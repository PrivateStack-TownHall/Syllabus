# Assignment 3 - Header Sticky dan Floating Badge dengan CSS Position

## Gambaran Tugas

Pada halaman katalog e-commerce modern, beberapa elemen harus keluar dari alur dokumen biasa: bar navigasi tetap menempel di tepi atas saat pengguna menggulir puluhan produk (**`position: sticky`**), label diskon dan tombol favorit menempel presisi di sudut atas foto produk (**`position: relative` + `position: absolute`**), serta tombol kembali ke puncak halaman melayang tetap di pojok kanan bawah layar (**`position: fixed`**).

Pada tugas ini kamu akan merancang halaman **Katalog Produk Pilihan** berisi minimal 6 kartu produk yang memadukan keempat teknik CSS positioning tersebut secara harmonis dengan skala `z-index` yang tertib.

## Prasyarat & Struktur Folder

Siapkan minimal 6 gambar produk di dalam folder `images/`:

```txt
assignment-3-css-positioning-katalog/
├── index.html
├── css/
│   └── styles.css
└── images/
    ├── produk-1.jpg
    ├── produk-2.jpg
    ├── produk-3.jpg
    ├── produk-4.jpg
    ├── produk-5.jpg
    └── produk-6.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Pasang Jangkar `#top` & Smooth Scroll**: Berikan `id="top"` pada tag `<body>` (atau elemen pembungkus paling atas) dan tambahkan `html { scroll-behavior: smooth; }` di `css/styles.css`.
2. **Langkah 2 — Bangun Sticky Navbar (`z-index: 40`)**: Buat `<header class="sticky-header">` dengan `position: sticky; top: 0; z-index: 40;`, warna latar solid atau semi-transparan dengan `backdrop-filter: blur(8px)`, serta `border-bottom`. Isi dengan brand toko, link filter kategori, dan indikator keranjang belanja (boleh memakai badge angka kecil `position: absolute` di sudut ikon keranjang!).
3. **Langkah 3 — Bangun Grid Minimal 6 Product Cards (`position: relative`)**: Buat section katalog yang cukup panjang untuk di-scroll (tambahkan banner promo pembuka + 6 kartu produk). Pada setiap `.product-card` (atau `.product-media` pembungkus gambarnya), pasang **`position: relative`** sebagai jangkar koordinat.
4. **Langkah 4 — Pasang Badge Diskon & Tombol Favorit (`position: absolute`)**:
   - Di pojok kiri atas kartu (`top: 12px; left: 12px; z-index: 10;`), pasang `<span class="badge-discount">-20%</span>` atau `Baru`.
   - Di pojok kanan atas kartu (`top: 12px; right: 12px; z-index: 10;`), pasang `<button type="button" class="btn-wishlist" aria-label="Simpan ke favorit">♡</button>` berbentuk lingkaran rapi.
5. **Langkah 5 — Tambahkan Floating Back-to-Top Button (`position: fixed`)**: Buat `<a href="#top" class="btn-back-top" aria-label="Kembali ke atas halaman">↑ Ke Atas</a>` dengan `position: fixed; bottom: 24px; right: 24px; z-index: 30;` beserta shadow lembut agar mudah terlihat di atas latar halaman.

## Spesifikasi Elemen & Panduan Kode

| Komponen | Nilai `position` | Koordinat & `z-index` | Syarat Kritis |
| --- | --- | --- | --- |
| `.sticky-header` | `sticky` | `top: 0; z-index: 40` | Tetap menempel di atas semua kartu & badge saat halaman di-scroll |
| `.product-card` / `.product-media` | `relative` | *(jangkar induk)* | Mencegah badge `absolute` kabur ke pojok halaman browser |
| `.badge-discount` | `absolute` | `top: 12px; left: 12px; z-index: 10` | Pill warna kontras di pojok kiri atas foto produk |
| `.btn-wishlist` | `absolute` | `top: 12px; right: 12px; z-index: 10` | Tombol `<button>` bulat dengan `aria-label` yang jelas |
| `.btn-back-top` | `fixed` | `bottom: 24px; right: 24px; z-index: 30` | Meluncur mulus ke `#top` saat diklik dari bawah halaman |

**Contoh Kerangka Awal HTML & CSS Kartu Ber-Badge:**

```html
<article class="product-card">
  <div class="product-media">
    <span class="badge-discount">Hemat 25%</span>
    <button type="button" class="btn-wishlist" aria-label="Simpan Tas Kanvas ke favorit">
      ♡
    </button>
    <img src="./images/produk-1.jpg" alt="Tas punggung kanvas tahan air warna olive" />
  </div>
  <div class="product-body">
    <h3>Tas Kanvas Nusantara</h3>
    <p class="price">Rp289.000 <del>Rp385.000</del></p>
  </div>
</article>
```

```css
.sticky-header {
  position: sticky;
  top: 0;
  z-index: 40;
  background-color: rgb(255 255 255 / 0.94);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid #e2e8f0;
}

.product-media {
  position: relative;
  aspect-ratio: 4 / 3;
  overflow: hidden;
  border-radius: 12px;
}

.badge-discount {
  position: absolute;
  top: 12px;
  left: 12px;
  z-index: 10;
  padding: 4px 10px;
  border-radius: 9999px;
  background-color: #dc2626;
  color: #ffffff;
  font-size: 0.75rem;
  font-weight: 700;
}

.btn-wishlist {
  position: absolute;
  top: 12px;
  right: 12px;
  z-index: 10;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  border: 1px solid #e2e8f0;
  background-color: #ffffff;
  cursor: pointer;
}

.btn-back-top {
  position: fixed;
  right: 24px;
  bottom: 24px;
  z-index: 30;
}
```

## Panduan Pengujian Mandiri

1. **Uji Urutan Tumpukan `z-index` Saat Scroll**: Gulir halaman perlahan hingga baris kartu produk melewati bagian bawah *Sticky Navbar*. Pastikan kartu beserta badge diskon dan tombol favorit melintas **di bawah** navbar (tidak menembus di atas teks menu navbar!).
2. **Uji Ketepatan Anchor `relative`**: Ubah ukuran lebar jendela browser dari `1280px` ke `768px` dan `375px`; pastikan setiap badge diskon tetap menempel di pojok kiri atas fotonya masing-masing.
3. **Uji Fungsi Back-to-Top**: Gulir sampai ke bagian paling bawah halaman, lalu klik tombol *Ke Atas*; pastikan halaman meluncur mulus kembali ke puncak dokumen.

## Checklist Pengumpulan

- [ ] Sticky Navbar (`position: sticky; top: 0`) tetap menempel saat di-scroll dan berada di lapisan teratas (`z-index` rapi)
- [ ] Menampilkan minimal 6 kartu produk dengan jangkar `position: relative`
- [ ] Setiap kartu memiliki badge di pojok kiri atas dan tombol favorit (`aria-label`) di pojok kanan atas memakai `position: absolute`
- [ ] Terdapat tombol *Back-to-Top* memakai `position: fixed` yang mengarah mulus ke `#top`
- [ ] Tidak ada penyalahgunaan angka `z-index` ekstrem dan tidak ada tabrakan layer antar elemen

---

[← Kembali ke Daftar Assignment](../README.md)
