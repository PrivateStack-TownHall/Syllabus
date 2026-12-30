# Assignment 4 - Dashboard Shell Responsif Sidebar dan Table

## Gambaran Tugas

Hampir setiap aplikasi web modern — termasuk dashboard admin CRUD dan panel Host pada studi kasus akhir — membutuhkan kerangka tata letak (*App Shell*) yang terdiri dari **Sidebar navigasi**, **Topbar**, **Kartu ringkasan KPI**, dan **Tabel data**.

Pada tugas ini, kamu akan membangun **Admin Dashboard Shell** responsif yang menampilkan sidebar kiri permanen di layar tablet/desktop (`hidden md:flex w-60 shrink-0`), *slide-over drawer* dengan backdrop gelap di layar mobile, topbar pencarian & profil user, 4 kartu statistik KPI, serta tabel transaksi dengan scroll horizontal aman (`overflow-x-auto`).

---

## Prasyarat & Struktur Folder

Inisialisasi proyek Vite React + Tailwind CSS + `lucide-react`:

```bash
npm create vite@latest fe03-dashboard-shell -- --template react
cd fe03-dashboard-shell
npm install tailwindcss @tailwindcss/vite lucide-react
npm run dev
```

Susun struktur folder proyek seperti berikut:

```txt
src/
├── components/
│   ├── DashboardLayout.jsx
│   ├── KpiCard.jsx
│   ├── OrdersTable.jsx
│   ├── SidebarNav.jsx
│   └── Topbar.jsx
├── data/
│   └── dashboardData.js
├── App.jsx
├── index.css
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan Data KPI & Transaksi**
   - Buat `src/data/dashboardData.js` berisi **4 objek KPI** (mis. *Total Pendapatan*, *Pesanan Baru*, *Pelanggan Aktif*, *Tingkat Konversi*) lengkap dengan persentase tren (`+12.4%` / `-2.1%`).
   - Tambahkan minimal **6 baris data transaksi** (`id`, `customer`, `email`, `product`, `date`, `status` dengan variasi `paid` / `pending` / `canceled`, dan `amount`).
2. **Langkah 2 — Bangun `SidebarNav` & Drawer Mobile di `DashboardLayout`**
   - Di desktop (`md:flex`), tampilkan sidebar kiri tetap `w-60 shrink-0 flex-col border-r border-slate-200 bg-white`.
   - Di mobile (`md:hidden`), ketika `isSidebarOpen === true`, render overlay `fixed inset-0 z-50 flex` berisi backdrop `bg-slate-900/50` (klik backdrop menutup sidebar) dan panel sidebar `w-64 bg-white`.
3. **Langkah 3 — Bangun `Topbar` dengan Search Filter & Avatar**
   - Pasang tombol buka sidebar (`md:hidden`) di sisi kiri topbar, `<input type="search">` untuk memfilter baris tabel berdasarkan nama pelanggan/ID pesanan, serta info nama & avatar user di sisi kanan.
   - Penting: beri `min-w-0 flex-1` pada kolom utama sebelah kanan sidebar agar tabel lebar di dalamnya tidak mendorong lebar halaman melampaui layar!
4. **Langkah 4 — Rakit Grid 4 Kartu KPI & `OrdersTable` Responsif**
   - Tampilkan 4 `KpiCard` memakai `grid grid-cols-1 gap-4 sm:grid-cols-2 xl:grid-cols-4` (atau `grid-cols-2 lg:grid-cols-4`).
   - Bungkus `<table>` di `OrdersTable` menggunakan `<div className="w-full overflow-x-auto rounded-2xl border border-slate-200 bg-white shadow-sm">` dan beri `whitespace-nowrap` pada sel penting beserta badge warna sesuai status transaksi.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Pemetaan Badge Status Tabel

| Nilai `status` | Warna Class Tailwind | Label UI |
| --- | --- | --- |
| `"paid"` | `bg-emerald-100 text-emerald-700` | `Lunas` |
| `"pending"` | `bg-amber-100 text-amber-700` | `Menunggu` |
| `"canceled"` | `bg-rose-100 text-rose-700` | `Dibatalkan` |

### Contoh Kerangka Shell Anti-Overflow (`DashboardLayout.jsx`)

```jsx
export default function DashboardLayout({
  isSidebarOpen,
  onOpenSidebar,
  onCloseSidebar,
  sidebar,
  topbar,
  children,
}) {
  return (
    <div className="flex min-h-screen bg-slate-50 text-slate-900">
      {/* Sidebar Desktop */}
      <aside className="hidden w-60 shrink-0 flex-col border-r border-slate-200 bg-white md:flex">
        {sidebar}
      </aside>

      {/* Slide-over Sidebar Mobile */}
      {isSidebarOpen ? (
        <div className="fixed inset-0 z-50 flex md:hidden">
          <button
            type="button"
            aria-label="Tutup sidebar"
            onClick={onCloseSidebar}
            className="fixed inset-0 bg-slate-900/50"
          />
          <aside className="relative z-10 flex w-64 flex-col bg-white shadow-xl">
            {sidebar}
          </aside>
        </div>
      ) : null}

      {/* Area Utama: min-w-0 wajib agar overflow-x-auto pada tabel berfungsi! */}
      <div className="flex min-w-0 flex-1 flex-col">
        {topbar}
        <main className="flex-1 space-y-6 p-4 sm:p-6 lg:p-8">{children}</main>
      </div>
    </div>
  );
}
```

### Aturan Perilaku UI

- **Isolasi Scroll Tabel:** Pada layar `375px`, hanya kotak tabel yang memiliki horizontal scroll ketika digeser ke kanan/kiri; Topbar, grid KPI, dan body halaman **tidak boleh ikut bergeser horizontal**.
- **Pencarian Interaktif:** Mengetik kata kunci pada search input di Topbar memfilter baris tabel secara langsung; jika tidak ada hasil cocok, baris `<tbody>` menampilkan 1 baris *empty state* (`colSpan`) bertuliskan `"Tidak ada transaksi yang cocok dengan pencarian."`.
- **Navigasi Drawer Mobile:** Sidebar mobile dapat ditutup baik lewat tombol `X`, klik item navigasi, maupun klik area backdrop gelap di luar sidebar.

---

## Panduan Pengujian Mandiri

1. Buka Chrome DevTools dan uji di 3 ukuran viewport wajib: **`375px`** (Mobile), **`768px`** (Tablet), dan **`1440px`** (Desktop).
2. Pada ukuran `375px`, geser halaman ke kiri/kanan pada area luar tabel untuk memastikan **tidak ada horizontal overflow pada `<body>`**, lalu geser area di dalam tabel untuk memastikan semua kolom tabel tetap dapat dibaca.
3. Pada ukuran `375px`, klik ikon menu di Topbar untuk membuka slide-over sidebar, lalu klik area backdrop gelap untuk memastikan drawer tertutup mulus.
4. Ketik kata kunci yang tidak ada (mis. `"zzz"`) pada search bar Topbar dan pastikan pesan *empty state* di dalam tabel muncul rapi.

---

## Checklist Pengumpulan

- [ ] Sidebar kiri memakai `w-60 shrink-0 hidden md:flex` di desktop dan *slide-over drawer* + backdrop di mobile.
- [ ] Topbar memiliki tombol menu mobile, search input fungsional, serta informasi & avatar user.
- [ ] Area konten memuat 4 kartu KPI responsif dan tabel transaksi ber-badge status.
- [ ] Kontainer utama memakai `min-w-0` dan tabel dibungkus `overflow-x-auto` sehingga layout utuh di `375px`, `768px`, dan `1440px`.

---

[← Kembali ke Daftar Assignment](../README.md)
