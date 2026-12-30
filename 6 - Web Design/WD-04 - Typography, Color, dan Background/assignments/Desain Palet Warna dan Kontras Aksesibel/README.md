# Assignment 2 - Desain Palet Warna dan Kontras Aksesibel

## Gambaran Tugas

Warna yang indah secara estetika belum tentu berfungsi baik di antarmuka web apabila pengguna kesulitan membaca teks di atasnya. Pada tugas ini kamu akan merancang halaman mini **Brand Color & Accessibility Style Guide** untuk sebuah produk digital fiktif yang menerapkan distribusi warna **60-30-10** sekaligus memenuhi standar kontras **WCAG 2.1 Level AA** (`>= 4.5:1` untuk teks normal).

Selain menampilkan deretan kartu *color swatch* lengkap dengan kode HEX/HSL-nya, kamu juga akan mendemonstrasikan bagaimana token warna tersebut diterapkan secara nyata pada komponen tombol, kartu konten, serta kotak status semantik (*Success, Warning, Danger*).

## Prasyarat & Struktur Folder

Siapkan struktur folder kerja seperti berikut:

```txt
assignment-2-palet-warna-aksesibel/
├── index.html
├── css/
│   └── styles.css
└── images/
```

## Langkah Pengerjaan

1. **Langkah 1 — Definisikan Token Palet Warna di `:root`**: Buka `css/styles.css` dan susun minimal **8 token warna** di `:root`: Surface/Background Dominan (60%), Brand Secondary / Ink (30%), Brand Primary Accent (10%), Text Primary, Text Muted, serta pasangan warna latar lembut + teks pekat untuk status **Success**, **Warning**, dan **Danger**.
2. **Langkah 2 — Bangun Grid Color Swatches**: Di `index.html`, buat section pertama **Palet Warna Brand** yang menampilkan kartu kotak warna (*color swatches*). Setiap kartu memperlihatkan blok warna, nama token (`--color-primary`), kode HEX, peran proporsinya (60%, 30%, atau 10%), serta catatan rasio kontrasnya.
3. **Langkah 3 — Bangun Pratinjau Komponen Nyata (60-30-10)**: Buat section kedua berisi contoh kartu produk/layanan yang membuktikan proporsi 60% warna permukaan netral, 30% warna struktur/tipografi, dan 10% warna aksen hanya pada tombol CTA utama serta badge penting.
4. **Langkah 4 — Bangun 3 Status Alert Aksesibel**: Buat section ketiga berisi kotak status **Success** (hijau), **Warning** (kuning/amber), dan **Danger** (merah). Hindari menaruh teks putih di atas warna kuning terang; gunakan kombinasi latar pastel terang dengan teks gelap sewarna (mis. latar `#fef3c7` dengan teks `#92400e`) agar lolos kontras AA dengan mudah.
5. **Langkah 5 — Audit Semua Pasangan Warna dengan DevTools Color Picker**: Periksa setiap teks di halaman menggunakan Color Picker Chrome DevTools dan perbaiki warna apa pun yang masih di bawah `4.5:1`.

## Spesifikasi Elemen & Panduan Kode

| Kategori Token | Contoh Warna Latar | Contoh Warna Teks | Target Rasio Kontras WCAG |
| --- | --- | --- | --- |
| Surface Utama (60%) | `#f8fafc` / `#ffffff` | Text Primary `#0f172a` | `> 15:1` (AAA) |
| Teks Sekunder / Muted | `#ffffff` | Text Muted `#475569` | `>= 7:1` (Lolos AA & AAA) |
| Tombol CTA Aksen (10%) | Primary `#1d4ed8` | Putih `#ffffff` | `>= 4.5:1` (Lolos AA) |
| Status Success | `#dcfce7` | `#166534` | `>= 4.5:1` (Lolos AA) |
| Status Warning | `#fef3c7` | `#92400e` | `>= 4.5:1` (Lolos AA) |
| Status Danger | `#fee2e2` | `#991b1b` | `>= 4.5:1` (Lolos AA) |

**Contoh Kerangka Awal Swatch & Status Alert:**

```html
<section class="section">
  <h2>Palet Warna Inti (60-30-10)</h2>
  <div class="swatch-list">
    <article class="swatch-card">
      <div class="swatch-preview swatch-primary"></div>
      <div class="swatch-meta">
        <h3>Primary Accent (10%)</h3>
        <code>--color-primary: #1D4ED8</code>
        <p>Kontras teks putih: 6.70:1 (WCAG AA Lolos)</p>
      </div>
    </article>
  </div>
</section>

<section class="section">
  <h2>Status Semantik Aksesibel</h2>
  <div class="alert alert-warning">
    <strong>Perhatian:</strong> Langganan domain kamu akan berakhir dalam 7 hari.
  </div>
</section>
```

```css
:root {
  --bg-page: #f8fafc;
  --surface: #ffffff;
  --text-primary: #0f172a;
  --text-muted: #475569;
  --color-primary: #1d4ed8;
  --warn-bg: #fef3c7;
  --warn-text: #92400e;
  --warn-border: #f59e0b;
}

.alert-warning {
  background-color: var(--warn-bg);
  color: var(--warn-text);
  border-left: 4px solid var(--warn-border);
  padding: 14px 18px;
  border-radius: 10px;
}
```

## Panduan Pengujian Mandiri

1. **Cek Rasio Kontras di Chrome DevTools Color Picker**: Inspect elemen teks (terutama `.text-muted`, tombol CTA, dan teks di dalam kotak Warning). Di panel **Styles**, klik kotak kecil warna di samping properti `color:`. Bentangkan baris **Contrast ratio** di dalam popup Color Picker dan pastikan muncul tanda centang hijau (**AA** `>= 4.5`).
2. **Audit Otomatis Lighthouse**: Buka tab **Lighthouse**, jalankan audit kategori **Accessibility**, dan pastikan tidak ada temuan error pada bagian *Background and foreground colors do not have a sufficient contrast ratio*.
3. **Tes Penyempitan Mata (*Squint Test*)**: Mundur sedikit dari layar; pastikan tombol CTA aksen (10%) langsung terlihat paling menonjol dibanding permukaan netral (60%).

## Checklist Pengumpulan

- [ ] Seluruh warna didefinisikan menggunakan CSS Variables di `:root`
- [ ] Halaman menampilkan visual *color swatches* lengkap dengan kode HEX dan peran 60-30-10
- [ ] Tersedia contoh pemakaian nyata pada kartu, tombol CTA, serta 3 varian status (*Success, Warning, Danger*)
- [ ] Setiap kombinasi teks normal dan latar belakang lolos rasio kontras WCAG AA (`>= 4.5:1`)
- [ ] Audit Lighthouse Accessibility tidak melaporkan pelanggaran kontras warna

---

[← Kembali ke Daftar Assignment](../README.md)
