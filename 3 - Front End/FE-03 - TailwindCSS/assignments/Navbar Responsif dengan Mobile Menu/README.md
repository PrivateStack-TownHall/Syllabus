# Assignment 2 - Navbar Responsif dengan Mobile Menu

## Gambaran Tugas

Navigasi utama adalah komponen pertama yang dilihat pengguna di setiap ukuran perangkat. Pada tugas ini, kamu akan membangun komponen `Navbar` *sticky* dengan efek kaca buram (*backdrop blur*) yang otomatis beradaptasi dari barisan menu horizontal di layar desktop (`md:flex`) menjadi tombol *hamburger menu* interaktif dengan panel menu *dropdown/drawer* di layar mobile (`md:hidden`).

Selain itu, kamu akan menambahkan penanda link aktif dan tombol aksi akun (*Login* & *Sign Up*) agar siap dipakai ulang pada proyek multi-halaman berikutnya.

---

## Prasyarat & Struktur Folder

Gunakan proyek Vite React + Tailwind CSS (boleh membuat proyek baru atau mengembangkan workspace modul ini) dan pasang paket ikon ringan `lucide-react` (atau gunakan SVG inline):

```bash
npm create vite@latest fe03-responsive-navbar -- --template react
cd fe03-responsive-navbar
npm install tailwindcss @tailwindcss/vite lucide-react
npm run dev
```

Struktur folder yang direkomendasikan:

```txt
src/
├── components/
│   └── Navbar.jsx
├── App.jsx
├── index.css
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Buat Data Item Navigasi & State Menu**
   - Di dalam `src/components/Navbar.jsx`, definisikan array `NAV_ITEMS` berisi minimal **4 menu** (misalnya `Beranda`, `Katalog`, `Harga`, `Tentang Kami`).
   - Siapkan state `isMobileOpen` (`useState(false)`) untuk membuka/menutup menu mobile dan `activeMenu` (`useState("Beranda")`) untuk menandai menu yang sedang dipilih.
2. **Langkah 2 — Rancang Header Sticky & Baris Desktop (`>= 768px`)**
   - Gunakan elemen `<header className="sticky top-0 z-40 border-b border-slate-200 bg-white/90 backdrop-blur">`.
   - Di dalam kontainer `mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8`:
     - **Kiri:** Logo brand + nama aplikasi.
     - **Tengah (`hidden md:flex items-center gap-6`):** Daftar 4 link navigasi dengan indikator warna tebal untuk item aktif.
     - **Kanan (`hidden md:flex items-center gap-3`):** Tombol *Login* (outline/ghost) dan *Sign Up* (solid `bg-indigo-600`).
3. **Langkah 3 — Rancang Tombol Hamburger & Panel Mobile (`< 768px`)**
   - Tampilkan tombol hamburger dengan `md:hidden` dan atribut aksesibilitas `aria-label="Toggle Menu"` serta `aria-expanded={isMobileOpen}`.
   - Ganti ikon antara garis tiga (`Menu`) saat tertutup dan tanda silang (`X`) saat terbuka.
   - Saat `isMobileOpen === true`, render panel menu mobile di bawah baris utama (`md:hidden border-t border-slate-200 bg-white px-4 py-4 space-y-3`) berisi ke-4 link navigasi vertikal penuh beserta tombol *Login* & *Sign Up* lebar penuh (`w-full`).
4. **Langkah 4 — Uji Perilaku Sticky dengan Konten Panjang di `App.jsx`**
   - Tambahkan beberapa section konten dummy panjang (`min-h-[150vh]`) di `App.jsx` agar efek `sticky top-0` dan `backdrop-blur` terlihat jelas ketika halaman di-scroll ke bawah.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak Props `Navbar`

| Nama Prop | Tipe Data | Wajib | Default | Deskripsi |
| --- | --- | --- | --- | --- |
| `brandName` | `string` | Tidak | `"NovaStore"` | Nama merek yang tampil di sebelah ikon logo |
| `items` | `{ id: string, label: string, href: string }[]` | Tidak | `DEFAULT_NAV` | Daftar minimal 4 tautan navigasi utama |
| `onAuthClick` | `(mode: "login" | "signup") => void` | Tidak | - | Callback opsional saat tombol Login / Sign Up ditekan |

### Contoh Kerangka JSX `Navbar.jsx`

```jsx
import { useState } from "react";
import { Menu, X } from "lucide-react";

const DEFAULT_NAV = [
  { id: "home", label: "Beranda", href: "#beranda" },
  { id: "catalog", label: "Katalog", href: "#katalog" },
  { id: "pricing", label: "Harga", href: "#harga" },
  { id: "about", label: "Tentang", href: "#tentang" },
];

export default function Navbar({ brandName = "NovaStore", items = DEFAULT_NAV }) {
  const [isMobileOpen, setIsMobileOpen] = useState(false);
  const [activeId, setActiveId] = useState("home");

  const handleSelect = (id) => {
    setActiveId(id);
    setIsMobileOpen(false);
  };

  return (
    <header className="sticky top-0 z-40 border-b border-slate-200 bg-white/90 backdrop-blur">
      <nav className="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6 lg:px-8">
        <a href="#beranda" className="text-lg font-bold tracking-tight text-indigo-600">
          {brandName}
        </a>

        <ul className="hidden items-center gap-6 md:flex">
          {items.map((item) => (
            <li key={item.id}>
              <a
                href={item.href}
                onClick={() => handleSelect(item.id)}
                className={`text-sm font-medium transition ${
                  activeId === item.id ? "text-indigo-600" : "text-slate-600 hover:text-slate-900"
                }`}
              >
                {item.label}
              </a>
            </li>
          ))}
        </ul>

        <div className="hidden items-center gap-3 md:flex">
          <button type="button" className="rounded-lg px-3.5 py-2 text-sm font-medium text-slate-700 hover:bg-slate-100">
            Login
          </button>
          <button type="button" className="rounded-lg bg-indigo-600 px-4 py-2 text-sm font-semibold text-white hover:bg-indigo-700">
            Sign Up
          </button>
        </div>

        <button
          type="button"
          aria-label="Toggle Menu"
          aria-expanded={isMobileOpen}
          onClick={() => setIsMobileOpen((prev) => !prev)}
          className="inline-flex items-center justify-center rounded-lg p-2 text-slate-700 hover:bg-slate-100 md:hidden"
        >
          {isMobileOpen ? <X className="h-6 w-6" /> : <Menu className="h-6 w-6" />}
        </button>
      </nav>

      {isMobileOpen ? (
        <div className="space-y-3 border-t border-slate-200 bg-white px-4 py-4 md:hidden">
          {/* Render daftar menu vertikal + tombol Login & Sign Up w-full di sini */}
        </div>
      ) : null}
    </header>
  );
}
```

### Aturan Perilaku UI

- **Layar Desktop (`>= 768px`):** Logo di kiri, 4 menu di tengah, tombol *Login/Sign Up* di kanan; tombol hamburger dan panel dropdown mobile tersembunyi otomatis (`md:hidden`).
- **Layar Mobile (`< 768px`):** Menu tengah dan tombol desktop tersembunyi; klik tombol hamburger membuka/menutup panel navigasi vertikal.
- **Auto-Close setelah Pilih Menu:** Mengklik salah satu link di dalam menu mobile otomatis memperbarui menu aktif dan menutup panel (`setIsMobileOpen(false)`).
- **Perilaku Sticky:** Saat halaman di-scroll ke bawah, `Navbar` tetap menempel di bagian paling atas layar tanpa tertutup elemen konten lain (`z-40`).

---

## Panduan Pengujian Mandiri

1. Buka aplikasi di lebar desktop `1280px`, klik tiap item navigasi untuk memastikan indikator aktif berpindah, lalu scroll halaman ke bawah untuk menguji efek `sticky top-0` dan `backdrop-blur`.
2. Kecilkan viewport di Chrome DevTools ke `375px` (iPhone SE): pastikan tidak ada teks bertumpuk atau horizontal scrollbar, dan hanya Logo + tombol Hamburger yang terlihat di baris atas.
3. Klik tombol Hamburger untuk membuka menu mobile, lalu klik salah satu item menu — pastikan menu langsung tertutup kembali dengan rapi.
4. Saat menu mobile sedang terbuka di `375px`, perlebar layar langsung ke `1024px` dan pastikan panel mobile otomatis hilang berkat class `md:hidden`.

---

## Checklist Pengumpulan

- [ ] `Navbar` memakai `sticky top-0 z-40 backdrop-blur bg-white/90 border-b` dan tetap di atas saat halaman di-scroll.
- [ ] Tampilan desktop (`md:flex`) menampilkan Logo, 4 link navigasi dengan state aktif, dan tombol *Login / Sign Up*.
- [ ] Tampilan mobile (`md:hidden`) menampilkan tombol hamburger aksesibel (`aria-label`, `aria-expanded`) yang men-toggle menu menggunakan `useState`.
- [ ] Layout bebas tumpang-tindih dan bebas horizontal overflow pada lebar `375px`, `768px`, dan `1280px`.

---

[← Kembali ke Daftar Assignment](../README.md)
