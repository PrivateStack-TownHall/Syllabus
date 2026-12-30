# useEffect, Fetch API & Async State Management

## Tujuan Pembelajaran

Setelah mempelajari materi ini, kamu diharapkan mampu:

- Memahami siklus hidup efek samping (*side effects*) pada functional component menggunakan `useEffect`, aturan *dependency array*, serta fungsi *cleanup*.
- Mengambil data dari REST API menggunakan **Fetch API** maupun **Axios** lengkap dengan penanganan tiga state antarmuka wajib: `isLoading`, `error`, dan `data` (termasuk *empty state*).
- Mencegah *race condition* dan pembaruan state pada komponen yang sudah *unmount* menggunakan `AbortController`.
- Menerapkan pola *debouncing* pada input pencarian dan memisahkan logika HTTP ke dalam *service layer* yang bersih.

---

## Gambaran & Alur Konsep

Fungsi render komponen React harus bersifat murni (*pure*) — ia hanya bertugas menghitung tampilan JSX dari `props` dan `state` saat ini. Operasi yang berinteraksi dengan dunia luar, seperti memanggil REST API lewat jaringan, memasang timer `setTimeout`, atau mendaftarkan event listener `window`, disebut **side effects** dan dijalankan di dalam `useEffect` setelah React selesai merender DOM.

```mermaid
flowchart LR
    MNT["Komponen Render / Dependency Berubah"] --> EFF["useEffect Dijalankan"]
    EFF --> LOAD["Set isLoading = true, error = null"]
    LOAD --> REQ["Fetch / Axios Request (+ AbortController)"]
    REQ -- "Sukses (2xx)" --> OK["Set data & isLoading = false"]
    REQ -- "Gagal (4xx/5xx/Network)" --> ERR["Set error & isLoading = false"]
    EFF -. "Unmount / Re-run" .-> CLN["Cleanup: controller.abort() / clearTimeout()"]
```

---

## Pembahasan Materi Inti

### 1. Siklus `useEffect`, Dependency Array & Cleanup

`useEffect(setupFn, dependencies)` menerima dua argumen: fungsi efek dan array dependensi yang menentukan **kapan** efek dijalankan ulang:
- **Tanpa array kedua:** Berjalan di *setiap* selesai render (berbahaya memicu *infinite loop* jika di dalamnya memanggil `setState`).
- **Array kosong `[]`:** Hanya berjalan sekali ketika komponen pertama kali dipasang (*mount*).
- **Berisi nilai `[category, page]`:** Berjalan saat *mount* dan setiap kali `category` atau `page` berubah nilai.

Jika fungsi di dalam `useEffect` mengembalikan sebuah fungsi (*return cleanup function*), React otomatis memanggil fungsi cleanup tersebut **sebelum efek berikutnya berjalan** dan **saat komponen dilepas (*unmount*)**.

```jsx
useEffect(() => {
  const timerId = setTimeout(() => {
    setDebouncedQuery(searchInput.trim());
  }, 400);

  // Cleanup: batalkan timer lama jika user mengetik huruf baru sebelum 400ms
  return () => clearTimeout(timerId);
}, [searchInput]);
```

### 2. Tiga State Async Wajib & Jebakan `res.ok` pada Fetch API

Setiap pemanggilan data asinkron wajib direpresentasikan ke pengguna melalui minimal tiga state: `data`, `isLoading`, dan `error`.

Perbedaan penting antara `fetch` bawaan browser dan `axios`:
- **`fetch()` TIDAK melempar error otomatis pada status HTTP `404` atau `500`** — Promise `fetch` hanya *reject* jika jaringan putus atau request dibatalkan. Oleh karena itu, kamu **wajib memeriksa `if (!res.ok) throw new Error(...)`** sebelum memanggil `await res.json()`.
- **`axios`** otomatis melempar error untuk status di luar `2xx` dan langsung menyediakan payload JSON terurai di `response.data`.

```jsx
// Catatan penting: callback utama useEffect TIDAK BOLEH diberi keyword async langsung!
// Definisikan fungsi async di dalamnya, lalu panggil.
useEffect(() => {
  const controller = new AbortController();

  async function loadPosts() {
    setIsLoading(true);
    setError(null);
    try {
      const res = await fetch("https://jsonplaceholder.typicode.com/posts?_limit=6", {
        signal: controller.signal,
      });
      if (!res.ok) {
        throw new Error(`Gagal memuat data (HTTP ${res.status})`);
      }
      const json = await res.json();
      setPosts(json);
    } catch (err) {
      if (err.name !== "AbortError") {
        setError(err.message || "Terjadi gangguan jaringan.");
      }
    } finally {
      if (!controller.signal.aborted) {
        setIsLoading(false);
      }
    }
  }

  loadPosts();
  return () => controller.abort();
}, []);
```

### 3. Mencegah Race Condition & Memisahkan Axios Service Layer

Bayangkan pengguna mengklik filter kategori **Laptop** (respons lambat, 2 detik) lalu segera mengklik **Aksesoris** (respons cepat, 0.3 detik). Tanpa pembatalan request, respons **Laptop** yang datang belakangan akan menimpa daftar **Aksesoris** di layar! Masalah ini disebut **race condition** dan diselesaikan dengan mengirim `controller.signal` lalu memanggil `controller.abort()` di dalam cleanup `useEffect`.

Untuk proyek nyata, jangan menebar URL hardcoded di dalam JSX — buat instance `axios.create` di `src/lib/apiClient.js` dan bungkus endpoint di `src/services/`.

---

## Contoh Implementasi Lengkap

Berikut contoh komponen pencarian produk lengkap yang memadukan **debounce 400ms**, **AbortController**, penanganan **loading / error + tombol Retry / empty state**, serta pemicu `reloadKey` untuk mencoba ulang tanpa me-reload halaman browser:

```jsx
import { useEffect, useState } from "react";

export default function ProductDirectory() {
  const [searchInput, setSearchInput] = useState("");
  const [debouncedQuery, setDebouncedQuery] = useState("");
  const [products, setProducts] = useState([]);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState(null);
  const [reloadKey, setReloadKey] = useState(0);

  // Effect 1: Debounce input pencarian selama 400ms
  useEffect(() => {
    const timer = setTimeout(() => setDebouncedQuery(searchInput.trim()), 400);
    return () => clearTimeout(timer);
  }, [searchInput]);

  // Effect 2: Fetch data setiap kali debouncedQuery atau reloadKey berubah
  useEffect(() => {
    const controller = new AbortController();

    async function fetchProducts() {
      setIsLoading(true);
      setError(null);
      try {
        const url = debouncedQuery
          ? `https://dummyjson.com/products/search?q=${encodeURIComponent(debouncedQuery)}&limit=8`
          : "https://dummyjson.com/products?limit=8";

        const res = await fetch(url, { signal: controller.signal });
        if (!res.ok) throw new Error(`Server merespons dengan status ${res.status}`);

        const payload = await res.json();
        setProducts(payload.products || []);
      } catch (err) {
        if (err.name !== "AbortError") {
          setError(err.message || "Gagal menghubungi server.");
        }
      } finally {
        if (!controller.signal.aborted) {
          setIsLoading(false);
        }
      }
    }

    fetchProducts();
    return () => controller.abort();
  }, [debouncedQuery, reloadKey]);

  return (
    <section className="mx-auto max-w-5xl space-y-6 p-6">
      <div className="flex flex-col gap-3 sm:flex-row sm:items-center sm:justify-between">
        <h1 className="text-2xl font-bold text-slate-900">Eksplorasi Produk</h1>
        <input
          type="search"
          value={searchInput}
          onChange={(e) => setSearchInput(e.target.value)}
          placeholder="Cari nama produk..."
          className="w-full rounded-xl border border-slate-300 px-4 py-2 text-sm sm:w-72"
        />
      </div>

      {isLoading ? (
        <p className="text-sm text-slate-500">Memuat data produk...</p>
      ) : error ? (
        <div className="rounded-xl border border-rose-200 bg-rose-50 p-4 text-rose-700">
          <p className="text-sm font-medium">{error}</p>
          <button
            type="button"
            onClick={() => setReloadKey((k) => k + 1)}
            className="mt-3 rounded-lg bg-rose-600 px-3 py-1.5 text-xs font-semibold text-white"
          >
            Coba Lagi
          </button>
        </div>
      ) : products.length === 0 ? (
        <p className="rounded-xl border border-dashed p-8 text-center text-sm text-slate-500">
          Tidak ada produk yang cocok dengan kata kunci &ldquo;{debouncedQuery}&rdquo;.
        </p>
      ) : (
        <ul className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
          {products.map((item) => (
            <li key={item.id} className="rounded-xl border border-slate-200 bg-white p-4 shadow-sm">
              <img src={item.thumbnail} alt={item.title} className="aspect-video w-full rounded-lg object-cover" />
              <h2 className="mt-3 line-clamp-1 font-semibold text-slate-900">{item.title}</h2>
              <p className="mt-1 text-sm font-bold text-indigo-600">${item.price}</p>
            </li>
          ))}
        </ul>
      )}
    </section>
  );
}
```

---

## Kesalahan Umum & Solusinya

- **Menjadikan callback `useEffect` langsung `async` (`useEffect(async () => { ... }, [])`):** Fungsi `async` selalu mengembalikan `Promise`, padahal `useEffect` hanya boleh mengembalikan `undefined` atau fungsi cleanup. **Solusi:** Buat fungsi `async` di dalam body `useEffect`, lalu panggil fungsi tersebut.
- **Infinite Fetch Loop:** Memasukkan objek/array baru di dependency array atau lupa menulis `[]` saat di dalam effect terdapat `setData(...)`. **Solusi:** Masukkan hanya primitif penentu query (`[page, category, debouncedQuery]`).
- **Menganggap `AbortError` sebagai pesan error jaringan:** Saat user mengetik cepat atau berpindah tab di React `StrictMode`, request lama sengaja dibatalkan dan memicu error `AbortError` / `CanceledError`. **Solusi:** Abaikan error pembatalan dengan mengecek `err.name !== "AbortError"` (dan `!axios.isCancel(err)`).
- **Tidak mengecek `res.ok` pada `fetch()`:** Endpoint `404` tetap masuk ke blok `try` dan merusak state `data` dengan objek error JSON. **Solusi:** Selalu periksa `if (!res.ok) throw new Error(...)`.

---

## Checklist Pemahaman

- [ ] Saya memahami kapan `useEffect` dijalankan ketika tanpa dependency array, dengan `[]`, dan dengan `[dep1, dep2]`.
- [ ] Saya selalu menyediakan state `isLoading`, `error` (+ tombol *Retry*), serta *empty state* pada setiap komponen pemanggil API.
- [ ] Saya mampu mencegah *race condition* menggunakan `AbortController` di dalam cleanup `useEffect`.
- [ ] Saya dapat menerapkan *debounce* pada input pencarian sehingga aplikasi tidak menembak request di setiap ketikan huruf.

---

[← Kembali ke Daftar Lessons](../README.md)
