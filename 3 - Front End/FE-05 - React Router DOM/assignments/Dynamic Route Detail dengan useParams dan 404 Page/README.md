# Assignment 2 - Dynamic Route Detail dengan useParams dan 404 Page

## Gambaran Tugas

Setelah kerangka multi-halaman berdiri, langkah berikutnya adalah menghubungkan halaman daftar katalog (`/catalog`) dengan **halaman detail dinamis** (`/catalog/:id`) yang membaca parameter ID dari URL menggunakan `useParams()`.

Pada tugas ini, kamu akan mengambil detail produk langsung dari REST API (`https://dummyjson.com/products/:id`) berdasarkan parameter URL, menyediakan tombol **Kembali** cerdas berbasis `useNavigate()`, serta menampilkan tampilan khusus **Item Not Found** apabila pengguna mengakses ID produk yang tidak terdaftar di API (misalnya `/catalog/99999`).

---

## Prasyarat & Struktur Folder

Kembangkan dari proyek Assignment 1 atau buat proyek baru dengan dependensi yang sama:

```bash
npm create vite@latest fe05-dynamic-detail -- --template react
cd fe05-dynamic-detail
npm install react-router-dom tailwindcss @tailwindcss/vite
npm run dev
```

Susun struktur folder di dalam `src/` seperti berikut:

```txt
src/
├── layouts/
│   └── MainLayout.jsx
├── pages/
│   ├── CatalogDetailPage.jsx
│   ├── CatalogPage.jsx
│   ├── HomePage.jsx
│   └── NotFoundPage.jsx
├── App.jsx
├── index.css
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Tampilkan Daftar Katalog dengan Tautan Dinamis (`/catalog`)**
   - Di `CatalogPage.jsx`, ambil daftar produk dari `https://dummyjson.com/products?limit=12`.
   - Pada setiap kartu produk, tambahkan ``<Link to={`/catalog/${product.id}`}>Lihat Detail</Link>``.
2. **Langkah 2 — Daftarkan Dynamic Route `/catalog/:id`**
   - Di `App.jsx`, tambahkan `<Route path="catalog/:id" element={<CatalogDetailPage />} />` di dalam `MainLayout`.
3. **Langkah 3 — Fetch Detail Berdasarkan `useParams()` di `CatalogDetailPage`**
   - Ambil `const { id } = useParams()` dan `const navigate = useNavigate()`.
   - Di dalam `useEffect(..., [id])`, panggil ``fetch(`https://dummyjson.com/products/${id}`, { signal })``.
   - Bedakan penanganan status HTTP:
     - Jika `res.status === 404`, set state `isNotFound = true` untuk merender tampilan **Item Tidak Ditemukan** + tombol `<Link to="/catalog">Kembali ke Katalog</Link>`.
     - Jika error jaringan/server lainnya, tampilkan banner error + tombol **Coba Lagi**.
4. **Langkah 4 — Pasang Navigasi Kembali & Tautan Produk Lainnya**
   - Tambahkan tombol **← Kembali** yang memanggil `window.history.length > 2 ? navigate(-1) : navigate("/catalog")` agar tetap aman bahkan saat link detail dibuka langsung di tab baru.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Skenario Respons `/catalog/:id`

| URL yang Diakses | Respons API | Tampilan yang Wajib Muncul |
| --- | --- | --- |
| `/catalog/3` | `200 OK` (JSON produk) | Gambar, judul, kategori, rating, stok, deskripsi, harga, & tombol Kembali |
| `/catalog/99999` | `404 Not Found` | Tampilan *Item Not Found* ramah + tombol `<Link to="/catalog">` |
| Jaringan terputus | Network Error | Pesan gangguan koneksi + tombol **Coba Lagi** |

### Contoh Snippet `CatalogDetailPage.jsx`

```jsx
import { useEffect, useState } from "react";
import { Link, useNavigate, useParams } from "react-router-dom";

export default function CatalogDetailPage() {
  const { id } = useParams();
  const navigate = useNavigate();
  const [product, setProduct] = useState(null);
  const [isLoading, setIsLoading] = useState(true);
  const [isNotFound, setIsNotFound] = useState(false);
  const [error, setError] = useState(null);

  useEffect(() => {
    const controller = new AbortController();

    async function loadDetail() {
      setIsLoading(true);
      setIsNotFound(false);
      setError(null);
      try {
        const res = await fetch(`https://dummyjson.com/products/${id}`, {
          signal: controller.signal,
        });
        if (res.status === 404) {
          setIsNotFound(true);
          return;
        }
        if (!res.ok) throw new Error(`Gagal memuat detail (HTTP ${res.status})`);
        setProduct(await res.json());
      } catch (err) {
        if (err.name !== "AbortError") setError(err.message);
      } finally {
        if (!controller.signal.aborted) setIsLoading(false);
      }
    }

    loadDetail();
    return () => controller.abort();
  }, [id]);

  if (isLoading) return <p className="py-12 text-center text-sm text-slate-500">Memuat detail produk...</p>;

  if (isNotFound) {
    return (
      <div className="mx-auto max-w-md rounded-2xl border border-amber-200 bg-amber-50 p-8 text-center">
        <h1 className="text-xl font-bold text-amber-900">Item Tidak Ditemukan</h1>
        <p className="mt-2 text-sm text-amber-700">Produk dengan ID #{id} tidak tersedia di katalog.</p>
        <Link to="/catalog" className="mt-5 inline-block rounded-lg bg-indigo-600 px-4 py-2 text-sm font-semibold text-white">
          Kembali ke Katalog
        </Link>
      </div>
    );
  }

  if (error) return <p className="text-sm text-rose-600">{error}</p>;

  return (
    <article className="rounded-2xl border border-slate-200 bg-white p-6 shadow-sm">
      <button
        type="button"
        onClick={() => (window.history.length > 2 ? navigate(-1) : navigate("/catalog"))}
        className="text-sm font-medium text-indigo-600 hover:underline"
      >
        ← Kembali
      </button>
      <div className="mt-4 grid grid-cols-1 gap-6 md:grid-cols-2">
        <img src={product.thumbnail} alt={product.title} className="w-full rounded-xl object-cover" />
        <div>
          <span className="rounded-full bg-indigo-50 px-3 py-1 text-xs font-semibold text-indigo-600">
            {product.category}
          </span>
          <h1 className="mt-3 text-2xl font-bold text-slate-900">{product.title}</h1>
          <p className="mt-2 text-sm text-slate-600">{product.description}</p>
          <p className="mt-4 text-2xl font-extrabold text-indigo-600">${product.price}</p>
        </div>
      </div>
    </article>
  );
}
```

### Aturan Perilaku UI

- **Deep-Link Ready:** Membuka tab browser baru dan langsung menempelkan `http://localhost:5173/catalog/3` harus langsung memuat detail produk ke-3 tanpa bergantung pada state halaman sebelumnya.
- **Re-fetch saat Param Berubah:** Jika di halaman detail terdapat tautan *"Produk Berikutnya"* (``<Link to={`/catalog/${Number(id) + 1}`}>``), perubahan `id` wajib memicu pengambilan data produk berikutnya berkat `[id]` di dependency array `useEffect`.

---

## Panduan Pengujian Mandiri

1. Buka `/catalog`, klik tombol **Lihat Detail** pada salah satu kartu, lalu klik tombol **← Kembali**: pastikan halaman kembali mulus ke daftar katalog.
2. Buka tab baru dan ketik langsung `http://localhost:5173/catalog/5`: pastikan detail produk ID `5` tampil lengkap.
3. Ketik langsung `http://localhost:5173/catalog/99999`: pastikan tampilan *Item Tidak Ditemukan* tampil rapi (bukan layar putih crash akibat `product.title` bernilai `null`) dan tombol `<Link to="/catalog">` berfungsi.

---

## Checklist Pengumpulan

- [ ] Route `/catalog/:id` terdaftar dan membaca parameter menggunakan `useParams()`.
- [ ] `useEffect` memiliki `[id]` di dependency array serta cleanup `AbortController`.
- [ ] Tombol **Kembali** menggunakan `useNavigate()` berfungsi baik dari alur katalog maupun akses URL langsung.
- [ ] Status `404` dari API menampilkan tampilan *Item Not Found* dengan `<Link to="/catalog">`.

---

[← Kembali ke Daftar Assignment](../README.md)
