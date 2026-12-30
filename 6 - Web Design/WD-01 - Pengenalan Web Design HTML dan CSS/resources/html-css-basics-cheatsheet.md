# Cheatsheet — Dasar Web Design, HTML5 & CSS

Referensi cepat untuk membangun dokumen HTML5 pertama yang valid, menautkan stylesheet eksternal, menerapkan prinsip dasar desain visual, dan memeriksa hasil di browser.

---

## 1. Boilerplate Standar HTML5

Salin struktur dasar ini setiap kali memulai halaman HTML baru:

```html
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Judul Halaman — Nama Website</title>
    <link rel="stylesheet" href="./style.css" />
  </head>
  <body>
    <!-- Konten halaman dimulai di sini -->
  </body>
</html>
```

| Elemen `<head>` | Fungsi Utama |
| --- | --- |
| `<!DOCTYPE html>` | Memberi tahu browser agar merender halaman dalam mode standar HTML5 |
| `<html lang="id">` | Menetapkan bahasa utama dokumen (`id` untuk Bahasa Indonesia, `en` untuk Inggris) |
| `<meta charset="UTF-8" />` | Memastikan karakter huruf, simbol, dan tanda baca tampil tanpa karakter rusak |
| `<meta name="viewport" ... />` | Menyesuaikan lebar halaman dengan lebar layar perangkat (laptop, tablet, ponsel) |
| `<title>` | Judul yang tampil di tab browser dan hasil pencarian Google |
| `<link rel="stylesheet" href="...">` | Memuat aturan tampilan dari file CSS eksternal |

---

## 2. Referensi Tag HTML Esensial

| Tag HTML | Kategori | Kegunaan & Praktik Terbaik |
| --- | --- | --- |
| `<h1>` s.d. `<h6>` | Heading | Hierarki judul dokumen. Gunakan tepat **1 `<h1>`** per halaman, jangan melompati urutan level |
| `<p>` | Teks | Paragraf teks biasa. Hindari memakai `<br>` berulang kali untuk membuat jarak antar paragraf |
| `<strong>` / `<em>` | Penekanan | Penekanan penting (**tebal**) dan penekanan intonasi (*miring*) yang bermakna semantik |
| `<a href="...">` | Tautan | Navigasi antar halaman (`./about.html`), anchor (`#kontak`), URL eksternal, atau `mailto:` |
| `<img src="..." alt="...">` | Media | Menampilkan gambar; wajib memakai atribut `alt` sebagai deskripsi teks alternatif |
| `<ul>` + `<li>` | Daftar | Daftar poin tidak berurut (*unordered list*), misalnya daftar keahlian atau fitur |
| `<ol>` + `<li>` | Daftar | Daftar berurut (*ordered list*), misalnya langkah pengerjaan atau riwayat kronologis |
| `<div>` / `<span>` | Pembungkus | Wadah pengelompokan generik untuk keperluan layout blok (`<div>`) atau teks sebaris (`<span>`) |

### Pola Penulisan Path Relatif & Link

```html
<!-- 1. Tautan ke halaman lain dalam folder yang sama -->
<a href="./about.html">Tentang Saya</a>

<!-- 2. Tautan lompat ke bagian di halaman yang sama (Anchor Link) -->
<a href="#proyek">Lihat Proyek</a>
<section id="proyek">...</section>

<!-- 3. Tautan eksternal aman di tab baru -->
<a href="https://developer.mozilla.org" target="_blank" rel="noopener noreferrer">
  Dokumentasi MDN
</a>

<!-- 4. Gambar dari subfolder images/ -->
<img src="./images/profil.jpg" alt="Foto profil sedang bekerja di depan laptop" />
```

---

## 3. Anatomi & Properti CSS Dasar

```css
/* Selector memilih elemen HTML, Declaration Block mengatur properti visualnya */
.card {
  background-color: #ffffff; /* Warna latar */
  color: #0f172a;            /* Warna teks */
  padding: 24px;             /* Ruang di dalam kotak */
  margin-bottom: 16px;       /* Jarak luar ke elemen di bawahnya */
  border: 1px solid #e2e8f0; /* Garis tepi tipis */
  border-radius: 12px;       /* Sudut membulat */
}
```

| Properti CSS | Contoh Nilai | Fungsi |
| --- | --- | --- |
| `color` | `#0f172a`, `#334155` | Mengatur warna teks elemen |
| `background-color` | `#f8fafc`, `#ffffff` | Mengatur warna latar belakang kotak elemen |
| `font-family` | `system-ui, sans-serif` | Menentukan jenis huruf beserta huruf cadangan (*fallback*) |
| `font-size` | `1rem`, `1.5rem`, `16px` | Mengatur ukuran huruf (`1rem` umumnya setara `16px` default browser) |
| `font-weight` | `400`, `600`, `700` | Mengatur ketebalan huruf (`400` normal, `600` semi-bold, `700` bold) |
| `line-height` | `1.5`, `1.65` | Jarak vertikal antar baris teks agar paragraf tidak terasa rapat |
| `text-align` | `left`, `center`, `right` | Perataan horizontal teks di dalam wadahnya |
| `text-decoration` | `none`, `underline` | Menghilangkan atau menampilkan garis bawah pada tautan `<a>` |
| `max-width` | `640px`, `960px` | Membatasi lebar maksimum container agar tidak terlalu melebar di monitor besar |
| `object-fit` | `cover`, `contain` | Menjaga proporsi gambar `<img>` saat diberi `width` dan `height` tetap |
| `scroll-behavior` | `smooth` | Dipasang pada `html` untuk membuat gerakan anchor link `#id` meluncur halus |

---

## 4. Starter CSS Bersih (Copy-Paste Ready)

Gunakan potongan awal ini di `style.css` untuk tampilan dasar yang rapi sejak menit pertama:

```css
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
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  background-color: #f8fafc;
  color: #0f172a;
  line-height: 1.6;
}

img {
  max-width: 100%;
  display: block;
}

.container {
  width: 100%;
  max-width: 840px;
  margin: 0 auto;
  padding: 32px 20px;
}
```

---

## 5. Empat Prinsip Visual & Aksesibilitas Dasar

1. **Visual Hierarchy**: Pastikan perbedaan ukuran `<h1>` (`~2rem`), `<h2>` (`~1.5rem`), `<h3>` (`~1.2rem`), dan `<p>` (`1rem`) terlihat jelas dalam sekali pandang.
2. **Contrast**: Hindari teks abu-abu muda di atas latar putih. Gunakan rasio kontras minimal **4.5:1** untuk teks paragraf standar.
3. **Whitespace**: Beri jarak ruang dalam kartu minimal `20px–32px` dan jarak antar seksi `32px–48px` agar konten leluasa bernapas.
4. **Alignment**: Ratakan teks bacaan panjang ke kiri (`text-align: left`), bukan `justify` atau `center`, agar mata pembaca mudah menemukan awal baris berikutnya.

---

## 6. Tips Debugging di Chrome DevTools

- **CSS Tidak Berubah Saat Disimpan?** Buka DevTools (`F12`) → tab **Network**, centang **Disable cache**, lalu tekan `Ctrl + Shift + R` (*Hard Reload*). Pastikan nama file di `<link href="./style.css">` sama persis huruf besar/kecilnya dengan nama file asli.
- **Mencari Properti yang Dicoret**: Klik kanan elemen → **Inspect**. Di panel **Styles**, properti yang dicoret menandakan aturan tersebut tertimpa oleh aturan lain atau terdapat salah ketik (*typo*) disertai ikon tanda seru kuning.
- **Melihat Batas Kotak Elemen**: Arahkan kursor pada baris tag HTML di panel **Elements** untuk melihat sorotan warna biru (konten), hijau (`padding`), dan oranye (`margin`) langsung di halaman web.

---

[← Kembali ke Daftar Resource](./README.md)
