# Assignment 2 - Custom Hook useDebounce dan useLocalStorage

## Gambaran Tugas

Dua kebutuhan yang hampir selalu muncul di aplikasi produksi adalah: (1) menunda eksekusi pencarian hingga user selesai mengetik (**debounce**) agar aplikasi tidak memicu filter berat atau request beruntun pada setiap ketukan keyboard, dan (2) menyimpan state ke `localStorage` secara aman terhadap JSON rusak. Pada tugas ini kamu akan mengekstrak kedua pola tersebut ke dalam custom hook reusable **`useDebounce`** dan **`useLocalStorage`**, lalu memadukannya pada fitur **Pencarian Katalog Produk + Riwayat Pencarian Terakhir (*Recent Searches*)**.

## Prasyarat & Struktur Folder

Gunakan proyek Vite React + Tailwind CSS dengan struktur folder berikut:

```txt
src/
├── components/
│   ├── SearchBar.jsx
│   ├── RecentSearches.jsx
│   └── ProductGrid.jsx
├── data/
│   └── products.js
├── hooks/
│   ├── useDebounce.js
│   └── useLocalStorage.js
├── pages/
│   └── ProductSearchPage.jsx
└── App.jsx
```

## Langkah Pengerjaan

1. **Langkah 1 — Bangun `src/hooks/useDebounce.js`**:
   - Terima parameter `(value, delay = 400)`.
   - Simpan `debouncedValue` dalam `useState(value)`.
   - Di dalam `useEffect`, jalankan `const timerId = setTimeout(() => setDebouncedValue(value), delay)`.
   - Wajib kembalikan *cleanup function* `() => clearTimeout(timerId)` agar timer sebelumnya dibatalkan setiap kali user mengetik karakter baru sebelum `delay` habis.
2. **Langkah 2 — Bangun `src/hooks/useLocalStorage.js`**:
   - Terima parameter `(key, initialValue)` dan dukung *functional update* seperti `useState` biasa (`setValue((prev) => ...)`).
   - Gunakan `try/catch` saat `JSON.parse(localStorage.getItem(key))` pada lazy initializer; jika data corrupt (mis. `"{bad-json"`), kembalikan `initialValue` tanpa membuat aplikasi crash.
   - Sinkronkan perubahan ke `localStorage.setItem(key, JSON.stringify(storedValue))` di dalam `useEffect`, serta sediakan helper opsional atau cara bersih menghapus item.
3. **Langkah 3 — Siapkan Data & Halaman `ProductSearchPage`**:
   - Buat minimal 20 produk contoh di `src/data/products.js` (`id`, `name`, `category`, `price`).
   - Gunakan `searchInput` (`useState("")`) untuk input teks real-time dan `const debouncedSearch = useDebounce(searchInput, 400)` untuk memfilter daftar produk.
   - Tampilkan indikator kecil `"Mencari..."` ketika `searchInput !== debouncedSearch` sehingga user melihat efek debounce secara nyata.
4. **Langkah 4 — Integrasikan *Recent Searches* dengan `useLocalStorage`**:
   - Simpan array kata kunci terakhir menggunakan `useLocalStorage("recent_searches", [])` (maksimal 5 kata kunci unik terbaru, tanpa duplikat dan abaikan string kosong).
   - Otomatis tambahkan `debouncedSearch.trim()` (minimal 2 karakter) ke riwayat pencarian atau saat user menekan Enter.
   - Sediakan chip *Recent Searches* yang bisa diklik untuk mengisi ulang kotak pencarian, tombol hapus per item (`×`), dan tombol **"Hapus Semua Riwayat"**.

## Spesifikasi Teknis & Contoh Kode / Skenario UI

| Custom Hook | Parameter | Return Value | Catatan Penting |
| --- | --- | --- | --- |
| `useDebounce` | `(value, delay = 400)` | `debouncedValue` | Wajib `clearTimeout` pada cleanup `useEffect` |
| `useLocalStorage` | `(key, initialValue)` | `[storedValue, setValue]` | Wajib lazy init + `try/catch` untuk `JSON.parse` & `JSON.stringify` |

Contoh kerangka `src/hooks/useDebounce.js`:

```js
import { useEffect, useState } from "react";

export function useDebounce(value, delay = 400) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timerId = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => clearTimeout(timerId);
  }, [value, delay]);

  return debouncedValue;
}
```

**Perilaku Skenario UI yang Wajib Dipenuhi:**

- **Typing / Debouncing State**: Saat user mengetik `"mechanical keyboard"` dengan cepat, daftar hasil tidak berkedip di setiap huruf; indikator `"Menunggu ketikan selesai..."` tampil selama `400ms` lalu filter dijalankan sekali.
- **Empty State**: Jika `debouncedSearch` tidak cocok dengan produk mana pun, tampilkan pesan ramah `"Produk dengan kata kunci '...' tidak ditemukan"` beserta tombol **"Reset Pencarian"**.
- **Recent Searches Deduplication**: Mencari `"Mouse"` dua kali tidak membuat chip `"Mouse"` ganda, melainkan memindahkannya ke urutan paling atas (maksimal 5 chip).
- **Corrupt JSON Recovery**: Jika isi `localStorage` key `"recent_searches"` dirusak menjadi `"[[broken"` lewat DevTools lalu halaman di-refresh, halaman tetap tampil normal dengan riwayat kosong `[]`.

## Panduan Pengujian Mandiri

1. Ketik kata `"laptop"` secara cepat di input pencarian: amati indikator debounce dan pastikan riwayat pencarian hanya menyimpan `"laptop"`, bukan `"l"`, `"la"`, `"lap"`, `"lapt"`.
2. Klik salah satu chip *Recent Searches*: pastikan input langsung terisi dan daftar produk terfilter sesuai chip tersebut.
3. Buka **DevTools → Application → Local Storage**, ubah value `recent_searches` menjadi teks rusak `{oops`, lalu tekan **Refresh**: pastikan tidak ada *Uncaught SyntaxError* di Console.
4. Uji hapus satu chip dan klik **"Hapus Semua Riwayat"**, lalu refresh halaman untuk memastikan data di `localStorage` benar-benar ikut terbarui.

## Checklist Pengumpulan

- [ ] `useDebounce` berada di `src/hooks/useDebounce.js` dan membersihkan timer lewat cleanup `useEffect`
- [ ] `useLocalStorage` berada di `src/hooks/useLocalStorage.js` dengan lazy initializer dan `try/catch`
- [ ] Indikator status saat nilai input masih menunggu debounce ditampilkan dengan jelas di UI
- [ ] Riwayat *Recent Searches* membatasi maksimal 5 kata kunci unik, bisa diklik ulang, dan bisa dihapus
- [ ] Aplikasi tahan terhadap data JSON corrupt di `localStorage` tanpa crash

---

[← Kembali ke Daftar Assignment](../README.md)
