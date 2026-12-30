# Typography, Color System, dan Background Styling

## Tujuan Pembelajaran

- Mampu membangun sistem tipografi web yang nyaman dibaca menggunakan Google Fonts, skala ukuran berbasis `rem`, `line-height` proporsional, dan batas panjang baris baca (`60ch–75ch`).
- Mampu merancang palet warna antarmuka yang seimbang mengikuti prinsip **60-30-10** serta memenuhi standar aksesibilitas kontras **WCAG AA** (`>= 4.5:1`).
- Mampu menata latar belakang modern memadukan gambar (`background-size: cover`) dan gradasi CSS (`linear-gradient`, `radial-gradient`) tanpa mengorbankan keterbacaan teks.

## Gambaran & Alur Konsep

Sekitar 80–90% informasi di sebagian besar halaman web berupa teks. Karena itu, kualitas visual sebuah website sangat ditentukan oleh tiga fondasi yang saling menguatkan: **skala tipografi**, **proporsi warna**, dan **perlakuan latar belakang**.

```mermaid
flowchart LR
    TYPO["Typography System (Font Pairing, Skala rem, Lebar 65ch)"] --> UI["Antarmuka Nyaman & Kredibel"]
    COLOR["Color Rule 60-30-10 (60% Surface, 30% Brand/Ink, 10% Accent CTA)"] --> UI
    BG["Background Layering (Foto Cover + Dark Gradient Overlay)"] --> UI
```

Tipografi yang rapi menetapkan urutan kepentingan informasi, aturan warna **60-30-10** menjaga halaman tetap tenang namun memiliki titik fokus aksi yang tegas, sedangkan teknik *gradient overlay* memastikan teks di atas foto tetap kontras di segala kondisi pencahayaan gambar.

## Pembahasan Materi Inti

### 1. Skala Tipografi, Satuan `rem`, dan Kenyamanan Baca

Hindari menetapkan ukuran font dengan `px` kaku karena `px` mengabaikan preferensi pembesaran huruf di pengaturan browser pengguna. Gunakan satuan **`rem`** (*root em*, relatif terhadap `font-size` pada elemen `<html>`, umumnya `1rem = 16px`):

| Peran Teks | Ukuran (`rem`) | `line-height` | `font-weight` | Catatan Desain |
| --- | --- | --- | --- | --- |
| Display / `<h1>` | `2.25rem – 3rem` | `1.15 – 1.25` | `700 – 800` | Judul besar butuh jarak baris rapat & `letter-spacing: -0.02em` |
| Heading Bagian `<h2>` | `1.75rem` | `1.3` | `700` | Pemisah jelas antar topik utama |
| Sub-Heading `<h3>` | `1.25rem` | `1.4` | `600` | Judul kartu atau sub-bab artikel |
| Body Copy `<p>` | `1rem – 1.0625rem` | `1.6 – 1.75` | `400` | Batasi lebar paragraf `max-width: 65ch` agar mata tidak lelah |
| Caption / Metadata | `0.875rem` | `1.5` | `500` | Tanggal, label kecil, teks bantuan |

Saat memuat **Google Fonts**, batasi maksimal **2 keluarga huruf** (misalnya `Plus Jakarta Sans` untuk heading dan `Inter` untuk paragraf, atau cukup 1 keluarga serbaguna dengan bobot `400`, `600`, `700`) dan selalu sediakan *fallback font* seperti `system-ui, -apple-system, sans-serif`.

### 2. Format Warna Modern, Aturan 60-30-10 & Standar Kontras WCAG AA

CSS mendukung tiga format warna populer: **HEX** (`#2563eb`), **RGB/RGBA** (`rgb(37 99 235 / 0.15)` — praktis untuk transparansi), dan **HSL** (`hsl(221 83% 53%)` — paling intuitif untuk membuat variasi warna lebih terang/gelap hanya dengan menggeser angka *Lightness*).

Gunakan komposisi **60-30-10** agar warna halaman tidak saling berebut perhatian:
- **60% Warna Dominan (Netral)**: warna latar halaman dan permukaan kartu (`#f8fafc`, `#ffffff`).
- **30% Warna Sekunder**: warna teks utama, header, footer, atau permukaan pendukung (`#0f172a`, `#1e293b`).
- **10% Warna Aksen**: khusus untuk tombol CTA utama, badge sorotan, dan indikator aktif (`#2563eb` atau `#d97706`).

Berdasarkan standar **WCAG 2.1 Level AA**, rasio kontras warna teks normal terhadap latar belakangnya wajib minimal **`4.5:1`**, sedangkan untuk teks berukuran besar (`>= 18pt` / `24px` atau `14pt` bold) minimal **`3:1`**.

### 3. Background Image & Teknik Multi-Layer Gradient Overlay

Kesalahan klasik pemula adalah menaruh teks putih langsung di atas foto `background-image`. Ketika foto memiliki bagian awan atau dinding terang, teks langsung hilang tidak terbaca. Solusi standarnya adalah menumpuk `linear-gradient` semi-transparan **di atas** URL gambar dalam satu properti `background-image`:

```css
.hero-banner {
  color: #ffffff;
  background-image:
    linear-gradient(135deg, rgb(15 23 42 / 0.85), rgb(30 58 138 / 0.65)),
    url("./images/studio-workspace.jpg");
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}
```

Pada CSS, layer yang ditulis **pertama** berada paling depan (dekat dengan teks), sedangkan layer paling akhir berada paling belakang.

## Contoh Implementasi Lengkap

Berikut implementasi utuh Hero Editorial + Artikel Baca yang menggabungkan Google Fonts, aturan warna 60-30-10, batas lebar `65ch`, dan hero gradient overlay:

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Jurnal Desain — Tipografi & Warna</title>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link
      href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Plus+Jakarta+Sans:wght@700;800&display=swap"
      rel="stylesheet"
    />
    <link rel="stylesheet" href="./style.css" />
  </head>
  <body>
    <header class="hero">
      <div class="hero-inner">
        <span class="eyebrow">Edisi Tipografi Web</span>
        <h1>Merancang Halaman Baca yang Tenang, Tajam, dan Aksesibel</h1>
        <p class="hero-sub">
          Panduan praktis memilih pasangan huruf, menjaga rasio kontras, dan mengendalikan panjang baris.
        </p>
        <a href="#artikel" class="btn-accent">Mulai Membaca</a>
      </div>
    </header>

    <main id="artikel" class="article-container">
      <h2>Mengapa Lebar Baris 65 Karakter Sangat Penting?</h2>
      <p>
        Ketika baris teks terlalu panjang melintasi layar monitor penuh, mata pembaca kesulitan
        melompat secara akurat dari ujung kanan baris pertama menuju awal kiri baris berikutnya.
      </p>
      <blockquote>
        "Tipografi yang baik tidak berteriak meminta perhatian, melainkan mengantar pesan tanpa hambatan."
      </blockquote>
    </main>
  </body>
</html>
```

```css
/* style.css */
:root {
  --font-heading: "Plus Jakarta Sans", system-ui, sans-serif;
  --font-body: "Inter", system-ui, sans-serif;
  --bg-dominant: #f8fafc;   /* 60% */
  --ink-secondary: #0f172a; /* 30% */
  --ink-muted: #334155;
  --accent-cta: #2563eb;    /* 10% */
}

body {
  margin: 0;
  font-family: var(--font-body);
  font-size: 1rem;
  line-height: 1.7;
  background-color: var(--bg-dominant);
  color: var(--ink-secondary);
}

h1, h2, h3 {
  font-family: var(--font-heading);
  letter-spacing: -0.02em;
}

.hero {
  padding: 80px 20px;
  color: #ffffff;
  background-image:
    linear-gradient(120deg, rgb(15 23 42 / 0.88), rgb(30 41 59 / 0.72)),
    url("./images/editorial-cover.jpg");
  background-size: cover;
  background-position: center;
}

.hero-inner {
  max-width: 760px;
  margin: 0 auto;
}

.hero h1 {
  font-size: 2.5rem;
  line-height: 1.2;
  margin: 12px 0 16px;
}

.hero-sub {
  max-width: 58ch;
  color: #e2e8f0;
  margin-bottom: 28px;
}

.btn-accent {
  display: inline-block;
  background-color: var(--accent-cta);
  color: #ffffff;
  padding: 12px 22px;
  border-radius: 10px;
  font-weight: 600;
  text-decoration: none;
}

.article-container {
  max-width: 65ch;
  margin: 48px auto;
  padding: 0 20px;
}

.article-container p {
  color: var(--ink-muted);
}

blockquote {
  margin: 28px 0;
  padding: 16px 20px;
  border-left: 4px solid var(--accent-cta);
  background-color: #eff6ff;
  font-style: italic;
}
```

## Kesalahan Umum & Solusinya

| Kesalahan Umum | Dampak Visual & UX | Solusi yang Benar |
| --- | --- | --- |
| Teks putih langsung ditempel di atas foto latar terang | Judul tidak terbaca sama sekali pada area gambar yang cerah | Lapisi `background-image` dengan `linear-gradient(rgb(15 23 42 / 0.75), ...)` di urutan pertama |
| Paragraf membentang `100%` di layar desktop `1440px` | Mata pembaca cepat lelah dan sering salah pindah baris | Batasi wadah bacaan atau elemen `p` dengan `max-width: 65ch` |
| Memuat 4–5 jenis font berbeda dari Google Fonts | Tampilan terasa berantakan seperti brosur murah & loading lambat | Batasi maksimal 2 keluarga font dan hanya pilih bobot yang benar-benar dipakai |
| Menggunakan teks abu-abu terlalu pucat (`#cbd5e1`) di latar putih | Gagal standar aksesibilitas WCAG AA dan menyiksa mata pengguna | Gunakan minimal `#475569` di atas putih dan cek rasionya (`>= 4.5:1`) lewat DevTools Color Picker |
| Meratakan paragraf web dengan `text-align: justify` | Menciptakan celah spasi bolong-bolong (*rivers of whitespace*) di layar sempit | Gunakan perataan kiri alami (`text-align: left`) untuk seluruh teks bacaan panjang |

## Checklist Pemahaman

- [ ] Saya dapat memuat Google Fonts secara optimal beserta daftar font fallback yang aman
- [ ] Saya memahami alasan penggunaan `rem` untuk skala huruf dan `ch` untuk batas panjang baris bacaan
- [ ] Saya mampu menyusun palet warna mengikuti proporsi 60-30-10 dan memverifikasi kontras `>= 4.5:1` di DevTools
- [ ] Saya mampu menggabungkan `linear-gradient`/ `radial-gradient` dengan `background-image` ber-`background-size: cover`
- [ ] Seluruh heading dan paragraf di halaman saya memiliki perbedaan hierarki ukuran, ketebalan, dan `line-height` yang jelas

---

[← Kembali ke Daftar Lessons](../README.md)
