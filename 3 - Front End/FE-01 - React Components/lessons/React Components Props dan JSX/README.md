# React Components, JSX & Props

## Tujuan Pembelajaran

Setelah mempelajari materi ini, kamu diharapkan mampu:

- Menginisialisasi proyek React modern menggunakan Vite serta memahami fungsi setiap file inti di dalam folder `src/`.
- Memahami konsep *Component-Based Architecture*, cara kerja Virtual DOM, dan aturan penulisan sintaks JSX.
- Membangun komponen fungsional yang *reusable* menggunakan `props`, nilai default, serta pola komposisi `children`.
- Merender daftar data array menggunakan `.map()` dengan `key` yang stabil serta menerapkan *conditional rendering* yang aman dari bug tampilan.

---

## Gambaran & Alur Konsep

React memecah antarmuka pengguna yang kompleks menjadi pohon komponen (*component tree*) berukuran kecil dan independen. Data mengalir **satu arah dari atas ke bawah** (*unidirectional data flow*) melalui `props`, sehingga setiap komponen mudah diprediksi layaknya fungsi JavaScript murni: diberi input `props` yang sama, ia menghasilkan struktur UI yang konsisten.

```mermaid
flowchart TB
    MAIN["main.jsx (createRoot)"] --> APP["App.jsx (Sumber Data Statis)"]
    APP --> NAV["Navbar (title)"]
    APP --> SEC["SectionPanel (title + children)"]
    SEC --> LIST["ProductList (products[])"]
    LIST --> C1["ProductCard (key, name, price, stock)"]
    LIST --> C2["ProductCard (key, name, price, stock)"]
    C1 --> BADGE["Badge (variant, children)"]
```

---

## Pembahasan Materi Inti

### 1. Functional Component & Aturan Sintaks JSX

Komponen di React modern ditulis sebagai fungsi JavaScript biasa yang namanya **wajib diawali huruf kapital (PascalCase)** dan mengembalikan elemen JSX. Di balik layar, bundler seperti Vite mengompilasi JSX menjadi pemanggilan `React.createElement(...)`.

Tiga aturan utama JSX yang wajib diingat:
- **Satu Root Element:** Setiap komponen harus mengembalikan satu elemen pembungkus induk (gunakan Fragment `<>...</>` jika tidak ingin menambah `<div>` ekstra di DOM).
- **Atribut camelCase & Self-Closing Tag:** Gunakan `className` sebagai pengganti `class`, `htmlFor` sebagai pengganti `for`, dan tutup semua elemen tunggal seperti `<img />` atau `<input />`.
- **Ekspresi JavaScript di Dalam `{}`:** Kurung kurawal hanya menerima *expression* (variabel, pemanggilan fungsi, ternary `a ? b : c`), bukan *statement* seperti `if/else` atau `for`.

```jsx
export default function GreetingBanner({ userName = "Peserta" }) {
  return (
    <>
      <h1 className="page-title">Selamat datang, {userName}!</h1>
      <p>Mulai rakit antarmuka modular pertamamu dengan React.</p>
    </>
  );
}
```

### 2. Mengirim Data dengan `Props` & Komposisi `children`

`Props` (*properties*) adalah argumen objek yang dikirim komponen induk (*parent*) ke komponen anak (*child*). `Props` bersifat **read-only (immutable)** — komponen anak dilarang mengubah nilai `props` yang diterimanya.

Selain mengirim data primitif atau objek, React menyediakan prop spesial bernama `children` yang otomatis berisi elemen apa pun yang disisipkan di antara tag pembuka dan penutup komponen. Pola ini ideal untuk komponen pembungkus seperti `Card`, `Modal`, atau `DashboardLayout`.

```jsx
function Panel({ title, action, children }) {
  return (
    <section className="panel">
      <header className="panel-header">
        <h2>{title}</h2>
        {action ? <div>{action}</div> : null}
      </header>
      <div className="panel-body">{children}</div>
    </section>
  );
}
```

### 3. Rendering List (`.map()` + `key`) & Conditional Rendering Aman

Untuk menampilkan koleksi data, transformasikan array menggunakan `.map()` menjadi array elemen JSX. Setiap elemen hasil `.map()` wajib memiliki prop `key` unik yang berasal dari ID data (misalnya `item.id`), bukan indeks urutan array, agar proses rekonsiliasi Virtual DOM tetap akurat ketika urutan item berubah.

Untuk *conditional rendering*, berhati-hatilah terhadap nilai angka `0` pada operator `&&`. Ekspresi `{discount && <span>Promo</span>}` akan mencetak angka `0` ke layar saat `discount === 0` karena JavaScript langsung mengembalikan operand falsy pertama. Selalu ubah kondisi menjadi boolean eksplisit (`discount > 0 ? ... : null`).

```jsx
{discount > 0 ? <span className="badge-sale">Hemat {discount}%</span> : null}
```

---

## Contoh Implementasi Lengkap

Berikut contoh utuh penggabungan komponen pembungkus `Card`, komponen `StockBadge`, rendering list `.map()`, penanganan kondisi diskon, dan *empty state*:

```jsx
function StockBadge({ stock }) {
  if (stock === 0) return <span className="badge danger">Stok Habis</span>;
  if (stock <= 3) return <span className="badge warning">Sisa {stock} unit</span>;
  return <span className="badge success">Tersedia</span>;
}

function Card({ title, headerRight, children }) {
  return (
    <article className="card">
      <div className="card-top">
        <h3>{title}</h3>
        {headerRight}
      </div>
      <div className="card-content">{children}</div>
    </article>
  );
}

export default function CatalogPreview({ products = [] }) {
  if (products.length === 0) {
    return <p className="empty-state">Belum ada produk untuk ditampilkan.</p>;
  }

  return (
    <div className="catalog-grid">
      {products.map((product) => {
        const finalPrice = Math.round(product.price * (1 - product.discountPercent / 100));

        return (
          <Card
            key={product.id}
            title={product.name}
            headerRight={<StockBadge stock={product.stock} />}
          >
            <p className="category">{product.category}</p>
            <div className="price-row">
              <strong>Rp {finalPrice.toLocaleString("id-ID")}</strong>
              {product.discountPercent > 0 ? (
                <del>Rp {product.price.toLocaleString("id-ID")}</del>
              ) : null}
            </div>
            <button type="button" disabled={product.stock === 0}>
              {product.stock === 0 ? "Tidak Tersedia" : "Beli Sekarang"}
            </button>
          </Card>
        );
      })}
    </div>
  );
}
```

---

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Menulis nama komponen dengan huruf kecil (`function profileCard()`):** React menganggap tag `<profileCard />` sebagai tag HTML bawaan browser yang tidak dikenal. **Solusi:** Selalu gunakan PascalCase (`function ProfileCard()`).
- **Angka `0` bocor ke layar akibat `{items.length && <List />}`:** Saat `items.length` bernilai `0`, React merender teks `0` ke DOM. **Solusi:** Gunakan perbandingan boolean eksplisit `{items.length > 0 ? <List /> : <Empty />}`.
- **Memakai `index` array sebagai `key` pada daftar dinamis:** Dapat menyebabkan data atau status elemen tertukar saat item dihapus atau diurutkan. **Solusi:** Gunakan ID unik dari data (`key={item.id}`).
- **Memodifikasi `props` di dalam komponen anak (`props.price = 0`):** Melanggar prinsip immutability React dan menimbulkan bug tak terduga. **Solusi:** Hitung nilai turunan ke dalam variabel lokal baru (`const finalPrice = ...`).

---

## Checklist Pemahaman

- [ ] Saya dapat membuat dan menjalankan proyek React baru dengan Vite di `http://localhost:5173`.
- [ ] Saya memahami perbedaan penulisan atribut HTML biasa dengan JSX (`className`, `htmlFor`, `style={{ ... }}`).
- [ ] Saya mampu memecah halaman menjadi komponen modular menggunakan destructuring `props`, default value, dan `children`.
- [ ] Saya dapat merender array objek dengan `.map()` dan `key` unik serta menangani kondisi diskon, stok habis, dan *empty state*.

---

[← Kembali ke Daftar Lessons](../README.md)
