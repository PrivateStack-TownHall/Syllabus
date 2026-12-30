# Assignment 3 - Bento Grid Showcase dengan Span Kolom dan Baris

## Gambaran Tugas

Gaya tata letak **Bento Grid** (terinspirasi dari kotak bekal Jepang dan populer di halaman fitur produk seperti Apple, Linear, maupun Vercel) menampilkan beberapa kartu fitur dalam satu bidang persegi panjang utuh dengan ukuran kotak yang bervariasi namun saling mengunci rapat tanpa celah kosong.

Pada tugas ini kamu akan merancang section **Bento Grid Showcase** berisi 6 kotak fitur produk di atas grid 4 kolom pada layar desktop menggunakan `grid-column: span` dan `grid-row: span`, sambil menata isi tiap kotak dengan Flexbox internal serta memastikan susunannya tetap rapi saat dibuka di tablet dan ponsel.

## Prasyarat & Struktur Folder

Siapkan struktur direktori berikut:

```txt
assignment-3-bento-grid-showcase/
├── index.html
├── css/
│   └── styles.css
└── assets/
    └── visuals/
```

Pastikan kamu menyiapkan minimal 6 konten unggulan sebuah aplikasi atau produk kreatif (misalnya platform kolaborasi desain, aplikasi catatan pintar, atau studio audio) sehingga hierarki kotak besar dan kotak kecil terasa masuk akal.

## Langkah Pengerjaan

1. **Langkah 1 — Hitung Matematika Sel Bento (Total Sel Harus Genap Kelipatan 4)**:
   - 1 kotak sorotan utama (`.bento-featured`): `2 kolom × 2 baris` = **4 sel**
   - 2 kotak horizontal lebar (`.bento-wide`): masing-masing `2 kolom × 1 baris` = **4 sel**
   - 3 kotak standar (`.bento-standard`): masing-masing `1 kolom × 1 baris` = **3 sel**? Perhatikan! Jika total sel `4 + 4 + 3 = 11 sel` di dalam grid 4 kolom (yang kelipatannya `8` atau `12` sel), maka akan tersisa 1 ruang kosong (*orphan hole*) kecuali salah satu kotak standar di baris bawah dibuat `span 2` **atau** salah satu kotak standar dibuat vertikal `grid-row: span 2` (`1×2` = 2 sel sehingga total `4 + 4 + 2 + 1 + 1 = 12 sel` = tepat 3 baris × 4 kolom!). Pilih komposisi `12 sel` tersebut atau gunakan penataan span yang menghasilkan persegi panjang penuh tanpa lubang kosong.
2. **Langkah 2 — Tulis Struktur Semantik HTML**: Buat `<section class="bento-section container">` berisi header section (badge kecil, `<h1>`, dan deskripsi) diikuti `<div class="bento-grid">` yang memuat 6 `<article class="bento-card">`.
3. **Langkah 3 — Bangun Grid Mobile-First**: Secara default (layar `< 640px`), buat `.bento-grid` berkolom tunggal (`grid-template-columns: 1fr; gap: 1rem;`) agar semua kartu menumpuk penuh di layar ponsel. Pada breakpoint tablet (`min-width: 640px`) naikkan menjadi 2 kolom, dan pada desktop (`min-width: 1024px`) gunakan `grid-template-columns: repeat(4, 1fr); grid-auto-rows: minmax(190px, auto); grid-auto-flow: dense;`.
4. **Langkah 4 — Terapkan Class Span pada Desktop**: Di dalam `@media (min-width: 1024px)`, terapkan `.bento-featured { grid-column: span 2; grid-row: span 2; }`, `.bento-wide { grid-column: span 2; }`, dan jika memilih 1 kartu tinggi vertikal gunakan `.bento-tall { grid-row: span 2; }` agar seluruh 6 kartu mengisi tepat `4 × 3 = 12` sel tanpa celah kosong.
5. **Langkah 5 — Tata Isi Internal Kotak dengan Flexbox**: Jadikan setiap `.bento-card` memiliki `display: flex; flex-direction: column; justify-content: space-between; padding: 1.5rem;` agar ikon/badge berada di atas dan judul beserta metrik/ilustrasi tertata rapi di bawah.

## Spesifikasi Layout & Panduan Visual

| Kartu Bento | Ukuran di Mobile (`375px`) | Ukuran di Tablet (`768px`) | Ukuran di Desktop (`1280px`) | Total Sel Desktop |
| --- | --- | --- | --- | --- |
| Kartu 1 (Sorotan Utama) | `1 kolom` | `span 2` (lebar penuh 2 kolom) | `grid-column: span 2; grid-row: span 2` | 4 sel (`2×2`) |
| Kartu 2 (Horizontal A) | `1 kolom` | `span 2` | `grid-column: span 2` | 2 sel (`2×1`) |
| Kartu 3 (Horizontal B) | `1 kolom` | `span 2` | `grid-column: span 2` | 2 sel (`2×1`) |
| Kartu 4 (Vertikal / Lebar Penyeimbang) | `1 kolom` | `1 kolom` | `grid-row: span 2` (atau `grid-column: span 2`) | 2 sel |
| Kartu 5 & Kartu 6 (Standar) | `1 kolom` | `1 kolom` | `1 kolom × 1 baris` | `1 + 1` = 2 sel |

Contoh potongan CSS Bento Grid bebas lubang (*zero orphan holes*):

```css
.bento-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.25rem;
}

.bento-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 1rem;
  padding: 1.5rem;
  border-radius: 20px;
  border: 1px solid #e2e8f0;
  background: #ffffff;
}

@media (min-width: 640px) {
  .bento-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  .bento-featured,
  .bento-wide {
    grid-column: span 2;
  }
}

@media (min-width: 1024px) {
  .bento-grid {
    grid-template-columns: repeat(4, 1fr);
    grid-auto-rows: minmax(190px, auto);
    grid-auto-flow: dense;
  }
  .bento-featured {
    grid-column: span 2;
    grid-row: span 2;
  }
  .bento-wide {
    grid-column: span 2;
  }
  .bento-tall {
    grid-row: span 2;
  }
}
```

## Panduan Pengujian Mandiri

1. **Verifikasi Nol Celah Kosong di Grid Overlay**: Buka DevTools pada lebar `1280px` dan aktifkan overlay `grid` pada `.bento-grid`. Pastikan seluruh area persegi panjang grid terisi penuh oleh ke-6 kartu tanpa ada sel kosong yang tertinggal di pojok atau tengah.
2. **Uji Transisi Breakpoint**: Periksa tampilan pada `375px` (semua 6 kartu 1 kolom utuh — pastikan tidak ada `span 2` yang aktif di mobile karena akan memaksa kolom ekstra dan memicu horizontal scroll!), `768px` (2 kolom rapi), dan `1280px` (4 kolom Bento).
3. **Cek Kontras & Lighthouse**: Bila kamu memberi warna aksen gelap pada kartu sorotan utama, pastikan rasio kontras teks lulus uji Lighthouse *Accessibility* minimal skor `95`.

## Checklist Pengumpulan

- [ ] Bento Grid menampilkan 6 kotak fitur dengan variasi ukuran (sorotan utama `2×2`, horizontal `span 2`, dan kotak pendamping) pada desktop 4 kolom
- [ ] Seluruh grid membentuk blok utuh tanpa *orphan holes* (celah kosong tak terpakai)
- [ ] Konten internal di dalam masing-masing kartu ditata rapi menggunakan Flexbox
- [ ] Pada layar mobile (`375px`), seluruh kartu kembali ke 1 kolom bersih tanpa horizontal overflow
- [ ] Tipografi, padding, dan `border-radius` konsisten di keenam kotak

---

[← Kembali ke Daftar Assignment](../README.md)
