# Assignment 4 - Finalisasi Landing Page KopiNusa Responsif dan Deploy

## Gambaran Tugas

Sebuah karya web design baru benar-benar tuntas ketika sudah diuji kualitasnya secara menyeluruh dan **dapat diakses secara publik melalui URL internet nyata**, bukan hanya berjalan di `localhost` laptop sendiri. Pada tahap final proyek **KopiNusa Specialty Coffee** ini, kamu akan melakukan polesan akhir (*production polish*), optimisasi gambar & SEO dasar, audit performa serta aksesibilitas menggunakan **Chrome Lighthouse**, lalu mendeploy website ke layanan hosting statis modern (**GitHub Pages**, **Vercel**, atau **Netlify**).

Hasil akhir dari tugas ini adalah satu karya portofolio Landing Page utuh yang siap kamu bagikan ke calon klien atau perekrut!

## Prasyarat & Struktur Folder

Pastikan folder proyek `kopinusa-landing/` sudah lengkap memuat seluruh 7 section dari Assignment 1–3 ditambah file dokumentasi `README.md` proyek:

```txt
kopinusa-landing/
├── index.html
├── README.md
├── css/
│   └── styles.css
└── images/
    ├── favicon.svg
    ├── og-preview.jpg
    ├── hero-kopinusa.jpg
    └── (6 gambar menu & 3 foto avatar terkompresi < 200 KB)
```

## Langkah Pengerjaan

1. **Langkah 1 — Audit & Kompresi Seluruh Aset Gambar**:
   - Periksa ukuran setiap file di dalam folder `images/`. Kompres atau konversi gambar ke format `.webp` / `.jpg` optimal sehingga setiap gambar berukuran **`< 200 KB`**.
   - Pastikan gambar Hero utama **tidak** memakai `loading="lazy"` (agar *Largest Contentful Paint* cepat), sedangkan seluruh gambar di bawah Hero (6 foto menu & 3 avatar) memakai `loading="lazy"` beserta atribut `width`, `height`, dan `alt` yang bermakna.
2. **Langkah 2 — Lengkapi Metadata SEO, Open Graph & Favicon**:
   - Di dalam `<head>` `index.html`, pastikan terdapat `<title>` unik, `<meta name="description">` (120–155 karakter), ikon tab `<link rel="icon" href="./images/favicon.svg">`, serta minimal 3 tag Open Graph (`og:title`, `og:description`, `og:type`) agar tautan tampil menarik saat dibagikan di aplikasi pesan/sosial media.
3. **Langkah 3 — Uji Lintas Viewport (`375px`, `768px`, `1280px`)**:
   - Periksa setiap section dari Navbar hingga Footer pada ketiga ukuran layar tersebut. Pastikan nol horizontal scroll, ukuran target sentuh tombol `>= 44px`, dan tidak ada path gambar yang rusak (perhatikan huruf besar/kecil nama file karena server Linux di Vercel/Netlify/GitHub Pages bersifat **case-sensitive**!).
4. **Langkah 4 — Jalankan Audit Chrome Lighthouse (Mode Incognito)**:
   - Buka halaman di jendela **Incognito / Penyamaran** Chrome (agar ekstensi browser tidak mengganggu skor), buka DevTools → tab **Lighthouse**, pilih perangkat **Mobile** dan **Desktop**, lalu jalankan analisis keempat kategori.
   - Perbaiki setiap temuan hingga mencapai target minimal: **Performance `>= 85`**, **Accessibility `>= 95`**, **Best Practices `>= 95`**, dan **SEO `>= 90`**.
5. **Langkah 5 — Deploy Live & Dokumentasikan di `README.md`**:
   - Publikasikan folder `kopinusa-landing` ke **Vercel**, **Netlify** (bisa melalui fitur *Deploy manually / Drag-and-Drop* atau integrasi repositori), atau **GitHub Pages**.
   - Tulis file `README.md` proyek yang mencantumkan **Live Demo URL**, deskripsi singkat brand KopiNusa, daftar fitur/section, palet warna & font yang dipakai, serta tangkapan layar/catatan skor Lighthouse yang berhasil kamu raih.

## Spesifikasi Elemen & Panduan Kode

| Aspek Kesiapan Produksi | Standar Kualitas Wajib | Cara Verifikasi |
| --- | --- | --- |
| **Optimisasi Gambar** | Setiap file `< 200 KB`, `width` + `height` tertulis, `loading="lazy"` di bawah Hero | Tab **Network → Img** di DevTools |
| **Path Case-Sensitivity** | Nama file di HTML/CSS (`./images/kopi-gayo.jpg`) persis sama huruf kecilnya dengan file asli | Uji langsung di URL Live setelah deploy |
| **Responsivitas** | Rapi & bebas overflow di `375px`, `768px`, dan `1280px` | Device Toolbar Chrome DevTools |
| **Skor Lighthouse** | Performance `>= 85`, Accessibility `>= 95`, Best Practices `>= 95`, SEO `>= 90` | Tab **Lighthouse** (Incognito Window) |
| **Publikasi & Dokumentasi** | Live URL publik dapat diakses siapa saja + `README.md` lengkap | Buka Live URL dari browser ponsel / tab baru |

**Contoh Kelengkapan `<head>` Siap Produksi:**

```html
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>KopiNusa Specialty Coffee — Biji Kopi Nusantara Segar Sangrai</title>
  <meta
    name="description"
    content="Pesan biji kopi Arabika single origin Nusantara segar sangrai mingguan atau berlangganan rutin langsung dari KopiNusa."
  />
  <meta property="og:title" content="KopiNusa Specialty Coffee" />
  <meta
    property="og:description"
    content="Aroma segar pegunungan Nusantara dalam setiap seduhan pagi. Sangrai segar setiap minggu."
  />
  <meta property="og:type" content="website" />
  <link rel="icon" type="image/svg+xml" href="./images/favicon.svg" />
  <link rel="stylesheet" href="./css/styles.css" />
</head>
```

## Panduan Pengujian Mandiri

1. **Verifikasi URL Live di Perangkat Berbeda**: Setelah deploy ke Vercel / Netlify / GitHub Pages selesai, buka tautan `https://...` tersebut di ponselmu atau di jendela Incognito. Pastikan tidak ada gambar pecah (`404`) maupun file CSS yang gagal termuat.
2. **Audit Lighthouse Langsung pada URL Live**: Jalankan Chrome Lighthouse terhadap **URL Live yang sudah ter-deploy** (karena kompresi CDN hosting statis memberikan pengukuran performa jaringan paling akurat!).
3. **Tes Interaksi Menyeluruh**: Uji klik seluruh link di Sticky Navbar, tombol CTA di Hero, kartu Menu, kartu Paket Langganan, buka-tutup ke-5 item FAQ, submit form Newsletter, dan tautan di Footer.

## Checklist Pengumpulan

- [ ] Seluruh 7 section Landing Page **KopiNusa** menyatu utuh, konsisten, dan bebas teks placeholder *Lorem Ipsum*
- [ ] Semua gambar berukuran `< 200 KB`, memiliki atribut `alt`, `width`/`height`, dan `loading="lazy"` pada gambar di bawah Hero
- [ ] Lulus uji responsif tanpa horizontal scroll pada lebar `375px`, `768px`, dan `1280px`
- [ ] Meraih skor Chrome Lighthouse minimal **Performance `>= 85`**, **Accessibility `>= 95`**, **Best Practices `>= 95`**, dan **SEO `>= 90`**
- [ ] Website sudah ter-deploy online dan `README.md` proyek mencantumkan **Live URL** yang aktif beserta ringkasan skor Lighthouse

---

[← Kembali ke Daftar Assignment](../README.md)
