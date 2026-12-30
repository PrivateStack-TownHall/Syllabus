# Assignment 4 - Halaman Portofolio Responsif Penuh di Mobile Tablet dan Desktop

## Gambaran Tugas

Tugas penutup modul `WD-08` ini menguji kemampuanmu menyatukan seluruh teknik Responsive Web Design ke dalam satu **Halaman Portofolio Personal** lengkap dari atas sampai bawah. Setiap section halaman memiliki pola perubahan kolom yang berbeda-beda melintasi **Mobile (`375px`)**, **Tablet (`768px`)**, dan **Desktop (`1280px`)**, sekaligus wajib mematuhi standar ergonomi layar sentuh (*touch target* minimal `44px × 44px`).

Selain kode HTML dan CSS, kamu juga diminta menyimpan tangkapan layar (*screenshot*) hasil tampilan Mobile (`375px`) dan Desktop (`1280px`) ke dalam folder proyek sebagai bukti pengujian lintas perangkat.

## Prasyarat & Struktur Folder

Susun proyek dengan struktur folder berikut:

```txt
assignment-4-full-responsive-portfolio/
├── index.html
├── css/
│   └── styles.css
├── assets/
│   ├── profile.jpg
│   └── projects/
│       ├── project-1.jpg
│       ├── project-2.jpg
│       └── project-3.jpg
└── screenshots/
    ├── mobile-375px.png
    └── desktop-1280px.png
```

## Langkah Pengerjaan

1. **Langkah 1 — Bangun Navbar Responsif & Touch-Friendly**: Buat `<header>` sticky berisi nama/logo dan link navigasi (`Tentang`, `Proyek`, `Keahlian`, `Kontak`). Pastikan setiap link/tombol navigasi dan aksi memiliki area klik minimal tinggi `44px` (`min-height: 44px; display: inline-flex; align-items: center;`) serta tidak saling berhimpitan di layar `375px` (boleh menggunakan menu yang membungkus rapi atau tombol toggle menu mobile).
2. **Langkah 2 — Bangun Hero & Section About (`1 → 2` Kolom)**:
   - Buat **Hero Section** dengan fluid typography `clamp()`, perkenalan singkat peranmu, dan tombol CTA `Lihat Proyek` + `Hubungi Saya`.
   - Buat **About Section** berisi foto profil + cerita singkat & daftar keahlian yang tampil **1 kolom** di mobile dan berubah menjadi **2 kolom** pada `@media (min-width: 768px)`.
3. **Langkah 3 — Bangun Projects Grid (`1 → 2 → 3` Kolom)**: Buat minimal 6 kartu proyek portofolio (thumbnail `aspect-ratio: 16 / 10`, judul proyek, ringkasan peran, tag teknologi, dan link demo/kode). Atur grid **1 kolom** di mobile (`< 640px`), **2 kolom** di tablet (`>= 640px`), dan **3 kolom** di desktop (`>= 1024px`).
4. **Langkah 4 — Bangun Multi-Column Footer (`1 → 2 → 4` Kolom)**: Buat `<footer>` dengan 4 kelompok informasi (*Profil Singkat*, *Navigasi Cepat*, *Layanan/Keahlian*, *Kontak & Sosial Media*) yang tersusun **1 kolom** di mobile, **2 kolom** di tablet (`>= 640px`), dan **4 kolom** di desktop (`>= 1024px`).
5. **Langkah 5 — Ambil Screenshot Bukti Pengujian**: Buka Chrome DevTools Device Toolbar (`Ctrl+Shift+M`), setel ukuran ke `375px`, klik menu titik tiga di pojok kanan Device Toolbar → **Capture full size screenshot**, lalu simpan sebagai `screenshots/mobile-375px.png`. Ulangi pada lebar `1280px` dan simpan sebagai `screenshots/desktop-1280px.png`.

## Spesifikasi Layout & Panduan Visual

| Section Halaman | Mobile (`375px`) | Tablet (`768px`) | Desktop (`1280px`) | Syarat Ergonomi & Visual |
| --- | --- | --- | --- | --- |
| **Navbar** | Ringkas / wrap rapi / drawer | Horizontal sejajar | Horizontal + tombol CTA | Touch target tiap link/tombol `>= 44px × 44px` |
| **Hero Section** | 1 kolom, CTA mudah dijangkau | 1 atau 2 kolom proporsional | Split 2 kolom + `clamp()` | Headline tajam, kontras tinggi |
| **About Section** | **1 kolom** (foto di atas teks) | **2 kolom** (`1fr 1.4fr`) | **2 kolom** dengan jarak lega | Foto tidak penyok (`object-fit: cover`) |
| **Projects Grid** | **1 kolom** | **2 kolom** | **3 kolom** (6 kartu = 2 baris) | Footer kartu proyek rata bawah |
| **Site Footer** | **1 kolom** | **2 kolom** | **4 kolom** | Link footer punya jarak vertikal nyaman disentuh |

Contoh pola CSS untuk transisi kolom lintas section dan touch target `44px`:

```css
/* Standar ukuran sentuh minimum mobile */
.nav-link,
.btn,
.footer-links a {
  min-height: 44px;
  min-width: 44px;
  display: inline-flex;
  align-items: center;
}

.about-grid,
.projects-grid,
.footer-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.5rem;
}

@media (min-width: 640px) {
  .projects-grid {
    grid-template-columns: repeat(2, 1fr);
  }
  .footer-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 768px) {
  .about-grid {
    grid-template-columns: 0.85fr 1.15fr;
    align-items: center;
    gap: 2.5rem;
  }
}

@media (min-width: 1024px) {
  .projects-grid {
    grid-template-columns: repeat(3, 1fr);
    gap: 1.75rem;
  }
  .footer-grid {
    grid-template-columns: repeat(4, 1fr);
  }
}
```

## Panduan Pengujian Mandiri

1. **Audit Overflow di Seluruh Lebar Layar**: Geser viewport DevTools dari `320px`, `375px`, `768px`, `1024px`, hingga `1440px`. Pastikan tidak pernah muncul scrollbar horizontal di satu titik pun.
2. **Audit Lighthouse Mode Mobile**: Jalankan **Chrome Lighthouse** dengan pilihan Device **Mobile**. Perhatikan khusus pemeriksaan *Tap targets are sized appropriately* dan *Document has a `<meta name="viewport">` tag* — pastikan keduanya hijau tanpa peringatan.
3. **Uji Navigasi Keyboard**: Tekan `Tab` dari atas halaman sampai link terakhir di Footer untuk memastikan seluruh elemen interaktif memiliki gaya `:focus-visible` yang jelas.

## Checklist Pengumpulan

- [ ] Seluruh 5 bagian halaman (Navbar, Hero, About `1→2`, Projects `1→2→3`, Footer `1→2→4`) lengkap dan ditulis dengan pendekatan *Mobile-First*
- [ ] Semua tombol dan link interaktif memiliki ukuran target sentuh minimal `44px × 44px` di layar mobile
- [ ] Nol horizontal overflow dan seluruh teks nyaman dibaca tanpa perlu zoom manual di `375px`, `768px`, dan `1280px`
- [ ] Folder `screenshots/` berisi tangkapan layar penuh `mobile-375px.png` dan `desktop-1280px.png`
- [ ] Skor Lighthouse Mobile *Accessibility* mencapai minimal `95`

---

[← Kembali ke Daftar Assignment](../README.md)
