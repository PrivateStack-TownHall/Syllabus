# Assignment 2 - Controlled Form Pendaftaran dengan Validasi Dasar

## Gambaran Tugas

Formulir adalah pintu utama input data pengguna pada hampir setiap aplikasi web. Di React, pendekatan standar untuk mengelola formulir adalah **Controlled Form**, di mana seluruh nilai field disimpan dalam state React dan diperbarui melalui satu fungsi `handleChange` terpadu.

Pada tugas ini, kamu akan membangun **Form Pendaftaran Peserta Workshop** yang mengelola 4 field berbeda (`fullName`, `email`, `track`, dan `agreeTerms`) di dalam **satu state object**, melakukan validasi sebelum data diterima, menampilkan pesan error spesifik per kolom, serta merender kartu ringkasan pendaftaran ketika submit berhasil.

---

## Prasyarat & Struktur Folder

Buat proyek Vite React baru untuk latihan formulir:

```bash
npm create vite@latest fe02-registration-form -- --template react
cd fe02-registration-form
npm install
npm run dev
```

Susun struktur folder `src/` seperti berikut:

```txt
src/
├── components/
│   ├── RegistrationForm.jsx
│   └── RegistrationSuccessCard.jsx
├── App.css
├── App.jsx
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan State Object Form, Error, & Data Sukses**
   - Di `src/components/RegistrationForm.jsx`, buat konstanta `INITIAL_FORM` berisi `{ fullName: "", email: "", track: "Frontend", agreeTerms: false }`.
   - Buat tiga state: `form` (`INITIAL_FORM`), `errors` (`{}`), dan `submittedData` (`null`).
2. **Langkah 2 — Buat Satu Fungsi `handleChange` Terpadu**
   - Baca `const { name, value, type, checked } = e.target`.
   - Perbarui state `form` secara immutable: `setForm((prev) => ({ ...prev, [name]: type === "checkbox" ? checked : value }))`.
   - Bersihkan pesan error pada field yang sedang diketik (`setErrors((prev) => ({ ...prev, [name]: "" }))`) agar pengalaman pengguna terasa responsif.
3. **Langkah 3 — Implementasikan Validasi pada `handleSubmit`**
   - Panggil `e.preventDefault()` di baris pertama agar browser tidak me-reload halaman.
   - Buat fungsi `validateForm(values)` yang mengembalikan objek `newErrors`:
     - `fullName.trim().length < 3` → `"Nama lengkap minimal 3 karakter."`
     - `!email.trim().includes("@") || !email.trim().includes(".")` → `"Masukkan alamat email yang valid."`
     - `!track` → `"Pilih salah satu jalur workshop."`
     - `agreeTerms !== true` → `"Kamu wajib menyetujui syarat & ketentuan."`
   - Jika `Object.keys(newErrors).length > 0`, simpan ke `setErrors(newErrors)` dan batalkan proses submit.
4. **Langkah 4 — Tampilkan Kartu Ringkasan Sukses & Reset Form**
   - Jika validasi lolos, simpan salinan data ke `setSubmittedData({ ...form, registeredAt: new Date().toLocaleTimeString("id-ID") })`, kosongkan `errors` menjadi `{}`, dan kembalikan `form` ke `INITIAL_FORM`.
   - Render komponen `RegistrationSuccessCard` untuk memperlihatkan ringkasan peserta yang baru saja terdaftar.

---

## Spesifikasi Komponen & Contoh Data / UI

### Spesifikasi Field Formulir

| Nama Field (`name`) | Elemen HTML | Tipe Nilai State | Aturan Validasi |
| --- | --- | --- | --- |
| `fullName` | `<input type="text">` | `string` | Wajib diisi, setelah `.trim()` minimal 3 karakter |
| `email` | `<input type="email">` | `string` | Wajib diisi, mengandung karakter `@` dan titik domain |
| `track` | `<select>` | `"Frontend" \| "Backend" \| "Fullstack"` | Wajib memilih satu opsi valid |
| `agreeTerms` | `<input type="checkbox">` | `boolean` | Wajib dicentang (`true`) sebelum dapat mendaftar |

### Contoh Handler Terpadu (`RegistrationForm.jsx`)

```jsx
const INITIAL_FORM = {
  fullName: "",
  email: "",
  track: "Frontend",
  agreeTerms: false,
};

function handleChange(e) {
  const { name, value, type, checked } = e.target;
  setForm((prev) => ({
    ...prev,
    [name]: type === "checkbox" ? checked : value,
  }));
  setErrors((prev) => ({ ...prev, [name]: "" }));
}
```

### Aturan Perilaku UI

- **Kondisi Error Validasi:** Setiap field yang tidak valid memiliki border merah dan teks pesan error spesifik tepat di bawah input tersebut (bukan menggunakan `window.alert()`).
- **Kondisi Submit Sukses:** Form kembali bersih ke nilai awal (`INITIAL_FORM`, checkbox kembali tidak tercentang), dan muncul kartu `RegistrationSuccessCard` berwarna hijau berisi Nama, Email, Jalur Workshop, serta jam pendaftaran.
- **Aksesibilitas Label:** Setiap `<label>` wajib terhubung ke input melalui pasangan `htmlFor` dan `id` (termasuk klik teks label pada checkbox ikut mencentang kotak).

---

## Panduan Pengujian Mandiri

1. Langsung klik tombol **Daftar Sekarang** saat form masih kosong: pastikan halaman **tidak reload** dan pesan error tampil di bawah `fullName`, `email`, serta `agreeTerms`.
2. Isi `fullName` dengan `"Al"` (2 huruf) dan `email` dengan `"budi"` (tanpa `@`), lalu submit: pastikan kedua error validasi tetap menahan pengiriman.
3. Ketik perbaikan pada kolom `fullName` hingga `"Alya Putri"`, lengkapi `email` dengan `"alya@mail.com"`, pilih jalur `"Fullstack"`, dan centang `agreeTerms`, lalu klik submit.
4. Pastikan kartu ringkasan sukses muncul menampilkan data `"Alya Putri"` - `"Fullstack"`, sementara seluruh kolom input kembali kosong dan siap menerima pendaftaran berikutnya.

---

## Checklist Pengumpulan

- [ ] Seluruh 4 field (`fullName`, `email`, `track`, `agreeTerms`) disimpan dalam 1 state object dan terikat secara *controlled*.
- [ ] Menggunakan 1 fungsi `handleChange` terpadu yang membedakan input teks/select (`value`) dan checkbox (`checked`).
- [ ] `e.preventDefault()` terpasang pada `onSubmit` elemen `<form>`.
- [ ] Pesan error tampil spesifik di bawah masing-masing field tanpa memakai `alert()`.
- [ ] Kartu ringkasan sukses tampil dan form otomatis ter-reset setelah data valid dikirim.

---

[← Kembali ke Daftar Assignment](../README.md)
