# Assignment 1 - Setup Vite React dan Komponen Kartu Profil

## Gambaran Tugas

Pada tugas pertama ini, kamu akan menginisialisasi aplikasi React modern menggunakan **Vite** dan membangun komponen fungsional pertamamu bernama `ProfileCard`. Tujuan utamanya adalah membiasakan diri dengan struktur proyek Vite, aturan penulisan JSX, pengiriman data satu arah melalui `props`, serta penampilan daftar kartu profil dari sebuah array data statis.

Aplikasi akan menampilkan halaman direktori tim developer yang memuat minimal 3 kartu profil berbeda lengkap dengan foto avatar, peran kerja, daftar keahlian (*skills*), dan indikator ketersediaan proyek (*availability badge*).

---

## Prasyarat & Struktur Folder

Jalankan perintah berikut di terminal untuk membuat dan menyalakan proyek React berbasis Vite:

```bash
npm create vite@latest fe01-profile-cards -- --template react
cd fe01-profile-cards
npm install
npm run dev
```

Susun struktur folder di dalam `src/` seperti berikut:

```txt
src/
├── components/
│   └── ProfileCard.jsx
├── data/
│   └── profiles.js
├── App.css
├── App.jsx
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Bersihkan Boilerplate Vite**
   - Buka `src/App.jsx` dan hapus kode counter bawaan Vite beserta logo SVG yang tidak diperlukan.
   - Siapkan styling sederhana di `src/App.css` (atau inline class CSS) untuk menata kartu dalam layout berjajar (`display: grid` atau `display: flex`).
2. **Langkah 2 — Buat Data Statis Profil**
   - Buat file `src/data/profiles.js` yang mengekspor array `profiles` berisi minimal **3 objek anggota tim** dengan kombinasi `isAvailable` bernilai `true` dan `false`.
   - Pastikan setiap objek memiliki properti `id` unik agar aman saat dirender menggunakan `.map()`.
3. **Langkah 3 — Bangun Komponen `ProfileCard`**
   - Buat file `src/components/ProfileCard.jsx` dengan nama fungsi menggunakan **PascalCase** (`export default function ProfileCard(...)`).
   - Gunakan *destructuring props* langsung pada parameter fungsi beserta nilai default untuk `skills = []` dan `isAvailable = false`.
   - Tampilkan elemen gambar (`<img />` dengan atribut `alt={name}`), nama lengkap, jabatan (`role`), badge status ketersediaan, serta daftar `skills` yang dirender menjadi chip/tag kecil.
4. **Langkah 4 — Render Daftar Kartu di `App.jsx`**
   - Impor `profiles` dari `src/data/profiles.js` dan `ProfileCard` dari `src/components/ProfileCard.jsx`.
   - Tambahkan judul halaman (misalnya *"Direktori Mentor & Engineer"*) dan render seluruh item `profiles` menggunakan `.map()` dengan `key={profile.id}`.
   - Tambahkan penanganan kondisi kosong (*empty state*) apabila array `profiles` kosong.

---

## Spesifikasi Komponen & Contoh Data / UI

### Kontrak Props `ProfileCard`

| Nama Prop | Tipe Data | Wajib | Default | Deskripsi |
| --- | --- | --- | --- | --- |
| `name` | `string` | Ya | - | Nama lengkap pemilik profil |
| `role` | `string` | Ya | - | Jabatan atau spesialisasi (mis. `"Frontend Engineer"`) |
| `avatarUrl` | `string` | Ya | - | URL foto profil (bisa memakai `https://i.pravatar.cc/150?img=12`) |
| `skills` | `string[]` | Tidak | `[]` | Daftar keahlian teknis yang dirender sebagai tag |
| `isAvailable` | `boolean` | Tidak | `false` | Status ketersediaan untuk menerima proyek baru |

### Contoh Struktur Data (`src/data/profiles.js`)

```js
export const profiles = [
  {
    id: "dev-1",
    name: "Nadia Putri",
    role: "Frontend Developer",
    avatarUrl: "https://i.pravatar.cc/150?img=32",
    skills: ["React", "JavaScript", "CSS Grid"],
    isAvailable: true,
  },
  {
    id: "dev-2",
    name: "Raka Pratama",
    role: "UI Engineer",
    avatarUrl: "https://i.pravatar.cc/150?img=14",
    skills: ["Design System", "JSX", "Accessibility"],
    isAvailable: false,
  },
  {
    id: "dev-3",
    name: "Sinta Maharani",
    role: "Fullstack Developer",
    avatarUrl: "https://i.pravatar.cc/150?img=45",
    skills: ["React", "Node.js", "PostgreSQL"],
    isAvailable: true,
  },
];
```

### Aturan Perilaku UI

- **Kondisi Sukses (Data Tersedia):** Menampilkan seluruh kartu profil secara rapi; jika `isAvailable === true` tampilkan badge hijau `"Open to Work"`, sedangkan jika `false` tampilkan badge abu-abu `"Sedang Dalam Proyek"`.
- **Kondisi `skills` Kosong:** Jika sebuah profil memiliki `skills: []`, tampilkan teks halus `"Belum ada skill dicantumkan"` agar area bawah kartu tidak tampak rusak.
- **Kondisi Empty State:** Jika array `profiles` bernilai `[]`, tampilkan pesan `"Belum ada profil anggota tim yang terdaftar."` di tengah halaman.
- **Fallback Gambar / Alt Text:** Pastikan `<img />` selalu memiliki atribut `alt` deskriptif seperti `alt={`Foto profil ${name}`}` sehingga tetap informatif jika URL gambar gagal dimuat.

---

## Panduan Pengujian Mandiri

1. Buka `http://localhost:5173` di browser dan pastikan minimal 3 kartu profil muncul dengan nama, foto, daftar skill, serta warna badge yang berbeda antara status tersedia dan tidak tersedia.
2. Buka **Chrome DevTools → Console** (`F12`), lalu pastikan **tidak ada warning merah** terkait `Each child in a list should have a unique "key" prop` maupun atribut HTML yang salah tulis (`class` vs `className`).
3. Buka tab **Components** pada ekstensi **React Developer Tools**, klik salah satu komponen `ProfileCard`, dan periksa panel `props` untuk memastikan tipe data `skills` (array) dan `isAvailable` (boolean) terkirim sesuai spesifikasi.
4. Uji kondisi *empty state* dengan mengganti sementara array di `App.jsx` menjadi `[]`, pastikan pesan kosong tampil rapi, lalu kembalikan ke data semula.

---

## Checklist Pengumpulan

- [ ] Proyek Vite React dapat dijalankan dengan `npm run dev` tanpa error kompilasi.
- [ ] Komponen `ProfileCard` berada di `src/components/ProfileCard.jsx` dan menggunakan destructuring props.
- [ ] Badge ketersediaan berubah teks dan tampilan visualnya berdasarkan prop boolean `isAvailable`.
- [ ] Daftar `profiles` dan daftar `skills` dirender menggunakan `.map()` dengan `key` yang unik dan stabil.
- [ ] Kondisi `skills` kosong dan *empty state* halaman tertangani dengan baik tanpa error di Console.

---

[← Kembali ke Daftar Assignment](../README.md)
