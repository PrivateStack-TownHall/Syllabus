# Assignment 2 - Halaman Artikel Blog Semantic dengan Figure dan Aside

## Gambaran Tugas

Artikel blog teknologi, jurnal online, dan dokumentasi produk merupakan contoh konten yang paling diuntungkan oleh kekayaan elemen semantik HTML5. Bukan sekadar judul dan paragraf, sebuah artikel berkualitas biasanya memuat metadata tanggal terbit, ilustrasi bergambar lengkap dengan keterangan (*caption*), kutipan penting (*blockquote*), tanya-jawab ringkas (*accordion* interaktif bawaan HTML), serta panel samping berisi profil penulis.

Pada tugas ini, kamu akan membangun satu **Halaman Baca Artikel Teknologi** yang memanfaatkan `<article>`, `<time>`, `<figure>`, `<figcaption>`, `<blockquote>`, `<details>` + `<summary>`, dan `<aside>` sesuai makna dokumen yang sesungguhnya.

## Prasyarat & Struktur Folder

Siapkan 1 gambar ilustrasi artikel dan 1 foto penulis di folder `images/` dengan struktur berikut:

```txt
artikel-blog-semantic/
├── index.html
├── style.css
└── images/
    ├── ilustrasi-artikel.jpg
    └── penulis.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Landmark Halaman**: Susun `<header>` (berisi nama blog & `<nav>`), `<main class="layout-wrapper">`, dan `<footer>` di bagian bawah halaman.
2. **Langkah 2 — Susun Kepala `<article>`**: Di dalam `<main>`, buat elemen `<article>`. Awali dengan `<header class="article-header">` yang memuat kategori tulisan, judul utama `<h1>`, nama penulis, serta tanggal publikasi menggunakan `<time datetime="2026-03-15">15 Maret 2026</time>`.
3. **Langkah 3 — Tambahkan `<figure>` & `<figcaption>`**: Sisipkan gambar ilustrasi artikel di dalam elemen `<figure>`, lengkapi `<img>` dengan atribut `alt`, lalu tulis keterangan sumber atau penjelasan gambar di dalam `<figcaption>`.
4. **Langkah 4 — Tulis Isi Artikel, Kutipan & Sub-Bab**: Buat minimal **2 sub-bab** menggunakan `<h2>` beserta paragraf penjelasannya. Di tengah pembahasan, tambahkan minimal **1 kutipan penting** menggunakan `<blockquote>` (boleh dilengkapi `<cite>` untuk sumber kutipan).
5. **Langkah 5 — Buat FAQ Interaktif Tanpa JavaScript**: Di bagian akhir `<article>`, tambahkan sub-bab `<h2>Pertanyaan Umum (FAQ)</h2>` yang berisi minimal **2 pasang elemen `<details>` dan `<summary>`** sehingga pembaca bisa membuka-tutup jawaban secara native.
6. **Langkah 6 — Tambahkan `<aside>` Pendamping**: Di luar `</article>` (namun masih di dalam `<main>`), buat elemen `<aside aria-label="Informasi penulis dan bacaan terkait">` yang memuat kartu profil singkat penulis serta daftar `<ul>` berisi **3 tautan artikel terkait**.

## Spesifikasi Elemen & Panduan Visual

| Elemen Semantik | Lokasi Pemakaian | Detail Implementasi Wajib |
| --- | --- | --- |
| `<article>` | Di dalam `<main>` | Membungkus keseluruhan konten tulisan blog yang dapat berdiri sendiri |
| `<time datetime="...">` | Header `<article>` | Format atribut mesin `YYYY-MM-DD`, mis. `<time datetime="2026-03-15">` |
| `<figure>` + `<figcaption>` | Di dalam `<article>` | Gambar ilustrasi + teks caption dengan ukuran font sedikit lebih kecil (`0.875rem`) |
| `<blockquote>` | Di dalam `<article>` | Kutipan diberi garis aksen kiri (`border-left: 4px solid #2563eb`) dan latar lembut |
| `<details>` + `<summary>` | Bagian FAQ artikel | Minimal 2 item FAQ yang dapat diklik atau ditekan `Enter`/`Space` untuk membuka isi |
| `<aside>` | Pendamping `<article>` | Memuat bio singkat penulis + minimal 3 link artikel terkait |

**Contoh Kerangka Markup Semantik Artikel (`index.html` & `style.css`):**

```html
<main class="page-container">
  <article class="blog-post">
    <header class="post-header">
      <p class="category">Web Standards</p>
      <h1>Mengapa HTML Semantik Menjadi Fondasi Web Aksesibel</h1>
      <p class="meta">
        Ditulis oleh <strong>Nadia Putri</strong> •
        <time datetime="2026-03-15">15 Maret 2026</time>
      </p>
    </header>

    <figure class="post-figure">
      <img src="./images/ilustrasi-artikel.jpg" alt="Perbandingan struktur div soup dan landmark HTML5" />
      <figcaption>Gambar 1: Pohon dokumen yang memakai elemen semantik memudahkan navigasi pembaca layar.</figcaption>
    </figure>

    <h2>1. Makna Konten Lebih Penting dari Sekadar Tampilan</h2>
    <p>Tulis paragraf pembahasan pertamamu di sini...</p>

    <blockquote>
      <p>"Kekuatan web terletak pada universalitasnya. Akses oleh semua orang terlepas dari disabilitas adalah aspek yang esensial."</p>
      <cite>— Tim Berners-Lee</cite>
    </blockquote>

    <h2>2. Pertanyaan Umum (FAQ)</h2>
    <details>
      <summary>Apakah `<article>` hanya boleh dipakai untuk blog?</summary>
      <p>Tidak. `<article>` cocok untuk semua komponen mandiri seperti kartu berita, komentar pengguna, atau widget cuaca.</p>
    </details>
  </article>

  <aside class="author-aside" aria-label="Profil penulis dan artikel terkait">
    <h2>Tentang Penulis</h2>
    <p>Nadia adalah desainer antarmuka yang fokus pada tipografi dan standar aksesibilitas web.</p>
    <h3>Artikel Terkait</h3>
    <ul>
      <li><a href="#top">Memahami Urutan Heading HTML</a></li>
      <!-- Tambahkan hingga 3 artikel terkait -->
    </ul>
  </aside>
</main>
```

```css
.page-container {
  max-width: 820px;
  margin: 40px auto;
  padding: 0 20px;
}

.post-figure {
  margin: 24px 0;
}

.post-figure figcaption {
  margin-top: 8px;
  font-size: 0.875rem;
  color: #475569;
}

blockquote {
  margin: 24px 0;
  padding: 16px 20px;
  background-color: #eff6ff;
  border-left: 4px solid #2563eb;
  border-radius: 0 8px 8px 0;
}

details {
  border: 1px solid #cbd5e1;
  border-radius: 8px;
  padding: 12px 16px;
  margin-bottom: 12px;
  background-color: #ffffff;
}

summary {
  font-weight: 600;
  cursor: pointer;
}
```

## Panduan Pengujian Mandiri

1. **Uji Interaksi `<details>` & `<summary>`**: Buka halaman di browser, klik judul pertanyaan pada bagian FAQ, lalu coba juga gunakan tombol `Tab` menuju `<summary>` dan tekan `Enter` atau `Space`. Pastikan konten jawaban terbuka dan tertutup tanpa bantuan JavaScript.
2. **Validasi Elemen `<time>` dan `<figure>`**: Inspeksi elemen tanggal dan gambar di Chrome DevTools (`F12`). Pastikan atribut `datetime` menggunakan format tanggal ISO standar (`YYYY-MM-DD`) dan `<figcaption>` berada tepat di dalam `<figure>`.
3. **Audit Hierarki Heading**: Pastikan judul artikel adalah satu-satunya `<h1>`, sub-bab artikel dan judul utama `<aside>` memakai `<h2>`, serta sub-bagian di dalam `<aside>` memakai `<h3>`.

## Checklist Pengumpulan

- [ ] Artikel utama dibungkus `<article>` dengan `<header>`, `<h1>`, penulis, dan `<time datetime="...">`
- [ ] Terdapat minimal 2 sub-bab (`<h2>`) dengan pembahasan yang rapi dan mudah dibaca
- [ ] Menyertakan minimal 1 `<figure>` lengkap dengan `<img>` (`alt`) dan `<figcaption>`
- [ ] Menyertakan minimal 1 `<blockquote>` dan minimal 2 item FAQ interaktif menggunakan `<details>` + `<summary>`
- [ ] Menyertakan `<aside>` berisi profil penulis dan daftar minimal 3 artikel terkait

---

[← Kembali ke Daftar Assignment](../README.md)
