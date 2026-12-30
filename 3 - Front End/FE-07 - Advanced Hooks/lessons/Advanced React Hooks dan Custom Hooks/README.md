# Advanced React Hooks & Custom Hooks

## Tujuan Pembelajaran

- Mampu menghindari *prop drilling* menggunakan `useContext` dan mengelola transisi state kompleks secara terprediksi dengan `useReducer`
- Mampu mengekstrak logika stateful yang berulang menjadi **Custom Hooks** yang bersih dan aman (`useLocalStorage`, `useDebounce`)
- Memahami perbedaan mendasar antara `useRef` vs `useState`, serta kapan tepat memakai `useMemo` dan `useCallback` tanpa jebakan *premature optimization*

## Gambaran & Alur Konsep

Seiring bertambahnya fitur pada aplikasi React, mengandalkan `useState` dan `useEffect` di setiap halaman saja akan memunculkan tiga masalah klasik: *prop drilling* lintas banyak lapisan komponen, logika pembaruan state yang tersebar dan rawan bug, serta re-render berat pada daftar berukuran besar. React menyediakan rangkaian hook tingkat lanjut dengan tanggung jawab yang spesifik.

```mermaid
flowchart TB
    UI["Komponen UI (Navbar, ProductCard, CartDrawer)"] -- "dispatch(action)" --> RED["Pure Reducer: cartReducer(state, action)"]
    RED -- "State Baru (Immutable)" --> PRV["Context Provider (CartProvider / ThemeProvider)"]
    PRV -- "useContext / Custom Hook useCart()" --> UI
    UI -- "Akses DOM / Nilai Mutable Tanpa Re-render" --> REF["useRef (inputRef.current)"]
    UI -- "Optimisasi Komputasi & Referensi Props" --> MEMO["useMemo (nilai) & useCallback (fungsi)"]
```

## Pembahasan Materi Inti

### 1. Mengatasi Prop Drilling dengan `useContext` & Pola Provider Guard

`useContext` memungkinkan sebuah *Provider* memancarkan nilai ke seluruh komponen di dalam sub-pohonnya tanpa perlu meneruskan props melewati komponen perantara. Praktik terbaik di industri adalah selalu membungkus `useContext` ke dalam custom hook khusus (misalnya `useTheme()` atau `useAuth()`) yang memvalidasi apakah komponen sudah berada di dalam Provider.

```jsx
import { createContext, useContext, useState } from "react";

const ThemeContext = createContext(null);

export function ThemeProvider({ children }) {
  const [theme, setTheme] = useState("light");
  const toggleTheme = () => setTheme((prev) => (prev === "light" ? "dark" : "light"));

  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error("useTheme harus dipanggil di dalam <ThemeProvider>");
  return ctx;
}
```

### 2. Mengelola Transisi State Kompleks dengan `useReducer`

Gunakan `useReducer` ketika satu entitas state memiliki banyak aksi perubahan yang saling berkaitan (contoh: keranjang belanja, multi-step wizard, atau filter kompleks). Fungsi `reducer(state, action)` **wajib berupa pure function**: tidak memodifikasi objek `state` secara langsung dan tidak menjalankan side effect seperti `fetch` di dalamnya.

```js
export function cartReducer(state, action) {
  switch (action.type) {
    case "ADD_ITEM": {
      const exists = state.items.find((i) => i.id === action.payload.id);
      const nextItems = exists
        ? state.items.map((i) =>
            i.id === action.payload.id ? { ...i, qty: i.qty + 1 } : i
          )
        : [...state.items, { ...action.payload, qty: 1 }];
      return { ...state, items: nextItems };
    }
    case "REMOVE_ITEM":
      return { ...state, items: state.items.filter((i) => i.id !== action.payload.id) };
    default:
      return state;
  }
}
```

### 3. `useRef`, `useMemo`, dan `useCallback`: Memahami Referensi & Render

Ketiga hook ini berkaitan dengan penyimpanan nilai lintas render, tetapi fungsinya sangat berbeda:

- **`useRef(initialValue)`**: Mengembalikan objek `{ current }` yang bertahan sepanjang umur komponen. Mengubah `ref.current = ...` **tidak memicu re-render**. Dipakai untuk mengakses elemen DOM (`inputRef.current?.focus()`), menyimpan ID timer, atau melacak nilai sebelumnya.
- **`useMemo(() => compute(), [deps])`**: Menyimpan (*cache*) **hasil perhitungan fungsi** agar kalkulasi mahal (misalnya memfilter & mengurutkan ribuan baris) hanya diulang ketika elemen di `deps` berubah.
- **`useCallback(fn, [deps])`**: Menyimpan **referensi fungsi** agar tidak dibuat ulang di setiap render. Baru memberikan manfaat nyata bila fungsi tersebut dikirim sebagai prop ke komponen anak yang dibungkus `React.memo`, atau dipakai di dependency array `useEffect`.

```jsx
const searchRef = useRef(null);

const visibleProducts = useMemo(() => {
  return products
    .filter((p) => p.name.toLowerCase().includes(keyword.toLowerCase()))
    .sort((a, b) => a.price - b.price);
}, [products, keyword]);

const handleTogglePin = useCallback((id) => {
  setPinnedMap((prev) => ({ ...prev, [id]: !prev[id] }));
}, []);
```

### 4. Mengekstrak Logika Menjadi Custom Hooks

Setiap kali kamu mendapati kombinasi `useState` + `useEffect` yang diulang di dua komponen atau lebih (seperti debounce pencarian, sinkronisasi `localStorage`, atau deteksi ukuran layar), ekstraklah menjadi fungsi di `src/hooks/useNamaHook.js`. Ingat dua aturan mutlak React Hooks: nama fungsi **wajib diawali `use`** dan hanya boleh dipanggil di *top-level* komponen atau custom hook lain (tidak boleh di dalam `if`, `for`, atau event handler).

## Contoh Implementasi Lengkap

Berikut contoh penggabungan Custom Hook `useLocalStorage` dan `useDebounce` pada komponen pencarian produk yang bersih dari logika berulang:

```jsx
// src/hooks/useLocalStorage.js
import { useEffect, useState } from "react";

export function useLocalStorage(key, initialValue) {
  const [value, setValue] = useState(() => {
    try {
      const raw = localStorage.getItem(key);
      return raw !== null ? JSON.parse(raw) : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    try {
      localStorage.setItem(key, JSON.stringify(value));
    } catch {
      // Abaikan error quota / private mode
    }
  }, [key, value]);

  return [value, setValue];
}
```

```jsx
// src/hooks/useDebounce.js
import { useEffect, useState } from "react";

export function useDebounce(value, delay = 400) {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);

  return debounced;
}
```

```jsx
// src/components/QuickCatalogSearch.jsx
import { useMemo, useRef, useState } from "react";
import { useDebounce } from "../hooks/useDebounce";
import { useLocalStorage } from "../hooks/useLocalStorage";

export function QuickCatalogSearch({ products }) {
  const [query, setQuery] = useState("");
  const [savedCategory, setSavedCategory] = useLocalStorage("catalog_cat", "all");
  const debouncedQuery = useDebounce(query, 350);
  const inputRef = useRef(null);

  const results = useMemo(() => {
    return products.filter((item) => {
      const matchCat = savedCategory === "all" || item.category === savedCategory;
      const matchText = item.name.toLowerCase().includes(debouncedQuery.toLowerCase());
      return matchCat && matchText;
    });
  }, [products, savedCategory, debouncedQuery]);

  return (
    <section className="space-y-4">
      <div className="flex gap-2">
        <input
          ref={inputRef}
          value={query}
          onChange={(e) => setQuery(e.target.value)}
          placeholder="Cari produk..."
          className="rounded border px-3 py-2"
        />
        <select
          value={savedCategory}
          onChange={(e) => setSavedCategory(e.target.value)}
          className="rounded border px-3 py-2"
        >
          <option value="all">Semua Kategori</option>
          <option value="hardware">Hardware</option>
          <option value="accessory">Accessory</option>
        </select>
        <button type="button" onClick={() => inputRef.current?.focus()}>
          Fokus Input
        </button>
      </div>
      <p className="text-sm text-slate-600">Menampilkan {results.length} produk</p>
    </section>
  );
}
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

| Kesalahan Umum | Dampak di Aplikasi | Solusi yang Benar |
| --- | --- | --- |
| Menaruh state yang berubah setiap ketikan input ke dalam satu Context global raksasa | Seluruh konsumen Context di satu halaman ikut re-render setiap user mengetik 1 huruf | Pisahkan Context sesuai domain (`AuthContext`, `ThemeContext`, `CartContext`) dan biarkan state ketikan lokal tetap di komponen form/search |
| Memutasi array/objek langsung di `reducer` (`state.items.push(...)`; `return state`) | React menganggap referensi state tidak berubah sehingga UI gagal update atau kuantitas bertambah dua kali di `<StrictMode>` | Selalu kembalikan objek/array baru menggunakan `map`, `filter`, dan spread `{ ...state }` |
| Membungkus semua fungsi kecil dengan `useCallback` padahal anak komponennya bukan `React.memo` | Kode menjadi berisik dan menambah overhead alokasi memori tanpa penghematan render sedikit pun | Gunakan `useCallback` hanya untuk prop komponen `React.memo` atau dependency `useEffect` |
| Menyimpan data yang ingin ditampilkan langsung di JSX menggunakan `useRef` | Saat `ref.current` berubah, layar tidak pernah diperbarui karena `useRef` tidak memicu re-render | Gunakan `useState` / `useReducer` untuk semua data yang memengaruhi hasil render visual |

## Checklist Pemahaman

- [ ] Mampu membuat Context + Provider lengkap dengan custom hook guard yang aman di `src/context/`
- [ ] Mampu menulis fungsi `reducer` murni tanpa mutasi langsung dan mengombinasikannya dengan `useContext`
- [ ] Mampu menjelaskan perbedaan kapan harus menggunakan `useState` dibandingkan `useRef`
- [ ] Mampu membuktikan penghematan re-render `React.memo` + `useCallback` + `useMemo` melalui React DevTools Profiler
- [ ] Mampu mengekstrak logika berulang menjadi custom hook reusable di `src/hooks/`

---

[← Kembali ke Daftar Lessons](../README.md)
