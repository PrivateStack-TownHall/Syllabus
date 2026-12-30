# Cheatsheet — Vercel Deployment untuk React Vite

## 1. Perintah Pra-Deploy Wajib di Lokal

```bash
# 1. Pastikan tidak ada hardcoded localhost di folder src/ (PowerShell)
Select-String -Path "src\**\*.js*","src\**\*.ts*" -Pattern "localhost"

# 2. Jalankan production build (menguji kompilasi Rollup/Vite)
npm run build

# 3. Uji hasil folder dist/ di server statis lokal (default: http://localhost:4173)
npm run preview
```

### Opsional — Deploy via Vercel CLI

```bash
npm install -g vercel
vercel login
vercel          # Deploy ke Preview URL
vercel --prod   # Deploy ke Production URL
```

---

## 2. Konfigurasi File Inti Deployment

### A. `vercel.json` (Sejajar dengan `package.json`)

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

### B. `.env.example` (Dikomit ke Git) vs `.env` (Diabaikan di `.gitignore`)

```ini
# .env.example
VITE_API_URL=https://api-contoh-backend.onrender.com
VITE_APP_NAME=NovaCatalog
```

### C. Pengaturan Build Project di Dashboard Vercel

| Setting Vercel | Nilai Standar Proyek Vite React | Catatan |
| --- | --- | --- |
| **Framework Preset** | `Vite` | Otomatis terdeteksi dari `package.json` |
| **Root Directory** | `./` (atau subfolder frontend bila monorepo) | Wajib sesuai letak `package.json` frontend |
| **Build Command** | `npm run build` (atau `vite build`) | Menghasilkan bundel statis teroptimasi |
| **Output Directory** | `dist` | Folder hasil build Vite |
| **Install Command** | `npm install` | Memasang dependencies sebelum build |

---

## 3. Checklist Metadata SEO & Head di `index.html`

```html
<!doctype html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <title>ByteBurger — Pesan Burger Digital Cepat & Hangat</title>
    <meta
      name="description"
      content="Pesan burger premium, camilan renyah, dan minuman segar secara online dengan pemantauan keranjang real-time."
    />
    <meta property="og:title" content="ByteBurger — Digital Fast Food Ordering" />
    <meta
      property="og:description"
      content="Eksplorasi katalog menu cepat saji favoritmu dan checkout dalam hitungan detik."
    />
    <meta property="og:type" content="website" />
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

---

## 4. Matriks Troubleshooting Deployment & Integrasi Production

| Error / Gejala di Production | Penyebab Utama | Cara Memperbaiki |
| --- | --- | --- |
| Build gagal: `Could not resolve "./components/Navbar"` | Perbedaan huruf besar/kecil nama file di Git vs pernyataan `import` | Samakan casing file dengan `git mv` dan cek semua baris `import` |
| `404: NOT_FOUND` milik Vercel saat tekan `F5` di `/catalog/2` | Belum ada aturan SPA rewrite ke `/index.html` | Tambahkan `vercel.json` di root frontend lalu push ulang |
| `import.meta.env.VITE_API_URL` bernilai `undefined` | Lupa prefix `VITE_` atau belum *Redeploy* setelah set env di Vercel | Namai variabel `VITE_API_URL` di Project Settings → *Redeploy* |
| Error Console: `Blocked by CORS policy: No 'Access-Control-Allow-Origin'` | Origin domain Vercel belum didaftarkan di backend live | Tambahkan `https://<project>.vercel.app` (tanpa `/` di akhir) ke `CORS_ORIGINS` backend |
| Error Console: `Mixed Content: requested an insecure resource 'http://...'` | `VITE_API_URL` memakai `http://` padahal Vercel berjalan di `https://` | Pastikan URL backend live memakai protokol `https://` |
| Request pertama setelah 15 menit lambat / timeout | *Cold start* pada free tier hosting backend (mis. Render) | Naikkan `timeout` Axios ke `15000–25000ms` dan beri indikator loading ramah |

---

## 5. Best Practices Performa & Keamanan Frontend Production

- **Jangan pernah menaruh Secret Key privat di `VITE_*`:** Semua isi `VITE_*` terbundel di dalam file `.js` publik yang bisa dibaca siapa saja lewat DevTools. Hanya taruh URL publik atau *publishable key* (seperti Firebase Web Config / Supabase Anon Key).
- **Gunakan `React.lazy()` untuk Halaman Sekunder/Admin:** Memperkecil ukuran JavaScript awal (*Initial Bundle Size*) sehingga halaman utama memuat jauh lebih cepat di jaringan seluler.
- **Audit dengan Chrome Lighthouse di Jendela Incognito:** Ekstensi browser sering menurunkan skor Lighthouse secara tidak akurat; selalu jalankan audit di mode *Incognito*.

---

[← Kembali ke Resources](./README.md)
