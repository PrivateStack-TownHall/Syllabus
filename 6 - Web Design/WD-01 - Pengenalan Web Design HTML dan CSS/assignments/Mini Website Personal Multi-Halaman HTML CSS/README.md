# Assignment 4 - Mini Website Personal Multi-Halaman HTML CSS

## Gambaran Tugas

Website nyata hampir selalu terdiri dari beberapa halaman yang saling terhubung namun tetap terasa sebagai satu kesatuan identitas visual. Pada tugas penutup modul `WD-01` ini, kamu akan membangun **Mini Website Personal Multi-Halaman** yang terdiri dari 3 dokumen HTML terpisah (`index.html`, `about.html`, dan `contact.html`) yang semuanya berbagi **1 file `style.css` yang sama**.

Melalui tugas ini, kamu akan merasakan langsung kekuatan utama *external stylesheet*: cukup mengubah satu baris warna atau jenis huruf di `style.css`, maka ketiga halaman website akan langsung ikut berubah secara serentak dan konsisten.

## Prasyarat & Struktur Folder

Buat struktur folder `website-personal/` dengan penamaan file huruf kecil (*lowercase*) persis seperti di bawah ini:

```txt
website-personal/
├── index.html
├── about.html
├── contact.html
├── style.css
└── images/
    ├── hero-profile.jpg
    └── karya-1.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Rancang `style.css` Bersama**: Buat file `style.css` yang mendefinisikan aturan dasar global: warna latar halaman, warna teks, `font-family`, kelas `.container` (`max-width: 900px; margin: 0 auto; padding: 0 20px;`), gaya `.site-header`, `.nav-link`, `.nav-link.active`, tombol `.btn`, serta `.site-footer`.
2. **Langkah 2 — Buat Navigasi & Footer Seragam**: Rancang komponen header navigasi yang memuat nama/logo di kiri dan 3 menu tautan relatif (`./index.html`, `./about.html`, `./contact.html`). Salin struktur header dan footer ini secara konsisten ke ketiga file HTML.
3. **Langkah 3 — Tandai Halaman Aktif (`.active`)**: Pada `index.html`, tambahkan class `active` pada link Beranda (`<a href="./index.html" class="nav-link active">Beranda</a>`). Pada `about.html`, pindahkan class `active` ke link Tentang Saya, dan pada `contact.html` pindahkan ke link Kontak, sehingga pengunjung selalu tahu sedang berada di halaman mana.
4. **Langkah 4 — Isi Konten Unik di Ketiga Halaman**:
   - **`index.html` (Beranda)**: Seksi sambutan (*hero*) dengan foto, headline utama `<h1>`, deskripsi singkat nilai yang kamu tawarkan, cuplikan 2 karya unggulan, serta tombol CTA menuju `./contact.html`.
   - **`about.html` (Tentang Saya)**: Judul `<h1>Tentang Saya</h1>`, cerita perjalanan belajarmu dalam 2–3 paragraf, daftar keahlian & *tools* (`<ul>`), serta timeline pendidikan (`<ol>`).
   - **`contact.html` (Kontak)**: Judul `<h1>Hubungi Saya</h1>`, daftar kanal komunikasi aktif ( link email `mailto:`, GitHub, LinkedIn), serta struktur form pesan sederhana (`<form>`, `<label>`, `<input>`, `<textarea>`, `<button type="submit">`).
5. **Langkah 5 — Uji Konsistensi Lintas Halaman**: Pastikan `<title>` di tab browser berbeda sesuai halaman (mis. `"Beranda — Nama"`, `"Tentang Saya — Nama"`, `"Kontak — Nama"`), sementara tampilan header, container, warna, dan footer tetap 100% identik posisinya saat berpindah halaman.

## Spesifikasi Elemen & Panduan Visual

| Halaman / Komponen | File Target | Elemen & Ketentuan Wajib |
| --- | --- | --- |
| Stylesheet Tunggal | `style.css` | Dipanggil oleh ketiga file HTML lewat `<link rel="stylesheet" href="./style.css">` |
| Header Navigasi | Ketiga file `.html` | Tautan relatif `./index.html`, `./about.html`, `./contact.html` + penanda `.active` |
| Halaman Beranda | `index.html` | Hero perkenalan (`<h1>`, `<img>`), ringkasan karya, dan tombol CTA ke `./contact.html` |
| Halaman Tentang | `about.html` | `<h1>`, narasi profil, daftar tools (`<ul>`), dan riwayat belajar (`<ol>`) |
| Halaman Kontak | `contact.html` | `<h1>`, link `mailto:` & sosial media, serta form kontak lengkap dengan `<label for="...">` |
| Footer Bersama | Ketiga file `.html` | Informasi hak cipta dan navigasi singkat di bagian paling bawah |

**Contoh Kerangka Navigasi Konsisten & CSS Aktif:**

```html
<!-- Contoh di about.html (perhatikan posisi class "active") -->
<header class="site-header">
  <div class="container header-inner">
    <a href="./index.html" class="brand">NamaKamu.dev</a>
    <nav>
      <a href="./index.html" class="nav-link">Beranda</a>
      <a href="./about.html" class="nav-link active">Tentang Saya</a>
      <a href="./contact.html" class="nav-link">Kontak</a>
    </nav>
  </div>
</header>
```

```css
.site-header {
  background-color: #ffffff;
  border-bottom: 1px solid #e2e8f0;
  padding: 16px 0;
}

.nav-link {
  color: #475569;
  text-decoration: none;
  margin-left: 16px;
  padding: 6px 12px;
  border-radius: 8px;
}

.nav-link:hover {
  color: #0f172a;
  background-color: #f1f5f9;
}

.nav-link.active {
  color: #1d4ed8;
  background-color: #dbeafe;
  font-weight: 600;
}
```

## Panduan Pengujian Mandiri

1. **Uji Klik Segitiga Navigasi**: Mulai dari `index.html`, klik ke **Tentang Saya**, lanjut ke **Kontak**, kembali ke **Beranda** lewat logo maupun menu, lalu coba juga tombol CTA di Beranda. Pastikan **tidak ada satu pun broken link (`Cannot GET /...` atau `ERR_FILE_NOT_FOUND`)**.
2. **Cek Lompatan Layout (*Layout Shift*)**: Saat berpindah dari `index.html` → `about.html` → `contact.html`, amati posisi header dan lebar container. Jika ketiganya memakai kelas `.site-header` dan `.container` dari satu `style.css`, posisi menu tidak akan bergeser-geser.
3. **Tes Perubahan Satu Sumber**: Buka DevTools atau edit warna aksen di `style.css`, simpan, lalu buka ketiga halaman. Pastikan perubahan warna tersebut otomatis berlaku di ketiga halaman sekaligus.
4. **Cek Pasangan Label Form di `contact.html`**: Klik teks `<label>` di halaman Kontak (misalnya teks *"Nama Lengkap"*). Jika atribut `for` pada `<label>` sudah cocok dengan `id` pada `<input>`, kursor ketik akan otomatis masuk ke kolom input tersebut.

## Checklist Pengumpulan

- [ ] Proyek memiliki `index.html`, `about.html`, `contact.html`, 1 file `style.css`, dan folder `images/`
- [ ] Ketiga file HTML menautkan file `./style.css` yang sama tanpa CSS duplikat atau *inline style*
- [ ] Navigasi antar halaman menggunakan path relatif yang valid dan tidak ada satu pun *broken link*
- [ ] Indikator halaman aktif (`.active`) berpindah dengan tepat sesuai halaman yang sedang dibuka
- [ ] Setiap halaman memiliki `<title>` dan satu `<h1>` yang unik sesuai topik halamannya
- [ ] Input pada halaman `contact.html` sudah dipasangkan dengan elemen `<label for="...">` yang sesuai

---

[← Kembali ke Daftar Assignment](../README.md)
