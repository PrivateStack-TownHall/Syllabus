# Assignment 3 - Shopping Cart State dengan useReducer dan Context

## Gambaran Tugas

Ketika sebuah fitur memiliki banyak aturan perubahan state yang saling bergantung—seperti menambah produk yang sudah ada di keranjang, menaikkan kuantitas hingga batas stok, mengurangi kuantitas hingga otomatis terhapus saat mencapai `0`, atau mengosongkan seluruh keranjang—menumpuk banyak fungsi `useState` akan mudah menimbulkan bug. Pada tugas ini kamu akan merancang arsitektur **Shopping Cart** terpusat menggunakan **`useReducer` + `useContext`** yang bersifat *pure function*, tersinkronisasi dengan `localStorage`, dan mudah diakses dari `Navbar`, katalog produk, maupun panel keranjang.

## Prasyarat & Struktur Folder

Siapkan struktur folder berikut pada proyek React Vite milikmu:

```txt
src/
├── components/
│   ├── Navbar.jsx
│   ├── ProductCard.jsx
│   └── CartDrawer.jsx
├── context/
│   ├── CartContext.jsx
│   └── cartReducer.js
├── data/
│   └── products.js
└── App.jsx
```

## Langkah Pengerjaan

1. **Langkah 1 — Rancang Pure Function `cartReducer.js`**:
   - Definisikan konstanta tipe action: `ADD_ITEM`, `INCREMENT_QTY`, `DECREMENT_QTY`, `REMOVE_ITEM`, dan `CLEAR_CART`.
   - Implementasikan `cartReducer(state, action)` tanpa mutasi langsung (`push`/`splice` dilarang; gunakan `map`, `filter`, dan spread `[...]`).
   - Aturan bisnis wajib di dalam reducer:
     - `ADD_ITEM`: jika `product.id` belum ada di `state.items`, tambahkan dengan `qty: 1`. Jika sudah ada, tambah `qty + 1` namun **jangan melebihi `product.stock`**.
     - `INCREMENT_QTY`: naikkan `qty + 1` hingga batas maksimum `item.stock`.
     - `DECREMENT_QTY`: kurangi `qty - 1`; jika hasilnya `<= 0`, otomatis hapus item tersebut dari array `items`.
     - `REMOVE_ITEM`: hapus item berdasarkan `id`.
     - `CLEAR_CART`: kembalikan `{ items: [] }`.
2. **Langkah 2 — Bangun `CartProvider` & Custom Hook `useCart()`**:
   - Di `src/context/CartContext.jsx`, inisialisasi `useReducer(cartReducer, initialState, initCartFromStorage)` menggunakan argumen ke-3 (*lazy initializer* `useReducer`) untuk membaca key `"shopping_cart"` dari `localStorage` di dalam `try/catch`.
   - Simpan setiap perubahan `state.items` kembali ke `localStorage` melalui `useEffect`.
   - Hitung nilai turunan (*derived state*) `totalItems` (jumlah seluruh `qty`) dan `totalPrice` (jumlah seluruh `price * qty`) dari `state.items`—jangan menyimpannya sebagai field terpisah yang rawan tidak sinkron!
3. **Langkah 3 — Bungkus Action menjadi Helper Bersih**:
   - Selain `items`, `totalItems`, dan `totalPrice`, ekspos fungsi helper `addItem(product)`, `incrementQty(id)`, `decrementQty(id)`, `removeItem(id)`, dan `clearCart()` dari `useCart()` agar komponen UI tidak perlu merakit objek `{ type, payload }` secara manual.
4. **Langkah 4 — Bangun Antarmuka Katalog & Keranjang**:
   - **`Navbar`**: menampilkan badge `totalItems` dan tombol untuk membuka/menutup `CartDrawer`.
   - **`ProductCard`**: menampilkan nama, harga (format Rupiah `Intl.NumberFormat("id-ID")`), sisa stok, serta tombol **"Tambah ke Keranjang"** (tampilkan jumlah yang sudah ada di cart dan disable tombol jika `qtyInCart >= product.stock`).
   - **`CartDrawer`**: menampilkan daftar item di keranjang, kontrol `-` / `qty` / `+`, subtotal per baris, `totalPrice` keseluruhan, dan tombol **"Kosongkan Keranjang"**.

## Spesifikasi Teknis & Contoh Kode / Skenario UI

| Action Type | Payload | Hasil Transisi State |
| --- | --- | --- |
| `ADD_ITEM` | `{ id, name, price, stock, image }` | Tambah item baru (`qty: 1`) atau `qty + 1` (maks `stock`) |
| `INCREMENT_QTY` | `{ id }` | `qty + 1` jika `qty < stock` |
| `DECREMENT_QTY` | `{ id }` | `qty - 1`, atau hapus item jika `qty - 1 === 0` |
| `REMOVE_ITEM` | `{ id }` | Menghapus item dengan `id` terkait |
| `CLEAR_CART` | `undefined` | Mengosongkan seluruh `items` menjadi `[]` |

Contoh kerangka `src/context/cartReducer.js`:

```js
export const initialCartState = { items: [] };

export function cartReducer(state, action) {
  switch (action.type) {
    case "ADD_ITEM": {
      const product = action.payload;
      const existing = state.items.find((item) => item.id === product.id);
      if (!existing) {
        return {
          ...state,
          items: [...state.items, { ...product, qty: 1 }],
        };
      }
      return {
        ...state,
        items: state.items.map((item) =>
          item.id === product.id
            ? { ...item, qty: Math.min(item.qty + 1, item.stock) }
            : item
        ),
      };
    }
    case "DECREMENT_QTY": {
      return {
        ...state,
        items: state.items
          .map((item) =>
            item.id === action.payload.id ? { ...item, qty: item.qty - 1 } : item
          )
          .filter((item) => item.qty > 0),
      };
    }
    case "REMOVE_ITEM":
      return {
        ...state,
        items: state.items.filter((item) => item.id !== action.payload.id),
      };
    case "CLEAR_CART":
      return { ...state, items: [] };
    default:
      return state;
  }
}
```

**Perilaku Skenario UI yang Wajib Dipenuhi:**

- **Empty Cart State**: Saat `items.length === 0`, `CartDrawer` menampilkan ilustrasi/pesan `"Keranjang belanjamu masih kosong"` dan menonaktifkan tombol Checkout / Kosongkan Keranjang.
- **Stock Guard**: Jika stok produk tinggal `3` dan user sudah menambahkan `3` unit, tombol `+` di `CartDrawer` maupun tombol tambah di `ProductCard` otomatis *disabled* dengan keterangan `"Mencapai batas stok"`.
- **Auto-Remove at Zero**: Menekan tombol `-` pada item dengan `qty === 1` langsung menghapus baris item tersebut dan memperbarui badge `Navbar`.

## Panduan Pengujian Mandiri

1. Tambahkan 2 produk berbeda masing-masing sebanyak 2 unit: verifikasi badge di `Navbar` menunjukkan angka `4` dan `totalPrice` sesuai penjumlahan subtotal.
2. Klik tombol `+` terus-menerus pada produk dengan stok kecil (mis. `stock: 3`): pastikan `qty` berhenti di `3` walaupun diklik berkali-kali, termasuk di React `<StrictMode>` (jika reducer murni, angka tidak akan melompat `+2`!).
3. Kurangi `qty` sebuah item hingga `0`: pastikan item hilang dari daftar.
4. Refresh browser (**F5**): pastikan seluruh isi keranjang, `totalItems`, dan `totalPrice` tetap utuh dari `localStorage`.

## Checklist Pengumpulan

- [ ] `cartReducer` menangani kelima action (`ADD_ITEM`, `INCREMENT_QTY`, `DECREMENT_QTY`, `REMOVE_ITEM`, `CLEAR_CART`) secara *immutable*
- [ ] Berjalan akurat di dalam `<React.StrictMode>` tanpa bug *double increment* akibat mutasi objek
- [ ] `useCart()` mengekspor `items`, `totalItems`, `totalPrice`, dan kelima fungsi helper
- [ ] Isi keranjang tersimpan otomatis di `localStorage` dan pulih saat halaman di-refresh
- [ ] Batas stok maksimum dan kondisi keranjang kosong (*Empty State*) ditangani rapi di UI

---

[← Kembali ke Daftar Assignment](../README.md)
