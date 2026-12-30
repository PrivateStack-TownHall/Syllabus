# Assignment 4 - Pricing Card Set dengan Elevasi dan Visual Hierarchy

## Gambaran Tugas

Halaman harga (*pricing section*) adalah salah satu halaman paling krusial dalam konversi produk digital. Saat menampilkan tiga pilihan paket berdampingan—**Basic**, **Pro**, dan **Enterprise**—seorang web designer menggunakan permainan **Box Model, border, elevasi `box-shadow`, badge, dan ruang padding** untuk mengarahkan pandangan pengunjung langsung ke paket rekomendasi utama (**Pro**).

Pada tugas ini kamu akan membangun satu set berisi 3 Pricing Cards dengan hierarki visual yang kuat, pemisah daftar fitur yang bersih, serta tombol aksi yang memenuhi standar ukuran target sentuh minimum (`min-height: 44px`).

## Prasyarat & Struktur Folder

Siapkan struktur folder proyek berikut:

```txt
assignment-4-pricing-cards-elevation/
├── index.html
├── css/
│   └── styles.css
└── images/
```

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan Token Desain & Header Section Pricing**: Di `css/styles.css`, pasang reset `box-sizing: border-box` dan definisikan token warna, skala spacing 8px, radius kartu, serta 2 tingkat shadow (`--shadow-subtle` untuk kartu biasa dan `--shadow-elevated` untuk kartu unggulan). Di `index.html`, buat judul section *"Pilih Paket yang Tepat untuk Timmu"* beserta subjudul penjelas.
2. **Langkah 2 — Bangun 3 Kartu Paket (*Basic, Pro, Enterprise*)**: Susun 3 `<article class="pricing-card">` di dalam container halaman (boleh disejajarkan di layar lebar dan menumpuk rapi di layar sempit). Setiap kartu wajib memuat: nama paket `<h3>`, deskripsi singkat target pengguna, nominal harga besar beserta periode `/bulan`, daftar minimal **5 rincian fitur** `<ul class="feature-list">`, dan tombol CTA.
3. **Langkah 3 — Tonjolkan Paket Pro sebagai Paket Unggulan**: Tambahkan modifier class `.pricing-card-featured` pada kartu tengah (**Pro**), lalu terapkan pembeda Box Model & elevasi:
   - Garis tepi aksen `border: 2px solid var(--color-primary)` (kartu Basic & Enterprise cukup `1px solid #e2e8f0`).
   - Pill badge **"Best Value"** atau **"Paling Populer"** di bagian atas kartu Pro.
   - `box-shadow` yang lebih dalam serta sedikit pengangkatan visual (misalnya `padding-block` sedikit lebih lega atau `transform: translateY(-8px)` pada layar desktop).
   - Tombol CTA kartu Pro memakai gaya **Primary Solid**, sedangkan kartu Basic & Enterprise memakai gaya **Secondary Outline** agar fokus mata tidak terpecah.
4. **Langkah 4 — Tata Daftar Fitur dengan Garis Pemisah Tipis**: Pada `.feature-list li`, berikan `padding: 12px 0` dan `border-bottom: 1px solid #f1f5f9` (hapus border pada `:last-child`) sehingga tiap fitur mudah dibandingkan antar paket.
5. **Langkah 5 — Pastikan Kenyamanan Target Klik/Sentuh**: Berikan seluruh tombol CTA `min-height: 44px` (atau `48px`), `width: 100%`, teks terpusat, serta state `:hover` dan `:focus-visible` yang responsif.

## Spesifikasi Elemen & Panduan Kode

| Elemen | Kartu Standar (*Basic & Enterprise*) | Kartu Rekomendasi (*Pro*) |
| --- | --- | --- |
| Border Kartu | `1px solid #e2e8f0` | `2px solid #2563eb` |
| Elevasi (`box-shadow`) | Halus (`0 2px 8px rgb(15 23 42 / 0.05)`) | Menonjol (`0 16px 36px -6px rgb(37 99 235 / 0.18)`) |
| Badge Sorotan | Tidak ada | Pill badge `Best Value` (`border-radius: 9999px`) |
| Daftar Fitur | Minimal 5 `<li>` dipisah `border-bottom` tipis | Minimal 5 `<li>` dipisah `border-bottom` tipis |
| Tombol CTA | Secondary / Outline (`min-height: 44px`) | Primary Solid kontras tinggi (`min-height: 44px`) |

**Contoh Kerangka Awal CSS Kartu Standar vs Kartu Pro:**

```css
.pricing-card {
  background-color: #ffffff;
  padding: 32px 28px;
  border: 1px solid #e2e8f0;
  border-radius: 20px;
  box-shadow: 0 2px 8px rgb(15 23 42 / 0.05);
}

.pricing-card-featured {
  border: 2px solid #2563eb;
  box-shadow:
    0 6px 12px -2px rgb(15 23 42 / 0.06),
    0 20px 38px -8px rgb(37 99 235 / 0.2);
}

.feature-list {
  list-style: none;
  padding: 0;
  margin: 24px 0 28px;
}

.feature-list li {
  padding: 12px 0;
  border-bottom: 1px solid #f1f5f9;
  color: #334155;
}

.feature-list li:last-child {
  border-bottom: none;
}

.btn-plan {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 100%;
  min-height: 46px;
  padding: 12px 20px;
  border-radius: 12px;
  font-weight: 600;
  text-decoration: none;
}
```

## Panduan Pengujian Mandiri

1. **Verifikasi Ukuran Tombol `>= 44px` di DevTools**: Arahkan alat Inspect ke tombol CTA di masing-masing kartu; baca tooltip ukuran piksel yang muncul (mis. `304 × 46`) dan pastikan tinggi tombol minimal `44px`.
2. **Tes Hierarki Visual 3 Detik**: Buka halaman lalu amati sekilas; paket **Pro** harus langsung menjadi kartu pertama yang menangkap perhatian mata tanpa membuat kartu **Basic** dan **Enterprise** menjadi sulit dibaca.
3. **Uji Responsivitas Mobile (`375px`)**: Buka Device Toolbar pada lebar `375px`; pastikan ketiga kartu bertumpuk rapi dengan jarak antar kartu minimal `20px–24px` (kartu Pro tidak menimpa kartu di atas/bawahnya).

## Checklist Pengumpulan

- [ ] Menampilkan 3 kartu paket harga lengkap (*Basic, Pro, Enterprise*) dengan minimal 5 baris fitur per paket
- [ ] Paket **Pro** memiliki hierarki visual paling menonjol lewat border 2px warna aksen, badge *Best Value*, shadow lebih dalam, dan tombol CTA Primary Solid
- [ ] Setiap baris fitur dipisahkan `border-bottom` tipis yang rapi dan dihapus pada item terakhir (`:last-child`)
- [ ] Seluruh tombol CTA memenuhi tinggi target sentuh minimal `44px` serta memiliki state `:hover` dan `:focus-visible`
- [ ] Tampilan rapi dan bebas meluber di layar mobile `375px` maupun desktop `1280px`

---

[← Kembali ke Daftar Assignment](../README.md)
