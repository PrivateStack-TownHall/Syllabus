# Cheatsheet — CSS Box Model, Spacing & Shadow

Referensi praktis untuk mengendalikan perhitungan ukuran kotak CSS, shorthand `margin`/`padding`, aturan *margin collapse*, skala jarak 8px, `border-radius`, hingga racikan `box-shadow` modern.

---

## 1. Reset Wajib & Perbandingan `box-sizing`

Selalu letakkan blok reset ini di baris paling awal setiap file CSS:

```css
*,
*::before,
*::after {
  box-sizing: border-box;
}
```

| Mode `box-sizing` | Rumus Lebar Aktual di Layar | Jika `width: 300px; padding: 20px; border: 2px` | Risiko & Kegunaan |
| --- | --- | --- | --- |
| `content-box` *(default lama)* | `width + padding kiri/kanan + border kiri/kanan` | **`344px`** (membengkak keluar) | Mudah membuat layout `100%` bocor/overflow |
| `border-box` *(standar modern)* | **Terkunci tepat sebesar `width`** (area konten otomatis menyesuaikan) | **`300px`** (konten di dalam `256px`) | Ukuran kartu, grid, dan input `width: 100%` selalu akurat |

---

## 2. Referensi Shorthand & Logical Properties (`margin` / `padding`)

### A. Shorthand Searah Jarum Jam (*Top → Right → Bottom → Left*)

| Jumlah Nilai | Contoh Sintaks | Arti Sisi yang Diatur |
| --- | --- | --- |
| **1 Nilai** | `padding: 24px;` | Atas `24px`, Kanan `24px`, Bawah `24px`, Kiri `24px` |
| **2 Nilai** | `padding: 12px 24px;` | Atas-Bawah `12px`, Kiri-Kanan `24px` |
| **3 Nilai** | `padding: 12px 24px 32px;` | Atas `12px`, Kiri-Kanan `24px`, Bawah `32px` |
| **4 Nilai** | `padding: 8px 16px 24px 12px;` | Atas `8px`, Kanan `16px`, Bawah `24px`, Kiri `12px` |

### B. Logical Properties Modern (Sangat Direkomendasikan)

| Logical Property | Setara Fisik (Teks Kiri-ke-Kanan) | Contoh Penggunaan Umum |
| --- | --- | --- |
| `margin-inline: auto;` | `margin-left: auto; margin-right: auto;` | Memusatkan container ber-`max-width` di tengah layar |
| `padding-inline: 20px;` | `padding-left: 20px; padding-right: 20px;` | Jarak aman kiri-kanan container dari tepi layar HP |
| `padding-block: 64px;` | `padding-top: 64px; padding-bottom: 64px;` | Ruang napas vertikal atas-bawah sebuah `<section>` |

---

## 3. Panduan Cepat: Kapan Pakai `padding` vs `margin`?

| Pertanyaan Desain | Gunakan Properti |
| --- | --- |
| Ingin memperluas area klik sebuah tombol atau badge? | **`padding`** |
| Ingin warna background atau garis border komponen tidak menempel ke teks? | **`padding`** |
| Ingin memberi jarak kosong di luar kartu terhadap kartu atau section lain? | **`margin`** (atau **`gap`** pada Flex/Grid) |
| Ingin memusatkan kotak blok ber-`max-width` secara horizontal? | **`margin-inline: auto`** |

> **Catatan Margin Collapse**: Dua margin **vertikal** yang bersentuhan langsung (misalnya `margin-bottom: 32px` bertemu `margin-top: 16px`) tidak dijumlahkan menjadi `48px`, melainkan melebur menjadi nilai terbesar (`32px`). Margin horizontal (kiri-kanan) **tidak pernah** mengalami collapse, dan padding juga **tidak pernah** collapse.

---

## 4. Skala Spacing 8px, Radius & Resep Elevasi `box-shadow`

### A. Skala Spacing Standar UI (8px Grid + Half-Step 4px)

| Token | Ukuran `px` | Ukuran `rem` | Pemakaian Ideal |
| --- | --- | --- | --- |
| `--space-1` | `4px` | `0.25rem` | Jarak mikro antara ikon kecil dan label badge |
| `--space-2` | `8px` | `0.5rem` | Jarak judul ke metadata atau antar pill tag |
| `--space-3` | `12px` | `0.75rem` | Padding vertikal input form & tombol standar |
| `--space-4` | `16px` | `1rem` | Jarak standar antar paragraf atau elemen dalam kartu |
| `--space-6` | `24px` | `1.5rem` | Padding dalam kartu komponen standar |
| `--space-8` | `32px` | `2rem` | Padding kartu besar (pricing/modal) atau jarak antar grup |
| `--space-12` | `48px` | `3rem` | Jarak pemisah antar sub-section |
| `--space-16` | `64px` | `4rem` | Padding vertikal utama antar `<section>` halaman |

### B. Resep Copy-Paste Border Radius & Soft Shadows

```css
:root {
  /* Radius Tokens */
  --radius-sm: 8px;      /* Input, tombol kecil */
  --radius-md: 12px;     /* Tombol CTA, callout alert */
  --radius-lg: 16px;     /* Kartu standar */
  --radius-xl: 20px;     /* Pricing card / modal */
  --radius-pill: 9999px; /* Pill badge & avatar bulat */

  /* Multi-layer Soft Elevation Tokens */
  --shadow-sm: 0 1px 2px rgb(15 23 42 / 0.05);
  --shadow-md:
    0 2px 4px -1px rgb(15 23 42 / 0.04),
    0 8px 20px -2px rgb(15 23 42 / 0.07);
  --shadow-lg:
    0 6px 12px -2px rgb(15 23 42 / 0.06),
    0 20px 36px -8px rgb(15 23 42 / 0.12);
}

/* Rumus Optical Concentric Radius: Outer Radius = Inner Radius + Padding */
.image-card {
  border-radius: 16px; /* Outer: 16px */
  padding: 8px;        /* Padding: 8px */
}

.image-card img {
  border-radius: 8px;  /* Inner: 16px - 8px = 8px (lengkungan sejajar sempurna!) */
}
```

---

## 5. Aturan Kenyamanan Sentuh & Tips Debugging DevTools

1. **Standar Target Sentuh (`44px × 44px`)**: Pastikan tombol, link aksi, dan kontrol input memiliki tinggi total minimal `44px` (melalui kombinasi `padding` dan `line-height`, atau `min-height: 44px`) agar mudah ditekan jari di layar ponsel.
2. **Membaca Warna Overlay Inspect Chrome DevTools**:
   - **Biru Muda** = Area *Content*
   - **Hijau** = Area *Padding*
   - **Kuning Kecokelatan** = Area *Border*
   - **Oranye** = Area *Margin*
3. **Edit Langsung Angka di Diagram Box Model**: Buka sub-tab **Computed** di DevTools, lalu klik dua kali angka mana pun di dalam diagram kotak persegi untuk menguji perubahan `padding`, `border`, atau `margin` secara langsung di layar!

---

[← Kembali ke Daftar Resource](./README.md)
