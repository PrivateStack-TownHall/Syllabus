# Assignment 4 - Dashboard Layout Kompleks Kombinasi Grid dan Flexbox

## Gambaran Tugas

Website aplikasi nyata hampir tidak pernah memakai Flexbox saja atau CSS Grid saja, melainkan **mengombinasikan keduanya sesuai kekuatan masing-masing**. CSS Grid sangat ideal untuk membangun kerangka makro dua dimensi seluruh halaman, sedangkan Flexbox sangat lincah untuk menyejajarkan komponen mikro satu dimensi di dalamnya.

Pada tugas ini kamu akan membangun kerangka **Admin Analytics Dashboard** yang utuh. Kerangka halaman luar (`sidebar`, `topbar`, `main`, `footer`) disusun memakai `grid-template-areas`, area konten utama dibagi menjadi 4 kartu KPI serta 2 panel analitik (`2fr 1fr`) memakai nested CSS Grid, sementara isi `topbar`, menu `sidebar`, dan isi tiap kartu KPI disejajarkan menggunakan Flexbox.

## Prasyarat & Struktur Folder

Siapkan struktur folder proyek berikut:

```txt
assignment-4-dashboard-grid-flexbox/
├── index.html
├── css/
│   └── styles.css
└── assets/
    └── avatar.png
```

Gunakan elemen HTML5 semantik yang tepat untuk tiap area dashboard: `<aside>` untuk sidebar, `<header>` untuk topbar, `<main>` untuk ruang kerja utama, dan `<footer>` untuk baris informasi bawah.

## Langkah Pengerjaan

1. **Langkah 1 — Bangun Shell Utama dengan `grid-template-areas`**: Buat pembungkus `<div class="app-shell">` setinggi minimal satu layar (`min-height: 100vh`). Pada layar desktop (`min-width: 1024px`), atur `grid-template-columns: 250px 1fr;`, `grid-template-rows: 64px 1fr auto;`, dan definisikan `grid-template-areas` untuk `sidebar`, `topbar`, `main`, dan `footer`. Pada layar mobile/tablet di bawah `1024px`, ubah peta area menjadi 1 kolom bertumpuk (`topbar`, `sidebar`, `main`, `footer`) agar tidak sempit.
2. **Langkah 2 — Tata Komponen Topbar & Sidebar dengan Flexbox**:
   - Di dalam `topbar`, gunakan `display: flex; justify-content: space-between; align-items: center;` untuk memisahkan judul halaman / kotak pencarian di kiri dengan tombol notifikasi + profil pengguna di kanan.
   - Di dalam `sidebar`, susun daftar navigasi vertikal menggunakan `display: flex; flex-direction: column; gap: 0.375rem;`, dan sejajarkan ikon + label tiap menu dengan `display: flex; align-items: center; gap: 0.75rem;`.
3. **Langkah 3 — Buat Baris 4 Kartu KPI dengan CSS Grid + Flexbox**: Di bagian atas `main`, buat `<section class="kpi-grid">` (1 kolom di mobile, 2 kolom di `640px`, 4 kolom di `1280px`). Di dalam masing-masing kartu KPI (misalnya *Total Pendapatan*, *Pesanan Aktif*, *Pelanggan Baru*, *Tingkat Konversi*), gunakan Flexbox untuk menyejajarkan judul metrik + ikon di baris atas, angka utama berukuran tegas, dan badge persentase pertumbuhan (`+14.2%`).
4. **Langkah 4 — Buat 2 Panel Analitik Bawah (`2fr 1fr`)**: Tepat di bawah `.kpi-grid`, buat `<section class="analytics-panels">` yang menggunakan CSS Grid `grid-template-columns: 1fr` di mobile dan `grid-template-columns: 2fr 1fr` di desktop (`min-width: 1024px`). Isi panel kiri (`2fr`) dengan visualisasi batang progres/ringkasan penjualan bulanan dan panel kanan (`1fr`) dengan daftar aktivitas terbaru yang tiap barisnya ditata menggunakan Flexbox.
5. **Langkah 5 — Cegah Overflow Anak Grid**: Tambahkan `min-width: 0;` pada area `main` dan panel grid agar teks panjang atau komponen di dalamnya tidak memaksa kolom `1fr` melebar melampaui layar.

## Spesifikasi Layout & Panduan Visual

| Area / Komponen | Teknik Layout | Konfigurasi Desktop (`>= 1024px`) | Konfigurasi Mobile (`375px`) |
| --- | --- | --- | --- |
| `.app-shell` | CSS Grid (`grid-template-areas`) | `250px 1fr`, sidebar memanjang dari atas ke bawah kiri | `1fr` satu kolom vertikal, menu ringkas |
| `.topbar` | Flexbox (`row`) | `justify-content: space-between`, `align-items: center` | Tetap `flex`, jarak `gap: 0.75rem` |
| `.kpi-grid` | CSS Grid | `repeat(4, 1fr)` (atau `repeat(2, 1fr)` di `1024px` & `4` di `1280px`) | `1fr` (4 kartu bertumpuk rapi) |
| `.kpi-card-header` | Flexbox (`row`) | `justify-content: space-between`, `align-items: center` | Judul kiri, badge ikon kanan |
| `.analytics-panels` | CSS Grid Proporsional | `grid-template-columns: 2fr 1fr; gap: 1.5rem;` | `grid-template-columns: 1fr;` |

Contoh kerangka CSS `grid-template-areas` yang bersih dan responsif:

```css
.app-shell {
  min-height: 100vh;
  display: grid;
  grid-template-columns: 1fr;
  grid-template-areas:
    "topbar"
    "sidebar"
    "main"
    "footer";
}

.sidebar { grid-area: sidebar; }
.topbar  { grid-area: topbar; }
.main    { grid-area: main; min-width: 0; padding: 1.5rem; }
.footer  { grid-area: footer; }

@media (min-width: 1024px) {
  .app-shell {
    grid-template-columns: 250px 1fr;
    grid-template-rows: 64px 1fr auto;
    grid-template-areas:
      "sidebar topbar"
      "sidebar main"
      "sidebar footer";
  }
}

.analytics-panels {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.5rem;
  margin-top: 1.5rem;
}

@media (min-width: 1024px) {
  .analytics-panels {
    grid-template-columns: 2fr 1fr;
  }
}
```

## Panduan Pengujian Mandiri

1. **Inspeksi Nama Area di DevTools**: Buka Chrome DevTools, aktifkan tombol `grid` pada `.app-shell`, dan centang opsi **Show area names** pada tab *Layout* di DevTools untuk memastikan label `sidebar`, `topbar`, `main`, dan `footer` terpetakan persis sesuai desain.
2. **Uji 3 Ukuran Layar Standar**: Uji dashboard di `1280px` (sidebar kiri penuh, 4 kartu KPI sejajar, panel bawah `2fr : 1fr`), `768px` (kartu KPI 2 kolom), dan `375px` (1 kolom penuh tanpa elemen terpotong atau horizontal scroll).
3. **Uji Keyboard & Audit Lighthouse**: Pastikan link menu sidebar dan kontrol di topbar dapat diakses berurutan dengan tombol `Tab`, lalu jalankan Lighthouse untuk memastikan aksesibilitas dan kontras teks angka maupun label memadai.

## Checklist Pengumpulan

- [ ] Struktur luar halaman menggunakan `grid-template-areas` mencakup `sidebar`, `topbar`, `main`, dan `footer`
- [ ] Area `main` memuat 4 kartu KPI dalam CSS Grid dan 2 panel analitik bawah dengan proporsi `2fr 1fr` di desktop
- [ ] Komponen internal `topbar`, menu `sidebar`, kartu KPI, dan daftar aktivitas ditata rapi memakai Flexbox + `gap`
- [ ] Pembagian tugas antara CSS Grid (layout 2D) dan Flexbox (alignment komponen 1D) konsisten dan tepat sasaran
- [ ] Layout beradaptasi bersih pada `375px`, `768px`, dan `1280px` tanpa horizontal overflow

---

[← Kembali ke Daftar Assignment](../README.md)
