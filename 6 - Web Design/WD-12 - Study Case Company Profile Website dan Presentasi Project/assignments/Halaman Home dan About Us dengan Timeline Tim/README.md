# Assignment 2 - Halaman Home dan About Us dengan Timeline Tim

## Gambaran Tugas

Setelah kerangka multi-halaman dan *Brand System* **NusaCraft Digital Studio** berdiri kokoh pada Assignment 1, kini saatnya mengisi penuh dua halaman pertama yang membangun kesan profesionalisme dan kepercayaan calon klien: **`index.html` (Home)** dan **`about.html` (About Us)**.

Pada halaman **Home**, pengunjung harus langsung menangkap kapabilitas unggulan NusaCraft, bukti angka pencapaian, serta cuplikan hasil karya terbaik. Sementara pada halaman **About Us**, pengunjung diajak mengenal cerita di balik berdirinya studio, nilai kerja (Visi & Misi), jejak tonggak sejarah perusahaan (**Timeline Perjalanan 2022–2026**), serta wajah-wajah profesional di dalam **Grid Tim Inti**.

## Prasyarat & Struktur Folder

Tambahkan aset visual studio, cuplikan proyek, dan foto anggota tim (seluruhnya terkompresi `< 200 KB`) ke dalam `assets/images/`:

```txt
nusacraft-company-profile/
├── index.html
├── about.html
├── services.html
├── contact.html
├── css/
│   └── styles.css
└── assets/
    └── images/
        ├── hero-studio.jpg
        ├── work-preview-1.jpg ... work-preview-3.jpg
        └── team-1.jpg ... team-4.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Bangun Konten Lengkap `index.html` (Home — 5 Section)**:
   - **Hero Agency**: Headline posisi nilai studio, subjudul, tombol Primary CTA (*"Diskusikan Proyek"* → `./contact.html`) & Secondary CTA (*"Lihat Portofolio"* → `./services.html#portfolio`), serta foto/visual karya studio.
   - **Bar Statistik Angka Kunci**: Grid 3–4 metrik pencapaian (*50+ Produk Diluncurkan*, *30+ Mitra Korporat & Startup*, *5 Tahun Pengalaman*, *98% Kepuasan Klien*).
   - **Ringkasan 3 Layanan Inti**: Kartu *UI/UX Product Design*, *Modern Web Development*, dan *Brand & Design System* lengkap dengan link menuju `./services.html`.
   - **Cuplikan 3 Proyek Unggulan**: Kartu studi kasus pilihan dengan gambar rasio seragam, kategori industri, judul, dan hasil singkat.
   - **Banner CTA Penutup**: Ajakan kolaborasi menuju halaman kontak.
2. **Langkah 2 — Bangun Section Cerita Perusahaan & Visi-Misi di `about.html`**:
   - Tambahkan Breadcrumb (`Home / About Us`) dan *Page Hero* yang menjelaskan filosofi kerja NusaCraft.
   - Susun layout 2 kolom responsif berisi kartu **Visi** dan daftar poin **Misi / Nilai Inti Studio** (*Clarity First, Accessible by Default, Measurable Impact*).
3. **Langkah 3 — Bangun Komponen Timeline Perjalanan (2022–2026) di `about.html`**:
   - Gunakan daftar berurut semantik `<ol class="timeline">` berisi minimal **4 tonggak pencapaian tahunan** dari tahun `2022` hingga `2026`.
   - Gambarlah garis penghubung vertikal dan titik penanda tahun (*milestone dot*) menggunakan kombinasi `border-left` serta pseudo-element `::before` di `css/styles.css`.
4. **Langkah 4 — Bangun Grid Tim Inti (Minimal 4 Anggota) di `about.html`**:
   - Buat `<section class="team-section">` dengan grid responsif (1 kolom di HP → 2 kolom di tablet → 4 kolom di desktop) yang menampilkan minimal **4 anggota tim** (mis. *Creative Director, Lead UI/UX Designer, Frontend Architect, Project Manager*) lengkap dengan foto potret `object-fit: cover`, nama `<h3>`, jabatan, dan spesialisasi singkat.

## Spesifikasi Elemen & Panduan Kode

| Halaman & Section | Struktur HTML & Layout | Kriteria Visual & UX |
| --- | --- | --- |
| **Home — Hero & Stats** | Split Hero + Grid Metrik Angka Kunci | Pesan agensi tajam, angka statistik besar mudah dipindai |
| **Home — Layanan & Karya** | 3 Kartu Layanan + 3 Kartu Proyek Unggulan | Seluruh link *"Lihat Semua"* terhubung valid ke `./services.html` |
| **About — Visi, Misi & Cerita** | Breadcrumb + Page Header + Grid 2 Kolom | Lebar paragraf cerita nyaman dibaca (`60ch–70ch`) |
| **About — Timeline (2022–2026)** | `<ol class="timeline">` minimal 4 item tahun | Garis & titik milestone presisi memakai `position: relative` + `::before` |
| **About — Grid Tim Inti** | Minimal 4 Kartu Anggota (1 → 2 → 4 kolom) | Foto aspek rasio seragam (`aspect-ratio: 1 / 1` atau `4 / 5`), `loading="lazy"` |

**Contoh Kerangka Kartu Anggota Tim di `about.html`:**

```html
<section class="section">
  <div class="container">
    <div class="section-head">
      <span class="eyebrow">Tim Multidisiplin</span>
      <h2>Orang-Orang di Balik Karya NusaCraft</h2>
    </div>

    <div class="team-grid">
      <article class="team-card">
        <img
          src="./assets/images/team-1.jpg"
          alt="Potret Aruna Wijaya, Co-Founder dan Design Director"
          loading="lazy"
          width="320"
          height="360"
        />
        <div class="team-info">
          <h3>Aruna Wijaya</h3>
          <p class="team-role">Co-Founder &amp; Design Director</p>
          <p class="team-bio">Fokus pada arsitektur informasi dan sistem desain skala enterprise.</p>
        </div>
      </article>
      <!-- Lengkapi hingga minimal 4 anggota tim -->
    </div>
  </div>
</section>
```

```css
.team-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 24px;
}

@media (min-width: 640px) {
  .team-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .team-grid {
    grid-template-columns: repeat(4, 1fr);
  }
}

.team-card {
  background-color: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  overflow: hidden;
}

.team-card img {
  width: 100%;
  aspect-ratio: 4 / 4.5;
  object-fit: cover;
}

.team-info {
  padding: 20px;
}
```

## Panduan Pengujian Mandiri

1. **Periksa Konsistensi Shared CSS**: Pastikan semua class baru yang kamu tambahkan untuk Home dan About di `css/styles.css` tidak merusak tampilan Sticky Navbar maupun Footer bersama.
2. **Uji Responsivitas Timeline & Grid Tim**: Buka `about.html` pada lebar `375px`, `768px`, dan `1280px`. Pastikan titik lingkaran pada garis Timeline tidak terpotong di tepi kiri layar ponsel, dan foto ke-4 anggota tim tidak gepeng di ukuran layar mana pun.
3. **Verifikasi Hierarki Heading**: Pastikan `index.html` memiliki tepat satu `<h1>` dan `about.html` juga memiliki tepat satu `<h1>` dengan urutan `<h2>` → `<h3>` tanpa lompatan level.

## Checklist Pengumpulan

- [ ] `index.html` terisi lengkap: Hero Agency, Statistik Angka Kunci, 3 Layanan Inti, 3 Proyek Unggulan, dan Banner CTA menuju halaman kontak
- [ ] `about.html` terisi lengkap: Breadcrumb, Cerita Perusahaan, Visi & Misi, Timeline Perjalanan (2022–2026), dan Grid minimal 4 Anggota Tim
- [ ] Timeline menggunakan markup daftar berurut `<ol>` dengan garis aksen dan penanda titik CSS
- [ ] Semua gambar menggunakan path relatif lokal, terkompresi ringan, ber-rasio seragam (`object-fit: cover`), dan memiliki `alt` deskriptif
- [ ] Kedua halaman responsif mulus di `375px`, `768px`, dan `1280px` tanpa horizontal overflow

---

[← Kembali ke Daftar Assignment](../README.md)
