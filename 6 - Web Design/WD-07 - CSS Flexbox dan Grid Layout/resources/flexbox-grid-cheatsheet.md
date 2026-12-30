# Cheatsheet — CSS Flexbox & CSS Grid Developer Reference

## 1. Panduan Cepat: Kapan Pakai Flexbox vs CSS Grid?

| Skenario Komponen / Halaman | Pilihan Terbaik | Alasan Teknis |
| --- | --- | --- |
| Navbar (Logo kiri, menu tengah, aksi kanan) | **Flexbox** | Penyusunan 1 baris mengikuti lebar alami tiap kelompok elemen |
| Barisan badge / tag kategori yang bisa turun baris | **Flexbox (`flex-wrap: wrap`)** | Lebar tiap tag berbeda sesuai panjang kata, tidak perlu lurus per kolom |
| Isi internal kartu (mendorong tombol ke dasar kartu) | **Flexbox (`flex-direction: column`)** | `margin-top: auto` pada elemen terakhir menyerap sisa ruang vertikal |
| Galeri produk / artikel / tim (kartu tinggi & lebar seragam) | **CSS Grid** | Kolom sejajar vertikal dan tinggi per baris otomatis disamakan |
| Bento Showcase (kotak merentang 2 kolom × 2 baris) | **CSS Grid** | Hanya Grid yang bisa merentangkan 1 elemen di 2 sumbu sekaligus (`span`) |
| Shell aplikasi (`sidebar` + `topbar` + `main` + `footer`) | **CSS Grid (`grid-template-areas`)** | Peta layout 2D terbaca jelas dan mudah diubah lintas breakpoint |

---

## 2. Referensi Properti CSS Flexbox

### A. Properti pada Flex Container (`display: flex`)

| Properti | Nilai Umum | Fungsi Utama |
| --- | --- | --- |
| `flex-direction` | `row` (default), `row-reverse`, `column`, `column-reverse` | Menentukan arah **Main Axis** (horizontal atau vertikal) |
| `flex-wrap` | `nowrap` (default), `wrap`, `wrap-reverse` | Mengizinkan item turun ke baris berikutnya jika ruang habis |
| `justify-content` | `flex-start`, `center`, `flex-end`, `space-between`, `space-around`, `space-evenly` | Mengatur distribusi item sepanjang **Main Axis** |
| `align-items` | `stretch` (default), `center`, `flex-start`, `flex-end`, `baseline` | Mengatur perataan item sepanjang **Cross Axis** dalam 1 baris |
| `align-content` | `flex-start`, `center`, `space-between`, `stretch` | Mengatur jarak antar beberapa baris flex (hanya aktif jika `flex-wrap: wrap`) |
| `gap` | `1rem`, `12px 24px` (`row-gap column-gap`) | Memberi jarak bersih hanya di **antara** elemen anak |

### B. Properti pada Flex Item (Anak Langsung)

| Properti | Contoh Nilai | Fungsi Utama |
| --- | --- | --- |
| `flex` | `1`, `0 0 auto`, `1 1 280px` | Shorthand dari `flex-grow`, `flex-shrink`, dan `flex-basis` |
| `flex-grow` | `0` (default), `1`, `2` | Proporsi pembesaran item saat masih ada ruang kosong di container |
| `flex-shrink` | `1` (default), `0` | Izinkan (`1`) atau cegah (`0`, misal pada ikon/avatar) item menyusut saat sempit |
| `flex-basis` | `auto`, `0`, `260px`, `30%` | Ukuran awal item sebelum ruang sisa dibagi atau disusutkan |
| `align-self` | `auto`, `flex-start`, `center`, `flex-end`, `stretch` | Meng-override `align-items` khusus untuk satu item tertentu |
| `order` | `0` (default), `-1`, `1` | Mengubah urutan visual tanpa mengubah urutan DOM (hati-hati urutan fokus `Tab`!) |

---

## 3. Referensi Properti CSS Grid

### A. Properti pada Grid Container (`display: grid`)

| Properti | Contoh Nilai | Fungsi Utama |
| --- | --- | --- |
| `grid-template-columns` | `repeat(3, 1fr)`, `260px 1fr`, `2fr 1fr` | Mendefinisikan jumlah dan lebar jalur kolom eksplisit |
| `grid-template-rows` | `64px 1fr auto`, `repeat(2, minmax(180px, auto))` | Mendefinisikan tinggi jalur baris eksplisit |
| `grid-auto-rows` | `minmax(180px, auto)` | Menentukan tinggi baris implisit (baris yang tercipta otomatis saat item bertambah) |
| `grid-auto-flow` | `row` (default), `column`, `dense` | Mengatur cara pengisian sel; `dense` menutup celah kosong pada Bento Grid |
| `grid-template-areas` | `"nav nav" "side main"` | Memetakan layout secara visual menggunakan nama area |
| `place-items` | `center`, `start stretch` | Shorthand untuk `align-items` dan `justify-items` di dalam sel grid |
| `gap` | `1.5rem`, `24px 16px` | Jarak antar baris dan antar kolom grid |

### B. Properti pada Grid Item (Anak Langsung)

| Properti | Contoh Nilai | Fungsi Utama |
| --- | --- | --- |
| `grid-column` | `span 2`, `1 / 3`, `1 / -1` (`-1` = garis paling ujung kanan) | Mengatur rentang kolom (`1 / -1` membuat elemen full-width melintasi semua kolom) |
| `grid-row` | `span 2`, `1 / 4` | Mengatur rentang baris vertikal |
| `grid-area` | `sidebar`, `topbar`, `main` | Menempatkan elemen ke nama area yang didefinisikan di `grid-template-areas` |
| `place-self` | `center`, `end start` | Mengatur perataan satu item di dalam sel grid miliknya sendiri |

> **Perbedaan `auto-fit` vs `auto-fill`**: Saat jumlah kartu sedikit (misalnya baru ada 2 kartu di layar lebar), `auto-fit` melipat track kosong menjadi `0px` sehingga ke-2 kartu melebar memenuhi baris. Sebaliknya, `auto-fill` tetap mempertahankan slot kolom kosong sehingga kartu tetap berukuran sempit di sisi kiri.

---

## 4. Pola Layout Copy-Paste Siap Pakai

### Pola 1: Navbar 3 Area + Ikon Anti-Gepeng

```css
.navbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1.25rem;
}

.avatar-icon {
  width: 40px;
  height: 40px;
  flex-shrink: 0; /* Mencegah ikon bulat tergencet saat teks di sebelahnya panjang */
}
```

### Pola 2: Auto-Responsive Card Grid + Rata Bawah CTA

```css
.auto-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(min(100%, 250px), 1fr));
  gap: 1.5rem;
}

.card {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.card-cta {
  margin-top: auto;
}
```

### Pola 3: Sticky Footer Halaman Penuh (`100vh`)

```css
body {
  min-height: 100vh;
  display: grid;
  grid-template-rows: auto 1fr auto; /* Header sesuai isi, Main mengisi sisa layar, Footer selalu di bawah */
}
```

---

## 5. Checklist Debugging & Tips Chrome DevTools

- [ ] **Nyalakan Badge `flex` / `grid`**: Di tab *Elements* Chrome DevTools, klik pill kecil bertuliskan `flex` atau `grid` di sebelah tag HTML untuk melihat garis track, nomor garis (`1`, `2`, `-1`), dan arsiran `gap` langsung di layar.
- [ ] **Gunakan Panel Layout DevTools**: Buka sub-tab **Layout** di DevTools untuk mencentang *Show line numbers*, *Show track sizes*, dan *Show area names* secara bersamaan.
- [ ] **Cek Masalah Overflow `1fr`**: Jika ada blok kode `<pre>` atau teks URL panjang yang membuat kolom `1fr` membengkak melewati batas layar, tambahkan `min-width: 0;` pada elemen grid/flex item tersebut.
- [ ] **Matikan `span 2` di Layar Mobile**: Jika Bento Grid memiliki `grid-column: span 2`, pastikan aturan tersebut hanya aktif di dalam `@media (min-width: 640px)` agar layar mobile `375px` tetap murni 1 kolom.

---

[← Kembali ke Daftar Resources](./README.md)
