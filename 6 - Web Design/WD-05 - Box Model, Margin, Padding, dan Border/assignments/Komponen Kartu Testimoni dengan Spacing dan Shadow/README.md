# Assignment 2 - Komponen Kartu Testimoni dengan Spacing dan Shadow

## Gambaran Tugas

Kartu testimoni (*testimonial card*) adalah komponen pembangun kepercayaan yang hampir selalu muncul di halaman produk maupun portofolio. Kualitas kartu testimoni sangat bergantung pada **proporsi ruang dalam (`padding`)**, **ritme jarak antar elemen**, **pembulatan foto avatar**, serta **kehalusan bayangan (`box-shadow`)**.

Pada tugas ini kamu akan merancang satu section ulasan pelanggan yang memuat minimal **3 kartu testimoni** menggunakan sistem skala jarak kelipatan `8px` (`8px`, `16px`, `24px`, `32px`) dan efek elevasi lembut saat kartu disorot kursor.

## Prasyarat & Struktur Folder

Siapkan 3 foto avatar persegi/potret ringan di dalam folder `images/` dengan struktur berikut:

```txt
assignment-2-kartu-testimoni/
├── index.html
├── css/
│   └── styles.css
└── images/
    ├── avatar-1.jpg
    ├── avatar-2.jpg
    └── avatar-3.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Pasang Reset `border-box` & Variabel Skala Spacing**: Buka `css/styles.css`, tulis reset universal `box-sizing: border-box`, lalu definisikan token spacing kelipatan `8px` di `:root` (`--space-1: 8px`, `--space-2: 16px`, `--space-3: 24px`, `--space-4: 32px`).
2. **Langkah 2 — Buat Header Section & Wadah 3 Kartu Testimoni**: Di `index.html`, buat `<section class="testimonials">` berisi judul section, subjudul singkat, dan 3 elemen `<article class="testimonial-card">`.
3. **Langkah 3 — Lengkapi Struktur Isi Setiap Kartu**: Di dalam setiap kartu, susun: baris rating bintang / label topik, teks kutipan ulasan `<blockquote>`, garis pemisah tipis opsional atau jarak bersih, serta blok profil pengulas (`<footer class="author">`) yang memuat foto avatar `<img>`, nama lengkap, dan jabatan/perusahaan.
4. **Langkah 4 — Bentuk Avatar Lingkaran Sempurna**: Berikan `width: 48px; height: 48px; border-radius: 9999px; object-fit: cover;` beserta border halus `2px solid #e2e8f0` pada foto avatar agar proporsinya tetap bulat dan tidak gepeng.
5. **Langkah 5 — Terapkan Padding, Border, & Hover Elevation**: Berikan kartu `padding: 24px` (atau `32px`), `border: 1px solid #e2e8f0`, `border-radius: 16px`, dan *soft shadow* berlapis. Tambahkan efek `:hover` berupa `transform: translateY(-4px)` dan peningkatan lembut pada `box-shadow` dengan `transition: transform 0.2s ease, box-shadow 0.2s ease`.

## Spesifikasi Elemen & Panduan Kode

| Bagian Kartu | Aturan Box Model & Visual | Nilai Acuan |
| --- | --- | --- |
| Reset Global | `*, *::before, *::after` | `box-sizing: border-box` |
| `.testimonial-card` | Padding, Border, Radius | `padding: 24px`, `border: 1px solid #e2e8f0`, `border-radius: 16px` |
| `.testimonial-card` | Elevasi Dasar (`box-shadow`) | `0 2px 4px rgb(15 23 42 / 0.04), 0 8px 20px rgb(15 23 42 / 0.06)` |
| `.testimonial-card:hover` | Interaksi Elevasi | `transform: translateY(-4px)` + shadow sedikit lebih dalam |
| `.avatar` | Dimensi & Radius | `48px × 48px`, `border-radius: 9999px`, `object-fit: cover` |
| Jarak Internal | Skala Spacing 8px | Jarak antar elemen memakai `8px`, `16px`, atau `24px` secara konsisten |

**Contoh Kerangka Awal HTML & CSS:**

```html
<article class="testimonial-card">
  <div class="rating" aria-label="Rating 5 dari 5 bintang">★★★★★</div>
  <blockquote class="quote">
    "Sistem desain baru membuat kecepatan tim kami merilis halaman kampanye meningkat dua kali lipat dengan tampilan jauh lebih rapi."
  </blockquote>
  <footer class="author">
    <img src="./images/avatar-1.jpg" alt="Foto Nadya Kusuma" class="avatar" />
    <div class="author-meta">
      <strong class="author-name">Nadya Kusuma</strong>
      <span class="author-role">Product Lead di SinarTech</span>
    </div>
  </footer>
</article>
```

```css
.testimonial-card {
  background-color: #ffffff;
  padding: 24px;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
  box-shadow:
    0 2px 4px rgb(15 23 42 / 0.04),
    0 8px 20px rgb(15 23 42 / 0.06);
  transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
}

.testimonial-card:hover {
  transform: translateY(-4px);
  border-color: #cbd5e1;
  box-shadow:
    0 8px 16px rgb(15 23 42 / 0.06),
    0 16px 32px rgb(15 23 42 / 0.1);
}

.quote {
  margin: 16px 0 24px;
  color: #334155;
}

.avatar {
  width: 48px;
  height: 48px;
  border-radius: 9999px;
  object-fit: cover;
}
```

## Panduan Pengujian Mandiri

1. **Periksa Reset Margin Default `<blockquote>`**: Secara default browser memberi `margin-left: 40px` dan `margin-right: 40px` pada tag `<blockquote>`. Pastikan melalui DevTools kamu sudah me-reset margin horizontal tersebut menjadi `0` agar kutipan rata kiri lurus dengan rating dan foto avatar!
2. **Audit Skala Spacing di DevTools**: Sorot masing-masing elemen di dalam kartu menggunakan alat Inspect (`Ctrl + Shift + C`); pastikan seluruh nilai padding dan margin merupakan kelipatan `4px` atau `8px` (tidak ada nilai ganjil acak).
3. **Cek Proporsi Foto Avatar**: Uji dengan mengganti salah satu foto memakai gambar persegi panjang lanskap; pastikan berkat `object-fit: cover`, wajah tidak tertarik gepeng.

## Checklist Pengumpulan

- [ ] Memasang reset `box-sizing: border-box` di bagian paling atas `css/styles.css`
- [ ] Menampilkan minimal 3 kartu testimoni lengkap dengan rating, kutipan `<blockquote>`, avatar bulat, nama, dan jabatan
- [ ] Margin horizontal bawaan `<blockquote>` sudah di-reset sehingga perataan kiri elemen di dalam kartu lurus sempurna
- [ ] Padding kartu dan jarak antar elemen mengikuti skala kelipatan 4px/8px secara disiplin
- [ ] Efek `box-shadow` tampak halus dan memiliki animasi elevasi mulus saat `:hover`

---

[← Kembali ke Daftar Assignment](../README.md)
