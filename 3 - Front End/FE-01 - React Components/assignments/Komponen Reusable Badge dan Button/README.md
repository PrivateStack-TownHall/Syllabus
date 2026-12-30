# Assignment 2 - Komponen Reusable Badge dan Button

## Gambaran Tugas

Dalam pengembangan aplikasi berskala tim, komponen antarmuka dasar seperti tombol dan label status tidak boleh dibuat berulang-ulang dengan gaya yang berbeda di setiap halaman. Pada tugas ini, kamu akan merancang dua komponen *UI primitives* yang konsisten dan dapat dipakai ulang (*reusable*), yaitu `Badge` dan `Button`.

Kamu juga akan membangun halaman **UI Component Showcase** di `App.jsx` untuk memamerkan seluruh kombinasi `variant`, `size`, dan kondisi `disabled` sehingga mudah diinspeksi layaknya dokumentasi *design system* mini.

---

## Prasyarat & Struktur Folder

Gunakan proyek Vite React baru atau workspace latihan modul `FE-01`:

```bash
npm create vite@latest fe01-ui-primitives -- --template react
cd fe01-ui-primitives
npm install
npm run dev
```

Susun struktur file di dalam folder `src/` seperti berikut:

```txt
src/
├── components/
│   ├── Badge.jsx
│   └── Button.jsx
├── styles/
│   └── primitives.css
├── App.jsx
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan Class Styling Dasar**
   - Buat file `src/styles/primitives.css` yang mendefinisikan class dasar `.badge`, variasi warna (`.badge-info`, `.badge-success`, `.badge-warning`, `.badge-danger`), serta `.btn` beserta variasi ukuran (`.btn-sm`, `.btn-md`, `.btn-lg`), tampilan (`.btn-primary`, `.btn-outline`, `.btn-ghost`), dan aturan `.btn:disabled` (`opacity: 0.5; cursor: not-allowed;`).
2. **Langkah 2 — Buat Komponen `Badge`**
   - Buat `src/components/Badge.jsx` yang menerima props `variant = "info"` dan `children`.
   - Gunakan objek pemetaan (*variant map*) agar jika pemanggil mengirim `variant` yang tidak dikenal, komponen otomatis jatuh ke fallback `"info"` tanpa merusak tampilan.
3. **Langkah 3 — Buat Komponen `Button`**
   - Buat `src/components/Button.jsx` yang menerima props `variant = "primary"`, `size = "md"`, `disabled = false`, `type = "button"`, dan `children`.
   - Teruskan atribut `type` dan `disabled` ke elemen `<button>` asli sehingga komponen aman dipakai di luar maupun di dalam `<form>`.
4. **Langkah 4 — Bangun Halaman Showcase di `App.jsx`**
   - Bagi halaman menjadi 4 bagian visual:
     1. **Semua Variant `Badge`** (`info`, `success`, `warning`, `danger`, plus pemanggilan tanpa prop `<Badge>Default</Badge>`).
     2. **Semua Variant `Button`** (`primary`, `outline`, `ghost`).
     3. **Perbandingan Ukuran `Button`** (`sm`, `md`, `lg`).
     4. **Kondisi `disabled` & Default Props** (`<Button>Simpan</Button>` dan `<Button disabled>Memproses...</Button>`).

---

## Spesifikasi Komponen & Contoh Data / UI

### Kontrak Props `Badge` & `Button`

| Komponen | Nama Prop | Tipe / Nilai Valid | Default | Deskripsi |
| --- | --- | --- | --- | --- |
| `Badge` | `variant` | `"info" \| "success" \| "warning" \| "danger"` | `"info"` | Skema warna latar dan teks badge |
| `Badge` | `children` | `ReactNode` | - | Konten teks atau ikon di dalam badge |
| `Button` | `variant` | `"primary" \| "outline" \| "ghost"` | `"primary"` | Gaya visual utama tombol |
| `Button` | `size` | `"sm" \| "md" \| "lg"` | `"md"` | Ukuran padding dan font tombol |
| `Button` | `disabled` | `boolean` | `false` | Menonaktifkan interaksi tombol |
| `Button` | `type` | `"button" \| "submit" \| "reset"` | `"button"` | Tipe tombol HTML standar |
| `Button` | `children` | `ReactNode` | - | Label teks atau elemen di dalam tombol |

### Kerangka Komponen (`src/components/Button.jsx`)

```jsx
const VARIANT_CLASSES = {
  primary: "btn-primary",
  outline: "btn-outline",
  ghost: "btn-ghost",
};

const SIZE_CLASSES = {
  sm: "btn-sm",
  md: "btn-md",
  lg: "btn-lg",
};

export default function Button({
  variant = "primary",
  size = "md",
  disabled = false,
  type = "button",
  children,
}) {
  const variantClass = VARIANT_CLASSES[variant] || VARIANT_CLASSES.primary;
  const sizeClass = SIZE_CLASSES[size] || SIZE_CLASSES.md;

  return (
    <button
      type={type}
      disabled={disabled}
      className={`btn ${variantClass} ${sizeClass}`}
    >
      {children}
    </button>
  );
}
```

### Aturan Perilaku UI

- **Default Props Aman:** Pemanggilan minimal `<Button>Simpan</Button>` otomatis merender tombol berukuran `"md"` dengan gaya `"primary"` dan `type="button"`.
- **Fallback Variant Tidak Valid:** Jika developer tidak sengaja mengirim `variant="unknown"`, komponen tetap memakai gaya default (`"info"` untuk `Badge`, `"primary"` untuk `Button`) tanpa menghasilkan class `undefined`.
- **State Disabled:** Ketika `disabled={true}`, tombol menampilkan kursor `not-allowed`, kontras diredam, dan atribut HTML `disabled` benar-benar terpasang pada DOM.

---

## Panduan Pengujian Mandiri

1. Jalankan `npm run dev` dan periksa halaman showcase di browser: pastikan keempat warna `Badge` memiliki kontras teks yang mudah dibaca.
2. Klik kanan pada tombol `<Button>Simpan</Button>` → pilih **Inspect Element**, lalu pastikan class yang terbentuk rapi (misalnya `class="btn btn-primary btn-md"`, tidak ada kata `undefined`) dan atribut `type="button"` terpasang.
3. Arahkan kursor ke tombol yang diberi prop `disabled`: pastikan efek hover normal tidak aktif dan atribut `disabled` terlihat di tab **Elements** Chrome DevTools.
4. Periksa lewat **React DevTools → Components** bahwa `children` dapat menerima teks biasa maupun kombinasi ikon + teks (mis. `<span>+</span> Tambah Data`).

---

## Checklist Pengumpulan

- [ ] Komponen `Badge` mendukung keempat variant (`info`, `success`, `warning`, `danger`) dengan default `"info"`.
- [ ] Komponen `Button` mendukung `variant`, `size`, `disabled`, `type`, dan `children` lengkap dengan nilai default.
- [ ] Tidak ada string `"undefined"` yang bocor ke atribut `className` ketika prop dikosongkan.
- [ ] Halaman `App.jsx` menampilkan showcase terstruktur untuk seluruh kombinasi `Badge` dan `Button`.
- [ ] Console browser bersih dari error maupun warning React.

---

[← Kembali ke Daftar Assignment](../README.md)
