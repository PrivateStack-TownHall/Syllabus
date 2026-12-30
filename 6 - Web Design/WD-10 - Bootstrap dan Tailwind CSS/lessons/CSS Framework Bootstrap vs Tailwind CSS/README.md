# CSS Framework: Bootstrap 5 dan Tailwind CSS

## Tujuan Pembelajaran

- Memahami perbedaan filosofi arsitektur antara framework **Component-Based (Bootstrap 5)** dan **Utility-First (Tailwind CSS)**.
- Mampu menyusun tata letak responsif serta komponen interaktif cepat menggunakan sistem Grid 12-kolom & komponen JS Bootstrap 5 maupun class utilitas responsif Tailwind CSS.
- Mampu mengevaluasi trade-off teknis dan visual untuk memilih kapan memakai Vanilla CSS, Bootstrap 5, atau Tailwind CSS pada proyek nyata.

## Gambaran & Alur Konsep

Setelah menguasai fondasi CSS murni (Box Model, Flexbox, CSS Grid, Media Queries, dan Design Tokens), kamu akan menyadari bahwa menulis ulang reset, grid, tombol, dan utilitas spacing dari nol di setiap proyek baru memakan banyak waktu. **CSS Framework** hadir untuk menstandarkan dan mempercepat alur kerja tersebut melalui dua pendekatan utama di industri:

```mermaid
flowchart LR
    BASE["Fondasi CSS Murni (WD-01 s.d. WD-09)"] --> BS["Bootstrap 5 — Component-Based (.navbar, .card, .modal + 12-Col Grid)"]
    BASE --> TW["Tailwind CSS — Utility-First (flex, grid-cols-3, p-6, md:, hover:)"]
    BS --> GOAL["Kecepatan Prototyping & Konsistensi Tim"]
    TW --> GOAL
```

Memahami CSS murni terlebih dahulu adalah kunci: setiap class di Bootstrap maupun Tailwind hanyalah pembungkus dari properti CSS standar yang sudah kamu pelajari sebelumnya.

## Pembahasan Materi Inti

### 1. Bootstrap 5: Pendekatan Berbasis Komponen & Grid 12 Kolom

**Bootstrap 5** menyediakan komponen antarmuka utuh siap pakai (`.btn`, `.card`, `.navbar`, `.accordion`, `.modal`, `.offcanvas`) lengkap dengan script perilaku interaktif berbasis atribut `data-bs-toggle` dan `data-bs-target` tanpa perlu menulis JavaScript manual.

Sistem tata letak Bootstrap bertumpu pada hierarki ketat **`.container` → `.row` → `.col-*`** yang membagi lebar baris menjadi **12 bagian kolom**:
- `.col-12` berarti mengambil 12/12 lebar penuh (1 kolom di mobile).
- `.col-md-6` berarti mengambil 6/12 lebar (2 kolom sejajar mulai layar `>= 768px`).
- `.col-lg-4` berarti mengambil 4/12 lebar (3 kolom sejajar mulai layar `>= 992px`).
- Gunakan class gutter seperti `.g-4` pada `.row` untuk jarak antar kolom/baris, serta `.h-100` pada `.card` agar tinggi seluruh kartu dalam satu baris sama rata.

```html
<!-- Hierarki Grid 12-Kolom Bootstrap 5 -->
<div class="container py-5">
  <div class="row g-4">
    <div class="col-12 col-md-6 col-lg-4">
      <div class="card h-100 shadow-sm border-0">
        <div class="card-body d-flex flex-column">
          <h3 class="h5 card-title fw-bold">Analitik Cepat</h3>
          <p class="card-text text-secondary">Pantau performa kampanye harian secara langsung.</p>
          <a href="#detail" class="btn btn-primary mt-auto align-self-start">Buka Laporan</a>
        </div>
      </div>
    </div>
  </div>
</div>
```

### 2. Tailwind CSS: Pendekatan Utility-First & Kustomisasi Tanpa Melawan Framework

Berbeda dengan Bootstrap yang memberikan komponen jadi seperti `.card`, **Tailwind CSS** menyediakan blok bangunan atomik satu-fungsi (*utility classes*) seperti `flex`, `items-center`, `rounded-2xl`, `bg-slate-900`, `px-5`, `py-3`, yang langsung dirangkai di atribut `class` HTML untuk menciptakan desain yang **100% unik (*bespoke*)** tanpa terlihat generik.

Keunggulan utama Tailwind CSS:
1. **Mobile-First & State Variants Langsung di HTML**: awalan `sm:` (`640px`), `md:` (`768px`), `lg:` (`1024px`), serta state `hover:`, `focus-visible:`, dan `dark:` ditulis konsisten (contoh: `grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3`).
2. **Ukuran File Produksi Sangat Kecil**: pada tahap build produksi, Tailwind memindai file proyek dan hanya menyertakan class CSS yang benar-benar tertulis di kode HTML/komponenmu.
3. **Kustomisasi Tema Mudah**: warna brand, keluarga font, dan skala ukuran dapat diperluas melalui konfigurasi tema (`tailwind.config`).

### 3. Matriks Pemilihan: Kapan Memakai Bootstrap, Tailwind, atau CSS Murni?

| Kriteria Proyek | Bootstrap 5 | Tailwind CSS | Vanilla CSS + Variables |
| --- | --- | --- | --- |
| Dashboard admin internal / prototipe cepat tanpa desainer UI khusus | **Sangat Tepat** | Bisa (butuh merakit komponen) | Kurang efisien waktu |
| Produk konsumen / SaaS / Landing page dengan identitas visual unik | Sering tampak generik & banyak override | **Sangat Tepat** | Tepat untuk skala kecil |
| Kebutuhan komponen JS instan (Modal, Accordion, Offcanvas) via HTML saja | **Unggul bawaan** | Perlu library tambahan / JS sendiri | Perlu HTML `<details>` / `<dialog>` + JS |
| Proyek belajar konsep dasar atau website statis sangat ringan tanpa dependensi | Terlalu berat jika hanya butuh sedikit gaya | Cocok via build CLI | **Sangat Tepat (0 dependensi)** |

**Aturan Penting**: jangan pernah mencampur Bootstrap CSS dan Tailwind CSS di dalam satu dokumen HTML yang sama karena keduanya memiliki CSS Reset (*Reboot* vs *Preflight*) serta nama class seperti `.container` atau `.collapse` yang akan saling bertabrakan!

## Contoh Implementasi Lengkap

Berikut perbandingan implementasi satu komponen **Feature Card Responsif** menggunakan **Tailwind CSS** (melalui Play CDN untuk latihan cepat beserta kustomisasi tema warna brand):

```html
<!-- index.html (Contoh Tailwind CSS dengan Konfigurasi Tema Brand) -->
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title> CloudPulse — Utility-First UI</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script>
      tailwind.config = {
        theme: {
          extend: {
            colors: {
              brand: {
                50: "#eff6ff",
                600: "#2563eb",
                700: "#1d4ed8",
              },
            },
          },
        },
      };
    </script>
  </head>
  <body class="bg-slate-50 text-slate-900 antialiased">
    <section class="mx-auto max-w-6xl px-5 py-16">
      <div class="max-w-2xl">
        <span class="inline-block rounded-full bg-brand-50 px-3 py-1 text-xs font-bold uppercase tracking-wider text-brand-700">
          Arsitektur Modern
        </span>
        <h1 class="mt-3 text-3xl font-extrabold tracking-tight sm:text-4xl">
          Bangun Antarmuka Kustom Lebih Cepat Tanpa Konflik CSS
        </h1>
      </div>

      <div class="mt-10 grid grid-cols-1 gap-6 md:grid-cols-3">
        <article class="flex flex-col rounded-2xl border border-slate-200 bg-white p-6 shadow-sm transition hover:-translate-y-1 hover:shadow-md">
          <h2 class="text-lg font-bold">Skala Desain Konsisten</h2>
          <p class="mt-2 text-sm leading-relaxed text-slate-600">
            Seluruh jarak, warna, dan bayangan mengikuti token terukur secara otomatis.
          </p>
          <a
            href="#pelajari"
            class="mt-auto pt-6 text-sm font-semibold text-brand-600 hover:text-brand-700 focus-visible:outline focus-visible:outline-2 focus-visible:outline-brand-600"
          >
            Pelajari Fitur →
          </a>
        </article>
      </div>
    </section>
  </body>
</html>
```

## Kesalahan Umum & Solusinya

| Kesalahan Umum | Dampak yang Terjadi | Solusi yang Benar |
| --- | --- | --- |
| Menaruh `.col-md-4` langsung di dalam `.container` tanpa pembungkus `.row` pada Bootstrap | Kolom tidak berjejer horizontal dan padding gutter kiri-kanan meleset | Selalu patuhi urutan tiga lapis: `.container` > `.row` > `.col-*` |
| Memuat Bootstrap CSS tetapi lupa menyertakan `bootstrap.bundle.min.js` | Tombol Hamburger Navbar, Modal, dan Accordion mati saat diklik | Pasang script `bootstrap.bundle.min.js` sebelum penutup `</body>` |
| Mencampur link CDN Bootstrap dan script Tailwind di satu file HTML | Class `.collapse`, `.container`, dan ukuran heading saling merusak | Pilih **satu** framework saja untuk satu halaman/proyek |
| Menulis `md:grid-cols-1 grid-cols-3` terbalik di Tailwind | Di mobile malah 3 kolom sempit karena mengira prefix `md:` berarti `max-width` | Ingat Tailwind **Mobile-First**: tulis base mobile dulu (`grid-cols-1`), baru `md:grid-cols-3` |

## Checklist Pemahaman

- [ ] Saya dapat menjelaskan perbedaan filosofi Component-Based (Bootstrap) dan Utility-First (Tailwind CSS)
- [ ] Saya mampu menyusun layout responsif menggunakan sistem `.container > .row > .col-12.col-md-6.col-lg-4` di Bootstrap 5
- [ ] Saya mampu mengaktifkan komponen interaktif Bootstrap (Navbar/Offcanvas, Modal, Accordion) menggunakan atribut `data-bs-*`
- [ ] Saya mampu membangun tampilan responsif, state `hover:`/`focus-visible:`, dan kustomisasi warna menggunakan Tailwind CSS
- [ ] Saya memahami alasan tidak mencampur dua framework CSS dalam satu proyek yang sama

---

[← Kembali ke Daftar Lessons](../README.md)
