# Assignment 2 - Layout Blog 2 Kolom Konten Utama dan Sidebar

## Gambaran Tugas

Ketika sebuah website memiliki banyak konten yang perlu dijelajahi—seperti blog teknologi, pusat bantuan, atau dokumentasi—pola **Layout 2 Kolom Asimetris** (sekitar **70% Konten Utama** + **30% Sidebar**) menjadi pilihan ideal. Kolom kiri menyajikan daftar artikel secara jelas, sementara kolom kanan menyediakan navigasi pendukung seperti kotak pencarian, kategori populer, dan formulir berlangganan buletin.

Pada tugas ini kamu akan membangun halaman beranda blog 2 kolom di dalam container `max-width: 1140px` yang tertata proporsional di layar desktop dan otomatis menumpuk menjadi 1 kolom rapi saat dibuka di layar mobile.

## Prasyarat & Struktur Folder

Siapkan minimal 4 gambar thumbnail artikel di dalam folder `images/`:

```txt
assignment-2-blog-2-kolom/
├── index.html
├── css/
│   └── styles.css
└── images/
    ├── post-1.jpg
    ├── post-2.jpg
    ├── post-3.jpg
    └── post-4.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan Container `1140px` & Header Blog**: Buat `<header class="blog-header">` di bagian atas halaman, lalu buat pembungkus utama `<div class="container blog-layout">` dengan `max-width: 1140px; margin-inline: auto; padding-inline: 20px;`.
2. **Langkah 2 — Susun Kolom Kiri (`<main class="post-feed">`)**: Masukkan minimal **4 kartu ringkasan artikel** (`<article class="post-card">`). Setiap kartu menampilkan gambar thumbnail, label kategori, judul artikel `<h2>` berisi link, tanggal rilis `<time>`, cuplikan 2 kalimat isi, dan tautan *"Baca Selengkapnya →"*.
3. **Langkah 3 — Susun Kolom Kanan (`<aside class="blog-sidebar">`)**: Buat **3 kotak widget** terpisah di dalam `<aside>`:
   - **Widget 1 — Pencarian**: `<form>` berisi `<label>`, `<input type="search" placeholder="Cari topik desain...">`, dan tombol Cari.
   - **Widget 2 — Daftar Kategori**: `<ul>` berisi minimal 5 kategori beserta badge jumlah artikel di sebelah kanannya.
   - **Widget 3 — Kotak Newsletter**: ajakan singkat berlangganan mingguan dengan input email dan tombol daftar penuh lebar.
4. **Langkah 4 — Atur Proporsi 2 Kolom (70% : 30%) dengan `gap`**: Gunakan CSS Grid (`grid-template-columns: minmax(0, 7fr) minmax(280px, 3fr)`) atau Flexbox dengan `gap: 32px` pada layar desktop (`@media (min-width: 900px)`), sementara untuk layar di bawah `900px` jadikan `1fr` (1 kolom bertumpuk vertikal).
5. **Langkah 5 — Jaga Alignment Atas Kedua Kolom**: Pastikan tepi atas kartu artikel pertama di kolom kiri sejajar lurus secara horizontal dengan tepi atas widget pencarian pertama di kolom kanan (`align-items: start`).

## Spesifikasi Elemen & Panduan Kode

| Area Layout | Elemen Semantik | Spesifikasi CSS Utama |
| --- | --- | --- |
| Pembungkus Halaman | `.container.blog-layout` | `max-width: 1140px; margin-inline: auto; gap: 32px` |
| Kolom Utama (~70%) | `<main class="post-feed">` | Memuat minimal 4 `<article class="post-card">` dengan thumbnail |
| Kolom Samping (~30%) | `<aside class="blog-sidebar">` | Memuat 3 widget (Search, Kategori + jumlah item, Newsletter) |
| Adaptasi Layar Sempit | Default Mobile → `@media (min-width: 900px)` | Mobile 1 kolom bertumpuk; Desktop 2 kolom berdampingan |

**Contoh Kerangka Awal CSS Layout 2 Kolom:**

```css
.container {
  width: 100%;
  max-width: 1140px;
  margin-inline: auto;
  padding-inline: 20px;
}

.blog-layout {
  display: grid;
  grid-template-columns: 1fr; /* Mobile default: 1 kolom nyaman */
  gap: 32px;
  padding-block: 36px 64px;
}

@media (min-width: 900px) {
  .blog-layout {
    grid-template-columns: minmax(0, 7fr) minmax(280px, 3fr);
    align-items: start;
  }
}

.post-card,
.widget-card {
  background-color: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
  padding: 24px;
}

.post-feed,
.blog-sidebar {
  display: flex;
  flex-direction: column;
  gap: 20px;
}
```

## Panduan Pengujian Mandiri

1. **Cek Kesejajaran Garis Atas (*Top Alignment*)**: Buka halaman pada lebar desktop `1280px`; tarik garis imajiner horizontal dari puncak kartu artikel pertama ke puncak kotak widget pencarian di kanan—keduanya harus sejajar rata atas tanpa selisih margin liar.
2. **Uji Transisi Mobile & Tablet (`375px` dan `768px`)**: Perkecil viewport di DevTools ke `375px`; pastikan kolom `<aside>` turun rapi ke bawah daftar artikel utama tanpa ada input pencarian atau kartu yang terpotong.
3. **Verifikasi Jarak `gap` di DevTools**: Klik badge `grid` pada `.blog-layout` di panel **Elements** untuk memeriksa jalur pemisah `32px` di antara kolom utama dan sidebar.

## Checklist Pengumpulan

- [ ] Dibungkus container terpusat `max-width: 1140px` dengan jarak aman `padding-inline`
- [ ] Kolom kiri (`<main>`) memuat minimal 4 kartu ringkasan artikel lengkap dengan thumbnail, tanggal `<time>`, judul, dan ringkasan
- [ ] Kolom kanan (`<aside>`) memuat lengkap 3 widget: Pencarian (dengan `<label>`), Daftar Kategori, dan Kotak Newsletter
- [ ] Proporsi desktop ~70% konten utama dan ~30% sidebar dipisahkan `gap` yang lega serta sejajar rata atas
- [ ] Otomatis menumpuk menjadi 1 kolom di layar mobile `375px` tanpa scrollbar horizontal

---

[← Kembali ke Daftar Assignment](../README.md)
