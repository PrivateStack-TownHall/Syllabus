# Cheatsheet — Pola Layout Kolom & CSS Positioning

Referensi cepat untuk memahami perilaku `display` dalam alur dokumen, memilih arsitektur kolom halaman, menguasai kelima nilai `position` CSS, serta menyusun lapisan `z-index` bebas konflik.

---

## 1. Perbandingan Nilai `display` Dasar

| Nilai `display` | Mulai Baris Baru? | Lebar Default | Bisa Diatur `width` & `height`? | Margin & Padding Vertikal | Contoh Elemen Bawaan |
| --- | :---: | --- | :---: | --- | --- |
| `block` | Ya | `100%` ruang induk | Ya | Berlaku penuh | `<div>`, `<section>`, `<p>`, `<h1>` |
| `inline` | Tidak | Selebar teks isi | **Tidak** (diabaikan) | Tidak mendorong baris vertikal | `<span>`, `<a>`, `<strong>`, `<em>` |
| `inline-block` | Tidak | Selebar isi | Ya | Berlaku penuh | Tombol/pill badge sebaris |
| `none` | — | `0` (hilang dari layar & layout) | — | — | Panel menu tertutup / modal tersembunyi |

---

## 2. Peta Pola Arsitektur Kolom Halaman

| Pola Kolom | Lebar Container | Resep CSS Modern | Kapan Dipilih? |
| --- | --- | --- | --- |
| **1 Kolom Fokus** | `max-width: 720px` | `margin-inline: auto; padding-inline: 20px` | Artikel baca, cerita studi kasus, halaman form login/checkout |
| **2 Kolom (Main + Sidebar)** | `max-width: 1140px` | `grid-template-columns: minmax(0, 1fr) 320px; gap: 32px` | Blog + widget, dokumentasi teknis, halaman detail + ringkasan |
| **Multi Kolom (3–4 Kolom)** | `max-width: 1200px` | `grid-template-columns: repeat(3, 1fr); gap: 24px` | Katalog produk, fitur layanan, portal berita, dan 4 kolom footer |

> **Catatan Sejarah Layout (`float` vs Modern Layout)**: Dahulu kolom dibuat memakai `float: left; width: 50%` yang mengharuskan trik `.clearfix::after { content: ""; display: table; clear: both; }` agar tinggi induk tidak kolaps menjadi `0px`. Saat ini gunakan **CSS Grid / Flexbox + `gap`** untuk seluruh struktur kolom, dan gunakan `float` hanya untuk huruf *drop-cap* di dalam paragraf!

---

## 3. Referensi Lengkap 5 Nilai CSS `position`

| Nilai `position` | Keluar dari Normal Flow? | Mengacu Koordinat (`top/right/bottom/left`) Ke Mana? | Menerima `z-index`? |
| --- | :---: | --- | :---: |
| **`static`** | Tidak | Mengabaikan semua koordinat (default browser) | Tidak |
| **`relative`** | Tidak (ruang asli tetap dijaga) | Bergeser dari posisi aslinya sendiri + **menjadi anchor bagi anak `absolute`** | Ya |
| **`absolute`** | **Ya** (elemen lain merapat mengisi tempatnya) | Leluhur terdekat yang ber-`position` selain `static` (bila tidak ada: `<html>`) | Ya |
| **`fixed`** | **Ya** | Jendela viewport browser (diam di layar saat halaman di-scroll) | Ya |
| **`sticky`** | Tidak (sampai batas ambang tersentuh) | Mengalir di dalam kotak induknya; menempel saat mencapai `top` dan berhenti di batas bawah induk | Ya |

---

## 4. Pola Copy-Paste Siap Pakai

### Pola 1: Centered Container Responsif

```css
.container {
  width: 100%;
  max-width: 1140px;
  margin-inline: auto;
  padding-inline: 20px;
}
```

### Pola 2: Kartu Produk (`relative`) + Badge Pojok (`absolute`)

```css
.card-media {
  position: relative; /* Wajib dipasang di induk! */
  overflow: hidden;
  border-radius: 14px;
}

.card-badge {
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
```

### Pola 3: Layout 2 Kolom dengan Sticky Sidebar Anti-Gagal

```css
.two-col-layout {
  display: grid;
  grid-template-columns: minmax(0, 1fr) 320px;
  align-items: start; /* Mencegah aside meregang setinggi kolom kiri */
  gap: 32px;
}

.sticky-sidebar {
  position: sticky;
  top: 88px; /* Tinggi sticky navbar (64px) + ruang sela (24px) */
}
```

---

## 5. Skala `z-index` Standar & Checklist Debugging DevTools

Gunakan token skala `z-index` kelipatan `10` di `:root` agar tidak pernah menulis `z-index: 99999`:

| Token Layer | Nilai | Komponen Pengguna |
| --- | :---: | --- |
| `--z-base` | `1` | Elemen normal yang sedikit bertumpuk |
| `--z-card-overlay` | `10` | Badge diskon & tombol wishlist di dalam kartu |
| `--z-dropdown` | `20` | Menu dropdown lokal |
| `--z-floating` | `30` | Floating button *Back-to-Top* / tombol chat pojok |
| `--z-sticky-nav` | `40` | Sticky Header / Navbar utama halaman |
| `--z-modal` | `50` | Backdrop gelap & dialog Modal pop-up |

### Tiga Penyebab Utama `position: sticky` Tidak Jalan:
1. Lupa menuliskan ambang koordinat seperti `top: 0;` atau `top: 80px;`.
2. Salah satu elemen pembungkus di atasnya (`body`, `main`, atau `.wrapper`) memiliki `overflow: hidden`, `overflow: auto`, atau `overflow: scroll`.
3. Tinggi elemen `sticky` sudah sama tingginya dengan container induknya (lupa menambahkan `align-items: start` pada parent Flex/Grid!).

---

[← Kembali ke Daftar Resource](./README.md)
