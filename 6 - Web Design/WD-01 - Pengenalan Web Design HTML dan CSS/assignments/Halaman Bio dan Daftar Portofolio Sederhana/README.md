# Assignment 2 - Halaman Bio dan Daftar Portofolio Sederhana

## Gambaran Tugas

Setelah berhasil membuat kartu profil dasar, saatnya mengembangkan halaman tersebut menjadi halaman **Bio & Mini Portofolio** yang lebih kaya informasi. Di dunia kerja, halaman semacam ini berfungsi sebagai CV digital ringkas yang memperkenalkan latar belakang pendidikan serta daftar karya terbaikmu kepada calon klien atau perekrut.

Fokus utama tugas ini adalah melatih **hierarki heading yang berurutan** (`<h1>` → `<h2>` → `<h3>`), memilih jenis daftar HTML yang tepat antara daftar berurut (`<ol>`) dan tidak berurut (`<ul>`), serta menjaga ruang kosong (*whitespace*) antar bagian halaman agar nyaman dipindai mata.

## Prasyarat & Struktur Folder

Siapkan folder proyek baru (atau salin dari struktur dasar sebelumnya) dengan susunan file berikut:

```txt
bio-portofolio/
├── index.html
├── style.css
└── images/
    └── avatar.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan Dokumen & Header Profil**: Buat `index.html` yang terhubung ke `./style.css`. Susun bagian perkenalan di atas halaman berisi foto avatar (`<img>`), nama lengkap sebagai satu-satunya `<h1>` di halaman, dan ringkasan bio dalam `<p>`.
2. **Langkah 2 — Buat Section Pendidikan / Pengalaman**: Tambahkan bagian baru dengan judul `<h2>Riwayat Pendidikan & Pengalaman</h2>`. Gunakan daftar berurut (`<ol>`) berisi minimal **3 tahapan kronologis** (misalnya SMA/SMK, Kuliah/Bootcamp, Organisasi/Magang) lengkap dengan tahun dan keterangan singkat.
3. **Langkah 3 — Buat Section Proyek Pilihan**: Tambahkan bagian kedua dengan judul `<h2>Proyek Pilihan</h2>`. Di dalamnya, buat minimal **3 blok proyek** (`.project-item`). Setiap proyek wajib memiliki judul level ketiga (`<h3>`), paragraf deskripsi singkat (`<p>`), daftar teknologi yang dipakai (`<ul>`), serta tautan (`<a>`) menuju Demo atau GitHub.
4. **Langkah 4 — Atur Hierarki Visual & Kontras di `style.css`**: Bedakan ukuran huruf `<h1>`, `<h2>`, dan `<h3>` secara jelas. Pastikan warna teks utama gelap di atas latar terang agar memiliki kontras baca yang tinggi.
5. **Langkah 5 — Beri Jarak Antar Section yang Konsisten**: Berikan `margin-bottom` atau `padding` yang seragam antar section (misalnya `32px` atau `40px`) serta garis pembatas halus (`border-bottom` atau kartu `.project-item` berbingkai tipis) agar setiap karya tampak terpisah rapi.

## Spesifikasi Elemen & Panduan Visual

| Komponen | Elemen HTML | Aturan Visual & Struktur |
| --- | --- | --- |
| Header Bio | `<header>`, `<img>`, `<h1>`, `<p>` | Hanya boleh ada **1 `<h1>`** di seluruh halaman (`font-size: 2rem`) |
| Section Pendidikan | `<section>`, `<h2>`, `<ol>`, `<li>` | Judul bagian memakai `<h2>` (`1.4rem`); minimal 3 riwayat dalam `<ol>` |
| Daftar Proyek | `<section>`, `<h2>`, `.project-item` | Minimal 3 proyek; masing-masing dipisahkan `margin-bottom: 20px` |
| Item Proyek | `<h3>`, `<p>`, `<ul>`, `<a href="...">` | Judul proyek wajib `<h3>` (`1.15rem`), tidak boleh melompat ke `<h4>` atau kembali ke `<h1>` |
| Kontras & Container | `.container` | `max-width: 720px`, `margin: 40px auto`, teks `#1e293b` di atas `#ffffff` |

**Contoh Kerangka Section Proyek (`index.html` & `style.css`):**

```html
<section class="section-block">
  <h2>Riwayat Pendidikan & Pengalaman</h2>
  <ol class="timeline-list">
    <li>
      <strong>2025 – Sekarang:</strong> Peserta Web Design & Frontend Development
    </li>
    <li>
      <strong>2022 – 2025:</strong> Jurusan Rekayasa Perangkat Lunak / Desain Komunikasi Visual
    </li>
  </ol>
</section>

<section class="section-block">
  <h2>Proyek Pilihan</h2>
  <div class="project-item">
    <h3>1. Landing Page Kedai Kopi Nusantara</h3>
    <p>Halaman katalog menu kopi lokal dengan informasi harga dan jam operasional.</p>
    <a href="https://github.com/" target="_blank" rel="noopener noreferrer">Lihat Repository</a>
  </div>
</section>
```

```css
.container {
  max-width: 720px;
  margin: 40px auto;
  padding: 0 20px;
}

.section-block {
  margin-top: 40px;
}

.project-item {
  padding: 20px;
  margin-bottom: 16px;
  background-color: #ffffff;
  border: 1px solid #cbd5e1;
  border-radius: 12px;
}
```

## Panduan Pengujian Mandiri

1. **Audit Urutan Heading**: Buka halaman di Chrome, tekan `F12` → tab **Elements**. Periksa dari atas ke bawah: pastikan urutan heading dimulai dari `<h1>` (Nama), diikuti `<h2>` (Judul Section), lalu `<h3>` (Judul tiap Proyek) tanpa ada level yang terlewat (seperti `<h1>` langsung ke `<h3>`).
2. **Periksa Kontras Warna di DevTools**: Inspeksi elemen `<p>` deskripsi proyek, klik kotak sampel warna (`color`) di tab **Styles** Chrome DevTools, lalu perluas baris **Contrast ratio**. Pastikan muncul tanda centang hijau minimal **AA** (`4.5` ke atas).
3. **Cek Kerapian Whitespace**: Kecilkan lebar jendela browser hingga sekitar `400px` untuk memastikan teks tidak menempel langsung ke tepi kiri/kanan layar berkat adanya `padding` pada `.container`.
4. **Uji Lighthouse Accessibility**: Jalankan **Lighthouse** kategori **Accessibility** di DevTools dan pastikan tidak ada error *"Heading elements are not in a sequentially-descending order"*.

## Checklist Pengumpulan

- [ ] Hanya terdapat tepat satu `<h1>` di halaman, dan urutan `<h1>` → `<h2>` → `<h3>` berurutan tanpa lompatan
- [ ] Bagian Pendidikan/Pengalaman menggunakan `<ol>` berisi minimal 3 item terurut
- [ ] Bagian Proyek Pilihan menampilkan minimal 3 proyek lengkap dengan judul `<h3>`, deskripsi `<p>`, dan tautan `<a>`
- [ ] Kontras warna teks dan latar belakang nyaman dibaca dan lolos cek kontras di DevTools
- [ ] Jarak antar section dan padding kartu proyek terlihat konsisten menggunakan `style.css` eksternal

---

[← Kembali ke Daftar Assignment](../README.md)
