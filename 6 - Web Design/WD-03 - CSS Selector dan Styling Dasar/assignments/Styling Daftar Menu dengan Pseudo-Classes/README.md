# Assignment 2 - Styling Daftar Menu dengan Pseudo-Classes

## Gambaran Tugas

Antarmuka web yang terasa hidup dan ramah pengguna selalu memberikan umpan balik visual setiap kali pengguna mengarahkan kursor, menekan tombol klik, atau berpindah fokus menggunakan tombol `Tab` di keyboard. Pada tugas ini, kamu akan mendesain halaman **Daftar Menu & Navigasi Kafe Nusantara** yang memanfaatkan CSS Pseudo-Classes baik untuk interaksi maupun penataan baris daftar otomatis.

Dengan memanfaatkan structural pseudo-classes seperti `:nth-child(even)`, `:first-child`, dan `:last-child`, kamu dapat membuat zebra striping dan sudut daftar yang rapi tanpa perlu menempelkan class `.genap` atau `.item-terakhir` secara manual di HTML.

## Prasyarat & Struktur Folder

Susun folder proyek dengan struktur berikut sebelum mulai menulis kode:

```txt
assignment-2-menu-pseudo-classes/
├── index.html
├── css/
│   └── styles.css
└── images/
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Navigasi Kategori Kafe**: Di dalam `<header>`, buat `<nav aria-label="Kategori Menu">` berisi daftar `<ul class="category-nav">` dengan 4 tautan kategori (`#kopi`, `#non-kopi`, `#pastry`, `#paket`), di mana tautan pertama ditandai aktif.
2. **Langkah 2 — Susun Daftar Harga Menu**: Di dalam `<main>`, buat daftar menu berisi minimal **8 baris menu** menggunakan `<ul class="menu-list">`. Setiap `<li class="menu-row">` menampilkan nama menu, deskripsi singkat, harga, serta tombol `<button type="button" class="btn-order">Pesan</button>`.
3. **Langkah 3 — Tambahkan Item Stok Habis**: Pada minimal **2 menu**, tambahkan atribut HTML `disabled` pada tombol pemesanan (`<button type="button" class="btn-order" disabled>Stok Habis</button>`) untuk melatih pseudo-class `:disabled`.
4. **Langkah 4 — Terapkan Interactive Pseudo-Classes**: Di `css/styles.css`, tambahkan gaya yang berbeda dan transisi halus (`transition: all 0.2s ease`) untuk state `:hover`, `:active` (misalnya `transform: scale(0.98)`), dan `:focus-visible` (outline kontras tinggi dengan `outline-offset: 2px`) pada link navigasi maupun tombol `.btn-order:not(:disabled)`.
5. **Langkah 5 — Terapkan Structural & State Pseudo-Classes**:
   - Gunakan `.menu-row:nth-child(even)` untuk memberikan warna latar selang-seling (*zebra striping*) yang lembut.
   - Gunakan `.menu-row:first-child` dan `.menu-row:last-child` untuk mengatur pembulatan sudut atas/bawah serta menghilangkan `border-bottom` pada baris terakhir.
   - Gunakan `.btn-order:disabled` untuk memberi warna abu-abu redup dan `cursor: not-allowed`.

## Spesifikasi Elemen & Panduan Kode

| Target Elemen | Pseudo-Class Wajib | Properti CSS Utama | Tujuan UX |
| --- | --- | --- | --- |
| Link Navigasi & Tombol | `:hover` | Perubahan warna latar/teks + `transition: 0.2s` | Umpan balik saat kursor menunjuk elemen |
| Link Navigasi & Tombol | `:active` | `transform: translateY(1px)` atau warna lebih gelap | Umpan balik taktil saat tombol diklik |
| Link Navigasi & Tombol | `:focus-visible` | `outline: 2px solid #2563eb; outline-offset: 2px` | Indikator fokus jelas bagi pengguna keyboard |
| Baris Daftar Menu | `:nth-child(even)` | `background-color: #f8fafc` | Memudahkan mata memindai nama menu ke harga |
| Baris Awal & Akhir | `:first-child`, `:last-child` | Radius sudut & `border-bottom: none` | Tampilan kartu daftar bersih tanpa garis ganda |
| Tombol Stok Habis | `:disabled` | `opacity: 0.55; cursor: not-allowed` | Menandakan aksi tidak tersedia saat ini |

**Contoh Kerangka Awal HTML & CSS:**

```html
<ul class="menu-list">
  <li class="menu-row">
    <div class="menu-info">
      <h3>Es Kopi Susu Gula Aren</h3>
      <p>Espresso Arabika Gayo, susu segar, dan gula aren organik.</p>
    </div>
    <div class="menu-action">
      <span class="price">Rp24.000</span>
      <button type="button" class="btn-order">Pesan</button>
    </div>
  </li>
  <li class="menu-row">
    <div class="menu-info">
      <h3>Cold Brew Flores Bajawa</h3>
      <p>Diseduh dingin 16 jam dengan aroma cokelat dan citrus.</p>
    </div>
    <div class="menu-action">
      <span class="price">Rp30.000</span>
      <button type="button" class="btn-order" disabled>Stok Habis</button>
    </div>
  </li>
</ul>
```

```css
.menu-list {
  list-style: none;
  padding: 0;
  margin: 0;
  border: 1px solid #e2e8f0;
  border-radius: 14px;
  overflow: hidden;
}

.menu-row {
  padding: 16px 20px;
  border-bottom: 1px solid #e2e8f0;
  background-color: #ffffff;
}

.menu-row:nth-child(even) {
  background-color: #f8fafc;
}

.menu-row:last-child {
  border-bottom: none;
}

.btn-order:not(:disabled):hover {
  background-color: #1d4ed8;
}

.btn-order:disabled {
  background-color: #cbd5e1;
  color: #64748b;
  cursor: not-allowed;
}
```

## Panduan Pengujian Mandiri

1. **Simulasi State Paksa di DevTools**: Klik kanan salah satu tombol **Pesan** → **Inspect**. Di panel **Styles**, klik tombol **`:hov`** (*Toggle Element State*), lalu centang `:hover`, `:active`, dan `:focus-visible` satu per satu untuk memastikan ketiganya memiliki gaya berbeda yang kontras.
2. **Uji Navigasi Keyboard (`Tab`)**: Klik area kosong di awal halaman, lalu tekan tombol `Tab` berulang kali. Pastikan fokus bergerak melewati semua menu navigasi dan tombol aktif, serta otomatis melompati tombol yang berstatus `disabled`.
3. **Uji Baris Dinamis**: Duplikat 1 elemen `<li class="menu-row">` di HTML menjadi 9 baris; pastikan warna selang-seling dan hilangnya border baris terakhir langsung menyesuaikan otomatis tanpa mengubah CSS.

## Checklist Pengumpulan

- [ ] Terdapat navigasi kategori dan minimal 8 baris menu dengan harga serta tombol aksi
- [ ] Seluruh elemen interaktif memiliki state `:hover`, `:active`, dan `:focus-visible` dengan `transition` halus
- [ ] Zebra striping menggunakan `:nth-child(even)` atau `:nth-child(odd)` tanpa class manual per baris
- [ ] Baris pertama/terakhir dirapikan menggunakan `:first-child` / `:last-child`
- [ ] Minimal 2 tombol memakai atribut `disabled` dan ditata menggunakan pseudo-class `:disabled`

---

[← Kembali ke Daftar Assignment](../README.md)
