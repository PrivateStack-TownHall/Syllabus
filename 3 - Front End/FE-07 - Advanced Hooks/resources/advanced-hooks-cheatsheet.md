# Cheatsheet — Advanced React Hooks & Custom Hooks

## 1. Setup Proyek & DevTools

```bash
# Inisialisasi proyek React Vite + Tailwind CSS
npm create vite@latest my-react-hooks-app -- --template react
cd my-react-hooks-app
npm install
npm install -D tailwindcss @tailwindcss/vite
```

- Pasang ekstensi browser **React Developer Tools** (tab **Components** untuk inspeksi nilai Context/Hooks & tab **Profiler** untuk melihat komponen mana yang re-render dan alasannya).

---

## 2. Tabel Keputusan: Kapan Memakai Hook Mana?

| Hook / API | Kegunaan Utama | Memicu Re-render? | Kapan JANGAN Dipakai |
| --- | --- | --- | --- |
| `useState` | State lokal sederhana dalam 1–2 level komponen | Ya (saat nilai berubah via `Object.is`) | Saat 5+ sub-state saling bergantung pada satu aksi bisnis |
| `useReducer` | State terstruktur dengan banyak transisi aksi (`ADD`, `UPDATE`, `REMOVE`, `RESET`) | Ya (saat reducer mengembalikan referensi baru) | Untuk toggle boolean tunggal (`isOpen`) |
| `useContext` | Membagikan state lintas level tanpa *prop drilling* (Theme, Auth, Cart, Locale) | Ya (semua konsumen Context ikut re-render saat `value` berubah) | Untuk state frekuensi tinggi (posisi mouse, ketikan input per karakter) |
| `useRef` | Referensi elemen DOM (`focus()`, `scrollIntoView()`) atau nilai mutable (timer ID, hitungan render) | **Tidak** | Untuk data yang harus langsung mengubah tampilan JSX saat nilainya diganti |
| `useMemo` | Meng-cache hasil kalkulasi sinkron yang berat (filter/sort ribuan item) atau menstabilkan objek/array dependency | Tidak (hanya menghitung saat render) | Untuk operasi aritmetika ringan (`a + b`) atau string concatenation sederhana |
| `useCallback` | Menstabilkan referensi fungsi untuk child `React.memo` atau dependency `useEffect` | Tidak | Pada handler tombol HTML biasa `<button onClick={...}>` yang tidak di-memo |
| `React.memo` | Membungkus komponen agar skip re-render bila seluruh props dangkal (*shallow*) tidak berubah | Mengontrol skip re-render komponen anak | Pada komponen yang props-nya hampir selalu berubah di setiap render |

---

## 3. Template Produksi: Context + `useReducer` + Custom Hook Guard

```jsx
// src/context/CartContext.jsx
import { createContext, useContext, useEffect, useMemo, useReducer } from "react";

const CartContext = createContext(null);
const STORAGE_KEY = "app_cart_v1";

function initCart(defaultState) {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    const parsed = raw ? JSON.parse(raw) : null;
    return Array.isArray(parsed?.items) ? parsed : defaultState;
  } catch {
    return defaultState;
  }
}

function cartReducer(state, action) {
  switch (action.type) {
    case "ADD_ITEM": {
      const item = action.payload;
      const found = state.items.find((x) => x.id === item.id);
      const items = found
        ? state.items.map((x) =>
            x.id === item.id ? { ...x, qty: Math.min(x.qty + 1, x.stock) } : x
          )
        : [...state.items, { ...item, qty: 1 }];
      return { ...state, items };
    }
    case "DECREMENT_QTY":
      return {
        ...state,
        items: state.items
          .map((x) => (x.id === action.payload.id ? { ...x, qty: x.qty - 1 } : x))
          .filter((x) => x.qty > 0),
      };
    case "REMOVE_ITEM":
      return {
        ...state,
        items: state.items.filter((x) => x.id !== action.payload.id),
      };
    case "CLEAR_CART":
      return { items: [] };
    default:
      return state;
  }
}

export function CartProvider({ children }) {
  const [state, dispatch] = useReducer(cartReducer, { items: [] }, initCart);

  useEffect(() => {
    try {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
    } catch {
      // Storage penuh atau diblokir browser
    }
  }, [state]);

  // Stabilkan objek value Context agar konsumen tidak re-render sia-sia
  const value = useMemo(() => {
    const totalItems = state.items.reduce((sum, i) => sum + i.qty, 0);
    const totalPrice = state.items.reduce((sum, i) => sum + i.price * i.qty, 0);

    return {
      items: state.items,
      totalItems,
      totalPrice,
      addItem: (product) => dispatch({ type: "ADD_ITEM", payload: product }),
      decrementQty: (id) => dispatch({ type: "DECREMENT_QTY", payload: { id } }),
      removeItem: (id) => dispatch({ type: "REMOVE_ITEM", payload: { id } }),
      clearCart: () => dispatch({ type: "CLEAR_CART" }),
    };
  }, [state.items]);

  return <CartContext.Provider value={value}>{children}</CartContext.Provider>;
}

export function useCart() {
  const context = useContext(CartContext);
  if (!context) {
    throw new Error("useCart wajib dipanggil di dalam <CartProvider>");
  }
  return context;
}
```

---

## 4. Koleksi Custom Hooks Siap Pakai

### `useDebounce` & `usePrevious`

```js
import { useEffect, useRef, useState } from "react";

export function useDebounce(value, delay = 400) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

export function usePrevious(value) {
  const prevRef = useRef(undefined);
  useEffect(() => {
    prevRef.current = value;
  }, [value]);
  return prevRef.current;
}
```

### Pintasan Keyboard Focus (`useKeyShortcut`)

```js
import { useEffect } from "react";

export function useCtrlKFocus(inputRef) {
  useEffect(() => {
    const onKeyDown = (event) => {
      if ((event.ctrlKey || event.metaKey) && event.key.toLowerCase() === "k") {
        event.preventDefault();
        inputRef.current?.focus();
      }
    };
    window.addEventListener("keydown", onKeyDown);
    return () => window.removeEventListener("keydown", onKeyDown);
  }, [inputRef]);
}
```

---

## 5. Troubleshooting Lookup Table

| Gejala / Error | Penyebab Utama | Cara Memperbaiki |
| --- | --- | --- |
| `Error: Invalid hook call. Hooks can only be called inside of the body of a function component` | Memanggil hook di dalam `if`, loop, fungsi event `onClick`, atau file utility biasa | Pindahkan pemanggilan hook ke baris paling atas (*top-level*) komponen React atau custom hook `use...` |
| `React.memo` sudah dipasang tetapi baris list tetap re-render semua | Mengirim inline arrow function `onClick={() => toggle(id)}` atau objek literal baru `{ style }` sebagai prop | Kirim fungsi yang dibungkus `useCallback` dengan functional updater `setMap(prev => ...)` dan kirim `id` lewat pemanggilan di dalam child |
| Kuantitas keranjang bertambah `+2` sekali klik saat development | `reducer` memutasi objek item secara langsung (`existing.qty += 1`) dan React `<StrictMode>` memanggil reducer 2x | Kembalikan objek baru `{ ...item, qty: item.qty + 1 }` tanpa mengubah objek lama |
| Aplikasi blank putih saat `localStorage` berisi teks non-JSON | `JSON.parse(localStorage.getItem(key))` dipanggil tanpa `try/catch` | Bungkus pembacaan dan penulisan `localStorage` dalam `try/catch` dengan fallback `initialValue` |
| Nilai variabel di dalam callback `useCallback` selalu usang (*stale closure*) | State/prop yang dibaca di dalam fungsi tidak dimasukkan ke dependency array `[...]` | Masukkan variabel ke dependency array, atau gunakan functional state updater `setState((prev) => ...)` |

---

## 6. Best Practices Ringkas

1. **Aturan Penamaan**: Semua custom hook wajib diawali kata kerja `use` (`useTheme`, `useCart`, `useDebounce`) agar plugin ESLint `eslint-plugin-react-hooks` otomatis memeriksa dependency array-mu.
2. **Hitung Derived State Saat Render**: Jangan membuat `useState` + `useEffect` terpisah untuk `totalPrice` atau `filteredItems`; hitung langsung dari `items` (atau bungkus `useMemo` jika jumlah datanya ribuan).
3. **Ukur Sebelum Mengoptimasi**: Gunakan React DevTools Profiler terlebih dahulu sebelum menambahkan `useMemo` dan `useCallback` di seluruh aplikasi.
