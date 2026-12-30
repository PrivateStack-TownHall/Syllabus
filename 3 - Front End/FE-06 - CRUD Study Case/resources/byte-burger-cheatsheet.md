# Cheatsheet — ByteBurger CRUD & json-server Setup

## 1. Setup Proyek & Menjalankan Mock API `json-server`

```bash
# 1. Buat proyek React Vite & pasang paket pendukung ByteBurger
npm create vite@latest byte-burger-app -- --template react
cd byte-burger-app
npm install axios react-router-dom lucide-react tailwindcss @tailwindcss/vite

# 2. Salin resources/byte-burger-data.json ke root proyek sebagai data.json
# 3. Jalankan mock REST API di terminal ke-1 (port 4000)
npx json-server@0.17.4 --watch data.json --port 4000

# 4. Jalankan Vite dev server di terminal ke-2 (port 5173)
npm run dev
```

> **Catatan Versi `json-server`:** Memakai `npx json-server@0.17.4 --watch data.json --port 4000` direkomendasikan karena mendukung penuh filter `?category=burger`, pencarian `?q=cheese`, sorting, dan auto-increment `id` numerik secara stabil. Jika memakai `json-server` v1+, jalankan `npx json-server data.json --port 4000` (tanpa flag `--watch`).

---

## 2. Peta Lengkap 6 Halaman (Routes) ByteBurger

| Route URL | Nama Halaman | Fitur Utama |
| --- | --- | --- |
| `/` | `HomePage` | Hero banner restoran futuristik, highlight menu terlaris, CTA ke `/menu` |
| `/menu` | `MenuListPage` | Grid 12+ menu, filter kategori (`all`, `burger`, `snack`, `hotdog`, `drink`), search, aksi CRUD & Add to Cart |
| `/menu/:id` | `MenuDetailPage` | Spesifikasi lengkap menu (`rating`, `stock`, `description`), tombol Edit & Add to Cart |
| `/menu/new` | `CreateMenuPage` | Form tambah menu baru (`POST /products`) memakai `ProductForm` |
| `/menu/:id/edit` | `EditMenuPage` | Preload detail menu lalu simpan perubahan (`PUT /products/:id`) memakai `ProductForm` |
| `/cart` | `CartPage` | Kontrol qty `-` / `+`, hapus item, kalkulasi Grand Total, & Checkout (`POST /orders`) |

---

## 3. Referensi Endpoint REST `byte-burger-data.json`

| Method | Endpoint | Contoh Query / Body | Kegunaan |
| --- | --- | --- | --- |
| `GET` | `/products` | `/products?category=burger` | Mengambil seluruh daftar menu / filter kategori |
| `GET` | `/products/:id` | `/products/1` | Mengambil detail 1 produk berdasarkan `id` |
| `POST` | `/products` | JSON objek produk baru | Menambahkan menu baru ke `data.json` |
| `PUT` | `/products/:id` | JSON objek produk utuh | Memperbarui seluruh field menu berdasarkan `id` |
| `PATCH` | `/products/:id` | `{ "stock": 18 }` | Memperbarui sebagian field (mis. kurangi stok) |
| `DELETE` | `/products/:id` | `/products/5` | Menghapus produk dari `data.json` |
| `GET` | `/orders` | `/orders` | Melihat riwayat pesanan checkout |
| `POST` | `/orders` | JSON objek order baru | Menyimpan transaksi checkout dari keranjang |

### Skema Payload `POST /products` & `POST /orders`

```json
// POST /products
{
  "name": "Cyber Truffle Burger",
  "price": 65000,
  "category": "burger",
  "stock": 15,
  "rating": 4.9,
  "image": "/img/burger1.jpg",
  "description": "Burger daging premium dengan saus truffle."
}
```

```json
// POST /orders
{
  "userId": 2,
  "items": [
    { "productId": 1, "name": "Byte Classic Burger", "qty": 2, "price": 45000 }
  ],
  "total": 90000,
  "status": "completed",
  "createdAt": "2026-03-01T12:30:00.000Z"
}
```

---

## 4. Pola Copy-Paste Siap Pakai

### A. Fallback Gambar Otomatis untuk Path `/img/*.jpg`

```jsx
const FALLBACK_IMAGES = {
  burger: "https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=600&q=80",
  snack: "https://images.unsplash.com/photo-1573080496219-bb080dd4f877?w=600&q=80",
  hotdog: "https://images.unsplash.com/photo-1619740455993-9e612b1af08a?w=600&q=80",
  drink: "https://images.unsplash.com/photo-1544145945-f90425340c7e?w=600&q=80",
};

export function MenuImage({ src, alt, category = "burger", className = "" }) {
  const fallback = FALLBACK_IMAGES[category] || FALLBACK_IMAGES.burger;
  const resolvedSrc = src?.startsWith("http") ? src : fallback;

  return (
    <img
      src={resolvedSrc}
      alt={alt}
      onError={(e) => {
        e.currentTarget.onerror = null;
        e.currentTarget.src = fallback;
      }}
      className={className}
    />
  );
}
```

### B. Reducer / Context Keranjang Belanja dengan Proteksi Stok

```jsx
import { createContext, useContext, useMemo, useState } from "react";

const CartContext = createContext(null);

export function CartProvider({ children }) {
  const [items, setItems] = useState([]);

  const addItem = (product, amount = 1) => {
    if (product.stock <= 0) return;
    setItems((prev) => {
      const existing = prev.find((i) => i.productId === product.id);
      if (existing) {
        return prev.map((i) =>
          i.productId === product.id
            ? { ...i, qty: Math.min(product.stock, i.qty + amount) }
            : i
        );
      }
      return [
        ...prev,
        {
          productId: product.id,
          name: product.name,
          price: Number(product.price),
          image: product.image,
          category: product.category,
          stock: Number(product.stock),
          qty: Math.min(product.stock, amount),
        },
      ];
    });
  };

  const updateQty = (productId, nextQty) => {
    setItems((prev) =>
      prev
        .map((i) => (i.productId === productId ? { ...i, qty: Math.min(i.stock, nextQty) } : i))
        .filter((i) => i.qty > 0)
    );
  };

  const removeItem = (productId) =>
    setItems((prev) => prev.filter((i) => i.productId !== productId));

  const clearCart = () => setItems([]);

  const summary = useMemo(() => {
    const totalCount = items.reduce((sum, i) => sum + i.qty, 0);
    const grandTotal = items.reduce((sum, i) => sum + i.price * i.qty, 0);
    return { totalCount, grandTotal };
  }, [items]);

  return (
    <CartContext.Provider value={{ items, addItem, updateQty, removeItem, clearCart, ...summary }}>
      {children}
    </CartContext.Provider>
  );
}

export const useCart = () => useContext(CartContext);
```

---

## 5. Troubleshooting & Best Practices

| Gejala Masalah | Penyebab Umum | Solusi |
| --- | --- | --- |
| `ERR_CONNECTION_REFUSED` ke `localhost:4000` | Terminal `json-server` belum dinyalakan atau tertutup | Nyalakan terminal ke-2 untuk `json-server` pada port `4000` |
| `PUT /products/:id` menghapus field `rating` | Payload `PUT` mengganti seluruh objek tanpa membawa `rating` lama | Sertakan seluruh field produk saat mengirim `PUT`, atau gunakan `PATCH` |
| ID produk di `json-server` v1 berubah jadi string acak (`"a83f"`) | Perilaku bawaan `json-server` v1+ untuk record baru | Jangan paksa `Number(id)` pada URL: gunakan `id` apa adanya di endpoint `/products/${id}` |
| Input form Edit tampak kosong sesaat lalu tidak terisi | `useState(initialValues)` di `ProductForm` hanya membaca nilai awal saat mount pertama | Tambahkan `useEffect` yang menyinkronkan `initialValues` saat data `GET /products/:id` selesai tiba |

---

[← Kembali ke Resources](./README.md)
