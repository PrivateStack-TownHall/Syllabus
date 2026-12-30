# Assignment 4 - Dashboard Ringkasan Modular dengan Komposisi Children

## Gambaran Tugas

Ketika aplikasi bertambah kompleks, menumpuk seluruh elemen UI di dalam satu file besar akan membuat kode sulit dibaca dan dirawat. Selain itu, meneruskan terlalu banyak prop menembus berlapis-lapis komponen (*prop drilling*) membuat komponen menjadi kaku. Solusi idiomatik di React adalah **komposisi komponen** memanfaatkan prop `children` dan *slot props* (seperti `sidebar`, `header`, dan `action`).

Pada tugas ini, kamu akan merancang halaman **Dashboard Ringkasan Kursus** yang dipecah menjadi komponen-komponen modular (`DashboardLayout`, `StatCard`, `SectionPanel`, `ActivityList`, dan `ActivityItem`) dengan aturan ketat: **setiap file komponen tidak boleh melebihi 100 baris kode**.

---

## Prasyarat & Struktur Folder

Siapkan proyek Vite React baru dengan perintah berikut:

```bash
npm create vite@latest fe01-modular-dashboard -- --template react
cd fe01-modular-dashboard
npm install
npm run dev
```

Susun arsitektur komponen yang terorganisir di dalam `src/`:

```txt
src/
├── components/
│   ├── activity/
│   │   ├── ActivityItem.jsx
│   │   └── ActivityList.jsx
│   ├── layout/
│   │   ├── DashboardHeader.jsx
│   │   ├── DashboardLayout.jsx
│   │   └── DashboardSidebar.jsx
│   └── ui/
│       ├── SectionPanel.jsx
│       └── StatCard.jsx
├── data/
│   └── dashboardData.js
├── App.css
├── App.jsx
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Buat Data Ringkasan Kursus**
   - Buat `src/data/dashboardData.js` berisi objek `stats` (minimal 4 metrik KPI seperti *Modul Selesai*, *Jam Belajar*, *Rata-rata Skor*, *Submission Aktif*), `courses` (daftar progres modul), dan `activities` (minimal 5 riwayat aktivitas terbaru siswa).
2. **Langkah 2 — Bangun `DashboardLayout` Berbasis Slot Props**
   - Buat `src/components/layout/DashboardLayout.jsx` yang menerima props `sidebar`, `header`, dan `children`.
   - Render `sidebar` di kolom navigasi kiri, `header` di baris atas area utama, dan `children` di area konten utama (`<main>`). Dengan pola ini, `DashboardLayout` sama sekali tidak perlu tahu data user atau metrik di dalamnya!
3. **Langkah 3 — Bangun `StatCard` dan `SectionPanel`**
   - Buat `StatCard.jsx` untuk menampilkan ringkasan angka (`label`, `value`, `delta`, `trend`, `icon`).
   - Buat `SectionPanel.jsx` sebagai pembungkus bagian konten yang menerima `title`, `subtitle` (opsional), `action` (elemen JSX opsional di pojok kanan judul, misalnya tombol `"Lihat Semua"`), serta `children`.
4. **Langkah 4 — Bangun `ActivityList` & `ActivityItem` Lalu Rakit di `App.jsx`**
   - Buat `ActivityItem.jsx` untuk merender satu baris aktivitas dan `ActivityList.jsx` untuk merender daftar item atau pesan kosong jika belum ada aktivitas.
   - Rakit seluruh halaman di `App.jsx` menggunakan komposisi `children`, dan pastikan **tidak ada satu pun file `.jsx` yang melebihi 100 baris**.

---

## Spesifikasi Komponen & Contoh Data / UI

### Kontrak Props Komponen Utama

| Komponen | Props yang Diterima | Peran Komposisi |
| --- | --- | --- |
| `DashboardLayout` | `sidebar`, `header`, `children` | Kerangka 2 kolom aplikasi (slot kiri, slot header atas, konten utama) |
| `StatCard` | `label`, `value`, `delta`, `trend` (`"up" \| "down" \| "neutral"`), `icon` | Kartu ringkasan metrik tunggal dengan indikator perubahan |
| `SectionPanel` | `title`, `subtitle`, `action`, `children` | Kartu kontainer berjudul yang membungkus tabel/list apa pun lewat `children` |
| `ActivityList` | `items` | Merender daftar `ActivityItem` dengan `key` unik atau *empty state* |
| `ActivityItem` | `title`, `moduleName`, `timestamp`, `status` | Baris tunggal riwayat aktivitas belajar |

### Contoh Pola Komposisi di `App.jsx`

```jsx
export default function App() {
  return (
    <DashboardLayout
      sidebar={<DashboardSidebar activeMenu="Ringkasan" />}
      header={<DashboardHeader studentName="Alya Pratama" cohort="Batch 12" />}
    >
      <div className="stats-grid">
        {stats.map((item) => (
          <StatCard key={item.id} {...item} />
        ))}
      </div>

      <div className="panels-grid">
        <SectionPanel
          title="Aktivitas Terbaru"
          action={<button type="button">Lihat Riwayat</button>}
        >
          <ActivityList items={activities} />
        </SectionPanel>
      </div>
    </DashboardLayout>
  );
}
```

### Aturan Perilaku UI

- **Indikator `delta` pada `StatCard`:** Tampilkan warna hijau jika `trend === "up"` (mis. `"+12% minggu ini"`), merah jika `trend === "down"`, dan netral jika `"neutral"`.
- **Slot Opsional `action`:** Jika `SectionPanel` dipanggil tanpa prop `action`, area header panel tetap rapi tanpa elemen kosong tambahan.
- **Empty State Aktivitas:** Jika `activities` bernilai `[]`, `ActivityList` menampilkan pesan `"Belum ada aktivitas belajar minggu ini"` di dalam `SectionPanel`.

---

## Panduan Pengujian Mandiri

1. Buka aplikasi di browser dan periksa apakah struktur Sidebar, Header, 4 `StatCard`, serta minimal 2 `SectionPanel` (misalnya panel *Aktivitas Terbaru* dan panel *Progres Modul*) tampil proporsional.
2. Buka **React DevTools → Components** dan amati pohon komponen: pastikan `App` menyuntikkan komponen anak langsung ke `DashboardLayout` dan `SectionPanel` melalui `children` / slot props tanpa meneruskan data `activities` melewati `DashboardLayout`.
3. Periksa jumlah baris setiap file di folder `src/` (bisa melihat nomor baris terakhir di VS Code) dan pastikan semuanya berada di bawah atau sama dengan **100 baris**.
4. Uji `ActivityList` dengan `items={[]}` untuk memverifikasi tampilan *empty state*, serta cek Console browser bebas dari error.

---

## Checklist Pengumpulan

- [ ] Seluruh komponen wajib (`DashboardLayout`, `StatCard`, `SectionPanel`, `ActivityList`, `ActivityItem`) tersedia di file terpisah.
- [ ] `DashboardLayout` menerima `sidebar`, `header`, dan `children` tanpa mengalami *prop drilling*.
- [ ] `SectionPanel` mendukung slot `action` opsional dan membungkus konten fleksibel lewat `children`.
- [ ] Tidak ada satu pun file komponen `.jsx` yang melebihi 100 baris kode.
- [ ] Seluruh list menggunakan `key` unik dan memiliki penanganan *empty state*.

---

[← Kembali ke Daftar Assignment](../README.md)
