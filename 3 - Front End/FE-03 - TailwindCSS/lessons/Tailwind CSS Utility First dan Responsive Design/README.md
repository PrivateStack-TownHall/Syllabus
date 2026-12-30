# Tailwind CSS Utility-First & Responsive Design

## Tujuan Pembelajaran

Setelah mempelajari materi ini, kamu diharapkan mampu:

- Mengonfigurasi Tailwind CSS pada proyek React berbasis Vite serta memahami cara kerja *content scanning* untuk menghasilkan bundle CSS produksi yang kecil.
- Menerapkan paradigma *utility-first CSS* untuk menata spacing, tipografi, warna, border, dan bayangan langsung pada komponen JSX tanpa konflik nama class global.
- Membangun tata letak responsif *mobile-first* menggunakan Flexbox, CSS Grid, dan prefix breakpoint (`sm:`, `md:`, `lg:`, `xl:`).
- Mengimplementasikan variasi state interaktif (`hover:`, `focus-visible:`, `active:`, `disabled:`, serta `group-hover:`) yang aksesibel dan konsisten.

---

## Gambaran & Alur Konsep

Pada CSS konvensional, setiap komponen baru menuntut pembuatan nama class baru (seperti `.product-card-wrapper-header`) di file `.css` terpisah yang rawan bertabrakan secara global. **Tailwind CSS** membalik pendekatan tersebut: kamu merakit antarmuka langsung dari *atomic utility classes* berukuran kecil (`flex`, `items-center`, `p-4`, `rounded-xl`), lalu memanfaatkan **komponen React** sebagai unit *reusability* agar tidak terjadi pengulangan markup.

```mermaid
flowchart LR
    JSX["File JSX Komponen (src/**/*.jsx)"] --> SCAN["Tailwind Compiler (Content Scanner)"]
    CFG["Konfigurasi Tema & Breakpoint"] --> SCAN
    SCAN --> CSS["Output CSS Produksi (Hanya Class yang Dipakai)"]
    CSS --> UI["Antarmuka Responsif Mobile-First di Browser"]
```

Ketika aplikasi di-build untuk produksi (`npm run build`), mesin Tailwind memindai seluruh file di dalam `src/` dan **hanya menyertakan utility class yang benar-benar tertulis utuh** di kode sumbermu, sehingga ukuran file CSS akhir tetap sangat ringan (umumnya di bawah `15 KB` setelah kompresi).

---

## Pembahasan Materi Inti

### 1. Paradigma Utility-First & Aturan Class Statis Utuh

Di React, satu komponen seperti `Button` atau `ProductCard` cukup ditulis sekali lalu dipakai berulang kali lewat `props`. Karena mesin pemindai Tailwind mencari teks class secara statis tanpa mengeksekusi JavaScript, **jangan pernah merangkai nama class secara terpotong** seperti `bg-${color}-600`. Selalu petakan variasi ke dalam objek kamus (*variant map*) dengan string class yang tertulis lengkap.

```jsx
const VARIANT_STYLES = {
  primary: "bg-indigo-600 text-white hover:bg-indigo-700",
  secondary: "bg-slate-100 text-slate-800 hover:bg-slate-200",
  danger: "bg-rose-600 text-white hover:bg-rose-700",
};

export function ActionButton({ variant = "primary", children, ...props }) {
  const variantClass = VARIANT_STYLES[variant] || VARIANT_STYLES.primary;
  return (
    <button
      type="button"
      className={`inline-flex items-center justify-center rounded-lg px-4 py-2 text-sm font-semibold transition active:scale-95 disabled:cursor-not-allowed disabled:opacity-50 ${variantClass}`}
      {...props}
    >
      {children}
    </button>
  );
}
```

### 2. Layout Flexbox, CSS Grid & Konsep Mobile-First Breakpoint

Seluruh breakpoint di Tailwind bekerja secara **mobile-first** (`min-width`). Artinya, class **tanpa prefix** (misalnya `grid-cols-1` atau `text-base`) berlaku untuk layar ponsel terkecil ke atas, sedangkan class ber-prefix seperti `md:grid-cols-2` (`>= 768px`) dan `lg:grid-cols-3` (`>= 1024px`) menimpa aturan tersebut ketika layar melebar.

- Gunakan **Flexbox** (`flex items-center justify-between gap-3`) untuk penyusunan satu dimensi seperti baris Navbar, grup tombol, atau meratakan footer kartu ke bawah (`flex flex-col justify-between`).
- Gunakan **CSS Grid** (`grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6`) untuk tata letak katalog kartu dua dimensi dengan lebar kolom seragam.

```jsx
export function StatsRow({ stats = [] }) {
  return (
    <section className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
      {stats.map((item) => (
        <div key={item.id} className="rounded-xl border border-slate-200 bg-white p-5 shadow-sm">
          <p className="text-sm font-medium text-slate-500">{item.label}</p>
          <p className="mt-2 text-2xl font-bold text-slate-900">{item.value}</p>
        </div>
      ))}
    </section>
  );
}
```

### 3. State Modifiers (`hover:`, `focus-visible:`, `group-hover:`)

Tailwind mempermudah penulisan pseudo-class tanpa harus menulis selector CSS bersarang. Selain `hover:` dan `focus:`, kamu dapat menandai elemen induk dengan class `group`, lalu membuat elemen anak bereaksi saat kursor menyentuh induknya menggunakan `group-hover:` — sangat berguna untuk efek zoom gambar atau memunculkan ikon panah di dalam kartu.

```jsx
<article className="group overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-sm transition hover:shadow-md">
  <div className="aspect-video overflow-hidden bg-slate-100">
    <img
      src={imageUrl}
      alt={title}
      className="h-full w-full object-cover transition duration-300 group-hover:scale-105"
    />
  </div>
</article>
```

---

## Contoh Implementasi Lengkap

Berikut contoh utuh komponen katalog produk responsif yang menggabungkan *mobile-first grid*, `group-hover`, *badge* stok, perataan tinggi kartu dengan `flex flex-col`, serta tombol interaktif:

```jsx
export default function ProductShowcase({ products = [], onAddToCart }) {
  if (products.length === 0) {
    return (
      <div className="rounded-2xl border border-dashed border-slate-300 bg-slate-50 p-10 text-center text-slate-500">
        Belum ada produk di katalog saat ini.
      </div>
    );
  }

  return (
    <div className="mx-auto max-w-6xl px-4 py-8">
      <header className="mb-6 flex flex-col gap-2 sm:flex-row sm:items-end sm:justify-between">
        <div>
          <h2 className="text-2xl font-bold tracking-tight text-slate-900 sm:text-3xl">
            Katalog Perangkat Kerja
          </h2>
          <p className="text-sm text-slate-600">Pilihan perlengkapan terbaik untuk produktivitas harian.</p>
        </div>
        <span className="text-xs font-semibold uppercase tracking-wider text-indigo-600">
          {products.length} Produk Tersedia
        </span>
      </header>

      <div className="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3">
        {products.map((product) => {
          const isOutOfStock = product.stock === 0;
          return (
            <article
              key={product.id}
              className="group flex flex-col justify-between overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-sm transition hover:-translate-y-0.5 hover:shadow-md"
            >
              <div>
                <div className="relative aspect-video overflow-hidden bg-slate-100">
                  <img
                    src={product.image}
                    alt={product.name}
                    className="h-full w-full object-cover transition duration-300 group-hover:scale-105"
                  />
                  <span className="absolute left-3 top-3 rounded-full bg-slate-900/80 px-3 py-1 text-xs font-medium text-white backdrop-blur">
                    {product.category}
                  </span>
                </div>
                <div className="p-5">
                  <h3 className="line-clamp-2 text-lg font-semibold text-slate-900">
                    {product.name}
                  </h3>
                  <p className="mt-1 line-clamp-2 text-sm text-slate-500">{product.description}</p>
                </div>
              </div>

              <div className="flex items-center justify-between border-t border-slate-100 px-5 py-4">
                <span className="text-lg font-bold text-indigo-600">
                  Rp {product.price.toLocaleString("id-ID")}
                </span>
                <button
                  type="button"
                  disabled={isOutOfStock}
                  onClick={() => onAddToCart?.(product)}
                  className="rounded-lg bg-indigo-600 px-4 py-2 text-sm font-semibold text-white transition hover:bg-indigo-700 focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-indigo-500 focus-visible:ring-offset-2 active:scale-95 disabled:cursor-not-allowed disabled:bg-slate-300"
                >
                  {isOutOfStock ? "Habis" : "+ Keranjang"}
                </button>
              </div>
            </article>
          );
        })}
      </div>
    </div>
  );
}
```

---

## Kesalahan Umum & Solusinya

- **Menulis interpolasi nama class terpotong (`text-${color}-500`):** Tailwind tidak mengenali potongan string dinamis saat proses build sehingga warna tidak muncul. **Solusi:** Simpan string class utuh di dalam objek mapping (`{ success: "text-emerald-600", danger: "text-rose-600" }`).
- **Mendesain dari prefix `lg:` lalu bingung memperbaiki tampilan HP:** Membuat class menumpuk dan saling bertabrakan. **Solusi:** Tulis layout dasar tanpa prefix untuk layar mobile (`375px`) terlebih dahulu, baru tambahkan `sm:`, `md:`, dan `lg:`.
- **Tabel lebar merusak layout halaman di layar ponsel:** Tabel mendorong lebar viewport melebihi layar sehingga seluruh halaman bergeser horizontal. **Solusi:** Bungkus elemen `<table>` dengan `<div className="w-full overflow-x-auto">`.
- **Lupa mendaftarkan path `./src/**/*.{js,jsx,ts,tsx}` pada konfigurasi `content` (Tailwind v3):** Semua utility class hilang ketika di-build. **Solusi:** Pastikan pola `content` mencakup `index.html` dan seluruh ekstensi JSX di `src/`.

---

## Checklist Pemahaman

- [ ] Saya dapat memasang dan mengonfigurasi Tailwind CSS di proyek React Vite hingga class utility aktif di browser.
- [ ] Saya memahami aturan *mobile-first* pada prefix `sm:`, `md:`, `lg:`, dan `xl:`.
- [ ] Saya mampu memilih kapan memakai Flexbox satu dimensi dan kapan memakai CSS Grid dua dimensi.
- [ ] Saya dapat menerapkan variasi state (`hover:`, `focus-visible:`, `active:`, `disabled:`, `group-hover:`) tanpa membuat class dinamis yang terpotong.

---

[← Kembali ke Daftar Lessons](../README.md)
