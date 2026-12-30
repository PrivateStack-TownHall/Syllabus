# Assignment 4 - Komparasi dan Mini Landing Page Modern dengan Tailwind CSS

## Gambaran Tugas

Pada tugas penutup modul framework ini, kamu akan membangun **Mini Landing Page Produk SaaS Modern** secara utuh menggunakan **Tailwind CSS**, sekaligus menuliskan dokumen refleksi teknis `notes.md` yang merangkum perbandingan pengalaman nyatamu setelah mempraktikkan langsung Bootstrap 5 dan Tailwind CSS.

Landing page ini dirancang sebagai pemanasan langsung menuju modul *Study Case* berikutnya: memadukan Sticky Navbar transparan (*backdrop blur*), Hero dengan kartu pratinjau antarmuka (*UI mockup card*), 3 Pricing Cards berhierarki tajam, serta Footer 4 Kolom responsif.

## Prasyarat & Struktur Folder

Siapkan struktur folder proyek berikut (perhatikan adanya file `notes.md` selain `index.html`):

```txt
assignment-4-tailwind-landing-komparasi/
├── index.html
├── notes.md
└── images/
```

## Langkah Pengerjaan

1. **Langkah 1 — Konfigurasi Tema Brand & Tipografi di `index.html`**: Muat pasangan Google Fonts modern, pasang Tailwind CSS Play CDN beserta `tailwind.config` kustom (warna utama, warna aksen, dan font sans), serta aktifkan `class="scroll-smooth"` pada elemen `<html>`.
2. **Langkah 2 — Bangun Section 1: Sticky Navbar**: Buat header `sticky top-0 z-50 border-b border-slate-200/80 bg-white/85 backdrop-blur-md` dengan logo produk SaaS, link navigasi anchor (`#fitur`, `#harga`, `#kontak`) ber-`scroll-mt-20` pada tiap section tujuan, serta tombol aksi *Masuk* dan *Coba Gratis*.
3. **Langkah 3 — Bangun Section 2: Hero + Kartu Mockup UI**: Susun Hero modern (1 kolom terpusat atau split 2 kolom di `lg:`) yang menampilkan headline kuat, subjudul, 2 CTA button, serta **UI Mockup Card** yang dibangun murni dengan elemen HTML + Tailwind (misalnya kartu simulasi metrik analitik dengan titik jendela merah-kuning-hijau, bar progres, dan badge pertumbuhan `+28%`).
4. **Langkah 4 — Bangun Section 3 & 4: 3 Pricing Cards + Footer 4 Kolom**:
   - **Pricing Section**: 3 tier paket (*Starter, Growth — Paling Populer, Scale*) dalam `grid-cols-1 lg:grid-cols-3`, di mana paket tengah disorot dengan `ring-2 ring-brand-600 shadow-xl` dan pill badge di puncaknya.
   - **Footer 4 Kolom**: menggunakan `grid-cols-1 gap-8 sm:grid-cols-2 lg:grid-cols-4` berisi kolom profil brand, produk, sumber daya, dan legal/sosial media.
5. **Langkah 5 — Tulis Analisis Komparasi di `notes.md`**: Buat file `notes.md` berisi **5 poin perbandingan konkret** berdasarkan pengalaman pribadimu mengerjakan Tugas 1–3 (Bootstrap) vs Tugas 2 & 4 (Tailwind): kecepatan awal pembuatan komponen, kemudahan kustomisasi desain unik, keterbacaan HTML, penanganan komponen interaktif JS, dan kapan kamu akan memilih masing-masing framework.

## Spesifikasi Elemen & Panduan Kode

| Section / Dokumen | Spesifikasi Wajib Tailwind CSS | Target Kualitas |
| --- | --- | --- |
| **1. Sticky Navbar** | `sticky top-0 z-50 backdrop-blur-md` + anchor links | Tetap tajam saat di-scroll, nyaman di mobile & desktop |
| **2. Hero + UI Mockup** | Headline `text-4xl sm:text-5xl font-extrabold` + kartu pratinjau UI | Visual produk SaaS terasa nyata & modern |
| **3. 3 Pricing Cards** | `grid-cols-1 lg:grid-cols-3` + `ring-2` pada paket unggulan | Hierarki paket populer langsung menonjol & tombol sejajar |
| **4. Footer 4 Kolom** | `grid-cols-1 sm:grid-cols-2 lg:grid-cols-4` | Transisi kolom 1 → 2 → 4 mulus sesuai lebar viewport |
| **5. File `notes.md`** | Minimal 5 aspek perbandingan Bootstrap 5 vs Tailwind CSS | Ditulis dengan bahasa sendiri disertai contoh class nyata |

**Contoh Pola Kartu Mockup UI & Paket Unggulan dengan Tailwind CSS:**

```html
<!-- Contoh Ringkas UI Mockup Card Murni Tailwind -->
<div class="rounded-2xl border border-slate-200 bg-white p-5 shadow-xl">
  <div class="flex items-center gap-2 border-b border-slate-100 pb-3">
    <span class="h-3 w-3 rounded-full bg-rose-400"></span>
    <span class="h-3 w-3 rounded-full bg-amber-400"></span>
    <span class="h-3 w-3 rounded-full bg-emerald-400"></span>
    <span class="ml-2 text-xs font-medium text-slate-400">analytics.pulse.app</span>
  </div>
  <div class="mt-4 grid grid-cols-2 gap-4">
    <div class="rounded-xl bg-slate-50 p-4">
      <p class="text-xs font-medium text-slate-500">Konversi Mingguan</p>
      <p class="mt-1 text-2xl font-extrabold text-slate-900">4.82%</p>
      <span class="text-xs font-semibold text-emerald-600">↑ +14.2% minggu ini</span>
    </div>
    <div class="rounded-xl bg-slate-50 p-4">
      <p class="text-xs font-medium text-slate-500">Waktu Muat Rata-Rata</p>
      <p class="mt-1 text-2xl font-extrabold text-slate-900">0.6s</p>
      <span class="text-xs font-semibold text-brand-600">Skor Core Web Vitals A</span>
    </div>
  </div>
</div>
```

## Panduan Pengujian Mandiri

1. **Uji Rentang Layar Penuh (`375px` → `768px` → `1024px` → `1440px`)**: Geser lebar responsif di Chrome DevTools secara perlahan; pastikan seluruh 4 section (termasuk UI Mockup Card dan Footer 4 kolom) menyesuaikan lebar tanpa ada teks pecah atau horizontal scrollbar.
2. **Uji Anchor Scroll dengan Sticky Header**: Klik tautan `#harga` di Navbar; pastikan berkat `scroll-smooth` dan `scroll-mt-20` pada section tujuan, judul section Harga tidak tertutup oleh Sticky Navbar!
3. **Audit Lighthouse Accessibility**: Pastikan rasio kontras warna teks (terutama teks sekunder seperti `text-slate-600`, hindari `text-slate-300` di atas putih!) meraih skor Accessibility `>= 95`.

## Checklist Pengumpulan

- [ ] Landing page Tailwind CSS lengkap memiliki 4 section: Sticky Navbar, Hero + UI Mockup Card, 3 Pricing Cards, dan Footer 4 Kolom
- [ ] Paket rekomendasi pada Pricing Section disorot secara visual dan tombol di ketiga paket sejajar rapi
- [ ] Navigasi anchor meluncur mulus (`scroll-smooth`) tanpa membuat judul section tertutup sticky header (`scroll-mt-*`)
- [ ] Responsif penuh dari `375px` hingga `1440px` dan lolos audit kontras warna
- [ ] Menyertakan file `notes.md` berisi minimal 5 poin refleksi perbandingan Bootstrap 5 vs Tailwind CSS

---

[← Kembali ke Daftar Assignment](../README.md)
