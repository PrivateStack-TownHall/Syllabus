# Cheatsheet — Checklist Company Profile & Presentasi 5 Menit

Panduan praktis merancang arsitektur website Company Profile multi-halaman yang konsisten, melakukan QA pra-peluncuran, serta menyampaikan presentasi desain 5 menit yang terstruktur dan meyakinkan.

---

## 1. Blueprint Arsitektur 4 Halaman Company Profile

| Halaman | Pertanyaan Pengunjung yang Dijawab | Komponen Wajib Utama |
| --- | --- | --- |
| **`index.html` (Home)** | *"Perusahaan apa ini dan apakah mereka kredibel?"* | Hero posisi nilai, metrik angka pencapaian, ringkasan 3 layanan, 3 proyek pilihan, CTA kontak |
| **`about.html` (About Us)** | *"Siapa orang-orang di baliknya dan bagaimana rekam jejaknya?"* | Cerita latar belakang, Visi & Misi, Timeline tonggak tahunan (`<ol>`), Grid foto & peran Tim Inti |
| **`services.html` (Services & Work)** | *"Apa detail layanannya, berapa cakupannya, dan mana buktinya?"* | Rincian deliverables layanan, tabel perbandingan paket (`overflow-x: auto`), galeri 6+ studi kasus |
| **`contact.html` (Contact)** | *"Bagaimana cara saya memulai diskusi atau meminta penawaran?"* | Alamat kantor, email/telepon aktif, jam kerja, dan form *project inquiry* bervalidasi aksesibel |

---

## 2. Pola Arsitektur CSS Bersama (*Shared Stylesheet Architecture*)

Susun file `css/styles.css` tunggal dalam urutan blok dari paling umum ke paling spesifik agar mudah dirawat oleh tim:

```css
/* 1. Reset & Base */
*, *::before, *::after { box-sizing: border-box; }
html { scroll-behavior: smooth; }

/* 2. Design Tokens (:root) */
:root {
  --bg-page: #f8fafc;
  --surface: #ffffff;
  --ink-900: #0b132b;
  --ink-600: #475569;
  --brand-600: #4f46e5;
  --border: #e2e8f0;
  --radius-lg: 16px;
}

/* 3. Layout Primitives (.container, .section, .grid-2, .grid-3, .grid-4) */
/* 4. Shared Shell (.site-header, .navbar, a[aria-current="page"], .site-footer) */
/* 5. Reusable UI Components (.btn, .card, .badge, .breadcrumb, .table-wrapper, .form-control) */
/* 6. Page-Specific Sections (.timeline, .team-card, .work-card) */
```

### Checklist Sinkronisasi `<head>` & Navigasi Lintas Halaman

```html
<!-- Pastikan 3 hal ini diperiksa unik di SETIAP file HTML: -->
<!-- 1. <title> spesifik halaman -->
<title>Tentang Kami — NusaCraft Digital Studio</title>

<!-- 2. <meta name="description"> spesifik halaman -->
<meta name="description" content="Cerita perjalanan, visi misi, dan tim inti NusaCraft Digital Studio." />

<!-- 3. aria-current="page" berpindah ke link halaman yang bersangkutan -->
<li><a href="./about.html" aria-current="page">About Us</a></li>
```

---

## 3. Checklist Quality Assurance (QA) Pra-Presentasi

- [ ] **Konsistensi Shell 100%**: Berpindah antar ke-4 halaman tidak menggeser posisi logo, jarak menu, maupun tata letak 4 kolom footer.
- [ ] **Path Relatif Aman Hosting**: Seluruh link halaman dan aset menggunakan awalan `./` (`./about.html`, `./css/styles.css`, `./assets/images/...`) dengan huruf kecil yang sama persis dengan nama file.
- [ ] **Responsif 3 Titik Viewport**: Diuji di `375px` (Mobile), `768px` (Tablet), dan `1280px` (Desktop) — nol horizontal scroll, tabel bergulir di dalam wrapper, dan menu hamburger bekerja di ke-4 halaman.
- [ ] **Aksesibilitas & Semantik**: Tepat satu `<h1>` dan satu `<main>` per halaman, semua `<img>` punya `alt`, semua `<input>` punya `<label for>`, dan focus ring keyboard terlihat jelas.
- [ ] **Audit Lighthouse 4 Halaman**: Performance `>= 85`, Accessibility `>= 95`, Best Practices `>= 95`, dan SEO `>= 90`.

---

## 4. Panduan Struktur Presentasi Proyek 5 Menit

| Durasi | Fokus Pembahasan | Apa yang Ditampilkan di Layar? | Tips Penyampaian Profesional |
| --- | --- | --- | --- |
| **0:00 – 1:00** | **Konsep Brand & Design System** | Bagian Hero `index.html` / ringkasan token di `README.md` | Jelaskan *siapa target kliennya* dan *mengapa memilih warna & pasangan font tersebut* |
| **1:00 – 3:00** | **Live Demo 4 Halaman & Mobile** | Browser Live URL (Desktop `1280px` lalu perkecil ke Mobile `375px`) | Tunjukkan alur calon klien menjelajah dari Home → About → Services → mengisi Form Contact |
| **3:00 – 4:00** | **Tantangan Teknis & Solusi** | Komponen spesifik di browser + DevTools (mis. Timeline / Tabel / Sticky Nav) | Ceritakan 1 masalah nyata yang sempat kamu hadapi dan bagaimana CSS menyelesaikannya |
| **4:00 – 5:00** | **Bukti Kualitas & Tanya Jawab** | Tabel skor Lighthouse 4 halaman di `README.md` | Tunjukkan bukti angka performa & aksesibilitas, lalu sambut masukan mentor secara terbuka |

---

## 5. Pola Copy-Paste Komponen Multi-Halaman (Active Nav, Timeline & Footer 4 Kolom)

```css
/* 1. Penanda Menu Aktif Otomatis Berbasis Atribut Aksesibilitas */
.nav-links a[aria-current="page"] {
  color: var(--brand-600);
  font-weight: 700;
}

/* 2. Timeline Perjalanan Perusahaan (<ol class="timeline">) */
.timeline {
  list-style: none;
  margin: 0;
  padding: 0 0 0 24px;
  border-left: 2px solid var(--brand-600);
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
  background-color: var(--brand-600);
  border: 2px solid #ffffff;
}

/* 3. Grid Footer 4 Kolom Responsif (1 -> 2 -> 4 Kolom) */
.footer-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 32px;
}

@media (min-width: 640px) {
  .footer-grid { grid-template-columns: repeat(2, 1fr); }
}

@media (min-width: 1024px) {
  .footer-grid { grid-template-columns: 1.6fr 1fr 1fr 1fr; }
}
```

---

## 6. Cara Menjawab Pertanyaan Kritik Desain (*Design Critique*) & Tips DevTools

1. **Hindari Jawaban "Karena Kelihatan Bagus Saja"**: Kaitkan selalu jawabanmu dengan prinsip Web Design — misalnya *"Saya memilih lebar `65ch` dan warna teks `#334155` agar rasio kontrasnya mencapai `7.5:1` dan mata pembaca tidak cepat lelah."*
2. **Gunakan Panel CSS Overview di Chrome DevTools**: Buka DevTools → klik ikon titik tiga (`⋮`) → *More tools* → **CSS Overview** → klik **Capture overview**. Fitur ini merangkum seluruh warna, ukuran font, dan masalah kontras di halamanmu untuk mengecek apakah ada warna liar di luar token `:root`!
3. **Deteksi Cepat Overflow Horizontal**: Jika muncul scrollbar horizontal misterius di layar `375px`, periksa di DevTools apakah ada elemen dengan `width` piksel kaku atau `<table>` yang lupa dibungkus `overflow-x: auto`.
4. **Catat Setiap Masukan**: Umpan balik setelah presentasi adalah bahan iterasi berharga untuk menyempurnakan proyek sebelum kamu menaruhnya di CV dan LinkedIn.

---

[← Kembali ke Daftar Resource](./README.md)
