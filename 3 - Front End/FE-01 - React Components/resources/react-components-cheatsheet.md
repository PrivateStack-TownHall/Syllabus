# Cheatsheet — React Components, JSX & Props

## 1. CLI Setup & Struktur Proyek Vite + React

```bash
# Inisialisasi proyek React (JavaScript) dengan Vite
npm create vite@latest my-react-app -- --template react
cd my-react-app
npm install

# Menjalankan development server (default: http://localhost:5173)
npm run dev

# Membuat build produksi di folder dist/ & preview lokal
npm run build
npm run preview
```

| File / Folder | Peran Utama |
| --- | --- |
| `index.html` | Satu-satunya file HTML utama tempat `<div id="root"></div>` berada |
| `src/main.jsx` | Entry point JavaScript yang memasang komponen `<App />` ke `#root` via `createRoot` |
| `src/App.jsx` | Komponen akar (*root component*) tempat merakit layout dan halaman |
| `src/components/` | Konvensi folder untuk menyimpan komponen UI yang dapat dipakai ulang |
| `src/data/` | Konvensi folder untuk menyimpan data statis/konstanta selama tahap prototyping |

---

## 2. Tabel Perbandingan HTML vs JSX

| Kasus Penggunaan | HTML Standar | Sintaks JSX di React | Catatan Penting |
| --- | --- | --- | --- |
| Class CSS | `class="card"` | `className="card"` | `class` adalah reserved keyword di JS |
| Label input | `for="email"` | `htmlFor="email"` | Menghubungkan `<label>` dengan `id` input |
| Inline style | `style="font-size: 14px"` | `style={{ fontSize: "14px" }}` | Objek JS dengan properti camelCase |
| Void / self-closing tag | `<img src="...">` | `<img src="..." />` | Wajib ditutup dengan `/>` di JSX |
| Komentar di dalam markup | `<!-- komentar -->` | `{/* komentar */}` | Ditulis sebagai komentar JS di dalam `{}` |
| Menggabungkan tanpa wrapper | Tidak ada | `<>...</>` atau `<Fragment>` | Tidak menambah node `<div>` ekstra di DOM |
| Atribut boolean | `<button disabled>` | `<button disabled={isOut}>` | Otomatis aktif saat ekspresi bernilai `true` |

---

## 3. Pola Komponen & Props yang Sering Dipakai

### A. Destructuring Props + Default Value + Fallback Map

```jsx
const BADGE_VARIANTS = {
  info: "badge-info",
  success: "badge-success",
  warning: "badge-warning",
  danger: "badge-danger",
};

export function Badge({ variant = "info", children }) {
  const safeClass = BADGE_VARIANTS[variant] || BADGE_VARIANTS.info;
  return <span className={`badge ${safeClass}`}>{children}</span>;
}
```

### B. Komposisi Wrapper dengan `children` & Slot Props

```jsx
export function SectionPanel({ title, subtitle, action = null, children }) {
  return (
    <section className="section-panel">
      <header className="section-header">
        <div>
          <h2>{title}</h2>
          {subtitle ? <p className="muted">{subtitle}</p> : null}
        </div>
        {action ? <div className="section-action">{action}</div> : null}
      </header>
      <div className="section-body">{children}</div>
    </section>
  );
}
```

### C. Pola Conditional Rendering & List Mapping Aman

```jsx
export function ProductGrid({ items = [] }) {
  // 1. Guard clause / Early return untuk Empty State
  if (items.length === 0) {
    return <div className="empty-box">Tidak ada produk yang tersedia.</div>;
  }

  // 2. Render list dengan key berbasis ID unik data
  return (
    <div className="grid">
      {items.map((item) => (
        <article key={item.id} className="product-card">
          <h3>{item.name}</h3>
          <p>Rp {item.price.toLocaleString("id-ID")}</p>
          {/* Gunakan perbandingan boolean eksplisit agar angka 0 tidak ikut tercetak */}
          {item.discountPercent > 0 ? (
            <span>Diskon {item.discountPercent}%</span>
          ) : null}
        </article>
      ))}
    </div>
  );
}
```

---

## 4. Ringkasan Pola Conditional Rendering

| Pola Sintaks | Kapan Digunakan | Contoh Aman |
| --- | --- | --- |
| *Early Return* (`if`) | Menangani kondisi *empty*, *loading*, atau *error* di awal fungsi komponen | `if (!user) return <GuestBanner />;` |
| Ternary (`cond ? A : B`) | Memilih satu dari dua tampilan di dalam JSX | `{isAvailable ? "Tersedia" : "Penuh"}` |
| Ternary dengan `null` | Menampilkan elemen opsional tanpa risiko mencetak angka `0` | `{count > 0 ? <Badge>{count}</Badge> : null}` |
| Logical AND (`bool && A`) | Hanya jika sisi kiri **dijamin bertipe boolean murni** | `{Boolean(isAdmin) && <AdminMenu />}` |

---

## 5. Tabel Kesalahan Umum (Common Pitfalls)

| Gejala Masalah | Penyebab | Solusi Cepat |
| --- | --- | --- |
| Komponen tidak muncul & tag tertulis huruf kecil di DOM | Nama fungsi komponen memakai camelCase (`myCard`) | Ubah nama fungsi & pemanggilan menjadi PascalCase (`MyCard`) |
| Angka `0` muncul tiba-tiba di dalam kartu/halaman | Menulis `{stock && <Badge />}` saat `stock === 0` | Ubah menjadi `{stock > 0 ? <Badge /> : null}` |
| Error `Adjacent JSX elements must be wrapped...` | Mengembalikan dua tag sejajar tanpa satu root induk | Bungkus dengan Fragment `<>...</>` |
| Warning `Each child in a list should have a unique "key"` | Lupa menaruh `key` atau menaruh `key` di dalam komponen anak, bukan di elemen terluar `.map()` | Pasang `key={item.id}` langsung pada elemen/komponen terluar di callback `.map()` |
| Komponen tidak tampil saat diimpor | Ketidakcocokan `export default` vs *named import* `{ Comp }` | Samakan: `export default Comp` → `import Comp`, atau `export function Comp` → `import { Comp }` |

---

## 6. Checklist Debugging Cepat

- [ ] Apakah semua nama file dan fungsi komponen sudah memakai **PascalCase**?
- [ ] Apakah setiap pemanggilan `.map()` memiliki `key={item.id}` pada elemen paling luar yang dikembalikan callback?
- [ ] Apakah ada ekspresi `{angka && <JSX />}` yang berpotensi mencetak `0`?
- [ ] Apakah Console Chrome DevTools bersih dari warning `Invalid DOM property` (`class` / `for`)?
- [ ] Apakah komponen masih aman dirender ketika prop opsional (seperti `skills` atau `items`) tidak dikirim?

---

[← Kembali ke Resources](./README.md)
