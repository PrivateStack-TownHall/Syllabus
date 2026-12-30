# Desain Form Aksesibel, Table Data, dan Navigasi

## Tujuan Pembelajaran

- Mampu merancang **Form** antarmuka yang jelas, aksesibel (`<label for>`, `<fieldset>`, `<legend>`), memiliki state fokus yang tegas, serta memberikan umpan balik validasi ramah pengguna.
- Mampu menata **Table** data tabular yang mudah dipindai melalui perataan kolom sesuai tipe data, `tabular-nums`, *status badge*, serta pembungkus responsif `overflow-x: auto`.
- Mampu membangun sistem **Navigation** lengkap mulai dari *Sticky Navbar*, indikator halaman aktif (`aria-current="page"`), menu mobile responsif, dropdown submenu, hingga *Breadcrumb*.

## Gambaran & Alur Konsep

Form, tabel, dan navigasi adalah tiga komponen fungsional tempat pengguna berinteraksi paling intens di sebuah website. Ketiganya tidak boleh hanya tampak estetik secara permukaan, melainkan wajib dirancang mengikuti prinsip **usability** dan **aksesibilitas keyboard**.

```mermaid
flowchart LR
    NAV["Navigation UX — Sticky Header, Active State, Mobile Drawer & Breadcrumb"] --> FLOW["Pengalaman Interaksi Web"]
    FRM["Form UX — Label Eksplisit, Fieldset, Focus Ring & Validasi"] --> FLOW
    TBL["Table UX — Semantic thead/tbody/tfoot, Right-Align Angka & Scroll Wrapper"] --> FLOW
```

Ketika navigasi menunjukkan lokasi pengguna dengan jujur, tabel menyajikan perbandingan angka yang lurus sejajar, dan formulir memandu pengisian data tanpa membingungkan, tingkat penyelesaian tugas pengguna (*task completion rate*) meningkat signifikan.

## Pembahasan Materi Inti

### 1. Desain Form Modern, Aksesibilitas Label & Validation States

Aturan emas UX Form: **atribut `placeholder` bukan pengganti `<label>`**. Begitu pengguna mengetikkan satu huruf, teks placeholder lenyap sehingga pengguna lupa kolom tersebut meminta data apa—dan pembaca layar (*screen reader*) kehilangan konteks utama input.

- Selalu hubungkan `<label for="email">` dengan `<input id="email">` secara eksplisit, serta wariskan font dokumen lewat `font: inherit;` karena secara default `<input>`, `<select>`, dan `<textarea>` memakai font sistem bawaan browser yang berbeda dari `body`.
- Kelompokkan kumpulan pilihan terkait (seperti radio metode pembayaran atau grup alamat pengiriman) memakai `<fieldset>` dan `<legend>`.
- Gunakan pseudo-class **`:user-invalid`** (lebih ramah dibanding `:invalid` murni yang langsung menyala merah padahal pengguna belum mulai mengetik!) dipadukan dengan focus ring lembut pada `:focus-visible` atau `:focus`:

```css
.form-control {
  width: 100%;
  min-height: 44px;
  padding: 10px 14px;
  font: inherit;
  border: 1px solid #cbd5e1;
  border-radius: 10px;
  background-color: #ffffff;
}

.form-control:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgb(37 99 235 / 0.2);
}

.form-control:user-invalid {
  border-color: #dc2626;
  background-color: #fef2f2;
}
```

### 2. Anatomi Tabel Data Terbaca & Responsif di Layar Sempit

Gunakan elemen `<table>` **khusus untuk data tabular** (laporan transaksi, jadwal, perbandingan fitur), bukan untuk menyusun layout halaman. Agar tabel ratusan angka mudah dipindai mata dalam hitungan detik:

| Jenis Kolom Data | Perataan Teks (`text-align`) | Tips Tipografi & Struktur |
| --- | --- | --- |
| Teks, Nama, Email, Deskripsi | Rata Kiri (`left`) | Gunakan `<th scope="col">` pada baris kepala `<thead>` |
| Status, Badge pendek, Ikon Aksi | Rata Kiri atau Tengah (`center`) | Gunakan *pill badge* kontras lembut (`Paid`, `Pending`) |
| Nominal Uang, Kuantitas, Persentase | **Rata Kanan (`right`)** | Pasang `font-variant-numeric: tabular-nums` agar digit satuan-ribuan lurus vertikal |

Agar tabel lebar tidak merusak layout halaman di layar ponsel `375px`, selalu bungkus `<table>` di dalam `<div class="table-responsive">` ber-`overflow-x: auto` dan aktifkan `border-collapse: collapse` pada tabelnya.

### 3. Pola Navigasi Responsif, Active Link & Breadcrumb

Navigasi utama wajib dibungkus elemen `<nav aria-label="Navigasi Utama">`. Tandai tautan halaman yang sedang aktif bukan hanya dengan warna visual, tetapi juga atribut aksesibilitas **`aria-current="page"`**. Untuk hierarki halaman bertingkat, tambahkan navigasi kedua berupa **Breadcrumb** menggunakan daftar berurut `<ol>` karena urutan jejak halaman bersifat sekuensial (*Beranda → Layanan → Web Design*).

## Contoh Implementasi Lengkap

Berikut contoh terpadu **Breadcrumb + Form Filter Singkat + Tabel Transaksi Responsif** yang menerapkan praktik terbaik aksesibilitas dan tipografi data:

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Tagihan Klien — Form, Table & Nav</title>
    <link rel="stylesheet" href="./style.css" />
  </head>
  <body>
    <header class="topbar">
      <div class="container nav-row">
        <a href="#" class="brand">FinDesk</a>
        <nav aria-label="Navigasi Utama">
          <ul class="nav-list">
            <li><a href="#ringkasan">Ringkasan</a></li>
            <li><a href="#tagihan" aria-current="page">Tagihan</a></li>
            <li><a href="#pengaturan">Pengaturan</a></li>
          </ul>
        </nav>
      </div>
    </header>

    <main class="container">
      <nav aria-label="Breadcrumb" class="breadcrumb">
        <ol>
          <li><a href="#">Beranda</a></li>
          <li><span aria-current="page">Riwayat Tagihan</span></li>
        </ol>
      </nav>

      <form class="filter-box">
        <div class="field">
          <label for="email-klien">Kirim Salinan Laporan ke Email</label>
          <input id="email-klien" type="email" class="form-control" placeholder="nama@perusahaan.id" required />
        </div>
        <button type="submit" class="btn-submit">Kirim PDF</button>
      </form>

      <div class="table-wrapper">
        <table class="data-table">
          <thead>
            <tr>
              <th scope="col">No. Invoice</th>
              <th scope="col">Pelanggan</th>
              <th scope="col">Status</th>
              <th scope="col" class="num">Nominal</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>INV-2026-014</td>
              <td>PT Nusantara Kreatif</td>
              <td><span class="status-paid">Lunas</span></td>
              <td class="num">Rp4.500.000</td>
            </tr>
            <tr>
              <td>INV-2026-015</td>
              <td>CV Sinar Abadi</td>
              <td><span class="status-pending">Menunggu</span></td>
              <td class="num">Rp1.250.000</td>
            </tr>
          </tbody>
        </table>
      </div>
    </main>
  </body>
</html>
```

```css
/* style.css */
*,
*::before,
*::after {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: system-ui, -apple-system, sans-serif;
  background-color: #f8fafc;
  color: #0f172a;
}

.container {
  max-width: 960px;
  margin-inline: auto;
  padding-inline: 20px;
}

.topbar {
  background: #ffffff;
  border-bottom: 1px solid #e2e8f0;
}

.nav-row,
.nav-list,
.breadcrumb ol {
  display: flex;
  align-items: center;
  gap: 20px;
  list-style: none;
  padding: 0;
}

.nav-row {
  justify-content: space-between;
  min-height: 64px;
}

.nav-list a[aria-current="page"] {
  color: #2563eb;
  font-weight: 700;
}

.breadcrumb li + li::before {
  content: "/ ";
  color: #94a3b8;
}

.filter-box {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-end;
  gap: 12px;
  margin-block: 20px 24px;
}

.form-control {
  display: block;
  min-width: 260px;
  min-height: 44px;
  margin-top: 6px;
  padding: 10px 14px;
  font: inherit;
  border: 1px solid #cbd5e1;
  border-radius: 10px;
}

.form-control:focus {
  outline: none;
  border-color: #2563eb;
  box-shadow: 0 0 0 3px rgb(37 99 235 / 0.2);
}

.btn-submit {
  min-height: 44px;
  padding: 10px 20px;
  font: inherit;
  font-weight: 600;
  border: none;
  border-radius: 10px;
  background: #2563eb;
  color: #ffffff;
  cursor: pointer;
}

.table-wrapper {
  width: 100%;
  overflow-x: auto;
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 14px;
}

.data-table {
  width: 100%;
  min-width: 560px;
  border-collapse: collapse;
}

.data-table th,
.data-table td {
  padding: 14px 16px;
  text-align: left;
  border-bottom: 1px solid #e2e8f0;
}

.data-table .num {
  text-align: right;
  font-variant-numeric: tabular-nums;
}

.status-paid {
  padding: 4px 10px;
  border-radius: 9999px;
  background: #dcfce7;
  color: #166534;
  font-size: 0.75rem;
  font-weight: 700;
}

.status-pending {
  padding: 4px 10px;
  border-radius: 9999px;
  background: #fef3c7;
  color: #92400e;
  font-size: 0.75rem;
  font-weight: 700;
}
```

## Kesalahan Umum & Solusinya

| Kesalahan Umum | Dampak pada Pengguna | Solusi yang Benar |
| --- | --- | --- |
| Menghapus `<label>` dan hanya mengandalkan `placeholder` | Pengguna bingung saat mengedit isian dan gagal audit aksesibilitas | Selalu tampilkan `<label for="id">` yang terhubung ke `id` input |
| Menulis `outline: none` pada input/link tanpa pengganti fokus | Pengguna keyboard kehilangan posisi kursor sepenuhnya | Ganti dengan `border-color` tegas + `box-shadow: 0 0 0 3px ...` atau `:focus-visible` |
| Lupa membungkus `<table>` dengan `overflow-x: auto` | Seluruh halaman ikut bergeser horizontal dan rusak di layar HP `375px` | Bungkus tabel di dalam `<div class="table-wrapper">` ber-`overflow-x: auto` |
| Meratakan kolom nominal uang ke kiri atau tengah | Perbandingan ratusan ribu vs jutaan rupiah sulit dibaca cepat | Ratakan kanan (`text-align: right`) baik pada `<th>` maupun `<td>` angka + `tabular-nums` |
| Lupa `font: inherit` pada `<input>`, `<select>`, `<textarea>` | Font di dalam kotak form tampak kecil dan berbeda sendiri dari tema halaman | Tambahkan `input, button, select, textarea { font: inherit; }` di CSS reset |

## Checklist Pemahaman

- [ ] Setiap kontrol input di form saya memiliki pasangan `<label for="...">` dan mewarisi `font: inherit`
- [ ] Saya memahami kapan menggunakan `<fieldset>` + `<legend>` serta perbedaan `type="radio"` vs `type="checkbox"`
- [ ] Tabel data saya menggunakan struktur `<thead>`, `<tbody>`, `<tfoot>`, `border-collapse: collapse`, dan perataan kanan untuk angka
- [ ] Tabel lebar selalu aman dibuka di layar `375px` berkat container `overflow-x: auto`
- [ ] Navigasi saya menandai halaman aktif dengan `aria-current="page"` dan tetap nyaman dioperasikan via keyboard maupun layar sentuh

---

[← Kembali ke Daftar Lessons](../README.md)
