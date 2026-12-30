# Pengenalan Web Design, HTML, dan CSS

## Tujuan Pembelajaran

- Memahami peran **HTML** (struktur & makna konten), **CSS** (presentasi visual), serta 4 prinsip dasar Web Design (*visual hierarchy, contrast, whitespace, alignment*).
- Memahami bagaimana browser membaca dokumen HTML dan CSS lalu mengubahnya menjadi tampilan antarmuka di layar.
- Mampu menyusun dokumen HTML5 yang valid lengkap dengan heading, paragraf, daftar, tautan, dan gambar, serta menghubungkannya ke file CSS eksternal.
- Mampu menggunakan **Chrome DevTools** (panel *Elements* dan *Styles*) untuk memeriksa struktur dan menguji perubahan gaya secara langsung.

## Gambaran & Alur Konsep

Setiap kali kamu membuka sebuah alamat web, browser mengunduh file HTML sebagai kerangka dokumen, lalu membaca file CSS dan aset gambar yang direferensikan di dalamnya untuk menggambar piksel di layar pengguna.

```mermaid
flowchart LR
    HTML["index.html (Struktur & Konten)"] --> DOM["DOM Tree"]
    CSS["style.css (Warna, Tipografi & Ruang)"] --> CSSOM["CSSOM Tree"]
    DOM --> RENDER["Browser Rendering Engine"]
    CSSOM --> RENDER
    IMG["images/ (Media Visual)"] --> RENDER
    RENDER --> VIEW["Tampilan Halaman Web"]
```

Pemisahan tanggung jawab (*separation of concerns*) adalah fondasi utama dalam web design modern: **HTML menjawab "apa isi dan arti elemen ini?"**, sedangkan **CSS menjawab "bagaimana elemen ini terlihat di layar?"**.

## Pembahasan Materi Inti

### 1. Empat Prinsip Dasar Web Design

Sebelum menulis baris kode pertama, seorang web designer perlu memahami empat prinsip visual yang menentukan apakah sebuah halaman nyaman digunakan atau membingungkan pengunjung:

1. **Visual Hierarchy (Hierarki Visual)**: Elemen terpenting (seperti judul utama dan tombol aksi utama) harus langsung menarik perhatian melalui ukuran huruf lebih besar, ketebalan font, atau posisi di bagian atas.
2. **Contrast (Kontras)**: Teks harus memiliki perbedaan kecerahan yang tegas terhadap latar belakangnya (misalnya teks gelap `#0f172a` di atas latar terang `#f8fafc`) agar mudah dibaca oleh semua orang.
3. **Whitespace (Ruang Kosong)**: Jangan menjejalkan semua informasi tanpa jeda. Ruang kosong di dalam kartu (`padding`) dan antar bagian (`margin`) membantu mata mengelompokkan informasi.
4. **Alignment (Perataan)**: Sejajarkan teks, kartu, dan gambar pada garis batas container yang konsisten agar halaman terlihat rapi dan profesional.

### 2. Anatomi Dokumen HTML5 & Elemen Konten Esensial

Sebuah file HTML5 selalu terdiri dari deklarasi tipe dokumen, elemen akar `<html>`, kepala dokumen `<head>` (metadata untuk browser & mesin pencari), serta badan dokumen `<body>` (konten yang tampil di layar).

```html
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Belajar Web Design Dasar</title>
    <link rel="stylesheet" href="./style.css" />
  </head>
  <body>
    <h1>Judul Utama Halaman</h1>
    <p>Paragraf pembuka yang menjelaskan topik utama halaman web ini.</p>
  </body>
</html>
```

Beberapa aturan penting saat menulis elemen HTML dasar:
- Gunakan hanya **satu `<h1>`** per halaman sebagai topik utama, diikuti `<h2>` untuk sub-bagian, dan `<h3>` untuk rincian di dalam `<h2>`.
- Gunakan `<ul>` untuk daftar poin tanpa urutan prioritas, dan `<ol>` untuk langkah-langkah atau urutan kronologis.
- Selalu lengkapi tag `<img>` dengan atribut `src` berupa **path relatif** (`./images/foto.jpg`) dan atribut `alt` yang menjelaskan isi gambar bagi pembaca layar (*screen reader*) maupun saat gambar gagal dimuat.
- Tambahkan `target="_blank" rel="noopener noreferrer"` pada tautan `<a href="https://...">` yang mengarah ke situs eksternal di tab baru demi keamanan dan performa.

### 3. Menghubungkan CSS Eksternal vs Inline & Internal

Ada tiga cara menuliskan CSS:
- **Inline CSS** (`<p style="color: red;">`): mencampur gaya langsung di atribut HTML; sulit dirawat dan tidak bisa dipakai ulang.
- **Internal CSS** (`<style>...</style>` di dalam `<head>`): hanya berlaku untuk satu file HTML tersebut.
- **External CSS** (`<link rel="stylesheet" href="./style.css">`): **standar industri**. Satu file `style.css` dapat mengatur puluhan halaman HTML sekaligus, kode tetap bersih, dan file CSS dapat disimpan di *cache* browser sehingga halaman dimuat lebih cepat.

```css
/* Struktur satu aturan (rule) CSS di style.css */
/* selector { property: value; } */
.btn-primary {
  background-color: #2563eb;
  color: #ffffff;
  padding: 10px 20px;
  border-radius: 8px;
  text-decoration: none;
}
```

### 4. Inspeksi Cepat dengan Chrome DevTools

Biasakan membuka **Chrome DevTools** (`F12` atau klik kanan → **Inspect**) setiap kali menulis HTML dan CSS:
- **Panel Elements**: melihat pohon DOM aktual, memeriksa apakah tag sudah tertutup dengan benar, dan memantau ukuran kotak elemen saat disorot kursor.
- **Panel Styles**: melihat aturan CSS mana yang aktif pada elemen terpilih, mencentang/mematikan properti sementara, dan menguji warna secara *real-time* sebelum menyalinnya ke VS Code.

## Contoh Implementasi Lengkap

Berikut contoh utuh pemisahan `index.html` dan `style.css` untuk halaman perkenalan sederhana yang menerapkan keempat prinsip dasar Web Design:

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Raka Pratama — Junior Web Designer</title>
    <link rel="stylesheet" href="./style.css" />
  </head>
  <body>
    <main class="container">
      <img src="./images/raka.jpg" alt="Potret Raka Pratama tersenyum" class="avatar" />
      <h1>Halo, Saya Raka Pratama</h1>
      <p class="lead">
        Saya merancang antarmuka web yang bersih, kontras, dan mudah diakses oleh semua pengguna.
      </p>

      <h2>Fokus Belajar Saat Ini</h2>
      <ul class="skill-list">
        <li>Struktur Dokumen HTML5 Valid</li>
        <li>Styling Konsisten dengan External CSS</li>
        <li>Inspeksi Layout Menggunakan Chrome DevTools</li>
      </ul>

      <a href="https://github.com/" target="_blank" rel="noopener noreferrer" class="btn">
        Lihat Karya di GitHub
      </a>
    </main>
  </body>
</html>
```

```css
/* style.css */
body {
  margin: 0;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
  background-color: #f8fafc;
  color: #0f172a;
  line-height: 1.6;
}

.container {
  max-width: 600px;
  margin: 48px auto;
  padding: 32px;
  background-color: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
}

.avatar {
  width: 96px;
  height: 96px;
  border-radius: 50%;
  object-fit: cover;
}

.lead {
  color: #475569;
  font-size: 1.05rem;
}

.skill-list {
  padding-left: 20px;
  margin-bottom: 24px;
}

.btn {
  display: inline-block;
  background-color: #1d4ed8;
  color: #ffffff;
  padding: 10px 18px;
  border-radius: 8px;
  text-decoration: none;
  font-weight: 600;
}

.btn:hover {
  background-color: #1e40af;
}
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

| Kesalahan Umum | Dampak yang Terjadi | Solusi yang Benar |
| --- | --- | --- |
| Memakai path lokal absolut seperti `C:\Users\Asus\Desktop\foto.jpg` | Gambar rusak total saat proyek dibuka di komputer lain atau diunggah ke server | Simpan gambar di folder proyek dan gunakan **path relatif** `./images/foto.jpg` |
| Menulis banyak *inline style* (`style="..."`) di setiap tag | Kode HTML berantakan dan perubahan warna harus diedit satu per satu | Pindahkan semua aturan gaya ke class di file `style.css` eksternal |
| Lupa menyertakan `<meta name="viewport" ...>` di `<head>` | Tampilan halaman mengecil drastis dan sulit dibaca saat dibuka di layar HP | Selalu pasang tag meta viewport standar pada boilerplate HTML5 |
| Mengosongkan atau melupakan atribut `alt` pada `<img>` | Pengguna *screen reader* tidak tahu isi gambar dan menurunkan skor aksesibilitas | Tulis deskripsi singkat dan jelas pada `alt="..."` untuk setiap gambar konten |
| Salah menulis `href` pada `<link>` (mis. `styles.css` padahal nama file `style.css`) | Halaman tampil polos tanpa CSS sama sekali | Cek tab **Network** di Chrome DevTools untuk mendeteksi file `404 Not Found` |

## Checklist Pemahaman

- [ ] Saya dapat menjelaskan perbedaan fungsi HTML dan CSS dengan bahasa sendiri
- [ ] Dokumen HTML5 saya selalu memiliki `<!DOCTYPE html>`, `lang`, `charset`, `viewport`, dan `<title>`
- [ ] Saya mampu menghubungkan `style.css` eksternal dan memverifikasinya di Chrome DevTools
- [ ] Semua gambar menggunakan path relatif dan memiliki atribut `alt` yang deskriptif
- [ ] Hierarki heading (`<h1>`, `<h2>`, `<h3>`) tersusun rapi tanpa menggunakan heading hanya demi memperbesar huruf

---

[← Kembali ke Daftar Lessons](../README.md)
