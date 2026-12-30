# CSS Box Model, Sizing, dan Spacing System

## Tujuan Pembelajaran

- Memahami keempat lapisan **CSS Box Model** (*Content, Padding, Border, Margin*) serta cara memeriksanya secara presisi di Chrome DevTools.
- Memahami perbedaan mendasar antara `box-sizing: content-box` dan `box-sizing: border-box`, serta fenomena **Margin Collapse** vertikal.
- Mampu menerapkan sistem skala jarak (*8px spacing scale*), `border-radius`, dan berlapis `box-shadow` halus untuk membangun hierarki serta kedalaman visual komponen.

## Gambaran & Alur Konsep

Di mata browser, **setiap elemen HTML adalah sebuah kotak persegi panjang**—meskipun secara visual tampak bulat karena `border-radius`. Setiap kotak disusun dari empat lapisan konsentris dari dalam ke luar:

```mermaid
flowchart TD
    MAR["4. Margin — Jarak LUAR transparan antar elemen tetangga"] --> BRD["3. Border — Garis tepi pembatas kotak"]
    BRD --> PAD["2. Padding — Ruang napas DALAM antara isi & garis tepi (ikut warna background)"]
    PAD --> CNT["1. Content — Area teks, gambar, atau komponen anak"]
```

Kunci kerapian tata letak komponen terletak pada disiplin memilih lapisan yang tepat: gunakan **`padding`** untuk memberi ruang napas di dalam kartu atau tombol agar teks tidak menempel ke garis tepi, dan gunakan **`margin`** (atau `gap` pada layout modern) untuk mendorong jarak keluar terhadap elemen lain di sekitarnya.

## Pembahasan Materi Inti

### 1. `content-box` vs `border-box` (Reset Wajib CSS Modern)

Secara bawaan (*default* standar CSS lama), browser menggunakan `box-sizing: content-box`. Artinya, saat kamu menulis `width: 300px; padding: 24px; border: 2px solid;`, lebar total kotak di layar membengkak menjadi `300 + 24 + 24 + 2 + 2 = 352px`! Hal ini sering merusak perhitungan kolom dan memicu elemen meluber keluar container.

Dengan mengubahnya menjadi **`box-sizing: border-box`**, nilai `width: 300px` sudah **mencakup** `padding` dan `border` di dalamnya, sehingga ukuran luar kotak tetap terkunci tepat `300px`:

```css
/* Reset standar yang selalu dipasang di baris paling atas setiap file CSS */
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

### 2. Shorthand Spacing, Pemusatan Horizontal & Margin Collapse

Properti `margin` dan `padding` menerima 1 hingga 4 nilai sekaligus (searah jarum jam: *Atas → Kanan → Bawah → Kiri*), atau menggunakan *logical properties* modern seperti `padding-inline` (kiri-kanan) dan `padding-block` (atas-bawah):

| Tujuan | Penulisan CSS | Penjelasan |
| --- | --- | --- |
| Padding seragam kartu | `padding: 24px;` | Keempat sisi bernilai `24px` |
| Padding tombol proporsional | `padding: 12px 24px;` | Atas-bawah `12px`, kiri-kanan `24px` |
| Memusatkan blok horizontal | `max-width: 720px; margin: 0 auto;` | Sisa ruang kiri & kanan dibagi rata otomatis |

Waspadai aturan **Vertical Margin Collapse**: ketika dua elemen blok bertumpuk vertikal—misalnya elemen atas memiliki `margin-bottom: 32px` dan elemen tepat di bawahnya memiliki `margin-top: 20px`—jarak di antara keduanya **bukan `52px`**, melainkan melebur menjadi nilai terbesar yaitu **`32px`**. Untuk menghindari kebingungan, biasakan memakai arah margin satu sisi secara konsisten (misalnya hanya mengatur `margin-bottom` pada elemen alur dokumen).

### 3. Skala Spacing 4px/8px, `border-radius`, dan Elevasi `box-shadow`

Antarmuka profesional tampak harmonis karena tidak memakai angka acak seperti `13px`, `19px`, atau `27px`. Gunakan **skala kelipatan 4px/8px** (`4px`, `8px`, `12px`, `16px`, `24px`, `32px`, `48px`, `64px`).

Untuk membangun kedalaman (*elevation*):
- **Konsistensi Sudut**: apabila kartu luar memakai `border-radius: 16px` dan `padding: 8px`, elemen di dalamnya idealnya memakai radius lebih kecil (`8px–10px`) agar lengkungannya sejajar secara optik. Untuk bentuk kapsul penuh (*pill badge*), gunakan `border-radius: 9999px`.
- **Soft Multi-Layer Shadow**: hindari bayangan hitam pekat `0 0 15px black`. Gunakan rona gelap kebiruan dengan opasitas sangat rendah (`4%–10%`) dan blur lebar:

```css
.card-elevated {
  border: 1px solid #e2e8f0;
  border-radius: 16px;
  box-shadow:
    0 1px 3px rgb(15 23 42 / 0.04),
    0 10px 24px -4px rgb(15 23 42 / 0.08);
}
```

## Contoh Implementasi Lengkap

Berikut contoh komponen kartu paket berlangganan yang menonjolkan hierarki visual murni melalui kombinasi `border-box`, skala spacing 8px, pill badge, border aksen, dan elevasi `box-shadow`:

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Paket Studio — Box Model & Elevation</title>
    <link rel="stylesheet" href="./style.css" />
  </head>
  <body>
    <main class="container">
      <article class="plan-card plan-featured">
        <span class="pill-badge">Paling Direkomendasikan</span>
        <h2>Paket Pro Designer</h2>
        <p class="plan-desc">Akses penuh pustaka komponen, design tokens, dan review portofolio.</p>
        <p class="plan-price">Rp149.000 <span>/ bulan</span></p>
        <ul class="plan-features">
          <li>50+ Template UI Siap Pakai</li>
          <li>Sistem Spacing & Token Terstandar</li>
          <li>Sesi Feedback Mingguan</li>
        </ul>
        <a href="#pilih-pro" class="btn-cta">Pilih Paket Pro</a>
      </article>
    </main>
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

body {
  margin: 0;
  font-family: system-ui, -apple-system, sans-serif;
  background-color: #f8fafc;
  color: #0f172a;
  line-height: 1.6;
}

.container {
  max-width: 420px;
  margin: 56px auto;
  padding: 0 16px;
}

.plan-card {
  background-color: #ffffff;
  padding: 32px;
  border: 2px solid #2563eb;
  border-radius: 20px;
  box-shadow:
    0 4px 6px -1px rgb(15 23 42 / 0.05),
    0 16px 32px -6px rgb(37 99 235 / 0.16);
}

.pill-badge {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 9999px;
  background-color: #dbeafe;
  color: #1d4ed8;
  font-size: 0.75rem;
  font-weight: 700;
  margin-bottom: 16px;
}

.plan-card h2 {
  margin: 0 0 8px;
  font-size: 1.5rem;
}

.plan-desc {
  margin: 0 0 24px;
  color: #475569;
}

.plan-price {
  margin: 0 0 24px;
  font-size: 2rem;
  font-weight: 800;
}

.plan-price span {
  font-size: 0.95rem;
  font-weight: 400;
  color: #64748b;
}

.plan-features {
  list-style: none;
  padding: 0;
  margin: 0 0 24px;
  border-top: 1px solid #e2e8f0;
}

.plan-features li {
  padding: 12px 0;
  border-bottom: 1px solid #e2e8f0;
}

.btn-cta {
  display: block;
  width: 100%;
  min-height: 44px;
  padding: 12px 20px;
  border-radius: 12px;
  background-color: #2563eb;
  color: #ffffff;
  text-align: center;
  text-decoration: none;
  font-weight: 600;
}
```

## Kesalahan Umum & Solusinya

| Kesalahan Umum | Dampak pada Layout | Solusi yang Benar |
| --- | --- | --- |
| Lupa memasang `box-sizing: border-box` | Input `width: 100%` yang diberi `padding: 16px` melebar keluar melewati batas kanan kartu induknya | Selalu tulis reset universal `*, *::before, *::after { box-sizing: border-box; }` di baris pertama CSS |
| Memakai `margin` untuk memberi jarak teks dari tepi kotak berlatar warna | Warna latar komponen menempel ketat ke huruf sehingga komponen tampak sesak | Gunakan **`padding`** untuk jarak di dalam batas border komponen, dan `margin` untuk jarak di luar border |
| Memberi `margin: 0 auto` pada elemen tanpa `max-width` / `width` atau pada elemen `inline` | Elemen tetap menempel di kiri karena blok default lebarnya sudah `100%`, atau elemen `inline` mengabaikan auto margin | Pastikan elemen ber-`display: block` dan memiliki batas lebar (mis. `max-width: 640px`) |
| Bayangan `box-shadow` hitam pekat dengan opasitas tinggi | Kartu tampak kusam, kasar, dan seperti desain web tahun 2000-an | Gunakan opasitas lembut `0.05 – 0.12` dengan `blur-radius` `12px – 28px` dan sedikit offset vertikal `Y` |

## Checklist Pemahaman

- [ ] Saya dapat menunjukkan area Content, Padding, Border, dan Margin pada diagram Box Model di tab Computed Chrome DevTools
- [ ] Saya dapat menghitung perbedaan lebar aktual elemen antara `content-box` dan `border-box`
- [ ] Saya memahami kapan terjadinya *vertical margin collapse* dan cara merapikannya
- [ ] Saya menggunakan skala jarak kelipatan 4px/8px secara konsisten pada seluruh komponen
- [ ] Saya mampu membangun variasi hierarki kartu menggunakan kombinasi border, `border-radius`, dan `box-shadow` halus

---

[← Kembali ke Daftar Lessons](../README.md)
