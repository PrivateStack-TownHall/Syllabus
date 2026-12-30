# Assignment 1 - Konversi Layout Desktop ke Mobile-First dengan Media Query

## Gambaran Tugas

Banyak pemula memulai proyek dengan menulis CSS khusus layar laptop (`width: 1200px`, 2 kolom tetap), lalu kesulitan ketika halaman tersebut pecah dan memunculkan scrollbar horizontal di ponsel. Pada tugas ini kamu akan mengonversi struktur **Halaman Artikel Blog 2 Kolom** (Konten Artikel Utama + Sidebar) menjadi arsitektur **Mobile-First** yang bersih.

Kamu akan menulis gaya dasar (*base styles*) untuk layar ponsel (`< 768px`) terlebih dahulu dalam bentuk 1 kolom vertikal, kemudian memperluasnya menjadi 2 kolom berdampingan (`2fr 1fr`) pada layar tablet dan desktop (`>= 768px`) menggunakan `@media (min-width: 768px)`.

## Prasyarat & Struktur Folder

Siapkan folder kerja dengan susunan file berikut:

```txt
assignment-1-mobile-first-blog/
├── index.html
├── css/
│   └── styles.css
└── assets/
    └── cover-article.jpg
```

Jika kamu sudah memiliki halaman blog 2 kolom dari modul sebelumnya (`WD-06`), salin konten HTML-nya ke folder ini lalu rapikan ulang file `css/styles.css` dengan pola Mobile-First.

## Langkah Pengerjaan

1. **Langkah 1 — Pasang Meta Viewport & Reset Media**: Pastikan `<meta name="viewport" content="width=device-width, initial-scale=1.0">` berada di dalam `<head>` pada `index.html`. Di bagian paling atas `css/styles.css`, tambahkan aturan global `*, *::before, *::after { box-sizing: border-box; }` serta `img, video, svg { max-width: 100%; height: auto; display: block; }`.
2. **Langkah 2 — Hapus Lebar Kaku (`Fixed Width`)**: Ganti semua deklarasi lebar kaku seperti `width: 1100px` atau `width: 800px` menjadi pola fleksibel `width: 100%; max-width: 1140px; margin-inline: auto; padding-inline: 1rem;`.
3. **Langkah 3 — Tulis Base CSS Mobile (`< 768px`)**: Tanpa media query apa pun, atur `.blog-header` (logo + menu navigasi sederhana yang bisa `flex-wrap: wrap`) dan `.blog-layout` sebagai 1 kolom vertikal (`display: grid; grid-template-columns: 1fr; gap: 2rem;`) sehingga artikel `<main>` tampil penuh di atas dan `<aside class="sidebar">` (kategori + artikel populer) tampil rapi di bawahnya.
4. **Langkah 4 — Tambahkan Breakpoint Tablet & Desktop (`>= 768px`)**: Buat blok `@media (min-width: 768px)` untuk mengubah `.blog-layout` menjadi `grid-template-columns: 2fr 1fr; align-items: start; gap: 2.5rem;` serta menaikkan padding horizontal `.container` menjadi `1.5rem`.
5. **Langkah 5 — Tambahkan Peningkatan Layar Lebar (`>= 1024px`)**: Buat blok `@media (min-width: 1024px)` untuk mempernyaman keterbacaan artikel panjang, misalnya mengatur ukuran font paragraf `1.0625rem`, `line-height: 1.75`, dan membuat panel ringkasan sidebar menjadi `position: sticky; top: 1.5rem;`.

## Spesifikasi Layout & Panduan Visual

| Breakpoint | SelektorMedia Query | Kolom `.blog-layout` | Padding Container | Perilaku Sidebar |
| --- | --- | --- | --- | --- |
| Mobile (`375px`) | Default (tanpa `@media`) | `1fr` (1 kolom bertumpuk) | `1rem` (`16px`) | Berada di bawah artikel utama, lebar `100%` |
| Tablet (`>= 768px`) | `@media (min-width: 768px)` | `2fr 1fr` (2 kolom) | `1.5rem` (`24px`) | Berdampingan di sisi kanan artikel |
| Desktop (`>= 1024px`) | `@media (min-width: 1024px)` | `2fr 1fr` dengan `gap: 3rem` | `2rem` (`32px`) | Sticky saat pembaca menggulir artikel panjang |

Contoh kode awal HTML dan CSS Mobile-First sebagai acuan:

```html
<header class="site-header">
  <div class="container header-inner">
    <a href="#" class="brand">CatatanWeb</a>
    <nav class="nav-menu" aria-label="Navigasi Blog">
      <a href="#">Beranda</a>
      <a href="#">Tutorial CSS</a>
      <a href="#">Tentang</a>
    </nav>
  </div>
</header>

<div class="container blog-layout">
  <main class="article-content">
    <article>
      <h1>Mengapa Pendekatan Mobile-First Mempermudah Kode CSS</h1>
      <img src="./assets/cover-article.jpg" alt="Ilustrasi desain web responsif di berbagai perangkat" />
      <p>Menulis gaya dari layar terkecil membantu kita memprioritaskan konten terpenting...</p>
    </article>
  </main>

  <aside class="sidebar" aria-label="Informasi Tambahan">
    <section class="widget">
      <h2>Artikel Populer</h2>
      <ul>
        <li><a href="#">Panduan Lengkap CSS Grid</a></li>
        <li><a href="#">Tips Memilih Skala Tipografi</a></li>
      </ul>
    </section>
  </aside>
</div>
```

```css
.container {
  width: 100%;
  max-width: 1140px;
  margin-inline: auto;
  padding-inline: 1rem;
}

/* Base Mobile (< 768px) */
.blog-layout {
  display: grid;
  grid-template-columns: 1fr;
  gap: 2rem;
  padding-block: 1.75rem;
}

/* Tablet & Desktop (>= 768px) */
@media (min-width: 768px) {
  .container {
    padding-inline: 1.5rem;
  }

  .blog-layout {
    grid-template-columns: 2fr 1fr;
    align-items: start;
    gap: 2.5rem;
  }
}
```

## Panduan Pengujian Mandiri

1. **Uji 3 Lebar Wajib di Chrome DevTools**: Tekan `Ctrl+Shift+M` di Chrome, ketik lebar `375px`, `768px`, dan `1280px`. Pastikan tepat di `767px` layout masih 1 kolom, dan tepat di `768px` layout berubah menjadi 2 kolom `2fr 1fr`.
2. **Deteksi Cepat Horizontal Overflow**: Coba geser halaman ke kiri dan kanan pada lebar `375px` (atau jalankan `document.documentElement.scrollWidth > window.innerWidth` di Console DevTools — hasilnya wajib `false`).
3. **Cek Keyboard & Lighthouse**: Uji perpindahan fokus `Tab` pada link navigasi dan daftar artikel populer, serta jalankan Lighthouse *Accessibility* dan *SEO* (memverifikasi keberadaan tag `<meta name="viewport">`).

## Checklist Pengumpulan

- [ ] Tag `<meta name="viewport" content="width=device-width, initial-scale=1.0">` terpasang dengan benar di `<head>`
- [ ] Seluruh aturan responsif ditulis secara **Mobile-First** menggunakan `@media (min-width: ...)` tanpa mencampur `max-width`
- [ ] Pada layar `< 768px` konten artikel dan sidebar bertumpuk 1 kolom, sedangkan pada `>= 768px` berdampingan `2fr 1fr`
- [ ] Gambar sampul artikel bersifat responsif (`max-width: 100%; height: auto;`) dan tidak keluar dari container
- [ ] Tidak ada elemen terpotong maupun scrollbar horizontal pada `375px`, `768px`, dan `1280px`

---

[← Kembali ke Daftar Assignment](../README.md)
