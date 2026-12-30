# Cheatsheet — Bootstrap 5 vs Tailwind CSS Quick Map

Kamus pemetaan langsung (*side-by-side translation*) dari CSS Murni ke **Bootstrap 5.3** dan **Tailwind CSS**, lengkap dengan referensi breakpoint, komponen interaktif, dan panduan memilih framework.

---

## 1. Perbandingan Breakpoints Responsif (Mobile-First)

Kedua framework menggunakan pendekatan **Mobile-First** (`min-width`): gaya tanpa awalan berlaku untuk mobile terkecil ke atas, lalu di-override di layar yang lebih lebar.

| Ukuran Perangkat | Bootstrap 5 Infix | Ambang Bootstrap | Tailwind Prefix | Ambang Tailwind |
| --- | --- | --- | --- | --- |
| Mobile Kecil (Default) | *(tanpa infix)*, mis. `col-12` | `0px+` | *(tanpa prefix)*, mis. `grid-cols-1` | `0px+` |
| Mobile Lanskap / Phablet | `sm` (`col-sm-6`) | `>= 576px` | `sm:` (`sm:grid-cols-2`) | `>= 640px` |
| Tablet | `md` (`col-md-6`) | `>= 768px` | `md:` (`md:grid-cols-2`) | `>= 768px` |
| Laptop | `lg` (`col-lg-4`) | `>= 992px` | `lg:` (`lg:grid-cols-3`) | `>= 1024px` |
| Desktop Monitor | `xl` (`col-xl-3`) | `>= 1200px` | `xl:` (`xl:grid-cols-4`) | `>= 1280px` |
| Monitor Lebar | `xxl` | `>= 1400px` | `2xl:` | `>= 1536px` |

---

## 2. Kamus Terjemahan Class: CSS Murni ↔ Bootstrap 5 ↔ Tailwind CSS

| Kebutuhan Styling | Properti CSS Murni | Class Bootstrap 5 | Class Tailwind CSS |
| --- | --- | --- | --- |
| Container terpusat | `max-width: ...; margin: 0 auto` | `container` | `mx-auto max-w-6xl px-4` |
| Flexbox sebaris rata tengah | `display: flex; align-items: center; justify-content: space-between` | `d-flex align-items-center justify-content-between` | `flex items-center justify-between` |
| Flex kolom tinggi penuh | `display: flex; flex-direction: column; height: 100%` | `d-flex flex-column h-100` | `flex h-full flex-col` |
| Dorong elemen ke dasar kartu | `margin-top: auto` | `mt-auto` | `mt-auto` |
| Grid 1 → 2 → 3 kolom | `display: grid; gap: 1.5rem` | `row g-4` > `col-12 col-md-6 col-lg-4` | `grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3` |
| Padding kiri-kanan & atas-bawah | `padding: 0.5rem 1rem` | `px-3 py-2` | `px-4 py-2` |
| Margin bawah `24px` | `margin-bottom: 1.5rem` | `mb-4` | `mb-6` *(skala Tailwind: 1 unit = 4px / 0.25rem)* |
| Font tebal & ukuran besar | `font-weight: 700; font-size: 1.5rem` | `fw-bold fs-4` | `text-2xl font-bold` |
| Teks sekunder redup | `color: #64748b` | `text-secondary` / `text-body-secondary` | `text-slate-600` |
| Sudut membulat & bayangan | `border-radius: 16px; box-shadow: ...` | `rounded-4 shadow-sm` | `rounded-2xl shadow-sm` |
| Pill bulat penuh | `border-radius: 9999px` | `rounded-pill` | `rounded-full` |
| Sembunyikan di HP, tampil di Tablet+ | `display: none` → `block` | `d-none d-md-block` | `hidden md:block` |
| Sticky di puncak layar | `position: sticky; top: 0` | `sticky-top` | `sticky top-0 z-40` |
| Gambar responsif | `max-width: 100%; height: auto` | `img-fluid` | `max-w-full h-auto` |

---

## 3. Starter Boilerplate Copy-Paste

### A. Starter CDN Bootstrap 5.3 (CSS + JS Bundle)

```html
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Judul Halaman — Bootstrap 5</title>
    <link
      href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
      rel="stylesheet"
    />
  </head>
  <body>
    <!-- Konten Bootstrap (.container > .row > .col-*) -->

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
  </body>
</html>
```

### B. Atribut Pemicu Komponen Interaktif Bootstrap 5 JS

| Komponen | Atribut pada Tombol Pemicu | Syarat pada Elemen Target |
| --- | --- | --- |
| **Collapse (Navbar)** | `data-bs-toggle="collapse" data-bs-target="#navUtama"` | `<div class="collapse navbar-collapse" id="navUtama">` |
| **Offcanvas Drawer** | `data-bs-toggle="offcanvas" data-bs-target="#menuSamping"` | `<div class="offcanvas offcanvas-end" id="menuSamping">` |
| **Modal Dialog** | `data-bs-toggle="modal" data-bs-target="#modalDaftar"` | `<div class="modal fade" id="modalDaftar" tabindex="-1">` |
| **Accordion** | `data-bs-toggle="collapse" data-bs-target="#panelSatu"` | `<div id="panelSatu" class="accordion-collapse collapse" data-bs-parent="#accInduk">` |

### C. Starter Play CDN Tailwind CSS (Khusus Belajar & Prototyping Cepat)

```html
<script src="https://cdn.tailwindcss.com"></script>
<script>
  tailwind.config = {
    theme: {
      extend: {
        colors: {
          primary: "#2563eb",
        },
      },
    },
  };
</script>
```

---

## 4. Aturan Praktik Terbaik & Tips Debugging DevTools

1. **Pahami Skala Angka Berbeda**: Di **Tailwind**, angka spacing linear `1 = 4px` (`p-4 = 16px`, `p-6 = 24px`, `p-8 = 32px`). Di **Bootstrap**, skala `0–5` bersifat non-linear (`p-2 = 8px`, `p-3 = 16px`, `p-4 = 24px`, `p-5 = 48px`).
2. **Jangan Campur Kedua Framework**: Memuat Bootstrap dan Tailwind dalam satu halaman akan memicu tabrakan CSS Reset dan class `.container` / `.collapse`.
3. **Debugging Class Panjang di DevTools**: Di panel **Styles** Chrome DevTools, gunakan kotak input **Filter** (ketik misalnya `padding` atau `grid`) untuk langsung menemukan utility class mana yang sedang mengatur properti tersebut pada elemen terpilih!

---

[← Kembali ke Daftar Resource](./README.md)
