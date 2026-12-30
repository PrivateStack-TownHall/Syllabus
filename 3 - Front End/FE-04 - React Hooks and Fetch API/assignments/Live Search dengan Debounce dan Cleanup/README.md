# Assignment 2 - Live Search dengan Debounce dan Cleanup

## Gambaran Tugas

Memanggil endpoint pencarian API tepat di setiap event `onChange` papan ketik akan menembakkan puluhan request sia-sia dan memicu *race condition* ketika pengguna mengetik cepat.

Pada tugas ini, kamu akan membangun fitur **Live Product Search** menggunakan teknik **debounce `400ms`** berbasis `setTimeout` + cleanup `clearTimeout` di dalam `useEffect` (atau custom hook `useDebounce`), dipadukan dengan `AbortController` saat memanggil endpoint `https://dummyjson.com/products/search?q=...`.

---

## Prasyarat & Struktur Folder

Inisialisasi proyek Vite React + Tailwind CSS:

```bash
npm create vite@latest fe04-debounced-search -- --template react
cd fe04-debounced-search
npm install tailwindcss @tailwindcss/vite
npm run dev
```

Susun struktur folder di dalam `src/` seperti berikut:

```txt
src/
├── components/
│   ├── ProductSearchCard.jsx
│   └── SearchBar.jsx
├── hooks/
│   └── useDebounce.js
├── App.jsx
├── index.css
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Buat Custom Hook `useDebounce` (400ms)**
   - Buat `src/hooks/useDebounce.js` yang menerima `(value, delay = 400)`.
   - Di dalam `useEffect`, jadwalkan `const timerId = setTimeout(() => setDebouncedValue(value), delay)` dan kembalikan cleanup `return () => clearTimeout(timerId)`.
2. **Langkah 2 — Bangun Komponen `SearchBar` Terkontrol**
   - Ikat state `searchInput` ke `<input type="search">`.
   - Tambahkan tombol **Clear (`×` / Reset)** untuk mengosongkan `searchInput` dengan cepat serta indikator halus *"Menunggu ketikan..."* ketika `searchInput.trim() !== debouncedQuery`.
3. **Langkah 3 — Fetch Data Berdasarkan `debouncedQuery`**
   - Di `App.jsx`, panggil `const debouncedQuery = useDebounce(searchInput.trim(), 400)`.
   - Di dalam `useEffect(..., [debouncedQuery])`, pasang `AbortController` dan ambil data dari `https://dummyjson.com/products/search?q=${encodeURIComponent(debouncedQuery)}&limit=12`.
   - Simpan daftar `products` sekaligus angka `total` dari respons API.
4. **Langkah 4 — Tampilkan Ringkasan Jumlah Hasil & Empty State**
   - Tampilkan informasi jumlah hasil (mis. `"Menampilkan 12 dari 24 hasil untuk 'phone'"` atau `"Menampilkan katalog awal"` jika input kosong).
   - Jika hasil `0`, tampilkan kotak *Empty State* informatif beserta tombol **Reset Pencarian**.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak Hook & State Pencarian

| Variabel / Hook | Tipe Data | Peran Utama |
| --- | --- | --- |
| `searchInput` | `string` | State langsung yang terikat ke `value` elemen `<input>` |
| `debouncedQuery` | `string` | Nilai yang baru berubah `400ms` setelah user berhenti mengetik |
| `isTyping` | `boolean` | `searchInput.trim() !== debouncedQuery` (indikator sedang mengetik) |
| `totalResults` | `number` | Nilai `payload.total` dari respons JSON API |

### Contoh Implementasi `src/hooks/useDebounce.js`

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

### Aturan Perilaku UI

- **Efisiensi Network:** Mengetik kata `"smartphone"` (10 karakter) secara beruntun tanpa jeda panjang hanya boleh menghasilkan **1 request API** di tab Network setelah jari berhenti mengetik selama `400ms`.
- **Kondisi Hasil Kosong (`total === 0`):** Menampilkan pesan jelas `"Tidak ditemukan produk untuk kata kunci '<query>'."` dan tombol untuk mengosongkan kotak pencarian.
- **Kondisi Loading & Error:** Menampilkan indikator loading selama fetch berlangsung dan pesan error + tombol *Coba Lagi* apabila koneksi terputus.

---

## Panduan Pengujian Mandiri

1. Buka Chrome DevTools → tab **Network**, filter berdasarkan **Fetch/XHR**, lalu bersihkan log network (`Clear`).
2. Ketik kata `"laptop"` dengan cepat tanpa berhenti di kotak pencarian: perhatikan bahwa selama kamu mengetik tidak ada request keluar, dan tepat `400ms` setelah berhenti hanya muncul **1 request** `search?q=laptop`.
3. Ketik kata acak seperti `"xyznonexistent99"` dan pastikan *Empty State* tampil beserta tombol **Reset Pencarian** yang langsung mengembalikan daftar produk awal saat diklik.
4. Ketik satu kata, tunggu `500ms` di jaringan lambat (*Slow 3G*), lalu segera ketik kata lain sebelum request pertama selesai: pastikan request pertama berstatus `(canceled)` dan hasil akhirnya sesuai kata kedua.

---

## Checklist Pengumpulan

- [ ] State `searchInput` terpisah dari `debouncedQuery` dengan jeda `400ms` menggunakan `setTimeout` dan cleanup `clearTimeout`.
- [ ] Pemanggilan API memakai `AbortController` dan memeriksa `res.ok`.
- [ ] Indikator jumlah hasil pencarian tampil akurat dan *Empty State* muncul saat hasil berjumlah `0`.
- [ ] Pengujian ketik cepat 10 huruf di tab Network terbukti hanya memicu 1 request HTTP.

---

[← Kembali ke Daftar Assignment](../README.md)
