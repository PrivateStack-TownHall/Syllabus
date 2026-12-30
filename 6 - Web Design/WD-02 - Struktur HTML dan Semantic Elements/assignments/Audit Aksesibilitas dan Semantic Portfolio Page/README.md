# Assignment 4 - Audit Aksesibilitas dan Semantic Portfolio Page

## Gambaran Tugas

Pada proyek puncak modul `WD-02` ini, kamu akan menggabungkan keterampilan menyusun struktur HTML5 semantik dengan proses **Audit Aksesibilitas menggunakan Google Lighthouse**. Di tim rekayasa produk modern, sebuah halaman web tidak dianggap siap rilis apabila memiliki *accessibility blockers* seperti form tanpa label, tombol ikon tanpa nama aksesibel, atau kontras teks yang gagal terbaca.

Kamu akan membangun halaman **Portofolio Profesional Lengkap** (mencakup *Header, Hero, About, Projects, Testimonials, Contact Form,* dan *Footer*), lalu mengujinya dengan Lighthouse di Chrome DevTools hingga mencapai skor **Accessibility minimal 95** dan mendokumentasikan catatan auditmu di dalam file `README.md` proyek.

## Prasyarat & Struktur Folder

Siapkan folder proyek lengkap dengan file catatan `README.md` untuk laporan hasil auditmu:

```txt
semantic-portfolio-audit/
├── index.html
├── style.css
├── README.md
└── images/
    ├── profil.jpg
    ├── proyek-1.jpg
    ├── proyek-2.jpg
    └── proyek-3.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Rancang Arsitektur Landmark Lengkap**:
   - Tambahkan `.skip-link` di awal `<body>`.
   - Buat `<header>` dengan logo teks/gambar dan `<nav aria-label="Navigasi portofolio">`.
   - Buat `<main id="main-content">` yang berisi 5 `<section>` terstruktur: **Hero** (`<h1>`), **Tentang Saya** (`<h2>`), **Proyek Unggulan** (`<h2>` dengan 3 `<article>` berjudul `<h3>`), **Testimoni Klien** (`<h2>` dengan `<figure>` + `<blockquote>` + `<figcaption>`), dan **Kontak** (`<h2>`).
   - Tutup dengan `<footer>` yang memuat tautan profil eksternal.
2. **Langkah 2 — Bangun Form Kontak yang 100% Aksesibel**:
   - Di dalam section Kontak, buat `<form action="#" method="post">`.
   - Setiap kolom `<input>` (Nama, Email, Subjek) dan `<textarea>` (Pesan) **wajib** memiliki atribut `id` dan dipasangkan dengan `<label for="...">` yang terlihat jelas di layar (jangan hanya mengandalkan `placeholder` sebagai pengganti `<label>`!).
   - Gunakan tipe input yang semantik (`type="text"`, `type="email"`, atribut `required`) dan tombol `<button type="submit">Kirim Pesan</button>`.
3. **Langkah 3 — Beri Nama Aksesibel pada Link Ikon / Media Sosial**: Jika kamu menyertakan tautan singkat atau ikon sosial (mis. SVG atau singkatan), tambahkan `aria-label` yang jelas seperti `<a href="https://github.com/..." aria-label="Kunjungi profil GitHub Nama Kamu">`. Hindari teks link ambigu seperti hanya *"Klik di sini"* — gunakan teks deskriptif seperti *"Lihat studi kasus Aplikasi Kasir"*.
4. **Langkah 4 — Jalankan Audit Lighthouse & Perbaiki Temuan**: Buka halaman di Chrome (disarankan mode *Incognito* agar ekstensi browser tidak mengganggu hasil), jalankan **Lighthouse → Accessibility**, catat temuan awal bila skor belum mencapai `95`, perbaiki kode HTML/CSS-mu, lalu jalankan ulang hingga mencapai skor **95–100**.
5. **Langkah 5 — Tulis Catatan Audit di `README.md`**: Di dalam `semantic-portfolio-audit/README.md`, tuliskan skor Lighthouse Accessibility akhir yang kamu peroleh serta minimal **3 daftar pengecekan/perbaikan aksesibilitas** yang kamu terapkan di proyek ini.

## Spesifikasi Elemen & Panduan Visual

| Bagian Portofolio | Elemen Semantik & Aksesibilitas Wajib |
| --- | --- |
| Skip Navigation & Header | `<a href="#main-content" class="skip-link">`, `<header>`, `<nav aria-label="...">` |
| Section Hero & About | `<section>` di dalam `<main>`, satu `<h1>` utama, foto dengan `alt` bermakna |
| Section Projects | Minimal 3 `<article>`, masing-masing dengan `<h3>`, gambar `alt`, dan teks link spesifik |
| Section Testimonials | Minimal 2 testimoni memakai `<figure>`, `<blockquote>`, dan `<figcaption>` nama pemberi testimoni |
| Section Contact Form | `<form>`, pasangan `<label for="id">` + `<input id="id">`, `<textarea>`, `<button type="submit">` |
| Dokumentasi Audit | File `README.md` mencatat skor Lighthouse Accessibility (`95–100`) & 3 poin perbaikan |

**Contoh Pola Form Kontak & Testimoni Aksesibel (`index.html`):**

```html
<section id="testimonials" aria-labelledby="heading-testimoni">
  <h2 id="heading-testimoni">Testimoni Kolaborator</h2>
  <figure class="testimonial-card">
    <blockquote>
      <p>"Struktur kode HTML yang dikirim sangat rapi, mudah diintegrasikan, dan langsung lolos uji aksesibilitas."</p>
    </blockquote>
    <figcaption>— Dimas Saputra, Product Manager di StudioKreatif</figcaption>
  </figure>
</section>

<section id="contact" aria-labelledby="heading-kontak">
  <h2 id="heading-kontak">Hubungi Saya</h2>
  <form class="contact-form" action="#" method="post">
    <div class="form-group">
      <label for="full-name">Nama Lengkap</label>
      <input type="text" id="full-name" name="fullName" required autocomplete="name" />
    </div>

    <div class="form-group">
      <label for="email-address">Alamat Email</label>
      <input type="email" id="email-address" name="email" required autocomplete="email" />
    </div>

    <div class="form-group">
      <label for="message-body">Pesan Proyek</label>
      <textarea id="message-body" name="message" rows="4" required></textarea>
    </div>

    <button type="submit" class="btn-submit">Kirim Pesan</button>
  </form>
</section>
```

## Panduan Pengujian Mandiri

1. **Menjalankan Audit Lighthouse**:
   - Buka halaman via Live Server di jendela Chrome **Incognito** (`Ctrl + Shift + N`).
   - Tekan `F12` → buka tab **Lighthouse**.
   - Pilih **Mode: Navigation**, **Device: Desktop** (uji juga **Mobile**), dan centang **Accessibility** serta **Best Practices** + **SEO**.
   - Klik **Analyze page load** dan periksa setiap item di bawah bagian *Passed audits* maupun *Diagnostics*.
2. **Uji Klik Label Form**: Klik tepat pada teks label *"Alamat Email"*. Pastikan fokus ketik langsung aktif di kotak input email.
3. **Cek Teks Tautan Deskriptif**: Pastikan Lighthouse tidak melaporkan peringatan *"Links do not have descriptive text"* (hindari menulis `<a href="...">klik di sini</a>`).

## Checklist Pengumpulan

- [ ] Halaman portofolio memuat lengkap `<header>`, `<nav>`, `<main>` (Hero, About, Projects, Testimonials, Contact), dan `<footer>`
- [ ] Setiap `<input>` dan `<textarea>` pada form kontak terhubung ke `<label for="...">` yang sesuai
- [ ] Seluruh gambar memiliki `alt` bermakna dan seluruh tautan memiliki teks atau `aria-label` yang deskriptif
- [ ] Skor **Lighthouse Accessibility mencapai minimal 95** tanpa error landmark atau urutan heading
- [ ] File `README.md` di dalam folder proyek sudah berisi skor hasil audit dan ringkasan perbaikan aksesibilitas yang dilakukan

---

[← Kembali ke Daftar Assignment](../README.md)
