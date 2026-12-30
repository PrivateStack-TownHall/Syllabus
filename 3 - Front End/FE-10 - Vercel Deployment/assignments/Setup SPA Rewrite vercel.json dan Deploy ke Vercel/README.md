# Assignment 2 - Setup SPA Rewrite vercel.json dan Deploy ke Vercel

## Gambaran Tugas

Setelah aplikasi lolos build lokal pada Assignment 1, kini saatnya mempublikasikan aplikasi React multi-halamanmu ke internet menggunakan **Vercel** dengan alur *Continuous Deployment* dari GitHub!

Fokus utama tugas ini adalah menambahkan konfigurasi SPA rewrite `vercel.json` agar tidak ada satu pun rute React Router (seperti `/catalog` atau `/catalog/1`) yang menghasilkan halaman `404: NOT_FOUND` bawaan Vercel ketika dibuka langsung melalui link maupun saat pengguna menekan tombol **Refresh (`F5`)**.

---

## Prasyarat & Struktur Folder

Pastikan proyek sudah memiliki repositori Git yang terhubung ke akun GitHub dan akun Vercel aktif:

```bash
# Pastikan build tetap bersih setelah menambah vercel.json
npm run build
git add .
git commit -m "chore: add vercel spa rewrite config"
git push origin main
```

Struktur file di root repositori frontend yang di-deploy:

```txt
my-react-spa/
├── .env.example
├── index.html
├── package.json
├── vercel.json           # Wajib sejajar dengan package.json!
├── vite.config.js
└── src/
    └── ...
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Buat File `vercel.json` di Root Proyek**
   - Buat file `vercel.json` tepat sejajar dengan `package.json` yang mengarahkan seluruh pola path `/(.*)` ke `/index.html`.
2. **Langkah 2 — Hubungkan Repositori GitHub ke Dashboard Vercel**
   - Masuk ke dashboard Vercel → klik **Add New... → Project** → pilih repositori GitHub proyekmu.
   - Jika repositorimu berupa monorepo (mis. memiliki folder `frontend/` dan `backend/`), ubah pengaturan **Root Directory** ke folder `frontend`.
   - Pastikan **Framework Preset** terdeteksi sebagai `Vite`, **Build Command** `npm run build`, dan **Output Directory** `dist`.
3. **Langkah 3 — Atur Environment Variables & Jalankan Production Deploy**
   - Buka bagian **Environment Variables** sebelum menekan tombol **Deploy**, lalu tambahkan `VITE_API_URL` beserta variabel `VITE_*` lainnya untuk environment *Production* dan *Preview*.
   - Klik **Deploy** dan pantau **Build Logs** hingga status menjadi *Ready* dan menghasilkan domain `https://<nama-app>.vercel.app`.
4. **Langkah 4 — Uji Preview Deployment via Branch Baru (Opsional Sangat Direkomendasikan)**
   - Buat satu perubahan kecil pada branch terpisah (mis. `feat/header-badge`) dan push ke GitHub untuk melihat Vercel otomatis menerbitkan **Preview URL** terpisah tanpa mengganggu domain utama.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak Konfigurasi `vercel.json`

| Properti | Nilai | Fungsi |
| --- | --- | --- |
| `rewrites[0].source` | `"/(.*)"` | Menangkap semua request URL yang tidak cocok dengan file aset statis fisik |
| `rewrites[0].destination` | `"/index.html"` | Menyajikan shell SPA agar React Router menangani routing di sisi browser |

### Isi Lengkap `vercel.json`

```json
{
  "rewrites": [
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

### Aturan Perilaku Deployment

- **Aset Statis Tetap Utuh:** File JS, CSS, dan gambar di dalam `/assets/*` tetap disajikan dengan MIME type aslinya (`application/javascript`, `text/css`), bukan tertimpa teks HTML.
- **Deep Link & Hard Refresh Aman:** Mengakses sub-route level 1 (`/menu` atau `/catalog`) dan sub-route berparameter level 2 (`/menu/1` atau `/catalog/3`) secara langsung di tab Incognito memuat halaman React yang benar dengan HTTP `200`.
- **Fallback 404 Milik React:** Mengakses URL ngawur `https://<nama-app>.vercel.app/rute-ngawur` menampilkan komponen `NotFoundPage` buatanmu di dalam `MainLayout`, **bukan** halaman putih abu-abu `404: NOT_FOUND` bawaan platform Vercel.

---

## Panduan Pengujian Mandiri

1. Buka URL live `https://<nama-app>.vercel.app` di jendela **Incognito / Private Window** baru.
2. Navigasikan ke minimal **2 sub-route** (contoh: `/catalog` dan `/catalog/1`), lalu tekan **Refresh (`F5` / `Ctrl+R`)** di masing-masing halaman tersebut — pastikan keduanya langsung merender halaman aplikasi tanpa error `404`.
3. Ketik `https://<nama-app>.vercel.app/halaman-tidak-terdaftar` di address bar dan pastikan halaman 404 kustom React milikmu yang tampil.
4. Buka DevTools → Console di domain Vercel tersebut dan pastikan tidak ada error kompilasi maupun gagal muat chunk JS/CSS.

---

## Checklist Pengumpulan

- [ ] File `vercel.json` terpasang di root proyek dengan konfigurasi rewrite ke `/index.html`.
- [ ] Repositori GitHub terhubung ke Vercel dengan Environment Variable `VITE_API_URL` terkonfigurasi.
- [ ] Domain live `https://<nama-app>.vercel.app` aktif dan dapat diakses publik.
- [ ] Pengujian refresh langsung (`F5`) pada minimal 2 sub-route dan 1 rute 404 kustom berjalan mulus.

---

[← Kembali ke Daftar Assignment](../README.md)
