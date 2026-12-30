# Assignment 3 - Halaman Services Portfolio Filter dan Contact Form

## Gambaran Tugas

Melanjutkan proyek `nusacraft-company-profile/` dari Assignment 2, sekarang kita menuntaskan dua halaman penentu keputusan bisnis klien: **`services.html` (Services & Portfolio)** dan **`contact.html` (Contact & Project Inquiry)**.

Calon klien yang membuka `services.html` ingin melihat rincian ruang lingkup layanan studio, membandingkan cakupan paket kerja sama dalam bentuk tabel yang jernih, serta menelusuri bukti nyata minimal **6 studi kasus portofolio**. Setelah yakin, mereka berpindah ke `contact.html` untuk menghubungi kantor studio atau mengirimkan formulir permintaan penawaran proyek (*project inquiry form*).

## Prasyarat & Struktur Folder

Tambahkan gambar thumbnail untuk ke-6 studi kasus portofolio ke dalam `assets/images/`:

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
        ├── (aset Home & About sebelumnya)
        └── portfolio-1.jpg ... portfolio-6.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Bangun Rincian Layanan & Tabel Perbandingan Paket di `services.html`**:
   - Sertakan Breadcrumb (`Home / Services & Portfolio`) dan Page Hero.
   - Tampilkan **3 Kartu Layanan Lengkap** (*UI/UX Research & Design*, *Custom Web Development*, *Brand Identity & Design System*) lengkap dengan daftar deliverables per layanan.
   - Di bawahnya, bangun **Tabel Perbandingan Paket Kerja Sama** (*Sprint MVP*, *Growth Partner*, *Enterprise Custom*) menggunakan struktur `<table>` semantik (`<thead>`, `<tbody>`) yang dibungkus `<div class="table-wrapper">` ber-`overflow-x: auto` agar nyaman digeser horizontal saat dibuka di layar ponsel `375px`.
2. **Langkah 2 — Bangun Galeri 6 Studi Kasus Portofolio + Bar Kategori di `services.html`**:
   - Buat section `id="portfolio"` lengkap dengan bar tombol/tab filter kategori di atasnya (*Semua, UI/UX, Web App, Branding* — boleh difungsikan interaktif memakai radio combinator CSS murni atau script filter singkat, maupun penanda kategori aktif yang aksesibel).
   - Tampilkan **minimal 6 kartu studi kasus portofolio** dalam grid responsif (1 → 2 → 3 kolom). Setiap kartu memuat gambar thumbnail `16:10` (`loading="lazy"`), badge kategori, judul proyek `<h3>`, ringkasan dampak bisnis, serta deretan pill tag teknologi/peran (mis. `Figma`, `Design System`, `Responsive Web`).
3. **Langkah 3 — Bangun Layout 2 Kolom Informasi Kantor & Form Penawaran di `contact.html`**:
   - Sertakan Breadcrumb (`Home / Contact`) dan Page Hero ramah klien.
   - Susun layout 2 kolom (`1fr 1.3fr` di desktop, menumpuk 1 kolom di mobile):
     - **Kolom Kiri (Info Studio)**: kartu alamat studio lengkap, email resmi (`mailto:`), telepon/WhatsApp, daftar **Jam Operasional** (Senin–Jumat), serta kotak perkiraan alur respons.
     - **Kolom Kanan (Form Permintaan Penawaran Aksesibel)**: `<form>` terstruktur dengan `<label for>` eksplisit untuk Nama Lengkap, Email Perusahaan (`type="email" required`), Nama Perusahaan/Brand, Pilihan Layanan yang Dibutuhkan (`<select required>`), Estimasi Anggaran Proyek (radio/select), Deskripsi Singkat Kebutuhan (`<textarea rows="4" required>`), serta tombol submit ber-state fokus & validasi `:user-invalid`.

## Spesifikasi Elemen & Panduan Kode

| Halaman & Komponen | Elemen Semantik Wajib | Spesifikasi Teknis & Responsif |
| --- | --- | --- |
| **Services — Tabel Paket** | `<div class="table-wrapper">` > `<table>` (`<thead>`, `<tbody>`) | `overflow-x: auto; border-collapse: collapse; min-width: 640px` |
| **Services — Portfolio Grid** | Bar Filter Kategori + Minimal 6 `<article class="work-card">` | Grid `1 → 2 → 3` kolom, pill tags teknologi, tinggi kartu sejajar |
| **Contact — Info Kantor** | `<aside>` / `<address>` + daftar jam kerja | Kontras baca jelas, ikon/label terstruktur rapi |
| **Contact — Form Penawaran** | `<form>` + `<label for>` di tiap input/select/textarea | `font: inherit`, `min-height: 44px`, focus ring & `:user-invalid` jelas |

**Contoh Pola Tabel Perbandingan Paket & Kartu Portofolio di `services.html`:**

```html
<div class="table-wrapper" tabindex="0" role="region" aria-label="Perbandingan Paket Layanan">
  <table class="compare-table">
    <thead>
      <tr>
        <th scope="col">Cakupan Deliverables</th>
        <th scope="col">Sprint MVP</th>
        <th scope="col" class="col-featured">Growth Partner</th>
        <th scope="col">Enterprise</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <th scope="row">Riset Pengguna &amp; Wireframe</th>
        <td>Hingga 5 Layar</td>
        <td class="col-featured">Alur Penuh + Usability Test</td>
        <td>Multi-Produk</td>
      </tr>
      <tr>
        <th scope="row">Dokumentasi Design System</th>
        <td>Style Guide Dasar</td>
        <td class="col-featured">Token + Pustaka Komponen</td>
        <td>Multi-Brand System</td>
      </tr>
      <tr>
        <th scope="row">Estimasi Durasi</th>
        <td>3 Minggu</td>
        <td class="col-featured">6–8 Minggu</td>
        <td>Kuartalan</td>
      </tr>
    </tbody>
  </table>
</div>
```

```css
.table-wrapper {
  width: 100%;
  overflow-x: auto;
  border: 1px solid var(--border);
  border-radius: var(--radius-lg);
  background-color: var(--surface);
}

.compare-table {
  width: 100%;
  min-width: 640px;
  border-collapse: collapse;
}

.compare-table th,
.compare-table td {
  padding: 16px 20px;
  text-align: left;
  border-bottom: 1px solid var(--border);
}

.compare-table .col-featured {
  background-color: #eef2ff;
  font-weight: 600;
}
```

## Panduan Pengujian Mandiri

1. **Uji Tabel Layanan pada Layar `375px`**: Buka `services.html` di Device Toolbar `375px`; geser tabel perbandingan paket ke kanan dan pastikan halaman luarnya tetap terkunci stabil tanpa bergeser horizontal.
2. **Uji Aksesibilitas Keyboard Form Kontak**: Buka `contact.html`, tekan `Tab` melewati setiap field, coba klik teks `<label>`, dan uji pesan kesalahan `:user-invalid` saat format email salah.
3. **Cek Sambungan Tautan Lintas 4 Halaman**: Klik tombol *"Lihat Portofolio"* dari `index.html` (pastikan mendarat tepat di `services.html#portfolio`) dan klik tombol *"Mulai Proyek"* dari halaman mana pun (pastikan mendarat di `contact.html`).

## Checklist Pengumpulan

- [ ] `services.html` menampilkan 3 layanan lengkap, tabel perbandingan paket ber-`overflow-x: auto`, bar kategori, dan minimal 6 studi kasus portofolio
- [ ] Setiap kartu studi kasus portofolio menampilkan gambar proporsional, kategori, judul, deskripsi singkat, dan tag teknologi
- [ ] `contact.html` menampilkan layout 2 kolom responsif berisi informasi kantor/jam operasional di kiri dan form permintaan penawaran di kanan
- [ ] Seluruh kontrol form di `contact.html` memiliki `<label for>`, `font: inherit`, focus ring jelas, dan validasi HTML5 + CSS
- [ ] Keempat halaman (`index`, `about`, `services`, `contact`) kini terisi penuh dan saling terhubung tanpa satu pun broken link

---

[← Kembali ke Daftar Assignment](../README.md)
