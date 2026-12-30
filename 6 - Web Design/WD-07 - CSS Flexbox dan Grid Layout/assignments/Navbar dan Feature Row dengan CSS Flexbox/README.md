# Assignment 1 - Navbar dan Feature Row dengan CSS Flexbox

## Gambaran Tugas

Pada tugas ini kamu akan membangun dua komponen antarmuka yang hampir selalu hadir di setiap website modern: **Navigation Bar (Navbar)** tiga kelompok elemen dan **Feature Row** berisi tiga kartu keunggulan produk. Tujuan utamanya adalah membiasakan diri menggunakan CSS Flexbox satu dimensi (`display: flex`) untuk mengatur perataan horizontal (`justify-content`), perataan vertikal (`align-items`), pembagian lebar kartu yang merata (`flex: 1`), serta mendorong tombol aksi agar selalu sejajar di dasar kartu menggunakan `margin-top: auto`.

Seluruh jarak antar elemen pada tugas ini wajib menggunakan properti `gap` pada flex container, bukan memberi `margin-right` manual pada satu per satu elemen anak.

## Prasyarat & Struktur Folder

Siapkan folder kerja dengan struktur berikut sebelum menulis kode:

```txt
assignment-1-flexbox-navbar-features/
├── index.html
├── css/
│   └── styles.css
└── assets/
    └── icons/
```

Pastikan `<meta name="viewport" content="width=device-width, initial-scale=1.0">` sudah terpasang di dalam `<head>` pada `index.html`, serta hubungkan `css/styles.css` menggunakan tag `<link>`.

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan Reset & Container Dasar**: Di `css/styles.css`, terapkan `box-sizing: border-box` pada semua elemen, atur font keluarga modern (`system-ui` atau Google Fonts), dan buat class `.container` dengan `max-width: 1140px; margin-inline: auto; padding-inline: 1.25rem;`.
2. **Langkah 2 — Bangun Struktur HTML Navbar**: Buat elemen semantik `<header>` yang memuat `<nav class="navbar container">`. Bagi isi `<nav>` menjadi 3 kelompok langsung: link logo merek di kiri (`.brand`), daftar `<ul>` berisi 4 link navigasi di tengah (`.nav-links`), dan `<div class="nav-actions">` berisi 2 tombol (`Masuk` dan `Mulai Gratis`) di kanan.
3. **Langkah 3 — Terapkan Flexbox pada Navbar**: Berikan `display: flex; justify-content: space-between; align-items: center; gap: 1.5rem;` pada `.navbar`. Berikan juga `display: flex; align-items: center; gap: 1.75rem; list-style: none;` pada `.nav-links` serta `display: flex; gap: 0.75rem;` pada `.nav-actions`.
4. **Langkah 4 — Bangun Section 3 Feature Cards**: Di dalam `<main>`, buat `<section class="features container">` berisi judul section dan `<div class="feature-row">` dengan 3 `<article class="feature-card">`. Sengaja buat panjang paragraf deskripsi berbeda-beda (misalnya kartu pertama 2 baris, kartu kedua 4 baris, kartu ketiga 3 baris) untuk menguji keseragaman tinggi kartu.
5. **Langkah 5 — Sejajarkan Tinggi Kartu & Tombol Bawah**: Pada `.feature-row`, pasang `display: flex; flex-wrap: wrap; gap: 1.5rem;`. Pada `.feature-card`, pasang `flex: 1 1 280px; display: flex; flex-direction: column; gap: 0.75rem;`. Terakhir, tambahkan `margin-top: auto;` pada link atau tombol CTA di bagian bawah kartu agar ketiganya rata bawah sempurna.

## Spesifikasi Layout & Panduan Visual

| Komponen / Selector | Peran Flexbox | Properti Kunci CSS | Target Visual |
| --- | --- | --- | --- |
| `.navbar` | Flex Container (Row) | `display: flex`, `justify-content: space-between`, `align-items: center`, `gap: 1.5rem` | Logo kiri, menu tengah, aksi kanan sejajar vertikal |
| `.nav-links` | Nested Flex Container | `display: flex`, `gap: 1.75rem`, `flex-wrap: wrap` | 4 item navigasi berjarak konsisten tanpa bullet |
| `.feature-row` | Flex Container Kartu | `display: flex`, `flex-wrap: wrap`, `gap: 1.5rem` | 3 kartu berjejer di layar lebar dan turun rapi di layar sempit |
| `.feature-card` | Flex Item + Column Container | `flex: 1 1 280px`, `display: flex`, `flex-direction: column` | Tinggi semua kartu dalam satu baris otomatis sama |
| `.card-cta` | Flex Child Penutup | `margin-top: auto`, `align-self: flex-start` | Tombol aksi selalu menempel rata di dasar kartu |

Berikut acuan struktur awal HTML dan CSS yang dapat kamu kembangkan:

```html
<header class="site-header">
  <nav class="navbar container" aria-label="Navigasi Utama">
    <a href="#" class="brand">FlexCraft</a>
    <ul class="nav-links">
      <li><a href="#fitur">Fitur</a></li>
      <li><a href="#solusi">Solusi</a></li>
      <li><a href="#harga">Harga</a></li>
      <li><a href="#kontak">Kontak</a></li>
    </ul>
    <div class="nav-actions">
      <a href="#masuk" class="btn btn-ghost">Masuk</a>
      <a href="#daftar" class="btn btn-primary">Mulai Gratis</a>
    </div>
  </nav>
</header>
```

```css
.feature-row {
  display: flex;
  flex-wrap: wrap;
  gap: 1.5rem;
}

.feature-card {
  flex: 1 1 280px;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 1.5rem;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  background-color: #ffffff;
}

.feature-card .card-link {
  margin-top: auto;
  font-weight: 600;
}
```

## Panduan Pengujian Mandiri

1. **Inspeksi Overlay Flexbox di DevTools**: Buka Chrome DevTools (`F12`), klik badge `flex` di samping `<nav class="navbar">` dan `<div class="feature-row">` pada panel Elements untuk memverifikasi ruang distribusi dan area `gap` berwarna arsir.
2. **Uji Responsivitas Viewport**: Aktifkan Device Toolbar (`Ctrl+Shift+M`), lalu uji di lebar `1280px` (3 kartu sejajar), `768px` (kartu membungkus rapi berkat `flex-wrap: wrap`), dan `375px` (kartu menumpuk 1 kolom tanpa scrollbar horizontal).
3. **Uji Navigasi Keyboard & Aksesibilitas**: Tekan tombol `Tab` berulang kali dari logo hingga kartu terakhir; pastikan setiap link dan tombol menampilkan indikator fokus yang jelas, lalu jalankan audit **Lighthouse** kategori *Accessibility* (target skor minimal `95`).

## Checklist Pengumpulan

- [ ] Navbar memiliki logo di kiri, 4 link navigasi di tengah, dan 2 tombol aksi di kanan yang sejajar vertikal (`align-items: center`)
- [ ] Seluruh jarak antar item di Navbar maupun Feature Row menggunakan `gap` (bukan hack `margin-right` pada tiap anak)
- [ ] Ketiga Feature Card memiliki tinggi kotak yang sama walaupun jumlah kalimat deskripsinya berbeda
- [ ] Tombol atau link aksi di setiap kartu sejajar rata bawah menggunakan `margin-top: auto`
- [ ] Tidak muncul horizontal scrollbar saat diuji pada lebar layar `375px`, `768px`, dan `1280px`

---

[← Kembali ke Daftar Assignment](../README.md)
