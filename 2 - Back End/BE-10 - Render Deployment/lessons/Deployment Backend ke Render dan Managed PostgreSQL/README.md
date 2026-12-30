# Deployment Express & PostgreSQL ke Render

## Tujuan Pembelajaran

- Mampu menyiapkan aplikasi Express + Sequelize agar siap berjalan di environment production (`PORT`, `DATABASE_URL`, SSL, `NODE_ENV`)
- Mampu membuat Managed PostgreSQL dan Web Service di **Render** dengan konfigurasi Environment Variables yang aman
- Mampu mengotomatiskan migrasi database saat deploy serta melakukan verifikasi kesehatan server production

## Gambaran & Alur Konsep

API yang hanya jalan di `localhost` belum bisa digunakan oleh pengguna nyata maupun aplikasi Front End di Vercel. Pada modul ini kamu akan mempublikasikan server Express + PostgreSQL ke cloud menggunakan **Render**, memahami perbedaan environment lokal vs production, serta menguasai cara membaca log server saat troubleshooting.

```mermaid
flowchart LR
    DEV["GitHub Repository<br/>(branch main)"] -- "Webhook Auto-Deploy" --> BLD["Render Build<br/>npm ci"]
    BLD --> ST["Start Command<br/>npx sequelize-cli db:migrate --env production && npm start"]
    ST -- "DATABASE_URL (SSL)" --> PG[("Render Managed PostgreSQL")]
    FE["Frontend (Vercel)"] -- "HTTPS API Request" --> ST
```

## Pembahasan Materi Inti

### 1. Empat Perbedaan Kritis Lokal vs Production Cloud

| Aspek | Lokal (`development`) | Cloud Render (`production`) |
| --- | --- | --- |
| **Port Server** | Biasanya `3000` | Disuntikkan dinamis lewat `process.env.PORT` |
| **Koneksi Database** | `DB_HOST`, `DB_USER`, `DB_PASS`, `DB_NAME` terpisah | Satu string `DATABASE_URL` + wajib **SSL** |
| **Menjalankan App** | `nodemon src/server.js` | `node src/server.js` (`npm start`) |
| **Filesystem Lokal** | Persisten di harddisk laptop | **Ephemeral** (reset setiap deploy/restart) |

### 2. Konfigurasi `config/config.js` untuk `DATABASE_URL` + SSL

Managed PostgreSQL di cloud mewajibkan koneksi terenkripsi SSL. Konfigurasi `production` di `config/config.js` harus menggunakan `use_env_variable: "DATABASE_URL"`:

```js
require("dotenv").config();

module.exports = {
  development: {
    username: process.env.DB_USER,
    password: process.env.DB_PASS,
    database: process.env.DB_NAME,
    host: process.env.DB_HOST || "127.0.0.1",
    port: Number(process.env.DB_PORT) || 5432,
    dialect: "postgres",
  },
  production: {
    use_env_variable: "DATABASE_URL",
    dialect: "postgres",
    logging: false,
    dialectOptions: {
      ssl: {
        require: true,
        rejectUnauthorized: false,
      },
    },
  },
};
```

### 3. Internal vs External Database URL di Render

Saat membuat PostgreSQL di Render, kamu akan melihat dua URL:

- **Internal Database URL**: cepat dan gratis bandwidth internal — gunakan ini untuk variabel `DATABASE_URL` pada **Render Web Service** yang berada di region yang sama!
- **External Database URL**: gunakan hanya jika kamu ingin mengecek isi tabel dari laptop lokal menggunakan pgAdmin / DBeaver.

## Contoh Implementasi Lengkap

```js
// src/app.js — Trust Proxy (penting untuk express-rate-limit di belakang reverse proxy Render!)
app.set("trust proxy", 1);

app.get("/api/health", async (_req, res) => {
  try {
    await sequelize.authenticate();
    res.status(200).json({
      status: "ok",
      environment: process.env.NODE_ENV || "development",
      database: "connected",
    });
  } catch {
    res.status(503).json({
      status: "degraded",
      database: "disconnected",
    });
  }
});
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Lupa `app.set("trust proxy", 1)`**: di belakang load balancer Render, semua pengguna terlihat memiliki IP proxy yang sama sehingga `express-rate-limit` memblokir semua user sekaligus!
- **Menaruh `sequelize-cli` di `devDependencies` padahal Render diatur `NODE_ENV=production`**: jika `npm install` melewati devDependencies, perintah `npx sequelize-cli db:migrate` saat start akan lambat/gagal — pindahkan `sequelize-cli` ke `dependencies` atau jalankan `npm install --include=dev` pada Build Command.
- **Cold Start Free Tier**: Web Service gratis di Render akan *spin down* setelah 15 menit tanpa trafik; request pertama membutuhkan ~30–50 detik untuk bangun.

## Checklist Pemahaman

- [ ] `app.set("trust proxy", 1)` dan `process.env.PORT` sudah terpasang
- [ ] `config/config.js` siap membaca `DATABASE_URL` dengan SSL di mode `production`
- [ ] Memahami perbedaan Internal vs External Database URL di Render

---

[← Kembali ke Daftar Lessons](../README.md)
