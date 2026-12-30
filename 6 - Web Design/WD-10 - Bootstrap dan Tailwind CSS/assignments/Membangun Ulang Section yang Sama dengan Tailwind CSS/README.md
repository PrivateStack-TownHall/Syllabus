# Assignment 2 - Membangun Ulang Section yang Sama dengan Tailwind CSS

## Gambaran Tugas

Cara paling ampuh untuk benar-benar memahami perbedaan **Bootstrap 5** dan **Tailwind CSS** adalah membangun arsitektur halaman yang **sama persis** (Navbar, Split Hero Section, dan 3 Feature Cards) menggunakan pendekatan **Utility-First Tailwind CSS**, lalu membandingkan keleluasaan kustomisasi visualnya.

Pada tugas ini kamu tidak perlu menulis file `.css` terpisah sama sekali. Kamu akan merakit seluruh tampilan, responsivitas mobile-first (`md:`, `lg:`), warna kustom tema brand, transisi hover, serta focus ring langsung melalui utility classes Tailwind CSS.

## Prasyarat & Struktur Folder

Siapkan struktur folder proyek berikut (gunakan gambar produk/hero yang sama dengan Assignment 1 agar perbandingannya apel-ke-apel):

```txt
assignment-2-tailwind-hero-cards/
├── index.html
└── images/
    └── hero-dashboard.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Pasang Tailwind Play CDN & Kustomisasi Konfigurasi Tema**: Di dalam `<head>` `index.html`, muat Google Fonts (misalnya `Plus Jakarta Sans`), pasang `<script src="https://cdn.tailwindcss.com"></script>`, dan tambahkan blok konfigurasi `tailwind.config` untuk mendefinisikan palet warna `brand` unik pilihanmu (mis. nuansa *emerald*, *indigo*, atau *violet*) agar visualnya tampak lebih segar dan berbeda dari biru standar Bootstrap.
2. **Langkah 2 — Bangun Sticky Navbar dengan Utility Flexbox**: Buat `<header class="sticky top-0 z-40 border-b border-slate-200 bg-white/90 backdrop-blur">` berisi container `mx-auto flex max-w-6xl items-center justify-between px-5 py-4`. Sertakan juga menu responsif di layar mobile (boleh memakai tombol toggle singkat atau pola `<details>` rapi khusus mobile).
3. **Langkah 3 — Bangun Split Hero Section (`grid-cols-1 lg:grid-cols-2`)**: Susun section Hero dengan `grid grid-cols-1 items-center gap-10 lg:grid-cols-2`. Kolom kiri memuat pill badge aksen, judul `text-3xl font-extrabold tracking-tight sm:text-5xl`, paragraf `text-lg leading-relaxed text-slate-600`, dan 2 tombol aksi dengan efek `transition hover:-translate-y-0.5` serta `focus-visible:outline`. Kolom kanan menampilkan gambar `w-full rounded-2xl object-cover shadow-xl`.
4. **Langkah 4 — Bangun 3 Feature Cards (`grid-cols-1 md:grid-cols-2 lg:grid-cols-3`)**: Buat section fitur berisi 3 kartu `<article>` dengan `flex flex-col rounded-2xl border border-slate-200 bg-white p-7 shadow-sm transition duration-200 hover:-translate-y-1 hover:border-brand-600/40 hover:shadow-lg`.
5. **Langkah 5 — Sejajarkan CTA Kartu dengan `mt-auto`**: Di dalam tiap kartu, pastikan elemen link/tombol terakhir menggunakan `mt-auto pt-5` sehingga selalu rata di dasar kartu berapa pun panjang kalimat deskripsi di atasnya.

## Spesifikasi Elemen & Panduan Kode

| Komponen | Padanan di Bootstrap 5 (Tugas 1) | Utility Classes Tailwind CSS (Tugas 2) |
| --- | --- | --- |
| Container Halaman | `.container` | `mx-auto max-w-6xl px-5` |
| Grid Hero 2 Kolom | `.row.align-items-center` > `.col-lg-6` | `grid grid-cols-1 items-center gap-10 lg:grid-cols-2` |
| Grid 3 Kartu | `.row.g-4` > `.col-12.col-md-6.col-lg-4` | `grid grid-cols-1 gap-6 md:grid-cols-2 lg:grid-cols-3` |
| Kartu Tinggi Sama | `.card.h-100` + `.d-flex.flex-column` | `flex h-full flex-col rounded-2xl border bg-white p-7` |
| Dorong CTA ke Bawah | `.mt-auto` | `mt-auto` |
| State Interaktif | CSS komponen bawaan | `transition hover:-translate-y-1 hover:shadow-lg focus-visible:outline` |

**Contoh Kerangka Konfigurasi Tema & Kartu Tailwind CSS:**

```html
<script src="https://cdn.tailwindcss.com"></script>
<script>
  tailwind.config = {
    theme: {
      extend: {
        fontFamily: {
          sans: ['"Plus Jakarta Sans"', "system-ui", "sans-serif"],
        },
        colors: {
          brand: {
            50: "#ecfdf5",
            600: "#059669",
            700: "#047857",
          },
        },
      },
    },
  };
</script>
```

```html
<article class="flex h-full flex-col rounded-2xl border border-slate-200 bg-white p-7 shadow-sm transition duration-200 hover:-translate-y-1 hover:shadow-md">
  <span class="inline-flex w-fit rounded-full bg-brand-50 px-3 py-1 text-xs font-bold text-brand-700">
    Real-Time
  </span>
  <h3 class="mt-4 text-xl font-bold text-slate-900">Sinkronisasi Lintas Tim</h3>
  <p class="mt-2 text-slate-600 leading-relaxed">
    Seluruh pembaruan komponen langsung tersinkron ke perangkat rekan setim dalam hitungan milidetik.
  </p>
  <a
    href="#fitur-1"
    class="mt-auto inline-flex items-center gap-1 pt-6 font-semibold text-brand-600 hover:text-brand-700 focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-brand-600"
  >
    Pelajari Fitur <span aria-hidden="true">→</span>
  </a>
</article>
```

## Panduan Pengujian Mandiri

1. **Bandingkan Berdampingan dengan Hasil Assignment 1**: Buka tab browser Assignment 1 (Bootstrap) dan Assignment 2 (Tailwind) berdampingan. Amati bagaimana kustomisasi palet warna, radius `rounded-2xl`, backdrop blur, dan micro-interaction `hover:-translate-y-1` memberikan karakter visual yang jauh lebih khas.
2. **Uji Responsivitas Mobile-First**: Uji pada lebar `375px` (1 kolom), `768px` (kartu 2 kolom), dan `1280px` (hero 2 kolom & kartu 3 kolom); pastikan nol horizontal overflow.
3. **Pastikan Nol Konflik Framework**: Pastikan tidak ada link CDN Bootstrap di dalam file Tailwind ini dan tidak ada file CSS kustom tambahan yang tidak diperlukan.

## Checklist Pengumpulan

- [ ] Membangun ulang struktur lengkap Navbar, Split Hero, dan 3 Feature Cards murni menggunakan Tailwind CSS
- [ ] Menyertakan kustomisasi `tailwind.config` (palet warna `brand` dan/atau `fontFamily`) sehingga tampilan tidak terlihat generik
- [ ] Menerapkan prefix responsif mobile-first (`sm:`, `md:`, `lg:`) dengan transisi 1 → 2 → 3 kolom yang mulus
- [ ] Seluruh tombol, link, dan kartu memiliki state `hover:` dan `focus-visible:` yang jelas
- [ ] Ketiga kartu memiliki tinggi kotak seragam dan CTA bagian bawah rata menggunakan `mt-auto`

---

[← Kembali ke Daftar Assignment](../README.md)
