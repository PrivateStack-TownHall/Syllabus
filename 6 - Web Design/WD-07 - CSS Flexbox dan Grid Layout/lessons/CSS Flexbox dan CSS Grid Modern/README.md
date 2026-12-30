# CSS Flexbox dan CSS Grid Modern

## Tujuan Pembelajaran

- Memahami perbedaan mendasar antara **CSS Flexbox (tata letak 1 dimensi — baris atau kolom)** dan **CSS Grid (tata letak 2 dimensi — baris dan kolom bersamaan)**
- Mampu mengatur distribusi ruang, perataan elemen, dan pembungkusan baris menggunakan `justify-content`, `align-items`, `flex-wrap`, `flex`, serta `gap`
- Mampu membangun galeri responsif otomatis dengan `repeat(auto-fit, minmax(...))`, Bento Grid dengan `span`, serta kerangka halaman menggunakan `grid-template-areas`
- Mampu mengombinasikan CSS Grid untuk struktur makro halaman dan Flexbox untuk perataan komponen mikro di dalamnya

## Gambaran & Alur Konsep

Sebelum hadirnya Flexbox dan CSS Grid, developer terpaksa memakai `float`, `inline-block`, atau bahkan `<table>` untuk menyusun kolom halaman. Kini CSS memiliki dua mesin layout modern yang saling melengkapi—bukan saling menggantikan.

```mermaid
flowchart TD
    START["Analisis Kebutuhan Layout"] --> Q{"Mengatur 1 Sumbu atau 2 Sumbu?"}
    Q -->|"1 Sumbu (Baris ATAU Kolom)"| FLEX["Gunakan CSS Flexbox (display: flex)"]
    Q -->|"2 Sumbu (Baris DAN Kolom)"| GRID["Gunakan CSS Grid (display: grid)"]
    FLEX --> F1["Navbar, Button Group, Badge + Ikon"]
    FLEX --> F2["Konten Internal Card (margin-top: auto)"]
    GRID --> G1["Galeri Kartu: repeat(auto-fit, minmax())"]
    GRID --> G2["Kerangka Halaman: grid-template-areas"]
    GRID --> G3["Bento Showcase: grid-column / grid-row span"]
```

Prinsip praktisnya: **Flexbox adalah *content-out*** (ukuran konten menentukan bagaimana ruang dibagi sepanjang satu baris/kolom), sedangkan **CSS Grid adalah *layout-in*** (kamu menentukan jalur kolom dan baris terlebih dahulu, lalu elemen anak menempati sel-selnya).

## Pembahasan Materi Inti

### 1. Sumbu Flexbox: Main Axis, Cross Axis, dan `flex` Shorthand

Saat kamu menulis `display: flex` pada sebuah container, seluruh elemen anak langsung (*direct children*) berubah menjadi **flex items**. Flexbox bekerja berdasarkan dua sumbu yang bergantung pada nilai `flex-direction`:

- **`flex-direction: row` (default)**: *Main Axis* bergerak horizontal dari kiri ke kanan, sedangkan *Cross Axis* bergerak vertikal dari atas ke bawah.
- **`flex-direction: column`**: *Main Axis* bergerak vertikal dari atas ke bawah, sedangkan *Cross Axis* bergerak horizontal.

Properti `justify-content` selalu mengatur posisi di sepanjang **Main Axis** (`flex-start`, `center`, `space-between`), sementara `align-items` selalu mengatur posisi di sepanjang **Cross Axis** (`stretch`, `center`, `flex-start`). Untuk mengatur kelenturan anak, gunakan shorthand `flex: <grow> <shrink> <basis>` serta `margin-top: auto` untuk mendorong tombol ke dasar kartu:

```css
.toolbar {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
}

.feature-card {
  flex: 1 1 280px; /* Bisa membesar (1), bisa mengecil (1), lebar dasar 280px */
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.feature-card .btn-cta {
  margin-top: auto; /* Menyerap sisa ruang vertikal di atas tombol */
}
```

### 2. CSS Grid Track, Satuan `fr`, dan Pola `auto-fit` + `minmax()`

CSS Grid membagi container menjadi jalur kolom (`grid-template-columns`) dan jalur baris (`grid-template-rows`). Satuan **`fr` (fraction)** merepresentasikan pecahan dari **sisa ruang bebas** setelah dikurangi `gap` dan kolom berukuran tetap, sehingga kita tidak perlu menghitung persentase rumit yang sering meleset akibat celah antar kolom.

Salah satu pola paling ampuh di CSS modern adalah menggabungkan `repeat()`, `auto-fit`, dan `minmax()` untuk menghasilkan galeri responsif otomatis:

```css
.gallery-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 250px), 1fr));
  gap: 1.25rem;
}
```

Artinya: *"Buat sebanyak mungkin kolom dalam satu baris di mana tiap kolom minimal selebar `250px` (atau `100%` bila layar lebih sempit dari `250px`), lalu bagikan sisa ruang secara merata (`1fr`)."*

### 3. Penempatan 2 Dimensi: `span` dan `grid-template-areas`

Berbeda dari Flexbox, sebuah item di dalam CSS Grid dapat merentang melintasi beberapa kolom dan baris sekaligus untuk membentuk **Bento Grid**, atau dipetakan secara visual memakai nama area:

```css
.bento-highlight {
  grid-column: span 2;
  grid-row: span 2;
}

.dashboard-layout {
  display: grid;
  grid-template-columns: 240px 1fr;
  grid-template-rows: 64px 1fr auto;
  grid-template-areas:
    "sidebar header"
    "sidebar content"
    "sidebar footer";
}

.app-sidebar { grid-area: sidebar; }
.app-header  { grid-area: header; }
.app-content { grid-area: content; min-width: 0; }
.app-footer  { grid-area: footer; }
```

## Contoh Implementasi Lengkap

Berikut contoh halaman mini yang menggabungkan **Flexbox Navbar**, **CSS Grid Catalog**, dan **Flexbox Card Internal** dalam satu struktur harmonis:

```html
<header class="topbar">
  <a href="#" class="logo">NusaStore</a>
  <nav class="menu" aria-label="Menu Utama">
    <a href="#katalog">Katalog</a>
    <a href="#promo">Promo</a>
    <a href="#bantuan">Bantuan</a>
  </nav>
  <a href="#keranjang" class="cart-btn">Keranjang (2)</a>
</header>

<main class="catalog-wrapper">
  <section class="card-grid" id="katalog">
    <article class="card">
      <span class="badge">Terlaris</span>
      <h2>Lampu Meja Kayu Jati</h2>
      <p>Desain minimalis hangat dengan kap kain linen ramah mata untuk ruang kerja.</p>
      <div class="card-bottom">
        <strong>Rp340.000</strong>
        <button type="button">Tambah</button>
      </div>
    </article>
    <article class="card">
      <span class="badge">Baru</span>
      <h2>Rak Buku Modular</h2>
      <p>Mudah dirakit tanpa sekrup tambahan.</p>
      <div class="card-bottom">
        <strong>Rp520.000</strong>
        <button type="button">Tambah</button>
      </div>
    </article>
  </section>
</main>
```

```css
.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding: 1rem 1.5rem;
  border-bottom: 1px solid #e2e8f0;
}

.menu {
  display: flex;
  gap: 1.5rem;
}

.catalog-wrapper {
  max-width: 1100px;
  margin: 2rem auto;
  padding-inline: 1.25rem;
}

.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 260px), 1fr));
  gap: 1.25rem;
}

.card {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 1.25rem;
  border: 1px solid #cbd5e1;
  border-radius: 12px;
}

.card-bottom {
  margin-top: auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding-top: 0.75rem;
}
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

| Kesalahan Umum | Dampak Visual | Solusi yang Benar |
| --- | --- | --- |
| Menulis `width: 25%` + `gap: 16px` pada 4 item Flexbox | Item ke-4 jatuh ke baris baru karena `4 × 25% + 48px > 100%` | Gunakan CSS Grid `grid-template-columns: repeat(4, 1fr); gap: 16px;` |
| Lupa `flex-wrap: wrap` pada barisan pill/kartu Flexbox | Elemen memaksa keluar layar dan menimbulkan horizontal scroll di HP | Tambahkan `flex-wrap: wrap` pada flex container |
| Teks panjang / `pre` / `ellipsis` merusak lebar kolom `1fr` | Ukuran minimum default item flex/grid adalah `min-width: auto` | Tambahkan `min-width: 0;` pada flex item atau grid item pembungkus teks |
| Menulis `minmax(350px, 1fr)` langsung tanpa batas `100%` | Di layar HP `320px`, track tetap memaksa lebar `350px` (overflow) | Gunakan `minmax(min(100%, 350px), 1fr)` atau ukuran dasar `240px` |
| Memasang `justify-content` pada elemen anak (flex item) | Tidak berefek sama sekali karena itu properti milik container | Pasang pada elemen induk yang memiliki `display: flex` atau `display: grid` |

## Checklist Pemahaman

- [ ] Saya dapat menjelaskan kapan harus memilih CSS Flexbox (1D) dan kapan harus memilih CSS Grid (2D)
- [ ] Saya memahami cara kerja `justify-content` dan `align-items` saat `flex-direction` bernilai `row` maupun `column`
- [ ] Saya terbiasa memakai properti `gap` daripada margin manual untuk mengatur jarak antar elemen
- [ ] Saya mampu membuat galeri kartu adaptif dengan `repeat(auto-fit, minmax(..., 1fr))` dan meratakan footer kartu dengan `margin-top: auto`
- [ ] Saya dapat menyalakan overlay `flex` dan `grid` di Chrome DevTools untuk memeriksa struktur layout

---

[← Kembali ke Daftar Lessons](../README.md)
