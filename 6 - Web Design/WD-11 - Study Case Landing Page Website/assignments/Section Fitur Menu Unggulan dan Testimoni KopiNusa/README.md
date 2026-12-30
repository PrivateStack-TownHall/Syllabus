# Assignment 2 - Section Fitur Menu Unggulan dan Testimoni KopiNusa

## Gambaran Tugas

Melanjutkan proyek `kopinusa-landing/` dari Assignment 1, kini saatnya mengisi jantung informasi halaman **KopiNusa Specialty Coffee**. Setelah pengunjung tertarik dengan Hero Section, mereka ingin melihat *mengapa biji kopi KopiNusa layak dipilih*, *varian kopi apa saja yang tersedia beserta harganya*, serta *apa kata pelanggan yang sudah mencobanya*.

Pada tugas ini kamu akan membangun tiga section tengah secara lengkap: **Section Keunggulan (`#keunggulan`)**, **Section Katalog Menu Unggulan 6 Varian (`#menu`)**, dan **Section Testimoni Pelanggan**.

## Prasyarat & Struktur Folder

Tambahkan aset foto produk kopi dan avatar pengulas (seluruhnya sudah terkompresi ringan) ke dalam proyek `kopinusa-landing/`:

```txt
kopinusa-landing/
├── index.html
├── wireframe-notes.md
├── css/
│   └── styles.css
└── images/
    ├── hero-kopinusa.jpg
    ├── kopi-gayo.jpg
    ├── kopi-toraja.jpg
    ├── kopi-flores.jpg
    ├── kopi-kintamani.jpg
    ├── kopi-preanger.jpg
    ├── kopi-houseblend.jpg
    └── avatar-1.jpg ... avatar-3.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Bangun Section Keunggulan (`id="keunggulan"`)**: Buat section dengan header terpusat dan grid responsif berisi **4 kartu keunggulan** (*Single Origin Nusantara*, *Freshly Roasted Mingguan*, *Pengiriman Cepat Kedap Udara*, dan *Perdagangan Adil Ramah Petani*). Sertakan ikon visual/SVG sederhana, judul `<h3>`, dan penjelasan singkat 2 kalimat di tiap kartu.
2. **Langkah 2 — Bangun Section Katalog Menu Unggulan (`id="menu"`)**:
   - Susun grid responsif (1 kolom di mobile `< 640px`, 2 kolom di tablet `>= 640px`, dan **3 kolom** di desktop `>= 1024px`) yang memuat **6 kartu varian kopi** Nusantara.
   - Setiap kartu produk wajib memuat: foto kemasan/seduhan ber-rasio seragam (`aspect-ratio: 4 / 3; object-fit: cover; loading="lazy"`), tag daerah asal (*Origin*) & tingkat sangrai (*Light / Medium / Espresso Roast*), nama produk `<h3>`, *tasting notes* (mis. *"Gula Aren, Rempah, Dark Chocolate"*), harga (`Rp85.000 / 200g`), serta tombol aksi yang rata di dasar kartu (`margin-top: auto`).
   - Pasang badge melayang (`position: absolute`) bertuliskan **"Best Seller"** atau **"Panen Baru"** pada minimal 2 produk unggulan!
3. **Langkah 3 — Bangun Section Testimoni Pelanggan**: Buat section berlatar kontras lembut yang menampilkan **3 kartu ulasan penyeduh/barista** lengkap dengan indikator rating bintang (`aria-label="Rating 5 dari 5 bintang"`), teks kutipan `<blockquote>`, foto avatar bulat `48px × 48px`, nama, dan kota/profesi pelanggan.
4. **Langkah 4 — Jaga Keseragaman Tinggi Kartu & Ritme Antar Section**: Gunakan `padding-block: clamp(3.5rem, 6vw, 5.5rem)` pada setiap section dan selang-selingkan warna latar section secara halus (misalnya `#faf6f0` bergantian dengan `#ffffff`) agar batas tiap topik terasa jelas namun tetap menyatu dalam identitas brand KopiNusa.

## Spesifikasi Elemen & Panduan Kode

| Section | Jumlah Item & Layout Grid | Detail Komponen Wajib |
| --- | --- | --- |
| **Keunggulan (`#keunggulan`)** | 4 Kartu (1 → 2 → 4 kolom) | Ikon/simbol + judul `<h3>` + deskripsi singkat proporsional |
| **Menu Unggulan (`#menu`)** | 6 Kartu Produk (1 → 2 → 3 kolom) | Gambar `4:3` (`loading="lazy"`), badge *"Best Seller"*, origin, tasting notes, harga, tombol rata bawah |
| **Testimoni** | 3 Kartu Ulasan (1 → 3 kolom) | Rating bintang aksesibel, `<blockquote>` margin ter-reset, avatar bulat + nama & peran |

**Contoh Kerangka Kartu Produk KopiNusa:**

```html
<article class="menu-card">
  <div class="menu-media">
    <span class="menu-badge">Best Seller</span>
    <img
      src="./images/kopi-gayo.jpg"
      alt="Kemasan biji kopi Aceh Gayo Wine Process 200 gram"
      loading="lazy"
      width="400"
      height="300"
    />
  </div>
  <div class="menu-body">
    <p class="menu-origin">Aceh Tengah · Medium Roast</p>
    <h3>Aceh Gayo Atu Lintang</h3>
    <p class="menu-notes">Notes: Brown Sugar, Tropical Fruit, Clean Finish</p>
    <div class="menu-footer">
      <span class="menu-price">Rp92.000 <small>/ 200g</small></span>
      <a href="#langganan" class="btn-card">Pilih Kopi</a>
    </div>
  </div>
</article>
```

```css
.menu-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 24px;
}

@media (min-width: 640px) {
  .menu-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .menu-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.menu-card {
  display: flex;
  flex-direction: column;
  background-color: var(--surface);
  border: 1px solid var(--cream-200);
  border-radius: 18px;
  overflow: hidden;
}

.menu-media {
  position: relative;
  aspect-ratio: 4 / 3;
}

.menu-media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.menu-body {
  display: flex;
  flex: 1;
  flex-direction: column;
  padding: 22px;
}

.menu-footer {
  margin-top: auto;
  padding-top: 16px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
}
```

## Panduan Pengujian Mandiri

1. **Uji Adaptasi Grid 1 → 2 → 3 Kolom**: Buka Device Toolbar di Chrome DevTools dan periksa tampilan pada lebar `375px` (1 kolom), `768px` (2 kolom), dan `1280px` (3 kolom untuk Menu, 4 kolom untuk Keunggulan, 3 kolom untuk Testimoni).
2. **Cek Kesejajaran Dasar Kartu**: Sengaja buat salah satu deskripsi *tasting notes* produk menjadi 2 baris sementara kartu sebelahnya 1 baris; pastikan baris harga dan tombol **Pilih Kopi** di semua kartu sebaris tetap rata lurus di bagian bawah!
3. **Uji Anchor Link dari Navbar**: Klik menu **Keunggulan** dan **Menu Unggulan** di Sticky Navbar; pastikan halaman meluncur tepat ke atas judul section tanpa tertutup header.

## Checklist Pengumpulan

- [ ] Section `#keunggulan` menampilkan 4 kartu nilai utama KopiNusa yang responsif
- [ ] Section `#menu` menampilkan 6 kartu varian kopi lengkap dengan foto lokal (`loading="lazy"`), origin, tasting notes, harga, dan minimal 2 badge *"Best Seller"*
- [ ] Section Testimoni menampilkan 3 kartu ulasan dengan rating bintang, `<blockquote>`, dan foto avatar bulat
- [ ] Tinggi kartu dalam satu baris selalu sejajar dan bagian footer harga/tombol kartu rata bawah (`margin-top: auto`)
- [ ] Konsisten memakai sistem token warna dan tipografi KopiNusa dari Assignment 1

---

[← Kembali ke Daftar Assignment](../README.md)
