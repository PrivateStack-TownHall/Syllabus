# Pola Layout 1 Kolom, 2 Kolom, Multi Kolom, dan CSS Positioning

## Tujuan Pembelajaran

- Memahami perilaku alur dokumen normal (*normal flow*) pada `display: block`, `inline`, dan `inline-block`, serta teknik memusatkan container halaman (`max-width` + `margin-inline: auto`).
- Mampu memilih dan menyusun pola arsitektur halaman **1 Kolom**, **2 Kolom (Konten Utama + Sidebar)**, dan **Multi Kolom** sesuai jenis konten yang ditampilkan.
- Mampu mengendalikan posisi elemen di luar alur biasa menggunakan `position` (`static`, `relative`, `absolute`, `fixed`, `sticky`) dan menjaga keteraturan lapisan `z-index`.

## Gambaran & Alur Konsep

Sebelum terjun menulis properti layout yang rumit, seorang web designer selalu memulai dari pertanyaan arsitektur informasi: *"Pola kolom apa yang paling membantu pengunjung menyelesaikan tujuannya di halaman ini?"*

```mermaid
flowchart LR
    CONTENT["Tujuan Konten Halaman"] --> COL1["1 Kolom Terpusat (680px-760px) — Artikel, Form Login, Fokus Baca"]
    CONTENT --> COL2["2 Kolom Asimetris (70% + 30%) — Blog + Sidebar, Dokumentasi"]
    CONTENT --> COLM["Multi Kolom (3-4 Kolom) — Portal Berita, Katalog Produk, Footer"]
```

Di atas kerangka kolom tersebut, kita menggunakan **CSS Positioning** untuk elemen-elemen khusus yang perlu menempel saat layar digulir (seperti *Sticky Navbar* dan *Sticky Sidebar*), menempel di pojok kartu (seperti *Discount Badge*), atau mengambang tetap di sudut layar (*Back-to-Top Button*).

## Pembahasan Materi Inti

### 1. Normal Flow (`block`, `inline`, `inline-block`) & Container Terpusat

Secara bawaan, elemen HTML mengikuti *Normal Document Flow*:
- **`display: block`** (`<div>`, `<section>`, `<p>`, `<h1>`): selalu memulai baris baru, mengambil lebar `100%` ruang induknya, dan menghormati seluruh properti `width`, `height`, `margin`, serta `padding`.
- **`display: inline`** (`<span>`, `<a>`, `<strong>`): mengalir sebaris mengikuti kalimat, **mengabaikan** `width`/`height`, dan `margin` vertikal tidak mendorong baris di atas/bawahnya.
- **`display: inline-block`**: mengalir sebaris seperti teks, tetapi menghormati `width`, `height`, `padding`, dan `margin` utuh (cocok untuk pill badge atau tombol tunggal).

Untuk menjaga halaman tidak menempel ke pinggir monitor besar maupun melebar tanpa batas, setiap bagian halaman dibungkus dengan pola **Centered Container**:

```css
.container {
  width: 100%;
  max-width: 1140px;    /* Gunakan 720px untuk layout artikel 1 kolom */
  margin-inline: auto;  /* Pusatkan kotak di tengah layar */
  padding-inline: 20px; /* Jarak aman kiri-kanan saat dibuka di layar HP */
}
```

### 2. Memilih Pola 1 Kolom, 2 Kolom, dan Multi Kolom (beserta Evolusi dari `float`)

Secara historis, web generasi lama menyusun kolom memakai `float: left` dan `clearfix`—pendekatan rapuh yang sering menyebabkan container induk kehilangan tinggi (*collapsed parent*). Di pengembangan web modern, `float` hanya dipakai bila kita ingin teks mengalir mengelilingi huruf drop-cap atau gambar artikel, sedangkan susunan kolom halaman dibangun dengan **Flexbox** atau **CSS Grid** bersama properti `gap`:

| Pola Layout | Lebar Container Ideal | Proporsi Umum | Contoh Penggunaan Terbaik |
| --- | --- | --- | --- |
| **1 Kolom** | `680px – 760px` | `100%` terpusat | Artikel blog panjang, cerita editorial, form registrasi |
| **2 Kolom (Main + Sidebar)** | `1080px – 1200px` | `70% / 30%` atau `1fr 320px` | Halaman daftar blog + widget kategori, halaman dokumentasi |
| **Multi Kolom (3–4 Kolom)** | `1140px – 1280px` | `repeat(3, 1fr)` / `repeat(4, 1fr)` | Katalog kartu produk, portal berita, dan 4 kolom link footer |

Penting: di layar mobile yang sempit, layout 2 kolom maupun multi kolom harus kembali ditumpuk menjadi **1 kolom vertikal** agar konten tidak tergencet sempit.

### 3. Menguasai 5 Nilai CSS `position` & Skala `z-index`

| Nilai `position` | Keluar dari Normal Flow? | Titik Acuan Koordinat (`top`, `right`, `bottom`, `left`) | Kasus Penggunaan Utama |
| --- | :---: | --- | --- |
| `static` | Tidak | Mengabaikan `top/left` & `z-index` (default semua elemen) | Seluruh elemen standar halaman |
| `relative` | Tidak | Posisi aslinya sendiri; **menjadi jangkar (*anchor*)** bagi anak `absolute` | Kartu produk yang memuat badge di pojoknya |
| `absolute` | **Ya** | Leluhur terdekat yang ber-`position` selain `static` (jika tidak ada, mengacu ke halaman) | Badge diskon di pojok kartu, indikator angka notifikasi |
| `fixed` | **Ya** | Layar jendela browser (*viewport*); diam meskipun halaman di-scroll | Tombol mengambang *Back to Top* atau chat bantuan |
| `sticky` | Tidak (hibrida) | Mengalir normal hingga menyentuh batas `top` saat scroll, lalu menempel di dalam batas induknya | Sticky Navbar & sidebar *"Trending Hari Ini"* |

Agar `position: sticky` berfungsi, dua syarat wajib terpenuhi: (1) kamu menetapkan nilai ambang seperti `top: 0` atau `top: 88px`, dan (2) elemen pembungkusnya tidak memakai `overflow: hidden` (serta pada layout 2 kolom, tinggi sidebar tidak disamakan paksa `stretch` setinggi kolom utama—gunakan `align-items: start`).

## Contoh Implementasi Lengkap

Berikut contoh tata letak halaman **2 Kolom + Sticky Header + Kartu Ber-Badge Absolute + Sidebar Sticky**:

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>NusaMedia — Layout Kolom & Positioning</title>
    <link rel="stylesheet" href="./style.css" />
  </head>
  <body id="top">
    <header class="site-header">
      <div class="container header-inner">
        <a href="#top" class="brand">NusaMedia</a>
        <nav aria-label="Navigasi Utama">
          <a href="#terbaru">Terbaru</a>
          <a href="#populer">Populer</a>
        </nav>
      </div>
    </header>

    <div class="container layout-two-col">
      <main id="terbaru" class="main-feed">
        <article class="news-card">
          <span class="card-badge">Eksklusif</span>
          <h2>Arsitektur Layout Bersih Meningkatkan Waktu Baca Pengunjung</h2>
          <p>Menata keseimbangan antara kolom utama dan panel samping membuat pembaca fokus pada isi berita.</p>
        </article>
      </main>

      <aside id="populer" class="sidebar-sticky">
        <h3>Trending Minggu Ini</h3>
        <ol>
          <li>Panduan Memilih Pola 1 vs 2 Kolom</li>
          <li>Rahasia Sticky Sidebar Tanpa JavaScript</li>
          <li>Skala z-index yang Rapi untuk Tim UI</li>
        </ol>
      </aside>
    </div>

    <a href="#top" class="back-to-top" aria-label="Kembali ke atas">↑ Atas</a>
  </body>
</html>
```

```css
/* style.css */
*,
*::before,
*::after {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: system-ui, -apple-system, sans-serif;
  background-color: #f8fafc;
  color: #0f172a;
  line-height: 1.6;
}

.container {
  width: 100%;
  max-width: 1120px;
  margin-inline: auto;
  padding-inline: 20px;
}

.site-header {
  position: sticky;
  top: 0;
  z-index: 40;
  background-color: rgb(255 255 255 / 0.95);
  border-bottom: 1px solid #e2e8f0;
}

.header-inner {
  display: flex;
  justify-content: space-between;
  align-items: center;
  min-height: 64px;
}

.layout-two-col {
  display: grid;
  grid-template-columns: 1fr 320px;
  align-items: start; /* Wajib agar sidebar sticky bisa meluncur di jalur kolomnya */
  gap: 32px;
  padding-block: 32px;
}

.news-card {
  position: relative; /* Anchor bagi .card-badge */
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
  padding: 44px 24px 24px;
  margin-bottom: 20px;
}

.card-badge {
  position: absolute;
  top: 14px;
  left: 24px;
  padding: 4px 10px;
  border-radius: 9999px;
  background-color: #2563eb;
  color: #ffffff;
  font-size: 0.75rem;
  font-weight: 700;
}

.sidebar-sticky {
  position: sticky;
  top: 88px; /* 64px tinggi header + 24px jarak napas */
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
  padding: 24px;
}

.back-to-top {
  position: fixed;
  right: 24px;
  bottom: 24px;
  z-index: 30;
  padding: 10px 16px;
  border-radius: 9999px;
  background-color: #0f172a;
  color: #ffffff;
  text-decoration: none;
  font-weight: 600;
}
```

## Kesalahan Umum & Solusinya

| Kesalahan Umum | Dampak pada Halaman | Solusi yang Benar |
| --- | --- | --- |
| Menulis `position: absolute` pada badge tanpa `position: relative` di kartu induk | Badge melayang keluar kartu dan menempel di pojok atas layar browser | Selalu tambahkan `position: relative` pada komponen induk pembungkus |
| `position: sticky` pada sidebar tidak bergerak sama sekali saat scroll | Sidebar ikut memanjang setinggi kolom kiri atau terhalang `overflow: hidden` | Tambahkan `align-items: start` pada container 2 kolom, beri `top: 88px`, dan hindari `overflow: hidden` pada leluhurnya |
| Badge `absolute` pada kartu menembus ke atas *Sticky Navbar* saat di-scroll | Tampilan bertumpuk kacau karena navbar tidak memiliki `z-index` lebih tinggi | Gunakan skala `z-index` teratur: kartu `1–10`, floating button `30`, sticky header `40`, modal `50` |
| Memaksa 3–4 kolom tetap berjejer di layar HP `375px` | Lebar tiap kolom tinggal `80px` sehingga teks pecah per satu kata | Jadikan 1 kolom di layar sempit dan aktifkan multi kolom pada layar tablet/desktop |

## Checklist Pemahaman

- [ ] Saya memahami perbedaan perilaku `block`, `inline`, dan `inline-block` beserta rumus container terpusat
- [ ] Saya dapat memilih dengan tepat kapan memakai layout 1 kolom, 2 kolom, atau multi kolom berdasarkan jenis kontennya
- [ ] Saya selalu memasangkan `position: relative` pada induk saat menaruh elemen anak ber-`position: absolute`
- [ ] Saya mampu mengimplementasikan *Sticky Header* dan *Sticky Sidebar* yang berhenti rapi sebelum menyentuh footer
- [ ] Saya menjaga urutan layer `z-index` tetap bersih menggunakan skala angka terencana (tanpa `z-index: 999999`)

---

[← Kembali ke Daftar Lessons](../README.md)
