# Assignment 1 - Struktur Multi-Halaman dan Brand System NusaCraft

## Gambaran Tugas

Selamat datang di proyek puncak (*Capstone Project*) kurikulum Web Design: **NusaCraft Digital Studio — Company Profile Website**! Sama seperti modul sebelumnya, keempat tugas di `WD-12` ini saling berkesinambungan membangun satu website perusahaan profesional berskala **4 halaman penuh** yang siap menjadi karya unggulan utama di portofoliomu.

Kesalahan terbesar dalam membangun website multi-halaman adalah langsung terburu-buru mengisi konten halaman pertama sebelum fondasi komponen bersamanya matang—akibatnya ketika menyalin kerangka ke halaman ke-2, ke-3, dan ke-4, kita harus mengedit empat file berulang kali setiap ada perbaikan navbar atau footer. Oleh karena itu, pada Tugas 1 ini kamu akan menuntaskan **Arsitektur Multi-Halaman, Brand Design System, Sticky Navbar Responsif, Page Header, dan Shared Footer** terlebih dahulu hingga keempat halaman saling terhubung mulus 100%.

## Prasyarat & Struktur Folder

Buat satu folder proyek utama `nusacraft-company-profile/` dengan struktur bersih berikut:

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
        └── favicon.svg
```

## Langkah Pengerjaan

1. **Langkah 1 — Rancang Brand System NusaCraft di `css/styles.css`**:
   - Definisikan identitas visual modern untuk studio kreatif teknologi **NusaCraft Digital Studio** menggunakan CSS Custom Properties di `:root` (atau konfigurasi tema yang konsisten): palet warna 60-30-10 (misalnya permukaan terang bersih, *deep navy/slate* sebagai warna struktur profesional, dan aksen *electric indigo/teal* yang tegas), pasangan Google Fonts, skala tipografi `clamp()`, skala spacing 8px, radius sudut, serta sistem class tombol (`.btn`, `.btn-primary`, `.btn-outline`), kartu (`.card`), dan container (`.container`).
2. **Langkah 2 — Bangun Master Shell (Sticky Navbar + Footer 4 Kolom)**:
   - Buat **Sticky Header & Navbar** responsif berisi logo **NusaCraft**, 4 tautan halaman menggunakan path relatif aman (`./index.html`, `./about.html`, `./services.html`, `./contact.html`), tombol CTA *"Mulai Proyek"* (mengarah ke `./contact.html`), serta tombol toggle menu mobile untuk layar `< 768px`.
   - Buat **Shared Footer 4 Kolom** berisi deskripsi studio & lokasi kota, tautan halaman utama, daftar layanan inti, serta kontak email & sosial media.
3. **Langkah 3 — Duplikasikan Master Shell ke Keempat File HTML**:
   - Terapkan kerangka Header dan Footer yang sudah teruji sempurna tersebut ke `index.html`, `about.html`, `services.html`, dan `contact.html`.
4. **Langkah 4 — Sesuaikan `<title>`, Meta Description & `aria-current="page"` di Tiap Halaman**:
   - Berikan `<title>` dan `<meta name="description">` yang **unik** pada masing-masing dari keempat halaman.
   - Pindahkan atribut `aria-current="page"` tepat pada item menu yang sesuai di masing-masing file HTML sehingga indikator menu aktif berpindah akurat saat pengguna berganti halaman!
   - Tambahkan komponen `<section class="page-hero">` dengan satu judul `<h1>` sementara sesuai topik masing-masing halaman sebagai penanda bahwa halaman berhasil berpindah.

## Spesifikasi Elemen & Panduan Kode

| File Proyek | Judul Tab `<title>` Unik | Menu dengan `aria-current="page"` | Peran Halaman |
| --- | --- | --- | --- |
| `index.html` | `NusaCraft Digital Studio — UI/UX & Web Engineering Agency` | **Home** | Kesan pertama, statistik, cuplikan layanan & karya |
| `about.html` | `Tentang Kami — NusaCraft Digital Studio` | **About Us** | Cerita studio, visi misi, timeline, & tim inti |
| `services.html` | `Layanan & Portofolio — NusaCraft Digital Studio` | **Services & Portfolio** | Rincian layanan, tabel paket, & 6 studi kasus |
| `contact.html` | `Hubungi Kami — NusaCraft Digital Studio` | **Contact** | Informasi studio, jam operasional, & form penawaran |
| `css/styles.css` | *(1 Stylesheet Tunggal Bersama)* | Styling selector `a[aria-current="page"]` | Menyimpan seluruh token warna, font, layout, header & footer |

**Contoh Styling Otomatis Active Link Tanpa Tambahan Class Manual:**

```css
.nav-links a {
  position: relative;
  padding-block: 6px;
  color: var(--text-muted);
  text-decoration: none;
  font-weight: 600;
  transition: color 0.2s ease;
}

.nav-links a:hover,
.nav-links a[aria-current="page"] {
  color: var(--color-primary);
}

.nav-links a[aria-current="page"]::after {
  content: "";
  position: absolute;
  left: 0;
  right: 0;
  bottom: -2px;
  height: 2px;
  border-radius: 999px;
  background-color: var(--color-primary);
}
```

## Panduan Pengujian Mandiri

1. **Tes Keliling 4 Halaman (*Round-Trip Navigation Test*)**: Buka `index.html` di Live Server, lalu klik berturut-turut menu **About Us** → **Services & Portfolio** → **Contact** → logo **NusaCraft** (kembali ke Home) → link di **Footer**. Pastikan:
   - Posisi logo, tinggi Navbar, dan tombol CTA **tidak bergeser satu piksel pun** saat halaman berganti!
   - Garis indikator aktif (`aria-current="page"`) selalu berpindah ke menu yang tepat.
   - Judul di tab browser berubah sesuai halaman yang sedang dibuka.
2. **Uji Navbar & Footer di Layar Mobile `375px`**: Buka menu mobile di keempat halaman untuk memastikan tombol toggle berfungsi konsisten di semuanya.

## Checklist Pengumpulan

- [ ] Struktur folder memiliki lengkap `index.html`, `about.html`, `services.html`, `contact.html`, `css/styles.css`, dan `assets/images/`
- [ ] Keempat halaman memuat **satu file `./css/styles.css` bersama** yang berisi sistem token warna, tipografi, spacing, tombol, dan kartu
- [ ] Setiap halaman memiliki `<title>` dan `<meta name="description">` yang unik
- [ ] Tautan navigasi memakai path relatif (`./...`) dan menandai halaman aktif menggunakan `aria-current="page"`
- [ ] Tampilan Sticky Navbar dan Footer 4 Kolom 100% konsisten serta responsif di `375px` hingga `1280px`

---

[← Kembali ke Daftar Assignment](../README.md)
