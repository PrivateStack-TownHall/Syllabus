# Assignment 1 - Setup Google Fonts dan Skala Tipografi Artikel

## Gambaran Tugas

Pada tugas ini kamu akan mengubah sebuah artikel teks mentah yang tampak datar menjadi halaman baca bergaya jurnal/blog profesional yang sangat nyaman di mata. Fokus utamanya adalah membangun **sistem tipografi** yang disiplin: memilih pasangan huruf (*font pairing*) dari Google Fonts, menyusun skala ukuran berbasis `rem`, mengatur tinggi baris (`line-height`), serta menjaga panjang baris optimal `60ch–70ch`.

Melalui latihan ini, kamu akan melihat bagaimana perubahan tipografi saja—tanpa gambar rumit atau efek dekorasi berlebihan—sudah mampu menaikkan kualitas desain sebuah halaman web secara drastis.

## Prasyarat & Struktur Folder

Siapkan struktur folder proyek berikut:

```txt
assignment-1-typography-artikel/
├── index.html
├── css/
│   └── styles.css
└── images/
```

## Langkah Pengerjaan

1. **Langkah 1 — Pasang Pasangan Google Fonts di `<head>`**: Pilih satu pasangan Google Fonts yang serasi (contoh: `Plus Jakarta Sans` untuk heading + `Inter` untuk body, atau `Playfair Display` untuk heading + `Manrope` untuk body). Salin tag `<link rel="preconnect">` dan stylesheet Google Fonts ke dalam `index.html` sebelum `./css/styles.css`.
2. **Langkah 2 — Susun Konten Artikel Lengkap**: Di dalam `<main class="reader">`, buat `<article>` berisi: label kategori kecil (`.eyebrow`), satu judul utama `<h1>`, baris metadata penulis & tanggal baca (`<small>` + `<time>`), paragraf pengantar (`.lead`), minimal **2 sub-judul `<h2>`**, **1 sub-judul `<h3>`**, minimal **4 paragraf isi `<p>`**, dan **1 kutipan `<blockquote>`**.
3. **Langkah 3 — Definisikan Skala Tipografi dengan `rem`**: Di `css/styles.css`, simpan keluarga font dan skala ukuran huruf di `:root`, lalu terapkan skala `rem` yang tegas dari `<h1>` (`2.25rem–2.5rem`), `<h2>` (`1.65rem–1.75rem`), `<h3>` (`1.25rem`), `.lead` (`1.125rem`), `<p>` (`1rem`), hingga `<small>` (`0.875rem`).
4. **Langkah 4 — Atur `line-height`, `letter-spacing`, dan Lebar Baca `65ch`**: Berikan `line-height: 1.2` dan `letter-spacing: -0.02em` pada heading besar agar padat dan tegas, sedangkan untuk teks paragraf berikan `line-height: 1.7` serta batas lebar `max-width: 65ch` agar baris tidak melebar berlebihan di monitor besar.
5. **Langkah 5 — Rapikan Ritme Vertikal (*Vertical Rhythm*)**: Berikan `margin-top` lebih besar sebelum `<h2>` baru (misalnya `2.5rem`) dibanding `margin-bottom` ke paragraf di bawahnya (`0.75rem`) sehingga pembaca langsung melihat pengelompokan tiap sub-bab.

## Spesifikasi Elemen & Panduan Kode

| Elemen | Ukuran (`font-size`) | `line-height` | Ketebalan & Gaya | Aturan Tambahan |
| --- | --- | --- | --- | --- |
| `<h1>` | `2.35rem` | `1.2` | `700 / 800` | `letter-spacing: -0.02em` |
| `<h2>` | `1.75rem` | `1.3` | `700` | `margin-top: 2.5rem; margin-bottom: 0.75rem` |
| `<h3>` | `1.25rem` | `1.4` | `600` | `margin-top: 1.75rem` |
| `.lead` | `1.125rem` | `1.65` | `400 / 500` | Warna sedikit lebih lembut (`#334155`) |
| `<p>` | `1rem` | `1.7` | `400` | Lebar baca dibatasi `max-width: 65ch` |
| `<small>` / Meta | `0.875rem` | `1.5` | `500` | Informasi tanggal & estimasi waktu baca |

**Contoh Kerangka Awal CSS Tipografi:**

```css
:root {
  --font-display: "Plus Jakarta Sans", system-ui, -apple-system, sans-serif;
  --font-sans: "Inter", system-ui, -apple-system, sans-serif;
}

body {
  margin: 0;
  font-family: var(--font-sans);
  font-size: 1rem;
  line-height: 1.7;
  background-color: #fafaf9;
  color: #1c1917;
}

.reader {
  max-width: 65ch;
  margin: 56px auto;
  padding: 0 20px;
}

h1, h2, h3 {
  font-family: var(--font-display);
  color: #0c0a09;
  letter-spacing: -0.02em;
}

h1 { font-size: 2.35rem; line-height: 1.2; margin: 0.5rem 0 1rem; }
h2 { font-size: 1.75rem; line-height: 1.3; margin: 2.5rem 0 0.75rem; }
h3 { font-size: 1.25rem; line-height: 1.4; margin: 1.75rem 0 0.5rem; }

.lead {
  font-size: 1.15rem;
  color: #44403c;
}
```

## Panduan Pengujian Mandiri

1. **Verifikasi Font Terunduh di DevTools**: Buka Chrome DevTools → klik kanan `<h1>` → **Inspect** → buka sub-tab **Computed** dan gulir ke paling bawah pada bagian **Rendered Fonts**. Pastikan nama font dari Google Fonts muncul (bukan jatuh ke Times New Roman).
2. **Uji Preferensi Ukuran Huruf Browser**: Ubah sementara ukuran font di pengaturan Chrome (atau tambahkan `html { font-size: 18px; }` lewat DevTools); pastikan seluruh skala huruf membesar secara proporsional karena semuanya memakai `rem`.
3. **Cek Kenyamanan Lebar Baris**: Buka halaman pada jendela penuh desktop (`1280px+`); pastikan satu baris paragraf memuat sekitar 60–75 karakter dan tidak membentang dari ujung kiri ke ujung kanan monitor.

## Checklist Pengumpulan

- [ ] Memasang pasangan Google Fonts yang valid lengkap dengan fallback `system-ui, sans-serif`
- [ ] Seluruh ukuran huruf (`h1`, `h2`, `h3`, `.lead`, `p`, `small`) menggunakan satuan `rem`
- [ ] Panjang baris bacaan artikel dibatasi sekitar `60ch–70ch`
- [ ] Hierarki visual antara judul utama, sub-judul, paragraf isi, kutipan, dan metadata langsung terlihat jelas
- [ ] Tidak menggunakan `text-align: justify` pada paragraf artikel

---

[← Kembali ke Daftar Assignment](../README.md)
