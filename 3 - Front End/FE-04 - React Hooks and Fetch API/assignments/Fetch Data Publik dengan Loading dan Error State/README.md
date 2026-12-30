# Assignment 1 - Fetch Data Publik dengan Loading dan Error State

## Gambaran Tugas

Pada tugas pertama ini, kamu akan mempraktikkan pengambilan data asinkron dari REST API publik (`https://jsonplaceholder.typicode.com/posts?_limit=12`) di dalam `useEffect` saat komponen pertama kali dimuat (*mount*).

Fokus utamanya adalah memastikan pengalaman pengguna yang utuh di segala kondisi jaringan: menampilkan **Skeleton Loading** saat data sedang diambil, merender kartu artikel ketika berhasil, menangani kondisi daftar kosong (*empty state*), serta menampilkan kotak pesan error ramah lengkap dengan tombol **Coba Lagi** tanpa me-refresh seluruh tab browser.

---

## Prasyarat & Struktur Folder

Inisialisasi proyek Vite React + Tailwind CSS dengan perintah berikut:

```bash
npm create vite@latest fe04-public-fetch -- --template react
cd fe04-public-fetch
npm install tailwindcss @tailwindcss/vite
npm run dev
```

Susun struktur folder di dalam `src/` seperti berikut:

```txt
src/
├── components/
│   ├── ErrorBanner.jsx
│   ├── PostCard.jsx
│   └── PostSkeletonGrid.jsx
├── App.jsx
├── index.css
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan State Async di `App.jsx`**
   - Buat state `posts` (`[]`), `isLoading` (`true`), `error` (`null`), dan `reloadTrigger` (`0`).
   - Tambahkan juga tombol kecil opsional *"Simulasikan URL Rusak"* atau siapkan mekanisme retry yang menaikkan nilai `reloadTrigger`.
2. **Langkah 2 — Tulis `useEffect` dengan `fetch`, `res.ok`, dan `AbortController`**
   - Di dalam `useEffect(..., [reloadTrigger])`, inisialisasi `const controller = new AbortController()`.
   - Buat fungsi `async function loadPosts()` yang mengatur `setIsLoading(true)` dan `setError(null)`, memanggil `fetch(url, { signal: controller.signal })`, serta memeriksa `if (!res.ok) throw new Error(...)`.
   - Tangkap error di blok `catch`, abaikan jika `err.name === "AbortError"`, dan matikan `isLoading` di blok `finally` hanya jika `!controller.signal.aborted`.
   - Kembalikan cleanup `return () => controller.abort();`.
3. **Langkah 3 — Bangun Komponen `PostSkeletonGrid`, `ErrorBanner`, dan `PostCard`**
   - `PostSkeletonGrid`: Merender 6 kartu kerangka abu-abu beranimasi `animate-pulse` dengan tata letak grid yang sama persis dengan daftar kartu asli.
   - `ErrorBanner`: Menampilkan pesan error dan tombol **Coba Lagi** yang memanggil callback `onRetry`.
   - `PostCard`: Menampilkan badge nomor `Post #${post.id}`, judul berhuruf kapital di awal, dan isi ringkasan `post.body`.
4. **Langkah 4 — Rakit Alur Conditional Rendering di `App.jsx`**
   - Urutkan cabang tampilan secara tegas: `isLoading` → `error` → `posts.length === 0` → Grid `PostCard`.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak Endpoint & State UI

| Kondisi | State Aktif | Komponen yang Dirender |
| --- | --- | --- |
| Sedang memuat | `isLoading === true` | `<PostSkeletonGrid count={6} />` |
| Request gagal | `isLoading === false && error !== null` | `<ErrorBanner message={error} onRetry={...} />` |
| Data kosong | `!isLoading && !error && posts.length === 0` | Pesan *Empty State* `"Belum ada artikel tersedia."` |
| Request sukses | `!isLoading && !error && posts.length > 0` | Grid `<PostCard />` (`1 → 2 → 3` kolom) |

### Contoh Snippet Skeleton & Fetch Effect

```jsx
export function PostSkeletonGrid({ count = 6 }) {
  return (
    <div className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-3">
      {Array.from({ length: count }).map((_, idx) => (
        <div key={idx} className="animate-pulse rounded-2xl border border-slate-200 bg-white p-5">
          <div className="h-4 w-20 rounded bg-slate-200" />
          <div className="mt-4 h-5 w-3/4 rounded bg-slate-200" />
          <div className="mt-3 space-y-2">
            <div className="h-3 w-full rounded bg-slate-100" />
            <div className="h-3 w-5/6 rounded bg-slate-100" />
          </div>
        </div>
      ))}
    </div>
  );
}
```

### Aturan Perilaku UI

- **Validasi Status HTTP:** Jika URL diubah ke endpoint tidak valid seperti `/posts-salah` (HTTP `404`), aplikasi **wajib** masuk ke tampilan `ErrorBanner`, bukan crash saat merender `.map()`.
- **Retry Tanpa Full Reload:** Mengklik tombol **Coba Lagi** memicu ulang `useEffect` (menampilkan skeleton kembali lalu mengambil data), bukan memanggil `window.location.reload()`.
- **StrictMode Safe:** Saat berjalan di mode development React `StrictMode`, pembatalan request pertama oleh `AbortController` tidak boleh memunculkan pesan error palsu di layar.

---

## Panduan Pengujian Mandiri

1. Buka Chrome DevTools → tab **Network**, atur throttling ke **Slow 3G / Fast 3G**, lalu muat ulang halaman: pastikan `PostSkeletonGrid` beranimasi `animate-pulse` muncul terlebih dahulu sebelum berganti menjadi daftar post.
2. Pada tab **Network**, ubah mode menjadi **Offline**, lalu klik tombol refresh data / **Coba Lagi**: pastikan `ErrorBanner` tampil rapi tanpa crash di Console.
3. Kembalikan tab **Network** ke **No throttling (Online)**, lalu klik tombol **Coba Lagi** pada `ErrorBanner`: pastikan daftar 12 post langsung termuat kembali.
4. Uji skenario HTTP `404` dengan mengubah sementara path URL di kode menjadi `/posts-404`, pastikan pesan status HTTP tertangkap di `ErrorBanner`, lalu kembalikan URL seperti semula.

---

## Checklist Pengumpulan

- [ ] Fetch API dijalankan di dalam `useEffect` saat mount lengkap dengan cleanup `AbortController`.
- [ ] Kode memeriksa `if (!res.ok)` sebelum memproses JSON sehingga status `404/500` tertangani sebagai error.
- [ ] Tersedia tampilan **Skeleton Loading**, **Error Banner + tombol Coba Lagi**, **Empty State**, dan **Grid PostCard**.
- [ ] Console browser bersih dari error `AbortError` maupun unhandled promise rejection.

---

[← Kembali ke Daftar Assignment](../README.md)
