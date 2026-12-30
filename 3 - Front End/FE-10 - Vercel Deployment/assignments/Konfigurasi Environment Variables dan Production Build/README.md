# Assignment 1 - Konfigurasi Environment Variables dan Production Build

## Gambaran Tugas

Sebelum men-deploy aplikasi React ke cloud, langkah paling krusial adalah memastikan kode sumbermu **steril dari URL `http://localhost` hardcoded**, mematuhi sensitivitas huruf besar/kecil (*case-sensitivity*) sistem operasi Linux, serta berhasil dikompilasi melalui `npm run build` tanpa error.

Pada tugas ini, kamu akan mengambil salah satu proyek React multi-halamanmu (misalnya proyek **ByteBurger** atau katalog produk modul sebelumnya), memusatkan konfigurasi environment ke `src/config/env.js`, menyiapkan `.env.example`, dan memverifikasi hasil bundel produksi menggunakan `npm run preview`.

---

## Prasyarat & Struktur Folder

Jalankan perintah audit dan pengujian build berikut di dalam direktori proyek React yang akan kamu deploy:

```bash
# Cek sisa localhost di dalam src/
Select-String -Path "src\**\*.js*","src\**\*.ts*" -Pattern "localhost"

# Jalankan build produksi & nyalakan server preview lokal
npm run build
npm run preview
```

Pastikan struktur konfigurasi di root proyek terlihat seperti berikut:

```txt
my-react-spa/
├── .env                  # Diabaikan oleh .gitignore (JANGAN dikomit)
├── .env.example          # Dikomit ke Git sebagai dokumentasi tim
├── .gitignore
├── package.json
└── src/
    ├── config/
    │   └── env.js
    └── lib/
        └── apiClient.js
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Buat Modul Konfigurasi Terpusat (`src/config/env.js`)**
   - Baca `import.meta.env.VITE_API_URL` dan `import.meta.env.VITE_APP_NAME`.
   - Hapus garis miring berlebih di akhir URL (`.replace(/\/+$/, "")`) agar penggabungan endpoint `${API_URL}/products` tidak pernah menghasilkan double slash `//products`.
   - Ganti seluruh pemanggilan URL di `apiClient.js` / `services/*.js` agar hanya mengimpor dari `src/config/env.js`.
2. **Langkah 2 — Rapikan `.env`, `.env.example`, dan `.gitignore`**
   - Pastikan `.gitignore` memuat baris `.env`, `.env.local`, `.env.*.local`, dan `dist`.
   - Buat file `.env.example` yang mendokumentasikan semua key `VITE_*` yang dibutuhkan aplikasi.
3. **Langkah 3 — Audit Case-Sensitivity Seluruh Pernyataan `import`**
   - Periksa seluruh baris `import` di dalam `src/`: pastikan nama file komponen seperti `Navbar.jsx`, `ProductCard.jsx`, dan `product.service.js` ditulis dengan huruf besar/kecil yang **identik 100%** dengan nama file sebenarnya di disk dan di indeks Git (`git ls-files`).
4. **Langkah 4 — Eksekusi `npm run build` & Uji `npm run preview`**
   - Jalankan `npm run build` dan pastikan folder `dist/` terbentuk mulus dengan kode keluar `0`.
   - Jalankan `npm run preview`, buka `http://localhost:4173`, dan uji navigasi antar halaman serta pemanggilan data.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak Environment Variable Aplikasi

| Nama Variabel | Wajib di Production | Contoh Nilai | Kegunaan |
| --- | --- | --- | --- |
| `VITE_API_URL` | Ya | `https://api-demo.onrender.com` | Base URL utama untuk seluruh request HTTP API |
| `VITE_APP_NAME` | Tidak | `"NovaCatalog"` | Nama aplikasi pada header / judul dokumen |

### Contoh `src/config/env.js`

```js
const rawApiUrl = import.meta.env.VITE_API_URL || "";

if (!rawApiUrl && import.meta.env.PROD) {
  console.warn("[Config] VITE_API_URL belum diatur untuk mode production!");
}

export const ENV = {
  API_URL: (rawApiUrl || "http://localhost:4000").replace(/\/+$/, ""),
  APP_NAME: import.meta.env.VITE_APP_NAME || "React Vite App",
  IS_PROD: import.meta.env.PROD,
};
```

### Aturan Perilaku Build

- **Zero Hardcoded Localhost di Komponen/Service:** Satu-satunya fallback `localhost` hanya boleh berada di `src/config/env.js` untuk mode development lokal.
- **Clean Build Output:** `npm run build` selesai tanpa error resolusi module, tanpa broken asset import, dan menghasilkan `dist/index.html` serta chunk `dist/assets/*.js` & `*.css`.

---

## Panduan Pengujian Mandiri

1. Jalankan pencarian kata `localhost` di seluruh folder `src/` — pastikan tidak ada satu pun file komponen atau halaman yang masih menyimpan string `http://localhost:...`.
2. Jalankan `git status` untuk memastikan file `.env` dan folder `dist/` **tidak** masuk ke daftar file *untracked/staged*, sedangkan `.env.example` tercatat rapi.
3. Ubah sementara `VITE_API_URL=https://dummyjson.com` di `.env`, jalankan `npm run build` lalu `npm run preview`: buka `http://localhost:4173` dan periksa tab **Network** DevTools untuk memastikan request benar-benar menuju `https://dummyjson.com`.

---

## Checklist Pengumpulan

- [ ] Seluruh base URL API menggunakan `import.meta.env.VITE_API_URL` melalui modul konfigurasi terpusat.
- [ ] File `.env.example` tersedia lengkap dan `.env` serta `dist/` sudah tercantum di `.gitignore`.
- [ ] Seluruh path `import` konsisten huruf besar/kecilnya dengan nama file di `git ls-files`.
- [ ] Perintah `npm run build` dan `npm run preview` berjalan sukses tanpa error.

---

[← Kembali ke Daftar Assignment](../README.md)
