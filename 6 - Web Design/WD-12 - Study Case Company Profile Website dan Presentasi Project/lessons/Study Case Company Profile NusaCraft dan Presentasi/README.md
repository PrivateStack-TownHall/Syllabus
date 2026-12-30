# Study Case: Company Profile NusaCraft Digital Studio & Presentasi Project

## Tujuan Pembelajaran

- Memahami perbedaan tujuan bisnis dan arsitektur informasi antara **Landing Page** satu halaman dan **Company Profile Website** multi-halaman.
- Mampu merancang dan membangun website **NusaCraft Digital Studio** yang terdiri dari **4 halaman terhubung** (`index.html`, `about.html`, `services.html`, `contact.html`) menggunakan satu sistem stylesheet bersama (*shared brand system*).
- Mampu mengaudit kesiapan produksi lintas halaman (SEO unik per halaman, aksesibilitas, responsivitas, deployment) serta mempresentasikan alasan keputusan desain secara meyakinkan dalam 5 menit.

## Gambaran & Alur Konsep

Jika sebuah *Landing Page* dirancang untuk mendorong satu aksi konversi cepat pada satu penawaran spesifik, maka **Company Profile Website** bertugas membangun **kredibilitas, kepercayaan jangka panjang, dan kejelasan kapabilitas perusahaan** bagi berbagai pemangku kepentingan—mulai dari calon klien korporat, mitra bisnis, hingga talenta yang ingin bergabung.

Pada proyek puncak kurikulum Web Design ini, kamu akan membangun website resmi **NusaCraft Digital Studio** (studio desain UI/UX dan pengembangan produk digital) dengan arsitektur multi-halaman yang berbagi satu sumber kebenaran CSS:

```mermaid
flowchart TD
    TOKENS["css/styles.css — Shared Brand Tokens, Sticky Navbar, Components & Footer"] --> HOME["index.html — Home (Hero Agency, Statistik Kunci, Highlight Layanan & Karya)"]
    TOKENS --> ABOUT["about.html — About Us (Cerita Studio, Visi Misi, Timeline 2022-2026 & Grid Tim)"]
    TOKENS --> SERV["services.html — Services & Portfolio (3 Layanan, Tabel Paket & 6 Studi Kasus)"]
    TOKENS --> CONT["contact.html — Contact (Info Kantor, Jam Kerja & Form Permintaan Proyek)"]
```

Keempat file HTML tersebut memanggil file `./css/styles.css` yang **sama persis**. Dengan demikian, setiap perubahan pada warna brand, radius tombol, atau tata letak header otomatis berlaku konsisten di seluruh halaman tanpa duplikasi kode.

## Pembahasan Materi Inti

### 1. Perbedaan Strategis Landing Page vs Company Profile Multi-Halaman

| Dimensi Desain | Landing Page (`WD-11 — KopiNusa`) | Company Profile (`WD-12 — NusaCraft`) |
| --- | --- | --- |
| Fokus Utama | Satu kampanye / produk dengan 1 konversi langsung | Profil menyeluruh organisasi, rekam jejak, tim, & layanan |
| Struktur Navigasi | Anchor links dalam 1 halaman (`#menu`, `#faq`) | Navigasi lintas dokumen HTML (`./about.html`, `./services.html`) |
| Penanda Lokasi | Posisi scroll halaman | State aktif `aria-current="page"` pada menu halaman yang dibuka + Breadcrumb |
| Metadata SEO | 1 pasang `<title>` & `<meta name="description">` | **Wajib unik di setiap halaman** sesuai topik halamannya |

### 2. Arsitektur Shared Stylesheet, Komponen Konsisten & Metadata Unik

Tantangan paling umum saat membangun website multi-halaman secara statis adalah menjaga **Header Navbar** dan **Footer** tampak 100% identik ketika pengguna berpindah dari *Home* ke *About*, *Services*, dan *Contact*. Satu-satunya perbedaan di dalam markup `<nav>` keempat halaman hanyalah letak atribut **`aria-current="page"`**:

```html
<!-- Potongan <nav> pada halaman services.html -->
<ul class="nav-links">
  <li><a href="./index.html">Home</a></li>
  <li><a href="./about.html">About Us</a></li>
  <li><a href="./services.html" aria-current="page">Services &amp; Work</a></li>
  <li><a href="./contact.html">Contact</a></li>
</ul>
```

Di dalam `<head>`, pastikan setiap halaman memiliki `<title>` berpola `Nama Halaman — NusaCraft Digital Studio` serta `<meta name="description">` tersendiri agar mesin pencari mengindeks keempat halaman secara akurat.

### 3. Seni Mempresentasikan Proyek Web Design (Format Pitch 5 Menit)

Seorang web designer profesional tidak hanya dinilai dari kerapian kodenya, tetapi juga dari kemampuannya **mengomunikasikan alasan di balik keputusan desain** (*design rationale*) kepada klien atau tim produk. Hindari membacakan baris kode HTML/CSS satu per satu saat presentasi; fokuslah pada struktur cerita 5 menit berikut:

1. **Menit 1 — Konteks Brand & Sistem Desain**: Perkenalkan identitas **NusaCraft Digital Studio**, target kliennya, serta alasan pemilihan palet warna 60-30-10 dan pasangan tipografi yang merepresentasikan karakter studio.
2. **Menit 2–3 — Live Demo Lintas Halaman & Responsivitas**: Buka **Live URL** hasil deploy. Tunjukkan alur berpindah dari *Home → About (Timeline & Tim) → Services (Tabel Paket & 6 Portfolio) → Contact (Validasi Form)*, lalu aktifkan tampilan mobile `375px` untuk membuktikan kenyamanan responsifnya.
3. **Menit 4 — Tantangan Teknis & Solusi**: Ceritakan 1–2 masalah desain/CSS paling menarik yang berhasil kamu pecahkan (misalnya menjaga konsistensi komponen multi-halaman, merapikan tabel layanan di layar ponsel, atau menaikkan kontras warna).
4. **Menit 5 — Bukti Kualitas Lighthouse & Diskusi**: Tunjukkan hasil skor **Chrome Lighthouse** (Performance, Accessibility, Best Practices, SEO) dan buka sesi umpan balik dengan percaya diri.

## Contoh Implementasi Lengkap

Berikut contoh fondasi **Shared Brand System (`css/styles.css`)** beserta pola komponen **Page Hero + Timeline Vertikal** yang dapat dipakai lintas halaman **NusaCraft Digital Studio**:

```html
<!-- Potongan about.html (Menggunakan Shared Header, Page Banner & Timeline) -->
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>About Us — NusaCraft Digital Studio</title>
    <meta
      name="description"
      content="Kenali perjalanan NusaCraft Digital Studio sejak 2022, visi desain kami, dan tim multidisiplin di balik setiap produk digital."
    />
    <link rel="stylesheet" href="./css/styles.css" />
  </head>
  <body>
    <header class="site-header">
      <nav class="navbar container" aria-label="Navigasi Utama">
        <a href="./index.html" class="brand">NusaCraft<span>.</span></a>
        <ul class="nav-links">
          <li><a href="./index.html">Home</a></li>
          <li><a href="./about.html" aria-current="page">About</a></li>
          <li><a href="./services.html">Services</a></li>
          <li><a href="./contact.html">Contact</a></li>
        </ul>
        <a href="./contact.html" class="btn btn-primary">Mulai Proyek</a>
      </nav>
    </header>

    <main>
      <section class="page-banner container">
        <span class="eyebrow">Tentang Studio Kami</span>
        <h1>Merancang Produk Digital yang Jernih, Cepat, dan Manusiawi</h1>
      </section>

      <section class="container section-pad">
        <h2>Perjalanan NusaCraft</h2>
        <ol class="timeline">
          <li class="timeline-item">
            <span class="timeline-year">2022</span>
            <h3>Studio Didirikan di Bandung</h3>
            <p>Memulai perjalanan sebagai kolektif 3 desainer antarmuka untuk UMKM dan startup lokal.</p>
          </li>
          <li class="timeline-item">
            <span class="timeline-year">2026</span>
            <h3>50+ Produk Digital Diluncurkan</h3>
            <p>Dipercaya klien lintas Asia Tenggara untuk membangun sistem desain dan website berkinerja tinggi.</p>
          </li>
        </ol>
      </section>
    </main>
  </body>
</html>
```

```css
/* css/styles.css (Shared Stylesheet untuk Seluruh 4 Halaman) */
*,
*::before,
*::after {
  box-sizing: border-box;
}

:root {
  --bg-page: #f8fafc;
  --surface: #ffffff;
  --navy-950: #0b132b;
  --slate-600: #475569;
  --indigo-600: #4f46e5;
  --indigo-700: #4338ca;
  --border: #e2e8f0;
  --radius-lg: 16px;
}

body {
  margin: 0;
  font-family: "Plus Jakarta Sans", system-ui, -apple-system, sans-serif;
  background-color: var(--bg-page);
  color: var(--navy-950);
  line-height: 1.65;
}

.container {
  width: 100%;
  max-width: 1140px;
  margin-inline: auto;
  padding-inline: 20px;
}

.site-header {
  position: sticky;
  top: 0;
  z-index: 40;
  background-color: rgb(255 255 255 / 0.94);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid var(--border);
}

.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 72px;
  gap: 16px;
}

.nav-links {
  display: flex;
  gap: 24px;
  list-style: none;
  padding: 0;
  margin: 0;
}

.nav-links a {
  color: var(--slate-600);
  text-decoration: none;
  font-weight: 600;
}

.nav-links a[aria-current="page"] {
  color: var(--indigo-600);
}

.timeline {
  list-style: none;
  padding: 0 0 0 24px;
  margin: 24px 0 0;
  border-left: 2px solid var(--indigo-600);
}

.timeline-item {
  position: relative;
  padding-bottom: 28px;
}

.timeline-item::before {
  content: "";
  position: absolute;
  left: -31px;
  top: 6px;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background-color: var(--indigo-600);
  border: 2px solid #ffffff;
}

.timeline-year {
  display: inline-block;
  font-size: 0.8rem;
  font-weight: 800;
  color: var(--indigo-600);
}
```

## Kesalahan Umum & Solusinya

| Kesalahan Umum | Dampak pada Pengalaman Pengguna | Solusi yang Benar |
| --- | --- | --- |
| Membuat 4 file CSS berbeda (`home.css`, `about.css`, dst.) dengan kode navbar disalin ulang | Saat memperbaiki tinggi navbar di Home, halaman About & Contact tertinggal berbeda | Gunakan **1 stylesheet utama `css/styles.css`** yang dimuat bersama oleh keempat halaman |
| Lupa memperbarui `<title>` dan `aria-current="page"` setelah menyalin kerangka HTML | Keempat halaman menampilkan tab judul yang sama dan menu *Home* terus menyala di halaman *Contact* | Periksa satu per satu `<title>`, `<meta name="description">`, dan letak `aria-current="page"` di keempat file |
| Memakai tautan `href="/about.html"` (diawali garis miring root) | Broken link (`404`) saat di-deploy ke subfolder GitHub Pages (`username.github.io/repo-name/`) | Selalu gunakan **path relatif** dengan titik di depan: `href="./about.html"` dan `href="./index.html"` |
| Saat presentasi sibuk menggulir ratusan baris kode di VS Code | Audiens kehilangan gambaran kualitas produk dan keputusan UX | Tampilkan **Live Website** di browser (desktop & mobile) dan jelaskan alasan desain + bukti skor Lighthouse |

## Checklist Pemahaman

- [ ] Saya dapat menjelaskan perbedaan arsitektur dan tujuan antara Landing Page dan Company Profile Website
- [ ] Saya mampu menjaga konsistensi 100% pada Navbar, Footer, tipografi, dan komponen di 4 halaman HTML lewat satu shared stylesheet
- [ ] Setiap halaman HTML proyek saya memiliki `<title>` unik, `<meta name="description">` unik, satu `<h1>`, dan `aria-current="page"` yang akurat
- [ ] Saya mampu melakukan uji kelayakan menyeluruh (broken links, responsivitas `375px–1280px`, dan Lighthouse 4 kategori)
- [ ] Saya siap mempresentasikan alasan keputusan desain, live demo, dan tantangan teknis proyek dalam struktur 5 menit yang padat

---

[← Kembali ke Daftar Lessons](../README.md)
