# Assignment 1 - Theme Context Provider dengan useContext

## Gambaran Tugas

Pada aplikasi React yang mulai berkembang, mengoper state `theme` (`"light"` atau `"dark"`) dari komponen puncak `<App>` turun melewati `<Layout>`, `<Header>`, `<MainContent>`, hingga ke `<Card>` dan `<Footer>` (*prop drilling*) membuat kode sulit dirawat. Pada tugas ini kamu akan membangun **`ThemeContext`** beserta **`ThemeProvider`** dan custom hook **`useTheme()`** agar seluruh komponen dapat membaca serta mengubah mode tampilan secara langsung, sekaligus menyimpan preferensi user di `localStorage` agar tetap bertahan saat browser di-refresh.

## Prasyarat & Struktur Folder

Inisialisasi proyek React Vite dengan Tailwind CSS (atau gunakan workspace latihan `FE-07` milikmu):

```bash
npm create vite@latest fe07-theme-context -- --template react
cd fe07-theme-context
npm install
npm install -D tailwindcss @tailwindcss/vite
```

Susun struktur folder `src/` seperti berikut:

```txt
src/
├── components/
│   ├── Navbar.jsx
│   ├── HeroSection.jsx
│   ├── FeatureCard.jsx
│   └── Footer.jsx
├── context/
│   └── ThemeContext.jsx
├── App.jsx
├── index.css
└── main.jsx
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat `ThemeContext` dan `ThemeProvider`**:
   - Buat file `src/context/ThemeContext.jsx` menggunakan `createContext(null)`.
   - Di dalam `ThemeProvider`, inisialisasi state `theme` menggunakan *lazy initializer* `useState(() => ...)` yang membaca key `"app_theme"` dari `localStorage`. Jika nilainya bukan `"light"` atau `"dark"`, gunakan default `"light"`.
2. **Langkah 2 — Sinkronisasi ke `localStorage` & Elemen Root**:
   - Gunakan `useEffect` di dalam `ThemeProvider` setiap kali `theme` berubah untuk:
     1. Menyimpan nilai terbaru ke `localStorage.setItem("app_theme", theme)` di dalam blok `try/catch`.
     2. Menambahkan atau menghapus class `"dark"` pada `document.documentElement` (`<html>`) agar utilitas styling dark mode konsisten di seluruh halaman.
   - Sediakan fungsi `toggleTheme()` yang membalik nilai `"light"` ↔ `"dark"` serta `setTheme(nextTheme)` untuk memilih tema secara eksplisit.
3. **Langkah 3 — Buat Custom Hook Guard `useTheme()`**:
   - Ekspor fungsi `useTheme()` dari `ThemeContext.jsx`.
   - Jika `useContext(ThemeContext)` bernilai `null`, lempar `new Error("useTheme harus dipanggil di dalam <ThemeProvider>")` agar bug pemasangan Provider cepat terdeteksi saat development.
4. **Langkah 4 — Bungkus Aplikasi & Terapkan di Minimal 3 Komponen**:
   - Bungkus `<App />` dengan `<ThemeProvider>` di `src/main.jsx`.
   - Konsumsi `useTheme()` pada **`Navbar`** (tombol switch Light/Dark dengan label dan ikon status aktif), **`HeroSection`** (warna latar & teks utama), **`FeatureCard`** (minimal 3 kartu dengan border & surface kontras sesuai tema), serta **`Footer`**.

## Spesifikasi Teknis & Contoh Kode / Skenario UI

| Elemen / API | Tipe / Signature | Deskripsi |
| --- | --- | --- |
| `ThemeContext` | `React.Context<ThemeContextValue \| null>` | Context penyimpan state tema aplikasi |
| `theme` | `"light" \| "dark"` | Nilai tema aktif saat ini |
| `toggleTheme` | `() => void` | Mengubah `"light"` menjadi `"dark"` dan sebaliknya |
| `localStorage` key | `"app_theme"` | Key penyimpanan persisten di browser |

Contoh kerangka `src/context/ThemeContext.jsx`:

```jsx
import { createContext, useContext, useEffect, useState } from "react";

const ThemeContext = createContext(null);
const STORAGE_KEY = "app_theme";

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState(() => {
    try {
      const saved = localStorage.getItem(STORAGE_KEY);
      return saved === "dark" || saved === "light" ? saved : "light";
    } catch {
      return "light";
    }
  });

  useEffect(() => {
    try {
      localStorage.setItem(STORAGE_KEY, theme);
    } catch {
      // Abaikan jika akses storage dibatasi browser
    }
    document.documentElement.classList.toggle("dark", theme === "dark");
  }, [theme]);

  const toggleTheme = () => {
    setTheme((prev) => (prev === "light" ? "dark" : "light"));
  };

  return (
    <ThemeContext.Provider value={{ theme, setTheme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error("useTheme wajib digunakan di dalam <ThemeProvider>");
  }
  return context;
}
```

**Perilaku Skenario UI yang Wajib Dipenuhi:**

- **Initial Load**: Saat pertama kali dibuka tanpa data di `localStorage`, halaman tampil dalam mode `"light"` tanpa kedipan error.
- **Toggle Interaktif**: Klik tombol tema di `Navbar` langsung mengubah tampilan `Navbar`, `HeroSection`, `FeatureCard`, dan `Footer` secara serentak tanpa reload halaman.
- **Corrupt Storage Fallback**: Jika seseorang mengisi `app_theme` dengan `"neon-purple"` secara manual di DevTools, aplikasi tidak crash dan otomatis fallback ke `"light"`.
- **Developer Error Guard**: Memanggil `useTheme()` di luar `<ThemeProvider>` menghasilkan pesan error yang eksplisit di Console.

## Panduan Pengujian Mandiri

1. Jalankan `npm run dev` dan buka halaman di browser.
2. Buka **Chrome DevTools → Application → Local Storage** pada origin `http://localhost:5173`.
3. Klik tombol toggle tema di `Navbar`: pastikan nilai `app_theme` di Local Storage berubah dari `"light"` ke `"dark"`, dan minimal 3 komponen berbeda ikut berubah warna secara kontras dan nyaman dibaca.
4. Tekan **F5 / Refresh** browser saat mode `"dark"` aktif: pastikan halaman tetap berada di mode `"dark"`.
5. Ubah manual nilai `app_theme` di DevTools menjadi `"invalid_value"` lalu refresh: pastikan aplikasi tetap berjalan normal dengan fallback `"light"`.

## Checklist Pengumpulan

- [ ] `src/context/ThemeContext.jsx` mengekspor `ThemeProvider` dan custom hook `useTheme()`
- [ ] `useTheme()` memvalidasi keberadaan context dan melempar `Error` jelas jika di luar `<ThemeProvider>`
- [ ] Tidak ada prop `theme` atau `toggleTheme` yang dioper manual antar komponen (*zero prop drilling*)
- [ ] Minimal 3 komponen berbeda (`Navbar`, `HeroSection`/`Footer`, `FeatureCard`) merespons perubahan tema
- [ ] Nilai `theme` tersimpan aman di `localStorage` dan bertahan setelah browser di-refresh

---

[← Kembali ke Daftar Assignment](../README.md)
