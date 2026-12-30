# React Router DOM, Nested Routes & SPA Navigation

## Tujuan Pembelajaran

Setelah mempelajari materi ini, kamu diharapkan mampu:

- Memahami cara kerja *Client-Side Routing* pada Single Page Application (SPA) menggunakan `react-router-dom` tanpa memuat ulang (*full page reload*) seluruh dokumen HTML.
- Merancang *Nested Routes* dengan komponen layout bersama (`Navbar`, `<Outlet />`, `Footer`) serta halaman fallback `404 Not Found` (`path="*"`).
- Membaca parameter URL dinamis menggunakan `useParams()` dan menyinkronkan state filter/pencarian dengan query string URL menggunakan `useSearchParams()`.
- Menerapkan navigasi deklaratif (`<Link>`, `<NavLink>`) maupun navigasi terprogram (`useNavigate()`, `useLocation()`) setelah aksi seperti submit form.

---

## Gambaran & Alur Konsep

Pada situs multi-halaman tradisional (*server-side routing*), setiap klik tautan `<a href="/about">` memaksa browser meminta dokumen HTML baru ke server dan menghancurkan seluruh state JavaScript di memori. Sebaliknya, **React Router DOM** mencegat perubahan URL melalui **HTML5 History API**, mencocokkan path aktif terhadap pohon `<Routes>`, dan hanya menukar komponen halaman di dalam slot `<Outlet />` secara instan.

```mermaid
flowchart TB
    BRW["BrowserRouter (History API)"] --> RTS["Routes Matcher"]
    RTS --> LAY["MainLayout (Navbar + Outlet + Footer)"]
    LAY --> HOME["index (/) -> HomePage"]
    LAY --> CAT["/catalog -> CatalogPage (useSearchParams)"]
    LAY --> DET["/catalog/:id -> ProductDetailPage (useParams)"]
    LAY --> NF["* -> NotFoundPage (404)"]
```

---

## Pembahasan Materi Inti

### 1. Deklarasi Router, Nested Layout (`<Outlet />`) & `<NavLink>`

Agar bagian `Navbar` dan `Footer` tidak ditulis berulang di setiap halaman, bungkus rute-rute anak di dalam satu `<Route element={<MainLayout />}>`. Di dalam `MainLayout`, letakkan komponen `<Outlet />` sebagai titik tempat halaman anak akan dirender.

Untuk menu navigasi, selalu gunakan `<Link>` atau `<NavLink>` alih-alih tag `<a href="...">`. `<NavLink>` menyediakan fungsi `className={({ isActive }) => ...}` otomatis; tambahkan prop `end` pada menu root `to="/"` agar menu Home tidak ikut menyala terus saat user berada di `/catalog`.

```jsx
import { NavLink, Outlet } from "react-router-dom";

export function MainLayout() {
  const navClass = ({ isActive }) =>
    isActive ? "font-semibold text-indigo-600" : "text-slate-600 hover:text-slate-900";

  return (
    <div className="flex min-h-screen flex-col bg-slate-50">
      <header className="border-b bg-white px-6 py-4">
        <nav className="mx-auto flex max-w-6xl items-center gap-6">
          <NavLink to="/" end className={navClass}>Home</NavLink>
          <NavLink to="/catalog" className={navClass}>Catalog</NavLink>
          <NavLink to="/about" className={navClass}>About</NavLink>
        </nav>
      </header>
      <main className="mx-auto w-full max-w-6xl flex-1 p-6">
        <Outlet />
      </main>
      <footer className="border-t bg-white py-4 text-center text-xs text-slate-500">
        © NovaCatalog SPA
      </footer>
    </div>
  );
}
```

### 2. Dynamic Route (`useParams`) & Query String (`useSearchParams`)

Dua hook pembaca URL memiliki tanggung jawab yang berbeda:
- **`useParams()`** membaca segmen identitas resource dari pola path seperti `/catalog/:id` (misalnya `/catalog/42` menghasilkan `{ id: "42" }`). Perlu diingat bahwa seluruh nilai params selalu bertipe `string`.
- **`useSearchParams()`** membaca dan memperbarui query string opsional setelah tanda `?` (misalnya `/catalog?search=meja&category=furniture&page=2`). Menyimpan state filter di URL membuat hasil filter tetap bertahan saat browser di-refresh dan tautannya bisa langsung dibagikan ke orang lain.

```jsx
import { useSearchParams } from "react-router-dom";

export function CatalogFilterToolbar() {
  const [searchParams, setSearchParams] = useSearchParams();
  const category = searchParams.get("category") || "all";

  const handleCategoryChange = (nextCategory) => {
    const next = new URLSearchParams(searchParams);
    if (nextCategory === "all") next.delete("category");
    else next.set("category", nextCategory);
    next.set("page", "1"); // Reset ke halaman 1 setiap filter berubah
    setSearchParams(next);
  };

  return (
    <select value={category} onChange={(e) => handleCategoryChange(e.target.value)}>
      <option value="all">Semua Kategori</option>
      <option value="laptops">Laptops</option>
      <option value="furniture">Furniture</option>
    </select>
  );
}
```

### 3. Navigasi Terprogram (`useNavigate`) & Location State (`useLocation`)

Ketika perpindahan halaman dipicu oleh penyelesaian logika JavaScript — misalnya setelah form tambah produk berhasil disubmit atau tombol *Kembali* diklik — gunakan hook `useNavigate()`. Kamu juga dapat menyisipkan pesan sementara (*flash state*) melalui opsi `state` lalu membacanya di halaman tujuan menggunakan `useLocation()`.

```jsx
const navigate = useNavigate();

async function handleSubmit(e) {
  e.preventDefault();
  await saveItem(formData);
  navigate("/catalog", {
    replace: true,
    state: { flashMessage: "Produk baru berhasil ditambahkan!" },
  });
}
```

---

## Contoh Implementasi Lengkap

Berikut konfigurasi pohon routing lengkap dari `App.jsx` hingga halaman detail dinamis dan fallback `404 Not Found`:

```jsx
import { BrowserRouter, Link, Route, Routes, useNavigate, useParams } from "react-router-dom";
import { MainLayout } from "./layouts/MainLayout";

const ITEMS = [
  { id: "101", name: "Mechanical Keyboard K2", category: "Accessories", price: 1250000 },
  { id: "102", name: "Ultrawide Monitor 34", category: "Monitors", price: 5400000 },
];

function CatalogListPage() {
  return (
    <section className="space-y-4">
      <h1 className="text-2xl font-bold text-slate-900">Daftar Katalog</h1>
      <div className="grid grid-cols-1 gap-4 sm:grid-cols-2">
        {ITEMS.map((item) => (
          <article key={item.id} className="rounded-xl border bg-white p-5 shadow-sm">
            <p className="text-xs font-medium text-indigo-600">{item.category}</p>
            <h2 className="mt-1 text-lg font-semibold text-slate-900">{item.name}</h2>
            <p className="mt-2 text-sm text-slate-600">Rp {item.price.toLocaleString("id-ID")}</p>
            <Link
              to={`/catalog/${item.id}`}
              className="mt-4 inline-block rounded-lg bg-indigo-600 px-3.5 py-2 text-xs font-semibold text-white"
            >
              Lihat Detail →
            </Link>
          </article>
        ))}
      </div>
    </section>
  );
}

function CatalogDetailPage() {
  const { id } = useParams();
  const navigate = useNavigate();
  const item = ITEMS.find((entry) => entry.id === id);

  if (!item) {
    return (
      <div className="rounded-xl border border-amber-200 bg-amber-50 p-6">
        <h1 className="text-lg font-bold text-amber-900">Produk Tidak Ditemukan</h1>
        <p className="mt-1 text-sm text-amber-700">Item dengan ID &ldquo;{id}&rdquo; tidak terdaftar.</p>
        <Link to="/catalog" className="mt-4 inline-block text-sm font-semibold text-indigo-600">
          ← Kembali ke Katalog
        </Link>
      </div>
    );
  }

  return (
    <article className="rounded-2xl border bg-white p-6 shadow-sm">
      <button type="button" onClick={() => navigate(-1)} className="text-xs text-slate-500 hover:underline">
        ← Kembali
      </button>
      <h1 className="mt-3 text-2xl font-bold text-slate-900">{item.name}</h1>
      <p className="mt-2 text-lg font-semibold text-indigo-600">
        Rp {item.price.toLocaleString("id-ID")}
      </p>
    </article>
  );
}

function NotFoundPage() {
  return (
    <div className="py-16 text-center">
      <h1 className="text-4xl font-extrabold text-slate-900">404</h1>
      <p className="mt-2 text-sm text-slate-600">Halaman yang kamu tuju tidak tersedia.</p>
      <Link to="/" className="mt-5 inline-block rounded-lg bg-indigo-600 px-4 py-2 text-sm font-semibold text-white">
        Ke Beranda
      </Link>
    </div>
  );
}

export default function App() {
  return (
    <BrowserRouter>
      <Routes>
        <Route element={<MainLayout />}>
          <Route index element={<CatalogListPage />} />
          <Route path="catalog" element={<CatalogListPage />} />
          <Route path="catalog/:id" element={<CatalogDetailPage />} />
          <Route path="*" element={<NotFoundPage />} />
        </Route>
      </Routes>
    </BrowserRouter>
  );
}
```

---

## Kesalahan Umum & Solusinya

- **Memakai `<a href="/catalog">` untuk navigasi internal:** Menyebabkan browser melakukan *hard reload* dan mereset seluruh state React/Context/Redux. **Solusi:** Gunakan `<Link to="/catalog">` atau `<NavLink to="/catalog">`.
- **Membandingkan `useParams().id` langsung dengan ID angka (`item.id === id`):** `id` dari URL selalu bertipe `string` (`"3"`), sehingga `3 === "3"` menghasilkan `false`. **Solusi:** Konversi secara konsisten (`String(item.id) === id` atau `Number(id)`).
- **Lupa menaruh `<Outlet />` di dalam komponen Layout:** Header dan Footer muncul, tetapi isi seluruh halaman anak tampak kosong putih. **Solusi:** Pastikan `MainLayout` merender `<Outlet />` di dalam elemen `<main>`.
- **Memanggil `useNavigate()` di luar `<BrowserRouter>`:** Memicu crash `useNavigate() may be used only in the context of a <Router> component`. **Solusi:** Bungkus `<App />` dengan `<BrowserRouter>` di `src/main.jsx`.

---

## Checklist Pemahaman

- [ ] Saya memahami perbedaan *client-side routing* (SPA) dan *server-side routing* tradisional.
- [ ] Saya dapat menyusun shared layout menggunakan Nested `<Route>`, `<Outlet />`, dan `<NavLink end>`.
- [ ] Saya mampu membangun halaman detail dinamis memakai `useParams()` beserta penanganan `404 Not Found`.
- [ ] Saya dapat menyimpan filter pencarian di URL memakai `useSearchParams()` dan melakukan redirect terprogram dengan `useNavigate()`.

---

[← Kembali ke Daftar Lessons](../README.md)
