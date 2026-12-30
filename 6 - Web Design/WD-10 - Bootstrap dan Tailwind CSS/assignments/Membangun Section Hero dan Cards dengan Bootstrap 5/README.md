# Assignment 1 - Membangun Section Hero dan Cards dengan Bootstrap 5

## Gambaran Tugas

Pada tugas pertama modul framework ini, kamu akan merasakan seberapa cepat **Bootstrap 5** membangun halaman produk yang rapi dan responsif tanpa perlu menulis ratusan baris CSS dasar dari nol. Kamu akan memanfaatkan komponen siap pakai serta sistem **12-Column Responsive Grid** milik Bootstrap 5 melalui CDN resmi.

Halaman yang dibangun terdiri dari tiga bagian utama: **Responsive Navbar** (`navbar-expand-lg`), **Split Hero Section** (teks & tombol CTA di kolom kiri, ilustrasi/gambar di kolom kanan), serta **3 Feature Cards** sejajar dengan tinggi kartu seragam (`.h-100`).

## Prasyarat & Struktur Folder

Siapkan minimal 1 gambar hero/produk di folder `images/` dengan struktur berikut:

```txt
assignment-1-bootstrap-hero-cards/
├── index.html
├── css/
│   └── custom.css
└── images/
    └── hero-dashboard.jpg
```

*(Catatan: `css/custom.css` opsional dan hanya boleh berisi maksimal 10–15 baris aksen ringan jika diperlukan; minimal 95% tata letak wajib memanfaatkan class bawaan Bootstrap 5).*

## Langkah Pengerjaan

1. **Langkah 1 — Pasang CDN Bootstrap 5 CSS & JS Bundle**: Di dalam `index.html`, muat stylesheet Bootstrap 5.3 di `<head>` dan script `bootstrap.bundle.min.js` tepat sebelum `</body>` agar tombol toggle navbar mobile berfungsi otomatis.
2. **Langkah 2 — Bangun Navbar Responsif (`navbar-expand-lg`)**: Buat `<header>` berisi `<nav class="navbar navbar-expand-lg bg-white border-bottom sticky-top">`. Sertakan `.navbar-brand`, tombol `.navbar-toggler` dengan `data-bs-toggle="collapse"` dan `data-bs-target="#mainNav"`, serta daftar `.navbar-nav` berisi 4 menu dan 1 tombol CTA `.btn.btn-primary`.
3. **Langkah 3 — Bangun Split Hero Section dengan Grid Bootstrap**: Buat `<section class="py-5 bg-light">` berisi `.container` > `.row.align-items-center.g-5`. Gunakan `.col-12.col-lg-6` untuk kolom teks kiri (badge `.badge.text-bg-primary`, judul `<h1 class="display-5 fw-bold">`, paragraf `.lead.text-secondary`, serta grup 2 tombol `.btn-lg`) dan `.col-12.col-lg-6` untuk gambar kanan (`class="img-fluid rounded-4 shadow"`).
4. **Langkah 4 — Bangun Section 3 Feature Cards Sejajar**: Buat `<section class="py-5">` berisi `.container` > header section terpusat (`.text-center.mb-5`) > `.row.g-4`. Buat 3 kolom menggunakan `.col-12.col-md-6.col-lg-4` (1 kolom di HP, 2 kolom di tablet, 3 kolom di desktop!).
5. **Langkah 5 — Samakan Tinggi Kartu & Sejajarkan Tombol Bawah**: Di dalam tiap kolom, pasang `<article class="card h-100 shadow-sm border-0">` dengan `.card-body.d-flex.flex-column`. Dorong link/tombol bagian bawah kartu menggunakan utility `.mt-auto` milik Bootstrap agar ketiganya rata bawah sempurna.

## Spesifikasi Elemen & Panduan Kode

| Bagian Halaman | Class Bootstrap 5 Wajib | Perilaku Responsif |
| --- | --- | --- |
| Navbar | `navbar navbar-expand-lg sticky-top` + `collapse navbar-collapse` | Horizontal di `>= 992px`, collapse hamburger di bawahnya |
| Hero Layout | `container` > `row align-items-center g-5` > `col-12 col-lg-6` | Bertumpuk di mobile/tablet, berdampingan 50:50 di laptop |
| Gambar Hero | `img-fluid rounded-4 shadow` | Otomatis `max-width: 100%; height: auto` |
| Grid 3 Kartu | `row g-4` > `col-12 col-md-6 col-lg-4` | 1 kolom (HP) → 2 kolom (Tablet) → 3 kolom (Desktop) |
| Kartu Fitur | `card h-100 shadow-sm` + `card-body d-flex flex-column` + `mt-auto` | Tinggi kartu seragam & link bawah sejajar lurus |

**Contoh Kerangka Awal Grid Bootstrap 5:**

```html
<section id="fitur" class="py-5">
  <div class="container">
    <div class="text-center mx-auto mb-5" style="max-width: 600px;">
      <h2 class="fw-bold">Dirancang untuk Kecepatan Tim</h2>
      <p class="text-secondary">Komponen terstandar yang siap tampil rapi di semua ukuran layar.</p>
    </div>

    <div class="row g-4">
      <div class="col-12 col-md-6 col-lg-4">
        <article class="card h-100 border-0 shadow-sm">
          <div class="card-body d-flex flex-column p-4">
            <span class="badge text-bg-primary align-self-start mb-3">Otomatis</span>
            <h3 class="h5 card-title fw-bold">Sinkronisasi Real-Time</h3>
            <p class="card-text text-secondary">
              Perubahan data proyek langsung diperbarui ke seluruh perangkat anggota tim tanpa jeda.
            </p>
            <a href="#detail-1" class="btn btn-outline-primary mt-auto align-self-start">
              Pelajari Fitur
            </a>
          </div>
        </article>
      </div>
      <!-- Tambahkan Kartu 2 & Kartu 3 dengan struktur kolom yang sama -->
    </div>
  </div>
</section>
```

*(Tips: Hindari inline `style="..."`; jika ingin membatasi lebar judul tengah, gunakan kolom Bootstrap `row justify-content-center` > `col-lg-7 text-center` agar 100% bebas inline CSS!)*

## Panduan Pengujian Mandiri

1. **Verifikasi Hierarki `.container > .row > .col-*`**: Periksa panel **Elements** di DevTools; pastikan setiap `.col-*` merupakan anak langsung dari `.row` dan tidak ada horizontal scrollbar akibat margin negatif `.row` yang kehilangan `.container`.
2. **Uji Toggle Navbar Mobile**: Perkecil layar ke `375px`, lalu klik tombol ikon hamburger di kanan atas; pastikan daftar menu membuka dan menutup dengan animasi mulus (bukti `bootstrap.bundle.min.js` terpasang benar).
3. **Uji 3 Titik Breakpoint (`375px`, `768px`, `1280px`)**: Pastikan jumlah kolom kartu berubah dari 1 → 2 → 3 sesuai spesifikasi.

## Checklist Pengumpulan

- [ ] Bootstrap 5 CSS dan JS Bundle dimuat dengan benar dan bebas error di tab Console DevTools
- [ ] Navbar responsif menggunakan `navbar-expand-lg` dengan menu collapse yang berfungsi di layar mobile
- [ ] Hero Section tersusun 2 kolom responsif menggunakan Grid Bootstrap dan `img-fluid`
- [ ] Section Fitur menampilkan 3 kartu dengan `.row.g-4`, `.col-12.col-md-6.col-lg-4`, `.card.h-100`, dan tombol rata bawah `.mt-auto`
- [ ] Nol penggunaan inline style (`style="..."`) di dalam HTML

---

[← Kembali ke Daftar Assignment](../README.md)
