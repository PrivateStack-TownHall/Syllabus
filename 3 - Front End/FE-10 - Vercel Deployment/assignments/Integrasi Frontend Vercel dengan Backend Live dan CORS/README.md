# Assignment 3 - Integrasi Frontend Vercel dengan Backend Live dan CORS

## Gambaran Tugas

Men-deploy frontend saja belum cukup apabila ketika pengguna menekan tombol *Login* atau *Simpan Data*, browser memblokir request dengan pesan merah `Access to XMLHttpRequest has been blocked by CORS policy` atau `Mixed Content`.

Pada tugas ini, kamu akan mengintegrasikan secara penuh aplikasi **Frontend React di Vercel** dengan **Backend REST API live** (misalnya Express API yang di-deploy di Render/Railway, atau BaaS/API HTTPS publik ber-autentikasi), mengonfigurasi daftar putih `CORS_ORIGINS`, serta memverifikasi seluruh siklus baca-tulis data bekerja end-to-end di lingkungan produksi.

---

## Prasyarat & Struktur Folder

Pastikan kamu memiliki:
1. URL Frontend live di Vercel: `https://<frontend-app>.vercel.app`
2. URL Backend live ber-HTTPS: `https://<backend-api>.onrender.com` (atau platform cloud setara)

```txt
Alur Komunikasi Produksi:
Browser User (https://<frontend-app>.vercel.app)
   │  Origin: https://<frontend-app>.vercel.app
   ▼
Backend Live (https://<backend-api>.onrender.com)
   └─ Access-Control-Allow-Origin: https://<frontend-app>.vercel.app
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Daftarkan Domain Vercel pada `CORS_ORIGINS` Backend**
   - Salin origin domain utama Vercel milikmu **tanpa garis miring di akhir** (contoh benar: `https://nova-catalog.vercel.app`, contoh salah: `https://nova-catalog.vercel.app/`).
   - Masukkan origin tersebut ke variabel environment `CORS_ORIGINS` pada dashboard hosting backend (pisahkan dengan koma jika mengizinkan `http://localhost:5173` sekaligus domain produksi), lalu restart/redeploy layanan backend.
2. **Langkah 2 — Setel `VITE_API_URL` di Vercel & Redeploy Frontend**
   - Pastikan `VITE_API_URL` di Vercel Project Settings menunjuk ke URL **HTTPS** backend live.
   - Lakukan **Redeploy** pada Vercel agar nilai `VITE_API_URL` terbaru tertanam ke dalam bundle produksi.
3. **Langkah 3 — Tangani Cold Start & Status Koneksi di UI**
   - Karena layanan backend free-tier (seperti Render) dapat tidur setelah 15 menit tanpa trafik (*cold start* `15–30` detik), naikkan `timeout` Axios ke minimal `20000` ms dan tampilkan pesan ramah seperti *"Menghubungkan ke server..."* saat muatan pertama berlangsung agak lama.
4. **Langkah 4 — Uji Siklus Penuh End-to-End di Domain Production**
   - Jalankan pengujian nyata di domain `https://<frontend-app>.vercel.app`: Autentikasi/Login (jika ada) → Ambil daftar data (`GET`) → Tambah/Ubah/Hapus data (`POST` / `PUT` / `DELETE`).

---

## Spesifikasi Komponen & Contoh Kode / UI

### Checklist Header HTTP yang Diharapkan di Tab Network

| Header HTTP | Arah | Contoh Nilai Valid |
| --- | --- | --- |
| `Request URL` | Request | `https://<backend-api>.onrender.com/api/...` (Wajib `https://`) |
| `Origin` | Request | `https://<frontend-app>.vercel.app` |
| `Access-Control-Allow-Origin` | Response | `https://<frontend-app>.vercel.app` |
| `Status Code` | Response | `200 OK` / `201 Created` (Preflight `OPTIONS` `200/204`) |

### Contoh Konfigurasi Axios Tahan Cold-Start (`src/lib/apiClient.js`)

```js
import axios from "axios";
import { ENV } from "../config/env";

export const apiClient = axios.create({
  baseURL: ENV.API_URL,
  timeout: 25000, // Toleransi cold-start free tier cloud backend
  headers: {
    "Content-Type": "application/json",
  },
});

apiClient.interceptors.request.use((config) => {
  const token = localStorage.getItem("access_token");
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

### Aturan Perilaku UI

- **Bebas Mixed Content & CORS Error:** Tab Console Chrome di domain produksi memiliki **0 error CORS** dan **0 warning/error Mixed Content**.
- **Preflight `OPTIONS` Lolos:** Operasi mutasi (`POST`, `PUT`, `DELETE`) atau request ber-header `Authorization` berhasil melewati preflight `OPTIONS` dan memperbarui data di database live.

---

## Panduan Pengujian Mandiri

1. Buka `https://<frontend-app>.vercel.app` di jendela Incognito, tekan `F12` → buka tab **Network** dan **Console**.
2. Klik salah satu request API pada tab **Network** → buka sub-tab **Headers**: verifikasi `Request URL` berawalan `https://` dan bagian **Response Headers** memuat `access-control-allow-origin` yang cocok dengan domain Vercel-mu.
3. Lakukan aksi mutasi nyata (misalnya Login dan Tambah/Edit/Hapus 1 item), lalu buka domain yang sama dari perangkat lain (atau HP) untuk membuktikan data tersimpan di server backend live, bukan sekadar di memori lokal browser.

---

## Checklist Pengumpulan

- [ ] Origin domain Vercel (`https://<app>.vercel.app` tanpa trailing slash) telah terdaftar di `CORS_ORIGINS` backend live.
- [ ] Seluruh request dari Vercel mengarah ke endpoint `https://` backend tanpa *Mixed Content* maupun sisa `localhost`.
- [ ] Preflight `OPTIONS` serta siklus baca-tulis (`GET`, `POST`, `PUT`, `DELETE` / Auth) berhasil dijalankan langsung di URL produksi.
- [ ] Tab Console pada domain produksi bersih dari error jaringan dan CORS.

---

[← Kembali ke Daftar Assignment](../README.md)
