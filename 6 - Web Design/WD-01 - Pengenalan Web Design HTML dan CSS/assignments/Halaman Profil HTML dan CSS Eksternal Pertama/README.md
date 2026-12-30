# Assignment 1 - Halaman Profil HTML dan CSS Eksternal Pertama

## Gambaran Tugas

Pada tugas pertama ini, kamu akan membangun halaman perkenalan diri (*personal profile card*) pertamamu dari nol menggunakan dokumen HTML5 yang valid dan satu file CSS eksternal. Tugas ini melatih kebiasaan paling mendasar seorang web designer: memisahkan struktur konten (`.html`) dari aturan tampilan visual (`.css`) tanpa mencampur *inline style* di dalam tag HTML.

Halaman yang kamu rancang akan menampilkan foto profil, nama lengkap, deskripsi bio singkat, daftar keahlian yang sedang dipelajari, serta tautan menuju profil media sosial atau repositori kode milikmu.

## Prasyarat & Struktur Folder

Pastikan kamu sudah memasang VS Code (disarankan dengan ekstensi **Live Server**) dan menyiapkan minimal 1 foto profil berformat `.jpg`, `.png`, atau `.webp`. Susun folder proyekmu persis seperti berikut:

```txt
profil-web/
├── index.html
├── style.css
└── images/
    └── foto-profil.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Kerangka Dasar HTML5**: Buka `index.html`, tulis deklarasi `<!DOCTYPE html>`, atur atribut bahasa `<html lang="id">`, lalu lengkapi bagian `<head>` dengan `<meta charset="UTF-8">`, `<meta name="viewport" content="width=device-width, initial-scale=1.0">`, serta `<title>` berisi namamu.
2. **Langkah 2 — Hubungkan File CSS Eksternal**: Di dalam `<head>`, tambahkan elemen `<link rel="stylesheet" href="./style.css">` agar seluruh aturan gaya dimuat dari file terpisah.
3. **Langkah 3 — Susun Konten Profil di `<body>`**: Buat wadah utama `<main class="profile-card">`. Di dalamnya, tambahkan foto profil (`<img>`) menggunakan path relatif `./images/foto-profil.jpg` beserta atribut `alt` yang mendeskripsikan fotomu dengan jelas.
4. **Langkah 4 — Tambahkan Identitas & Bio**: Di bawah foto, tambahkan satu judul utama `<h1>` untuk nama lengkapmu, subjudul singkat atau peran (`<p class="role">`), serta satu paragraf `<p>` berisi perkenalan singkat 2–3 kalimat.
5. **Langkah 5 — Buat Daftar Keahlian & Tautan Sosial**: Buat sub-judul `<h2>Keahlian</h2>` diikuti daftar tidak berurut (`<ul>`) berisi minimal **5 keahlian** (`<li>`). Setelah itu, tambahkan minimal **2 tautan media sosial** (`<a>`) yang membuka tab baru secara aman menggunakan atribut `target="_blank" rel="noopener noreferrer"`.
6. **Langkah 6 — Tata Visual Dasar di `style.css`**: Atur warna latar halaman (`background-color`), font utama (`font-family`), warna teks yang kontras, lebar maksimum wadah kartu (`max-width: 560px`), jarak ruang dalam (`padding`), serta gaya tombol/link sosial agar rapi dan mudah diklik.

## Spesifikasi Elemen & Panduan Visual

| Bagian Halaman | Elemen HTML Wajib | Panduan Styling CSS (`style.css`) |
| --- | --- | --- |
| Halaman (`body`) | `<body>` | Background lembut `#f8fafc`, warna teks `#0f172a`, font `system-ui, sans-serif` |
| Wadah Profil | `<main class="profile-card">` | Background `#ffffff`, `max-width: 560px`, `margin: 48px auto`, `padding: 32px`, `border-radius: 16px` |
| Foto Profil | `<img src="./images/..." alt="...">` | Lebar `120px`, tinggi `120px`, `border-radius: 50%`, `object-fit: cover` |
| Nama & Bio | `<h1>`, `<p>` | `<h1>` ukuran `1.75rem`, paragraf dengan `line-height: 1.6` dan warna `#334155` |
| Daftar Keahlian | `<h2>` + `<ul>` + `<li>` | Minimal 5 item `<li>` dengan jarak antar baris `margin-bottom: 8px` |
| Tautan Sosial | `<a target="_blank" rel="noopener noreferrer">` | Warna aksen `#2563eb`, teks tebal, berubah warna saat kursor diarahkan (`:hover`) |

**Contoh Kerangka Awal (`index.html` & `style.css`):**

```html
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Profil — Nama Kamu</title>
    <link rel="stylesheet" href="./style.css" />
  </head>
  <body>
    <main class="profile-card">
      <img src="./images/foto-profil.jpg" alt="Foto potret Nama Kamu" class="avatar" />
      <h1>Nama Lengkap Kamu</h1>
      <p class="bio">Tulis perkenalan singkat mengenai minatmu di bidang Web Design.</p>
      <h2>Keahlian yang Dipelajari</h2>
      <ul>
        <li>HTML5 Dasar</li>
        <!-- Lengkapi hingga minimal 5 item -->
      </ul>
      <div class="social-links">
        <a href="https://github.com/" target="_blank" rel="noopener noreferrer">GitHub</a>
        <a href="https://linkedin.com/" target="_blank" rel="noopener noreferrer">LinkedIn</a>
      </div>
    </main>
  </body>
</html>
```

```css
body {
  margin: 0;
  font-family: system-ui, -apple-system, sans-serif;
  background-color: #f8fafc;
  color: #0f172a;
  line-height: 1.6;
}

.profile-card {
  max-width: 560px;
  margin: 48px auto;
  padding: 32px;
  background-color: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
}
```

## Panduan Pengujian Mandiri

1. **Cek Koneksi Stylesheet**: Buka `index.html` melalui Live Server di Chrome. Tekan `F12` untuk membuka **Chrome DevTools** → tab **Network**, lalu refresh (`Ctrl + R`). Pastikan `style.css` dan `foto-profil.jpg` berstatus `200` (tidak merah/`404`).
2. **Inspeksi Elemen & Styles**: Klik kanan pada judul `<h1>` → pilih **Inspect**. Di panel **Elements** dan **Styles**, pastikan aturan dari `style.css` muncul dan tidak ada atribut `style="..."` menempel langsung di HTML.
3. **Uji Tautan & Aksesibilitas Gambar**: Klik kedua tautan media sosial untuk memastikan keduanya terbuka di tab baru. Untuk menguji atribut `alt`, ubah sementara nama file gambar di HTML dan pastikan teks alternatifnya terbaca jelas di layar, lalu kembalikan path gambar seperti semula.
4. **Cek Cepat Lighthouse**: Buka tab **Lighthouse** di DevTools, centang kategori **Accessibility** dan **Best Practices**, lalu klik **Analyze page load** untuk memastikan tidak ada peringatan dasar yang terlewat.

## Checklist Pengumpulan

- [ ] Struktur folder memiliki `index.html`, `style.css`, dan folder `images/` berisi foto lokal
- [ ] Dokumen HTML memiliki `<!DOCTYPE html>`, `<html lang="id">`, `charset`, `viewport`, dan `<title>`
- [ ] Seluruh styling ditulis di `style.css` eksternal (nol penggunaan *inline CSS* maupun tag `<style>`)
- [ ] Foto profil menggunakan path relatif (`./images/...`) dan memiliki atribut `alt` yang bermakna
- [ ] Terdapat 1 elemen `<h1>`, minimal 5 item keahlian (`<ul>` + `<li>`), dan minimal 2 link eksternal dengan `rel="noopener noreferrer"`
- [ ] Indentasi HTML dan CSS rapi serta konsisten (2 spasi)

---

[← Kembali ke Daftar Assignment](../README.md)
