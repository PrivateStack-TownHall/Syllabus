# Assignment 3 - Navbar Responsif dengan Dropdown dan Active Link

## Gambaran Tugas

Sistem navigasi adalah peta jalan sebuah website. Di layar desktop yang lebar, pengguna mengharapkan bar navigasi horizontal lengkap dengan submenu *dropdown* dan tombol CTA di sisi kanan. Namun di layar ponsel yang sempit, deretan menu tersebut harus berubah menjadi tombol *hamburger* yang membuka panel menu vertikal secara rapi.

Pada tugas ini kamu akan membangun komponen **Sistem Navigasi Website Siap Produksi** yang mencakup: Sticky Navbar responsif (desktop horizontal + mobile toggle panel), satu item menu dengan **Dropdown Submenu** yang ramah mouse maupun keyboard, penanda halaman aktif (`aria-current="page"`), serta komponen **Breadcrumb** semantik di bawah navbar.

## Prasyarat & Struktur Folder

Siapkan struktur folder kerja berikut:

```txt
assignment-3-navbar-responsif-dropdown/
├── index.html
├── css/
│   └── styles.css
└── images/
```

## Langkah Pengerjaan

1. **Langkah 1 — Bangun Kerangka Sticky Header & Navbar**: Buat `<header class="site-header">` ber-`position: sticky; top: 0; z-index: 40;`. Di dalamnya, buat `<nav class="navbar container" aria-label="Navigasi Utama">` yang memuat Logo Brand di kiri, tombol Hamburger khusus mobile (`aria-expanded="false"` & `aria-controls="primary-menu"`), daftar menu `<ul id="primary-menu" class="nav-menu">`, dan tombol CTA di kanan.
2. **Langkah 2 — Tandai Active Link & Bangun Dropdown Submenu**:
   - Berikan atribut `aria-current="page"` pada salah satu link utama (mis. **Layanan**) dan beri penanda visual tegas (warna aksen + garis bawah indikator).
   - Pada item **Layanan** atau **Produk**, tambahkan submenu `<ul class="dropdown-menu">` berisi 3–4 sub-halaman. Di desktop, tampilkan dropdown secara mulus saat item induk di-`:hover` **maupun** saat menerima fokus keyboard (`:focus-within`)!
3. **Langkah 3 — Buat Panel Toggle Menu untuk Mobile (`< 768px`)**: Di layar `< 768px`, tampilkan tombol hamburger (`min-width: 44px; min-height: 44px;`) dan sembunyikan `.nav-menu` secara default. Saat tombol diklik (menggunakan script JS ringan ~10 baris yang men-toggle class `.is-open` sekaligus memperbarui `aria-expanded="true/false"`, atau pola CSS toggle aksesibel), buka panel menu vertikal rapi penuh lebar di bawah header.
4. **Langkah 4 — Bangun Komponen Breadcrumb Semantik**: Tepat di bawah header di dalam `<main class="container">`, tambahkan `<nav aria-label="Breadcrumb" class="breadcrumb">` berisi `<ol>` minimal 3 tingkat (*Beranda → Layanan → Desain Antarmuka Web*) dengan pemisah `/` atau `›` via CSS `::before` (bukan mengetik karakter `/` di HTML agar tidak dibaca berisik oleh screen reader).
5. **Langkah 5 — Tambahkan Konten Simulasi Halaman**: Sertakan 2–3 section konten ringkas di bawah breadcrumb agar perilaku sticky header dan tumpang-tindih layer dropdown di atas konten halaman dapat diuji secara nyata.

## Spesifikasi Elemen & Panduan Kode

| Bagian Navigasi | Perilaku Desktop (`>= 768px`) | Perilaku Mobile (`< 768px`) | Atribut Aksesibilitas |
| --- | --- | --- | --- |
| Navbar Utama | Horizontal sebaris (Logo — Menu — CTA) | Logo kiri + Tombol Hamburger kanan; menu membuka vertikal | `<nav aria-label="Navigasi Utama">` |
| Active Link | Warna aksen + indikator bawah aktif | Latar lembut warna aksen di dalam drawer | `aria-current="page"` |
| Dropdown Menu | Melayang (`position: absolute`) saat `:hover` & `:focus-within` | Terindentasi rapi di dalam daftar vertikal mobile | Submenu tetap terjangkau tombol `Tab` |
| Breadcrumb | Baris jejak halaman berurut dengan pemisah `::before` | Membungkus rapi (`flex-wrap: wrap`) jika judul panjang | `<nav aria-label="Breadcrumb">` + `<ol>` |

**Contoh Pola Dropdown Ramah Keyboard & Toggle Mobile Ringkas:**

```html
<header class="site-header">
  <nav class="navbar container" aria-label="Navigasi Utama">
    <a href="#" class="brand">NusaNav</a>

    <button
      type="button"
      class="nav-toggle"
      aria-expanded="false"
      aria-controls="primary-menu"
      aria-label="Buka menu navigasi"
    >
      ☰ Menu
    </button>

    <div id="primary-menu" class="nav-collapse">
      <ul class="nav-links">
        <li><a href="#">Beranda</a></li>
        <li class="has-dropdown">
          <a href="#layanan" aria-current="page">Layanan ▾</a>
          <ul class="dropdown-menu">
            <li><a href="#ui-ux">UI/UX Research</a></li>
            <li><a href="#web-design">Web Design System</a></li>
            <li><a href="#audit">Accessibility Audit</a></li>
          </ul>
        </li>
        <li><a href="#portofolio">Portofolio</a></li>
        <li><a href="#kontak">Kontak</a></li>
      </ul>
      <a href="#konsultasi" class="btn-cta">Konsultasi</a>
    </div>
  </nav>
</header>
```

```css
/* Desktop Dropdown muncul saat hover MAUPUN navigasi Tab (:focus-within) */
@media (min-width: 768px) {
  .nav-toggle {
    display: none;
  }

  .has-dropdown {
    position: relative;
  }

  .dropdown-menu {
    position: absolute;
    top: 100%;
    left: 0;
    min-width: 210px;
    opacity: 0;
    visibility: hidden;
    transform: translateY(6px);
    transition: opacity 0.18s ease, transform 0.18s ease, visibility 0.18s;
  }

  .has-dropdown:hover .dropdown-menu,
  .has-dropdown:focus-within .dropdown-menu {
    opacity: 1;
    visibility: visible;
    transform: translateY(0);
  }
}
```

## Panduan Pengujian Mandiri

1. **Uji Dropdown Tanpa Mouse (Keyboard `Tab`)**: Pada tampilan desktop `1280px`, tekan tombol `Tab` dari logo menuju menu **Layanan**. Pastikan begitu fokus masuk ke **Layanan**, kotak dropdown otomatis terbuka berkat `:focus-within` dan kamu bisa memilih ketiga sub-item di dalamnya memakai `Tab`!
2. **Uji Buka-Tutup Menu Mobile di `375px`**: Ubah layar ke `375px`, klik tombol Hamburger untuk membuka dan menutup menu, serta periksa di panel **Elements** bahwa nilai `aria-expanded` ikut berganti antara `"false"` dan `"true"`.
3. **Verifikasi Dua Landmark `<nav>` Berbeda**: Pastikan kedua elemen `<nav>` memiliki `aria-label` yang berbeda (`"Navigasi Utama"` dan `"Breadcrumb"`) agar tidak membingungkan teknologi bantu baca layar.

## Checklist Pengumpulan

- [ ] Navbar tampil horizontal di desktop (`>= 768px`) dan berubah menjadi menu toggle hamburger rapi di mobile (`< 768px`)
- [ ] Salah satu menu utama memiliki Dropdown Submenu yang berfungsi saat mouse `:hover` maupun keyboard `:focus-within`
- [ ] Halaman aktif ditandai dengan `aria-current="page"` beserta pembeda visual yang jelas
- [ ] Menyertakan komponen Breadcrumb semantik (`<nav aria-label="Breadcrumb">` + `<ol>`) dengan pemisah CSS `::before`
- [ ] Seluruh area klik tombol/link di mobile memenuhi tinggi nyaman sentuh dan bebas horizontal scroll

---

[← Kembali ke Daftar Assignment](../README.md)
