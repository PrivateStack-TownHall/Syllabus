# Cheatsheet — Tailwind CSS Layout & Responsive Utilities

## 1. Instalasi & Setup di Proyek Vite React

### Opsi A — Tailwind CSS v4 (Plugin Resmi Vite)

```bash
npm install tailwindcss @tailwindcss/vite
```

```js
// vite.config.js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

```css
/* src/index.css */
@import "tailwindcss";
```

### Opsi B — Tailwind CSS v3 (PostCSS & `tailwind.config.js`)

```bash
npm install -D tailwindcss@^3 postcss autoprefixer
npx tailwindcss init -p
```

```js
// tailwind.config.js
export default {
  content: ["./index.html", "./src/**/*.{js,ts,jsx,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
};
```

```css
/* src/index.css */
@tailwind base;
@tailwind components;
@tailwind utilities;
```

---

## 2. Tabel Breakpoint Mobile-First

| Prefix | Lebar Minimum (`min-width`) | Target Perangkat Umum | Contoh Penggunaan |
| --- | --- | --- | --- |
| *(tanpa prefix)* | `0px` | Smartphone potret (`375px+`) | `grid-cols-1 text-base px-4` |
| `sm:` | `640px` | Smartphone lanskap / tablet kecil | `sm:grid-cols-2 sm:px-6` |
| `md:` | `768px` | Tablet (`iPad`) | `md:flex md:w-64` |
| `lg:` | `1024px` | Laptop standar | `lg:grid-cols-3 lg:px-8` |
| `xl:` | `1280px` | Desktop lebar | `xl:grid-cols-4 xl:max-w-7xl` |
| `2xl:` | `1536px` | Monitor ultra-lebar | `2xl:max-w-screen-2xl` |

---

## 3. Referensi Cepat Utility Inti

| Kategori | Utility Populer | Efek CSS Utama |
| --- | --- | --- |
| **Container & Lebar** | `max-w-7xl mx-auto px-4 w-full` | Membatasi lebar konten & rata tengah otomatis |
| **Flexbox** | `flex items-center justify-between gap-4` | Baris sejajar vertikal tengah dengan jarak antar item |
| **Flex Column Stretch** | `flex flex-col justify-between h-full` | Mendorong footer kartu agar rata di bagian bawah |
| **CSS Grid** | `grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-6` | Kolom kartu responsif otomatis |
| **Spacing** | `p-4 px-6 py-3 mt-2 space-y-4` | Padding dalam, margin atas, & jarak vertikal antar sibling |
| **Tipografi** | `text-sm font-semibold tracking-tight text-slate-900 line-clamp-2` | Ukuran teks, ketebalan, warna, & potong maksimal 2 baris |
| **Gambar & Rasio** | `aspect-video w-full h-full object-cover` | Menjaga rasio `16:9` tanpa distorsi gambar |
| **Surface & Card** | `rounded-2xl border border-slate-200 bg-white shadow-sm` | Kartu bersih dengan sudut membulat & border halus |
| **Sticky Header** | `sticky top-0 z-40 bg-white/90 backdrop-blur border-b` | Navbar menempel di atas dengan efek kaca buram |

---

## 4. Pola Copy-Paste Siap Pakai

### A. Sticky Responsive Container & Input Focus Ring

```jsx
<input
  type="search"
  placeholder="Cari produk..."
  className="w-full rounded-xl border border-slate-300 bg-white px-4 py-2.5 text-sm text-slate-900 placeholder:text-slate-400 focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-500/20"
/>
```

### B. Responsive Table Wrapper (Anti Pecah di Mobile)

```jsx
<div className="w-full overflow-x-auto rounded-xl border border-slate-200 bg-white">
  <table className="min-w-full divide-y divide-slate-200 text-left text-sm">
    <thead className="bg-slate-50 text-xs font-semibold uppercase text-slate-500">
      <tr>
        <th className="px-4 py-3">Order ID</th>
        <th className="px-4 py-3">Pelanggan</th>
        <th className="px-4 py-3">Status</th>
        <th className="px-4 py-3 text-right">Total</th>
      </tr>
    </thead>
    <tbody className="divide-y divide-slate-100">
      <tr className="hover:bg-slate-50">
        <td className="whitespace-nowrap px-4 py-3 font-medium text-slate-900">#INV-102</td>
        <td className="whitespace-nowrap px-4 py-3 text-slate-600">Nadia Putri</td>
        <td className="whitespace-nowrap px-4 py-3">
          <span className="rounded-full bg-emerald-100 px-2.5 py-0.5 text-xs font-semibold text-emerald-700">
            Paid
          </span>
        </td>
        <td className="whitespace-nowrap px-4 py-3 text-right font-semibold">Rp 250.000</td>
      </tr>
    </tbody>
  </table>
</div>
```

### C. Mobile Overlay Backdrop + Slide Drawer

```jsx
{isSidebarOpen ? (
  <div className="fixed inset-0 z-50 flex md:hidden">
    <button
      type="button"
      aria-label="Tutup menu"
      onClick={() => setIsSidebarOpen(false)}
      className="fixed inset-0 bg-slate-900/50 backdrop-blur-xs"
    />
    <aside className="relative z-10 flex w-64 flex-col bg-white p-4 shadow-xl">
      {/* Isi navigasi mobile */}
    </aside>
  </div>
) : null}
```

---

## 5. Troubleshooting & Best Practices

| Gejala Masalah | Penyebab Umum | Solusi |
| --- | --- | --- |
| Semua style Tailwind tidak muncul sama sekali | `src/index.css` belum diimpor di `src/main.jsx` | Pastikan ada `import "./index.css";` di `src/main.jsx` |
| Warna prop dinamis `bg-${tone}-500` tidak tampil | Scanner Tailwind tidak mengevaluasi template string saat build | Gunakan objek kamus dengan nama class utuh |
| Sidebar flex menyempit saat area konten lebar | Flex item memiliki `flex-shrink: 1` secara bawaan | Tambahkan `shrink-0` pada sidebar (`w-60 shrink-0`) |
| Teks panjang di dalam flex/grid menembus batas kartu | Elemen flex child memiliki `min-width: auto` | Tambahkan `min-w-0` pada pembungkus teks lalu gunakan `truncate` atau `line-clamp-2` |
| Tombol di deretan kartu tidak sejajar tingginya | Panjang judul/deskripsi tiap kartu berbeda | Jadikan kartu `flex flex-col justify-between` dan pisahkan blok konten atas & footer tombol |

### Best Practices

- **Utamakan Komponen React dibanding `@apply` berlebihan:** Buat komponen `<Badge />` atau `<Button />` untuk menghindari duplikasi class panjang.
- **Batasi Palet Warna:** Pilih 1 warna brand utama (mis. `indigo`), 1 warna netral (`slate`), dan warna semantik (`emerald`, `amber`, `rose`).
- **Uji di 3 Ukuran Viewport:** Selalu uji di Chrome DevTools Device Toolbar pada lebar `375px` (Mobile), `768px` (Tablet), dan `1280px+` (Desktop).

---

[← Kembali ke Resources](./README.md)
