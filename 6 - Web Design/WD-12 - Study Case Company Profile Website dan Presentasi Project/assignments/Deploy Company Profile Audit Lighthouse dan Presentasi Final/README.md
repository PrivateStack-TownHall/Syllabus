# Assignment 4 - Deploy Company Profile Audit Lighthouse dan Presentasi Final

## Gambaran Tugas

Inilah tahap kelulusan akhir kurikulum Web Design! Keempat halaman **NusaCraft Digital Studio** (`index.html`, `about.html`, `services.html`, `contact.html`) yang sudah kamu bangun kini akan melewati proses *Quality Assurance (QA)* menyeluruh layaknya peluncuran website klien sungguhan: audit **Chrome Lighthouse** di keempat halaman sekaligus, publikasi online (*live deployment*), serta penyusunan dokumen & kerangka **Presentasi Final 5 Menit**.

Melalui tugas ini, kamu tidak hanya membuktikan kemampuan teknis menulis HTML dan CSS bersih, tetapi juga kemampuan mempertanggungjawabkan alasan di balik pemilihan tipografi, palet warna, tata letak responsif, dan standar aksesibilitas proyekmu.

## Prasyarat & Struktur Folder

Pastikan seluruh proyek `nusacraft-company-profile/` bersih, terkompresi, dan dilengkapi dokumentasi `README.md` final:

```txt
nusacraft-company-profile/
├── index.html
├── about.html
├── services.html
├── contact.html
├── README.md
├── css/
│   └── styles.css
└── assets/
    └── images/
        ├── favicon.svg
        ├── screenshot-desktop.png
        ├── screenshot-mobile.png
        └── (seluruh aset gambar terkompresi < 200 KB)
```

## Langkah Pengerjaan

1. **Langkah 1 — QA Konsistensi, Link & Responsivitas Lintas 4 Halaman**:
   - Uji keempat halaman pada lebar `375px`, `768px`, dan `1280px`. Pastikan nol horizontal scroll, nol teks dummy *Lorem Ipsum*, dan semua path relatif gambar/halaman sama persis besar-kecil hurufnya dengan nama file di folder.
   - Verifikasi setiap halaman memiliki `<title>` unik, `<meta name="description">` unik, favicon aktif, tepat satu `<h1>`, dan `aria-current="page"` yang akurat di Navbar.
2. **Langkah 2 — Audit Chrome Lighthouse pada Keempat Halaman**:
   - Buka jendela **Incognito** Chrome dan jalankan **Lighthouse** satu per satu pada `index.html`, `about.html`, `services.html`, dan `contact.html`.
   - Optimalkan temuan apa pun (kompresi gambar `.webp`, dimensi `width`/`height`, kontras teks sekunder, `aria-label` tombol) hingga rata-rata keempat halaman mencapai minimal:
     - **Performance `>= 85`**
     - **Accessibility `>= 95`**
     - **Best Practices `>= 95`**
     - **SEO `>= 90`**
3. **Langkah 3 — Deploy Website Multi-Halaman ke Hosting Publik**:
   - Publikasikan proyek ke **Vercel**, **Netlify**, atau **GitHub Pages**.
   - Buka Live URL tersebut dan klik seluruh menu berpindah halaman (`Home → About → Services → Contact`) langsung di server produksi untuk memastikan tidak ada `404 Not Found`.
4. **Langkah 4 — Susun Dokumen Presentasi & Ringkasan Proyek di `README.md`**:
   - Lengkapi `README.md` dengan struktur rapi yang siap menjadi panduan presentasi 5 menitmu:
     1. **Live Demo URL** & deskripsi singkat **NusaCraft Digital Studio** beserta target audiensnya.
     2. **Keputusan Desain (*Design Rationale*)**: palet warna 60-30-10 (kode HEX & alasan pemilihannya) serta pasangan Google Fonts yang dipakai.
     3. **Tangkapan Layar**: pratinjau tampilan Desktop (`1280px`) dan Mobile (`375px`).
     4. **Tabel Skor Lighthouse** untuk keempat halaman (`Home`, `About`, `Services`, `Contact`).
     5. **Refleksi Teknis**: 1–2 tantangan desain/CSS terbesar selama membangun 4 halaman dan solusi yang kamu terapkan.
5. **Langkah 5 — Latih Alur Presentasi Live 5 Menit**: Latih dirimu mempresentasikan proyek mengikuti alur: *1 menit Konsep & Brand System → 2 menit Live Demo Desktop & Mobile → 1 menit Tantangan Teknis → 1 menit Skor Lighthouse & Tanya Jawab*.

## Spesifikasi Elemen & Panduan Kode

| Kriteria Finalisasi | Target Minimum Kelulusan | Bukti yang Dicantumkan di `README.md` |
| --- | --- | --- |
| **Kelengkapan Multi-Halaman** | 4 halaman utuh terhubung tanpa broken link / gambar `404` | URL Live yang dapat diuji langsung |
| **Lighthouse Performance** | Rata-rata **`>= 85`** di keempat halaman | Tabel skor Lighthouse di `README.md` |
| **Lighthouse Accessibility** | Rata-rata **`>= 95`** di keempat halaman | Tabel skor Lighthouse di `README.md` |
| **Lighthouse Best Practices & SEO** | Best Practices **`>= 95`** & SEO **`>= 90`** | Tabel skor Lighthouse di `README.md` |
| **Dokumentasi & Presentasi** | Design rationale (warna + font), screenshot desktop & mobile, refleksi tantangan | Dokumen `README.md` terstruktur rapi |

**Contoh Template Tabel Skor & Design Rationale untuk `README.md` Proyekmu:**

```markdown
# NusaCraft Digital Studio — Company Profile

- **Live Demo URL**: https://nusacraft-studio.netlify.app
- **Target Audiens**: Startup teknologi & perusahaan menengah yang membutuhkan mitra UI/UX dan pengembangan web modern.

## Keputusan Sistem Desain (Design Rationale)

- **Tipografi**: `Plus Jakarta Sans` (Heading tegas & geometris) dipadukan `Inter` (keterbacaan tinggi pada tabel paket dan deskripsi studi kasus).
- **Palet Warna (60-30-10)**:
  - 60% Neutral Surface (`#F8FAFC` & `#FFFFFF`) — memberi ruang bersih agar visual portofolio klien menonjol.
  - 30% Deep Navy (`#0B132B`) — mencerminkan ketenangan, keandalan teknis, dan kontras teks `> 16:1`.
  - 10% Electric Indigo (`#4F46E5`) — memusatkan perhatian pada CTA utama dan elemen aktif.

## Hasil Audit Chrome Lighthouse (Live URL)

| Halaman | Performance | Accessibility | Best Practices | SEO |
| --- | :---: | :---: | :---: | :---: |
| `index.html` (Home) | 96 | 100 | 100 | 100 |
| `about.html` (About Us) | 95 | 100 | 100 | 100 |
| `services.html` (Services & Work) | 93 | 98 | 100 | 100 |
| `contact.html` (Contact) | 97 | 100 | 100 | 100 |
```

## Panduan Pengujian Mandiri

1. **Simulasi Latihan Waktu 5 Menit (*Stopwatch Dry-Run*)**: Nyalakan timer 5 menit di ponselmu, buka hanya 2 tab browser (**Live Website** dan **`README.md`**), lalu berbicaralah seolah menjelaskan kepada klien. Pastikan kamu tidak menghabiskan waktu untuk membuka file kode kecuali saat menunjuk 1 solusi teknis spesifik.
2. **Cek Semua Tautan Eksternal & Internal**: Klik setiap link di Navbar, tombol CTA di tengah halaman, dan ke-4 kolom Footer pada Live URL untuk menjamin 0 broken links.
3. **Uji Pengiriman Form Kontak di Live URL**: Pastikan saat tombol submit di `contact.html` ditekan, validasi berjalan baik dan halaman tidak mengarah ke halaman error `405 / 404`.

## Checklist Pengumpulan

- [ ] Keempat halaman (**Home, About Us, Services & Portfolio, Contact**) sudah ter-deploy online dan dapat diakses publik tanpa broken link
- [ ] Seluruh halaman berbagi satu sistem desain konsisten dan responsif penuh pada `375px`, `768px`, dan `1280px`
- [ ] Rata-rata skor Chrome Lighthouse keempat halaman memenuhi target: **Performance `>= 85`**, **Accessibility `>= 95`**, **Best Practices `>= 95`**, dan **SEO `>= 90`**
- [ ] `README.md` memuat lengkap Live URL, screenshot desktop & mobile, alasan pemilihan warna & tipografi, tabel skor Lighthouse 4 halaman, serta refleksi tantangan teknis
- [ ] Siap mendemokan proyek secara live (tampilan desktop & mobile) dan menjelaskan alasan keputusan desain dalam 5 menit

---

[← Kembali ke Daftar Assignment](../README.md)
