# Assignment 1 - Counter dan Toggle Interaktif dengan useState

## Gambaran Tugas

Pada tugas ini, kamu akan melatih siklus fundamental interaktivitas di React: **User Event → Event Handler → `setState` → Re-render UI**. Kamu akan membangun dua widget interaktif yang sangat sering dijumpai di aplikasi web modern, yaitu `QuantityCounter` (pengatur jumlah pesanan barang dengan batas minimum dan maksimum) serta `PasswordInput` (kolom kata sandi dengan tombol *Show / Hide Password* dan indikator panjang karakter).

Melalui kedua komponen ini, kamu akan mempraktikkan *functional state updater* (`setState(prev => ...)`), penanganan `onClick` dan `onChange`, serta pengaturan atribut `disabled` dinamis berdasarkan nilai state terkini.

---

## Prasyarat & Struktur Folder

Buat proyek Vite React baru dan jalankan server pengembangan:

```bash
npm create vite@latest fe02-counter-toggle -- --template react
cd fe02-counter-toggle
npm install
npm run dev
```

Susun struktur folder `src/` seperti berikut:

```txt
src/
├── components/
│   ├── PasswordInput.jsx
│   └── QuantityCounter.jsx
├── App.css
├── App.jsx
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Bangun Komponen `QuantityCounter`**
   - Buat file `src/components/QuantityCounter.jsx` yang menerima props opsional `min = 0`, `max = 10`, `initialValue = 1`, dan `itemName = "Item"`.
   - Inisialisasi state `const [qty, setQty] = useState(initialValue)`.
   - Buat handler `handleDecrement`, `handleIncrement`, dan `handleReset` menggunakan **functional updater**:
     - `setQty((prev) => Math.max(min, prev - 1))`
     - `setQty((prev) => Math.min(max, prev + 1))`
   - Pasang `disabled={qty <= min}` pada tombol `-` dan `disabled={qty >= max}` pada tombol `+`.
2. **Langkah 2 — Bangun Komponen `PasswordInput`**
   - Buat file `src/components/PasswordInput.jsx` dengan dua state: `password` (`""`) dan `isVisible` (`false`).
   - Hubungkan elemen `<input>` secara *controlled* menggunakan `value={password}`, `onChange={(e) => setPassword(e.target.value)}`, serta `type={isVisible ? "text" : "password"}`.
   - Tambahkan tombol `<button type="button">` di sebelah input untuk membalik nilai `isVisible` memakai `setIsVisible((prev) => !prev)`.
   - Tampilkan informasi jumlah karakter yang sudah diketik dan status kekuatan dasar (`< 8` karakter = *"Terlalu pendek"*, `>= 8` karakter = *"Panjang karakter cukup"*).
3. **Langkah 3 — Rakit Halaman Demo di `App.jsx`**
   - Tampilkan kedua komponen di dalam halaman demo yang rapi di `src/App.jsx` sehingga keduanya dapat diuji secara berdampingan.

---

## Spesifikasi Komponen & Contoh Data / UI

### Spesifikasi State & Props

| Komponen | State / Prop | Tipe | Nilai Awal / Default | Peran di UI |
| --- | --- | --- | --- | --- |
| `QuantityCounter` | `min` / `max` (props) | `number` | `0` / `10` | Batas bawah dan batas atas nilai counter |
| `QuantityCounter` | `qty` (state) | `number` | `initialValue` (`1`) | Nilai kuantitas saat ini yang tampil di tengah tombol |
| `PasswordInput` | `password` (state) | `string` | `""` | Teks kata sandi pada controlled `<input>` |
| `PasswordInput` | `isVisible` (state) | `boolean` | `false` | Mengubah `type` input antara `"password"` dan `"text"` |

### Kerangka Komponen (`src/components/QuantityCounter.jsx`)

```jsx
import { useState } from "react";

export default function QuantityCounter({
  itemName = "Tiket Workshop",
  min = 0,
  max = 10,
  initialValue = 1,
}) {
  const [qty, setQty] = useState(initialValue);

  const handleDecrement = () => setQty((prev) => Math.max(min, prev - 1));
  const handleIncrement = () => setQty((prev) => Math.min(max, prev + 1));
  const handleReset = () => setQty(min);

  return (
    <section className="widget-card">
      <h3>{itemName}</h3>
      <div className="counter-controls">
        <button type="button" onClick={handleDecrement} disabled={qty <= min}>
          -
        </button>
        <span className="qty-value">{qty}</span>
        <button type="button" onClick={handleIncrement} disabled={qty >= max}>
          +
        </button>
        <button type="button" onClick={handleReset} disabled={qty === min}>
          Reset
        </button>
      </div>
      {qty === max ? <p className="hint-warning">Batas maksimum {max} item tercapai.</p> : null}
    </section>
  );
}
```

### Aturan Perilaku UI

- **Batas Minimum (`qty === 0`):** Tombol `-` dan tombol `Reset` nonaktif (`disabled`), serta teks petunjuk menampilkan `"Belum ada item dipilih"`.
- **Batas Maksimum (`qty === 10`):** Tombol `+` nonaktif (`disabled`) dan muncul pemberitahuan `"Batas maksimum 10 item tercapai"`.
- **Toggle Password:** Mengklik tombol `"Tampilkan"` mengubahnya menjadi `"Sembunyikan"` dan memperlihatkan teks asli tanpa menghapus isi input yang sudah diketik.

---

## Panduan Pengujian Mandiri

1. Klik tombol `-` hingga angka mencapai `0`: pastikan angka tidak pernah menjadi `-1` dan tombol `-` otomatis tidak bisa diklik lagi.
2. Klik tombol `+` berulang kali dengan cepat hingga angka mencapai `10`: pastikan angka berhenti tepat di `10` dan pesan batas maksimum tampil.
3. Klik tombol `Reset` saat angka berada di `6`: pastikan nilai langsung kembali ke `0`.
4. Ketik kata sandi pada `PasswordInput`, klik tombol toggle *Tampilkan / Sembunyikan*, lalu periksa melalui **Chrome DevTools → Elements** bahwa atribut `type` pada `<input>` benar-benar berganti antara `"password"` dan `"text"`.
5. Buka **React DevTools → Components** untuk memantau perubahan nilai hooks `State` secara real-time saat tombol ditekan.

---

## Checklist Pengumpulan

- [ ] `QuantityCounter` menggunakan *functional updater* `setQty((prev) => ...)` pada operasi tambah dan kurang.
- [ ] Nilai counter terjaga ketat di rentang `0` sampai `10` dengan status tombol `disabled` yang akurat.
- [ ] `PasswordInput` merupakan *controlled input* (`value` dan `onChange` terhubung ke state).
- [ ] Tombol toggle berhasil mengubah visibilitas password dengan `type="button"` tanpa me-reload halaman.
- [ ] Tidak ada pemanggilan handler langsung seperti `onClick={handleReset()}` dan Console bebas error.

---

[← Kembali ke Daftar Assignment](../README.md)
