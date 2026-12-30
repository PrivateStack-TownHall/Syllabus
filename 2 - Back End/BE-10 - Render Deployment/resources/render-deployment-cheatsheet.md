# Cheatsheet — Render Deployment & Production Checklist

## 1. Pre-Flight Checklist Sebelum Push ke Production

- [ ] `process.env.PORT || 3000` digunakan pada `app.listen` (jangan pernah hardcode port!)
- [ ] `app.set("trust proxy", 1)` aktif di `src/app.js` agar `express-rate-limit` membaca IP asli client di balik load balancer Render
- [ ] `config/config.js` memiliki blok `production` dengan `use_env_variable: "DATABASE_URL"` dan opsi SSL
- [ ] `package.json` memiliki `"start": "node src/server.js"` (tanpa `nodemon`)
- [ ] `.env`, `node_modules/`, dan `uploads/` sudah terdaftar di `.gitignore`
- [ ] `errorHandler` menyembunyikan `err.stack` ketika `process.env.NODE_ENV === "production"`

---

## 2. Template `config/config.js` Siap Production

```js
require("dotenv").config();

module.exports = {
  development: {
    username: process.env.DB_USER || "postgres",
    password: process.env.DB_PASS || "",
    database: process.env.DB_NAME || "app_dev",
    host: process.env.DB_HOST || "127.0.0.1",
    port: Number(process.env.DB_PORT) || 5432,
    dialect: "postgres",
  },
  test: {
    username: process.env.DB_USER || "postgres",
    password: process.env.DB_PASS || "",
    database: process.env.DB_TEST_NAME || "app_test",
    host: process.env.DB_HOST || "127.0.0.1",
    port: Number(process.env.DB_PORT) || 5432,
    dialect: "postgres",
    logging: false,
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

---

## 3. Template `package.json` Scripts & Engines

```json
{
  "engines": {
    "node": ">=20.0.0"
  },
  "scripts": {
    "dev": "nodemon src/server.js",
    "start": "node src/server.js",
    "db:create": "npx sequelize-cli db:create",
    "db:migrate": "npx sequelize-cli db:migrate",
    "db:migrate:prod": "npx sequelize-cli db:migrate --env production",
    "db:seed": "npx sequelize-cli db:seed:all",
    "db:seed:prod": "npx sequelize-cli db:seed:all --env production"
  }
}
```

---

## 4. Konfigurasi Dashboard Render Web Service

| Pengaturan Render | Nilai Rekomendasi | Catatan |
| --- | --- | --- |
| **Region** | `Singapore (Southeast Asia)` | Wajib sama dengan region Render PostgreSQL |
| **Branch** | `main` / `master` | Otomatis redeploy setiap ada push baru |
| **Build Command** | `npm install --include=dev` | Memastikan `sequelize-cli` tetap terpasang untuk migrasi |
| **Start Command** | `npm run db:migrate:prod && npm start` | Menjalankan migrasi baru sebelum server menerima trafik |
| **Health Check Path** | `/api/health` | Render memantau endpoint ini untuk zero-downtime deploy |

---

## 5. Endpoint Health Check & Graceful Shutdown

```js
// Health check di src/app.js
app.get("/api/health", async (_req, res) => {
  try {
    await sequelize.authenticate();
    res.status(200).json({
      status: "ok",
      environment: process.env.NODE_ENV || "development",
      database: "connected",
      uptimeSeconds: Math.floor(process.uptime()),
    });
  } catch {
    res.status(503).json({ status: "degraded", database: "disconnected" });
  }
});

// Graceful shutdown di src/server.js saat Render merestart container (SIGTERM)
const server = app.listen(PORT, () => console.log(`Listening on port ${PORT}`));

process.on("SIGTERM", () => {
  server.close(async () => {
    await sequelize.close();
    process.exit(0);
  });
});
```

---

## 6. Membuat `JWT_SECRET` Kriptografis dari Terminal

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

---

## 7. Kamus Troubleshooting Deploy Render

| Pesan Error di Render Logs | Penyebab Utama | Solusi Cepat |
| --- | --- | --- |
| `Error: secretOrPrivateKey must have a value` | `JWT_SECRET` belum ditambahkan di tab Environment Render | Isi `JWT_SECRET` di Render → klik *Manual Deploy* |
| `no pg_hba.conf entry for host ... SSL off` | Koneksi ke Render PostgreSQL belum mengaktifkan SSL | Pastikan `dialectOptions.ssl` ada di blok `production` |
| `relation "Users" does not exist` | Migration belum dijalankan pada DB production | Jalankan `npm run db:migrate:prod` di Start Command |
| `getaddrinfo ENOTFOUND dpg-...` | Memakai *Internal URL* dari laptop lokal atau DB beda region | Samakan region Web Service & DB; gunakan *External URL* dari lokal |
| `Port scan timeout reached` | Server crash sebelum `app.listen` atau port hardcoded | Periksa stack trace di atasnya & gunakan `process.env.PORT` |
| `CORS policy: No 'Access-Control-Allow-Origin'` | Domain Vercel belum dimasukkan ke `CORS_ORIGINS` | Tambahkan `https://app.vercel.app` (tanpa trailing `/`) ke `CORS_ORIGINS` |
