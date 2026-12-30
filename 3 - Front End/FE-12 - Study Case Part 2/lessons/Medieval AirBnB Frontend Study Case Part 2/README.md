# Final Study Case: Medieval AirBnB Frontend (Part 2)

## Tujuan Pembelajaran

Setelah menyelesaikan bagian kedua sekaligus tahap puncak kurikulum Front End ini, kamu diharapkan mampu:

- Menyelesaikan alur transaksi penuh sisi **Traveler** pada **Medieval AirBnB**: pengelolaan keranjang (`/cart`), konfirmasi pemesanan tahan konflik tanggal (`/checkout`), hingga riwayat dan rincian tagihan (`/invoices` & `/invoices/:id`).
- Menerapkan konsep **Price Snapshot** dan **Multi-Key Cache Invalidation** di TanStack Query agar badge keranjang, daftar invoice, ketersediaan tanggal properti, serta pusat notifikasi selalu tersinkronisasi tanpa reload halaman.
- Membangun portal manajemen khusus **Lord / Host** (`/host/dashboard` & `/host/listings/*`) lengkap dengan statistik properti, form CRUD ber-validasi React Hook Form + Zod, upload multi-gambar, dan pengaturan blokir tanggal, ditambah **Notification Center** (`/notifications`).
- Memoles kualitas produksi (*UI polishing*, `ErrorBoundary`, `React.lazy`, `vercel.json`, dokumentasi portofolio) dan men-deploy aplikasi akhir secara live ke **Vercel**.

---

## Gambaran & Alur Konsep

Pada **Part 2 (`FE-12`)**, dua sisi ekosistem marketplace akhirnya bertemu secara utuh: properti baru atau perubahan blokir tanggal yang disimpan oleh **Lord / Host** langsung memengaruhi katalog Explore Traveler; sebaliknya, ketika seorang **Traveler** mengeksekusi **Checkout**, sistem mengunci slot tanggal, mengosongkan keranjang, menerbitkan **Invoice** dengan harga terkunci (*price snapshot*), serta memicu notifikasi baru di **Notification Center**.

```mermaid
flowchart LR
    CART["/cart (Ubah Tanggal & Qty)"] --> CHK["/checkout (Review & Price Snapshot)"]
    CHK -- "POST /cart/checkout (201)" --> INV["/invoices/:id (Status: pending / paid)"]
    CHK -. "409 Conflict (Tanggal Bentrok)" .-> ALERT["Banner Konflik + Arahkan Perbaiki Tanggal"]
    INV --> INVL["Invalidate: cart, invoices, notifications, listings"]
    HOST["/host/listings/* (CRUD + Block Dates)"] --> INVL
```

---

## Pembahasan Materi Inti

### 1. Price Snapshot, Penanganan `409 Conflict`, & Multi-Key Cache Invalidation

Di aplikasi reservasi nyata, harga sewa sebuah kastel bisa diubah oleh Host kapan saja. Karena itu, tampilan **Checkout** dan **Invoice Detail** wajib merender nominal dari field `priceSnapshot` (harga per malam yang tercatat pada item transaksi saat dipesan), bukan menghitung ulang dari harga listing masa depan yang mungkin sudah berubah.

Selain itu, dua Traveler bisa saja memasukkan tanggal kastel yang sama ke keranjang masing-masing. Traveler pertama yang menekan **Confirm Booking** akan berhasil (`201 Created`), sedangkan Traveler kedua akan menerima respons **HTTP `409 Conflict`** dari backend. Antarmuka Checkout wajib menangkap status `409` tersebut dan menampilkan alert ramah yang memberi tahu item/tanggal mana yang baru saja terisi agar Traveler dapat kembali ke `/cart` menyesuaikan tanggal.

Saat checkout berhasil, satu aksi di server memengaruhi **empat domain data sekaligus**, sehingga `onSuccess` wajib melakukan invalidasi berantai:
- `["cart"]` (mengosongkan isi keranjang & mereset angka badge di `Navbar` menjadi `0`)
- `["invoices"]` (memunculkan invoice baru di daftar riwayat)
- `["notifications"]` (memperbarui angka lonceng notifikasi belum dibaca)
- `["listings"]` (memperbarui kalender ketersediaan tanggal properti terkait)

### 2. Portal Manajemen Host (`/host/dashboard` & `/host/listings/*`)

Halaman khusus role `host` dan `admin` menggunakan komponen form terstruktur berbasis **React Hook Form + Zod** yang dipakai bersama untuk pembuatan properti baru (`/host/listings/new`) maupun penyuntingan (`/host/listings/:id/edit`).

Hal penting pada form Host Listing:
- Validasi angka menggunakan `z.coerce.number()` untuk `pricePerNight` (`> 0`) dan `capacity` (`int >= 1`).
- Dukungan pengelolaan multi-gambar (daftar URL foto dengan preview thumbnail atau upload `FormData` `multipart/form-data` sesuai kontrak API backend-mu) beserta pemilihan gambar sampul utama.
- Pengaturan status aktif/nonaktif (`active` / `inactive`) dan blokir rentang tanggal pemeliharaan kastel agar tidak bisa dipesan Traveler.

### 3. Notification Center & Production Hardening Sebelum Deploy ke Vercel

Komponen lonceng di `Navbar` membaca jumlah notifikasi yang memiliki `isRead === false` dari query `["notifications"]`. Ketika pengguna menekan tombol **Mark as Read** (`PUT /notifications/:id/read` atau *Mark All as Read*), mutasi meng-invalidate `["notifications"]` sehingga angka badge di `Navbar` otomatis berkurang seketika.

Menjelang deployment final ke **Vercel**, lakukan tiga langkah *production hardening*:
1. Pecah bundel halaman `/host/*` dan `/invoices/*` menggunakan `React.lazy` + `<Suspense>`.
2. Pastikan `vercel.json` terpasang di root proyek dan `VITE_API_URL` menunjuk ke backend HTTPS live yang sudah mengizinkan origin Vercel pada `CORS_ORIGINS`.
3. Lakukan uji regresi manual menyeluruh untuk kedua alur (**Traveler Flow** & **Host Flow**) di layar desktop dan mobile.

---

## Contoh Implementasi Lengkap

Berikut contoh custom hook `useCheckoutMutation` yang menangani **multi-key cache invalidation**, ekstraksi pesan **HTTP `409 Conflict`**, serta redirect otomatis ke halaman detail invoice yang baru terbit:

```jsx
import { useMutation, useQueryClient } from "@tanstack/react-query";
import { useNavigate } from "react-router-dom";
import { cartService } from "../services/cart.service";

export function useCheckoutMutation() {
  const queryClient = useQueryClient();
  const navigate = useNavigate();

  return useMutation({
    mutationFn: (checkoutPayload) => cartService.checkout(checkoutPayload),
    onSuccess: (response) => {
      const createdInvoice = response?.data || response;

      // Invalidate seluruh domain cache yang terdampak transaksi checkout
      queryClient.invalidateQueries({ queryKey: ["cart"] });
      queryClient.invalidateQueries({ queryKey: ["invoices"] });
      queryClient.invalidateQueries({ queryKey: ["notifications"] });
      queryClient.invalidateQueries({ queryKey: ["listings"] });

      navigate(`/invoices/${createdInvoice.id}`, {
        replace: true,
        state: { justBooked: true },
      });
    },
  });
}

// Helper ekstraksi pesan error spesifik pada halaman CheckoutPage.jsx
export function getCheckoutErrorMessage(error) {
  const status = error?.response?.status;
  const serverMsg = error?.response?.data?.message;

  if (status === 409) {
    return (
      serverMsg ||
      "Maaf, salah satu tanggal menginap di keranjangmu baru saja dipesan Traveler lain. Silakan kembali ke Cart untuk memilih tanggal lain."
    );
  }
  if (status === 400) {
    return serverMsg || "Data pesanan belum lengkap atau terdapat tanggal yang tidak valid.";
  }
  return serverMsg || "Terjadi kendala saat memproses reservasi. Silakan coba beberapa saat lagi.";
}
```

---

## Kesalahan Umum & Solusinya

- **Angka badge Cart di `Navbar` masih tertulis `2` padahal sudah selesai Checkout:** Hanya meng-invalidate `["invoices"]` dan lupa memanggil `queryClient.invalidateQueries({ queryKey: ["cart"] })`. **Solusi:** Invalidate keempat key (`cart`, `invoices`, `notifications`, `listings`) di dalam `onSuccess` mutasi checkout.
- **Tombol *Confirm Booking* diklik ganda sehingga menerbitkan dua invoice atau error `409` sendiri:** Tombol tidak dikunci selama mutasi berjalan. **Solusi:** Pasang `disabled={checkoutMutation.isPending || cartItems.length === 0}`.
- **Halaman `/checkout` tetap bisa disubmit ketika keranjang kosong (mis. diakses lewat ketik URL langsung):** Mengirim request kosong ke backend. **Solusi:** Redirect otomatis ke `/cart` atau tampilkan tampilan *Keranjang Kosong* bila `cartItems.length === 0`.
- **Link `https://<app>.vercel.app/invoices/12` menghasilkan 404 saat di-refresh pada sesi demo:** Lupa menyertakan `vercel.json` di root frontend. **Solusi:** Pasang aturan rewrite `/(.*) -> /index.html` di `vercel.json` sebelum deploy final.

---

## Checklist Pemahaman

- [ ] Saya dapat membangun halaman `/cart`, `/checkout`, `/invoices`, dan `/invoices/:id` yang konsisten menggunakan `priceSnapshot` dan kalkulasi jumlah malam.
- [ ] Saya mampu menangani respons `409 Conflict` pada saat checkout secara elegan tanpa membuat aplikasi crash.
- [ ] Saya dapat membangun **Host Dashboard**, **Host Listing CRUD** (RHF + Zod + gambar + blokir tanggal), serta **Notification Center** (`Mark as Read`).
- [ ] Saya siap men-deploy proyek penuh **Medieval AirBnB** ke **Vercel**, menulis dokumentasi `README.md` portofolio, dan mendemokan alur Traveler maupun Host secara live.

---

[← Kembali ke Daftar Lessons](../README.md)
