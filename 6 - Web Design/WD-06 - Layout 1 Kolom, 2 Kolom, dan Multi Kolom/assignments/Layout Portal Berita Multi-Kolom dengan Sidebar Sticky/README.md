# Assignment 4 - Layout Portal Berita Multi-Kolom dengan Sidebar Sticky

## Gambaran Tugas

Portal berita modern seperti *Kompas*, *The Guardian*, atau *TechCrunch* memadukan beberapa pola kolom sekaligus dalam satu halaman agar puluhan informasi tetap terorganisir dan mudah dipindai menurut tingkat kepentingannya.

Pada tugas akhir modul ini kamu akan merancang halaman depan **Portal Berita Multi-Kolom** yang mengombinasikan empat zona arsitektur layout: **Sticky Header + Bar Kategori**, **Zona Headline Sorotan 2 Kolom** (1 berita utama besar di kiri + 2 berita sorotan bertumpuk di kanan), **Zona Utama + Sidebar Trending Sticky** (daftar berita terbaru & grid 3 kolom kategori di kiri + panel *"Trending Hari Ini"* ber-`position: sticky` di kanan), serta **Footer 4 Kolom** di bagian penutup.

## Prasyarat & Struktur Folder

Siapkan minimal 5 gambar ilustrasi berita di dalam folder `images/`:

```txt
assignment-4-portal-berita-multikolom/
├── index.html
├── css/
│   └── styles.css
└── images/
    ├── headline-utama.jpg
    ├── sorotan-1.jpg
    ├── sorotan-2.jpg
    ├── berita-1.jpg
    └── berita-2.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Bangun Sticky Header & Bar Navigasi Kategori**: Buat `<header class="portal-header">` yang menempel di atas (`position: sticky; top: 0; z-index: 50;`) berisi logo portal berita, tanggal edisi hari ini, dan `<nav aria-label="Kategori Berita">` berisi tautan rubrik (*Nasional, Ekonomi, Teknologi, Desain, Olahraga*).
2. **Langkah 2 — Bangun Zona Atas: Headline 2 Kolom Asimetris**: Di dalam `<main class="container">`, buat `<section class="hero-grid">` dengan proporsi desktop sekitar `2fr 1fr`:
   - **Kiri**: 1 kartu Berita Utama berukuran besar lengkap dengan foto lebar, badge *"Laporan Utama"*, judul `<h1>`, ringkasan, dan waktu tayang.
   - **Kanan**: 2 kartu berita sorotan sekunder yang disusun vertikal memenuhi tinggi yang seimbang dengan kartu kiri.
3. **Langkah 3 — Bangun Zona Tengah: Feed Berita + Grid 3 Kolom + Sidebar Sticky**: Buat pembungkus 2 kolom `.content-with-sidebar` (`minmax(0, 1fr) 320px` dengan `align-items: start`):
   - **Area Kiri**: tampilkan daftar berita terbaru diikuti sub-section *"Pilihan Editor"* yang tersusun dalam **Grid 3 Kolom** kompak. Pastikan tinggi konten area kiri cukup panjang agar efek scroll terasa nyata.
   - **Area Kanan (`<aside class="trending-sidebar">`)**: pasang `position: sticky; top: 88px;` berisi daftar berurut `<ol>` **5 Berita Trending Hari Ini** dengan nomor urut besar bergaya editorial.
4. **Langkah 4 — Bangun Zona Bawah: Footer 4 Kolom**: Di luar pembungkus kolom tengah, buat `<footer class="portal-footer">` penuh lebar dengan container 4 kolom: (1) Tentang & Identitas Brand, (2) Rubrik Kategori, (3) Informasi Redaksi/Perusahaan, dan (4) Tautan Sosial Media & Newsletter.
5. **Langkah 5 — Pastikan Adaptasi Responsif Rapi**: Di layar mobile (`< 768px`), tumpuk seluruh zona menjadi 1 kolom dan matikan efek sticky sidebar (`position: static`) agar pengguna HP membaca berurutan dengan nyaman.

## Spesifikasi Elemen & Panduan Kode

| Zona Portal | Pola Kolom Desktop (`>= 1024px`) | Perilaku di Mobile (`< 768px`) |
| --- | --- | --- |
| Header Portal | Flex sebaris + `position: sticky; top: 0; z-index: 50` | Tetap rapi, link kategori dapat membungkus / digulir |
| Zona Headline Atas | 2 Kolom (`2fr 1fr`): 1 Berita Utama + 2 Sorotan Vertikal | Menumpuk 1 kolom berurutan |
| Zona Konten Tengah | 2 Kolom (`1fr 320px`) + sub-grid **3 Kolom** Pilihan Editor | Menumpuk 1 kolom |
| Sidebar Trending | `position: sticky; top: 88px` (`align-items: start` pada induk) | Kembali `position: static` di bawah berita terbaru |
| Footer Penutup | **4 Kolom** (`repeat(4, 1fr)` atau `2fr 1fr 1fr 1fr`) | Menumpuk 1 atau 2 kolom rapi |

**Contoh Pola Kunci Sticky Sidebar Berhenti Sebelum Footer:**

```css
.content-with-sidebar {
  display: grid;
  grid-template-columns: 1fr;
  gap: 32px;
  margin-block: 40px 56px;
}

.editor-picks-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
}

@media (min-width: 768px) {
  .editor-picks-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

@media (min-width: 1024px) {
  .content-with-sidebar {
    grid-template-columns: minmax(0, 1fr) 320px;
    align-items: start; /* Kunci agar tinggi aside tidak dipaksa sama dengan kolom kiri */
  }

  .trending-sidebar {
    position: sticky;
    top: 88px;
  }
}
```

## Panduan Pengujian Mandiri

1. **Uji Perjalanan Sticky Sidebar Hingga Menyentuh Footer**: Pada layar desktop `1280px`, gulir halaman dari puncak sampai ke bagian paling bawah. Pastikan panel *"Trending Hari Ini"* ikut menempel di `top: 88px` sepanjang pembacaan daftar berita, lalu **berhenti otomatis dengan anggun** tepat saat mencapai ujung bawah `.content-with-sidebar` tanpa menabrak Footer 4 Kolom!
2. **Cek Urutan Heading & Landmark**: Pastikan halaman hanya memiliki satu `<h1>` (pada berita utama atau identitas halaman), setiap section memiliki `<h2>`, dan judul kartu berita memakai `<h3>`.
3. **Uji Viewport Mobile `375px`**: Pastikan tidak ada satupun kolom yang terjepit sempit atau menyebabkan horizontal scroll di layar ponsel.

## Checklist Pengumpulan

- [ ] Sticky Header portal berita berfungsi rapi tanpa tertembus elemen kartu atau badge di bawahnya
- [ ] Zona Headline atas menampilkan komposisi 2 kolom (1 berita utama besar + 2 berita sorotan vertikal)
- [ ] Zona tengah memuat daftar berita + sub-grid 3 kolom serta Sidebar Trending ber-`position: sticky`
- [ ] Sidebar sticky terbukti ikut menempel saat scroll dan berhenti rapi sebelum masuk ke area Footer
- [ ] Footer bagian bawah tersusun atas 4 kolom informasi lengkap dan seluruh halaman responsif di `375px`–`1280px`

---

[← Kembali ke Daftar Assignment](../README.md)
