# Assignment 4 - Audit Performa SEO Metadata dan Custom Error Boundary

## Gambaran Tugas

Tahap terakhir sebelum sebuah aplikasi React layak dipamerkan di portofolio profesional adalah **Production Hardening & Polishing**: melengkapi metadata HTML/SEO agar tautan aplikasi tampil menarik saat dibagikan di LinkedIn/WhatsApp, memasang jaring pengaman **Custom Error Boundary** agar pengguna tidak pernah menghadapi layar putih kosong (*White Screen of Death*), memecah bundel dengan **Code Splitting (`React.lazy` + `Suspense`)**, serta mengaudit skor kualitasnya menggunakan **Google Lighthouse**.

---

## Prasyarat & Struktur Folder

Kembangkan langsung pada repositori proyek React yang sudah terhubung ke Vercel pada Assignment 1–3:

```bash
npm run build
npm run preview
```

Pastikan file-file berikut tersedia dan diperbarui di proyekmu:

```txt
my-react-spa/
├── index.html
├── public/
│   └── favicon.svg
├── README.md
└── src/
    ├── components/
    │   ├── ErrorBoundary.jsx
    │   └── PageLoader.jsx
    └── App.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Lengkapi SEO Metadata & Favicon di `index.html`**
   - Ubah `<html lang="id">`, pasang favicon kustom di `public/favicon.svg` (bukan ikon default Vite), serta tulis `<title>` spesifik dan `<meta name="description" content="...">`.
   - Tambahkan minimal 3 tag Open Graph (`og:title`, `og:description`, `og:type`) agar preview link aplikasi informatif saat dibagikan.
2. **Langkah 2 — Bangun `ErrorBoundary` & Fallback Ramah**
   - Buat class component `src/components/ErrorBoundary.jsx` menggunakan `static getDerivedStateFromError(error)` dan `componentDidCatch(error, info)`.
   - Sediakan UI fallback yang sopan dengan tombol **Muat Ulang Aplikasi** (`window.location.assign("/")`) dan bungkus pohon aplikasi utama di `App.jsx` atau `main.jsx`.
3. **Langkah 3 — Terapkan `React.lazy` & `<Suspense>` pada Minimal 2 Halaman**
   - Ubah import minimal 2 halaman sekunder/berat (misalnya halaman Form CRUD, Detail, atau Cart/Dashboard) menjadi `const CartPage = lazy(() => import("./pages/CartPage"))`.
   - Bungkus `<Routes>` dengan `<Suspense fallback={<PageLoader />}>` dan verifikasi saat `npm run build` bahwa Vite menghasilkan beberapa chunk JS terpisah di `dist/assets/`.
4. **Langkah 4 — Jalankan Audit Chrome Lighthouse & Dokumentasikan di `README.md`**
   - Redeploy ke Vercel, buka URL produksi di jendela **Chrome Incognito**, buka DevTools → tab **Lighthouse**, pilih kategori *Performance*, *Accessibility*, *Best Practices*, dan *SEO*, lalu klik **Analyze page load**.
   - Catat URL live Vercel serta keempat skor Lighthouse tersebut di dalam `README.md` repositorimu.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Target Standar Audit Produksi

| Aspek Audit | Indikator Keberhasilan |
| --- | --- |
| **SEO & Head** | `<title>`, `meta[name="description"]`, `lang="id"`, `og:title`, & favicon kustom aktif |
| **Resilience** | `ErrorBoundary` menangkap throw error saat render dan menampilkan tombol pemulihan |
| **Code Splitting** | Output `npm run build` menampilkan chunk halaman terpisah hasil `React.lazy()` |
| **Lighthouse** | Skor *Accessibility*, *Best Practices*, dan *SEO* masing-masing idealnya `>= 85` |

### Contoh Komponen `PageLoader.jsx` untuk Fallback `<Suspense>`

```jsx
export default function PageLoader() {
  return (
    <div
      role="status"
      aria-live="polite"
      className="flex min-h-[50vh] flex-col items-center justify-center gap-3 text-slate-500"
    >
      <div className="h-8 w-8 animate-spin rounded-full border-4 border-slate-200 border-t-indigo-600" />
      <p className="text-sm font-medium">Menyiapkan halaman...</p>
    </div>
  );
}
```

### Aturan Perilaku UI

- **Anti White-Screen:** Jika sebuah komponen anak melempar `new Error("Simulasi crash")`, browser tidak menampilkan halaman kosong putih, melainkan kartu pemulihan dari `ErrorBoundary`.
- **Aksesibilitas Dasar:** Semua gambar memiliki `alt`, semua tombol ikon memiliki `aria-label`, dan kontras teks mudah dibaca sehingga skor *Accessibility* Lighthouse tinggi.

---

## Panduan Pengujian Mandiri

1. Uji `ErrorBoundary` secara lokal dengan membuat kondisi pemicu sementara (mis. query `?simulateCrash=1` yang melempar `throw new Error("Tes ErrorBoundary")`), pastikan layar fallback + tombol *Reload* berfungsi, lalu hapus/nonaktifkan pemicu sementara bila tidak diperlukan.
2. Jalankan `npm run build` di terminal dan amati daftar file di `dist/assets/`: pastikan terdapat lebih dari satu file `.js` (tanda `React.lazy` berhasil memecah bundel halaman).
3. Buka URL produksi Vercel di **jendela Incognito**, jalankan audit **Lighthouse** (mode Desktop & Mobile), perbaiki temuan mudah (seperti `alt` gambar atau `meta description` yang terlewat), lalu cantumkan hasil akhirnya di `README.md`.

---

## Checklist Pengumpulan

- [ ] `index.html` memiliki `lang="id"`, `<title>`, `meta description`, tag Open Graph, dan favicon kustom.
- [ ] Komponen `ErrorBoundary` membungkus aplikasi dan menampilkan UI fallback + tombol pemulihan saat terjadi runtime crash.
- [ ] Minimal 2 komponen halaman dimuat menggunakan `React.lazy` + `<Suspense>` dan menghasilkan chunk terpisah saat `npm run build`.
- [ ] Audit Lighthouse telah dijalankan pada URL produksi Vercel dan skornya terdokumentasi di `README.md` proyek.

---

[← Kembali ke Daftar Assignment](../README.md)
