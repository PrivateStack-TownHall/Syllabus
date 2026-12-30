# Assignment 1 - Setup ByteBurger Project dan Mock API json-server

## Gambaran Tugas

Selamat datang di studi kasus **ByteBurger — Digital Fast Food Ordering App**! Keempat assignment pada modul `FE-06` saling menyambung membangun satu aplikasi restoran cepat saji futuristik yang utuh dari nol hingga checkout.

Pada tahap pertama ini, kamu akan menginisialisasi proyek `byte-burger-app`, menyalakan mock REST API menggunakan `json-server` dari file `resources/byte-burger-data.json`, menyiapkan lapisan `product.service.js` berbasis Axios, serta merakit `MainLayout` (`Navbar` dengan badge keranjang + `<Outlet />` + `Footer`) dan **Home Page** (`/`) yang menampilkan menu unggulan langsung dari endpoint `GET /products`.

---

## Prasyarat & Struktur Folder

Salin file `resources/byte-burger-data.json` ke root proyekmu dengan nama `data.json`, lalu jalankan dua terminal berikut:

```bash
# Terminal 1 — Setup proyek & jalankan mock API json-server di port 4000
npm create vite@latest byte-burger-app -- --template react
cd byte-burger-app
npm install axios react-router-dom lucide-react tailwindcss @tailwindcss/vite
npx json-server@0.17.4 --watch data.json --port 4000

# Terminal 2 — Jalankan Vite dev server di port 5173
npm run dev
```

Susun kerangka folder proyek agar siap dipakai hingga Assignment 4:

```txt
byte-burger-app/
├── data.json
├── .env.example
└── src/
    ├── components/
    │   ├── MenuImage.jsx
    │   └── Navbar.jsx
    ├── layouts/
    │   └── MainLayout.jsx
    ├── pages/
    │   └── HomePage.jsx
    ├── services/
    │   └── product.service.js
    ├── App.jsx
    ├── index.css
    └── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Jalankan & Verifikasi `json-server`**
   - Salin isi `byte-burger-data.json` ke `byte-burger-app/data.json`.
   - Nyalakan `json-server` pada port `4000` dan buka `http://localhost:4000/products` di browser untuk memastikan 12 menu awal ByteBurger tampil sebagai JSON.
   - Buat file `.env` dan `.env.example` berisi `VITE_API_URL=http://localhost:4000`.
2. **Langkah 2 — Bangun `src/services/product.service.js`**
   - Buat Axios instance dengan `baseURL: import.meta.env.VITE_API_URL || "http://localhost:4000"`.
   - Ekspor method CRUD lengkap: `getAll`, `getById`, `create`, `update`, dan `remove`.
3. **Langkah 3 — Bangun `MainLayout` & `MenuImage` Fallback**
   - Buat `Navbar` bertema ByteBurger (aksen warna *amber / slate-950* modern) dengan link `Home (/)`, `Menu (/menu)`, `+ Tambah Menu (/menu/new)`, serta ikon keranjang `/cart` ber-badge angka item.
   - Buat helper `MenuImage` yang memberi gambar fallback berkualitas sesuai kategori (`burger`, `snack`, `hotdog`, `drink`) apabila path `/img/*.jpg` dari `data.json` belum memiliki file gambar lokal.
4. **Langkah 4 — Bangun `HomePage` (`/`) dengan Preview Menu Unggulan**
   - Tampilkan Hero Banner bertema restoran cepat saji digital dengan CTA `<Link to="/menu">Pesan Sekarang</Link>`.
   - Ambil data dari `productService.getAll()` dan tampilkan **4 menu dengan `rating` tertinggi** di bagian *"Top Rated Byte Menus"* lengkap dengan penanganan loading dan error jika `json-server` belum menyala.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak `productService` (`src/services/product.service.js`)

| Method | HTTP Request | Return | Deskripsi |
| --- | --- | --- | --- |
| `getAll(params, signal)` | `GET /products` | `Promise<Product[]>` | Mengambil semua daftar produk ByteBurger |
| `getById(id, signal)` | `GET /products/:id` | `Promise<Product>` | Mengambil satu produk berdasarkan `id` |
| `create(payload)` | `POST /products` | `Promise<Product>` | Menyimpan menu baru |
| `update(id, payload)` | `PUT /products/:id` | `Promise<Product>` | Memperbarui data menu |
| `remove(id)` | `DELETE /products/:id` | `Promise<void>` | Menghapus menu dari database JSON |

### Contoh `src/services/product.service.js`

```js
import axios from "axios";

export const api = axios.create({
  baseURL: import.meta.env.VITE_API_URL || "http://localhost:4000",
  timeout: 10000,
});

export const productService = {
  getAll: (params = {}, signal) => api.get("/products", { params, signal }).then((r) => r.data),
  getById: (id, signal) => api.get(`/products/${id}`, { signal }).then((r) => r.data),
  create: (payload) => api.post("/products", payload).then((r) => r.data),
  update: (id, payload) => api.put(`/products/${id}`, payload).then((r) => r.data),
  remove: (id) => api.delete(`/products/${id}`).then((r) => r.data),
};
```

### Aturan Perilaku UI

- **Server Aktif:** `HomePage` menampilkan Hero Banner dan 4 kartu menu rating tertinggi (mis. *AI Cheese Burger* ★ 4.9, *Meta Milkshake* ★ 4.9, *Byte Classic Burger* ★ 4.8, *Mega Chicken Burger* ★ 4.8) dengan harga format Rupiah.
- **Server Mati (Offline Guidance):** Jika `json-server` sengaja dimatikan, halaman menampilkan pesan bantuan jelas: `"Gagal terhubung ke Mock API ByteBurger di port 4000. Pastikan json-server sedang berjalan."` beserta tombol **Coba Lagi**.

---

## Panduan Pengujian Mandiri

1. Buka `http://localhost:4000/products` dan pastikan array JSON berisi 12 produk tampil.
2. Buka `http://localhost:5173` dan periksa tab **Network** DevTools: pastikan request `GET http://localhost:4000/products` mengembalikan status `200 OK` dan 4 menu unggulan tampil dengan gambar yang tidak pecah.
3. Hentikan sementara `json-server` (`Ctrl+C` di Terminal 1), lalu refresh halaman React: pastikan pesan error ramah + tombol **Coba Lagi** tampil tanpa crash layar putih. Nyalakan kembali `json-server` dan klik **Coba Lagi**.

---

## Checklist Pengumpulan

- [ ] Proyek `byte-burger-app` terkonfigurasi dengan Tailwind CSS, `react-router-dom`, `axios`, dan `lucide-react`.
- [ ] `byte-burger-data.json` disalin menjadi `data.json` dan berjalan mulus di `json-server` port `4000`.
- [ ] `src/services/product.service.js` membaca `import.meta.env.VITE_API_URL` dengan fallback `http://localhost:4000`.
- [ ] `MainLayout` (`Navbar` + Cart Badge + `<Outlet />` + `Footer`) dan `HomePage` (`/`) tampil responsif dan memuat preview menu dari API.

---

[← Kembali ke Daftar Assignment](../README.md)
