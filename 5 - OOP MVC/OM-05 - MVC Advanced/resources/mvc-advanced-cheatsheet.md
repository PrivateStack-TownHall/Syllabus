# Cheatsheet — MVC Advanced & CLI Interaktif (prompt-sync)

## 1. Setup `prompt-sync` (CommonJS & ES Modules)

```bash
npm init -y
npm install prompt-sync
```

```js
// Jika memakai CommonJS (default Node.js):
const prompt = require("prompt-sync")({ sigint: true });

// Jika package.json memakai "type": "module" (ES Modules):
import promptSync from "prompt-sync";
const prompt = promptSync({ sigint: true });
```

---

## 2. Perbandingan `process.argv` vs `prompt-sync`

| Aspek | `process.argv` (OM-03 / OM-04) | `prompt-sync` (OM-05) |
| --- | --- | --- |
| Cara input | Sekali lewat argumen perintah terminal | Tanya-jawab interaktif berkali-kali |
| Cocok untuk | Perintah cepat/skrip otomasi (seperti `git`) | Aplikasi menu, kasir, kuis, antrian, booking |
| State sesi | Hilang setelah 1 eksekusi | Bertahan selama loop `while` masih berjalan |
| Package tambahan | Bawaan Node.js | Perlu `npm install prompt-sync` |

---

## 3. Pola Loop Interaktif & Validasi yang Tangguh

```js
// 1. Loop dengan perintah keluar "selesai"
while (true) {
  const input = prompt("Masukkan data (ketik 'selesai' untuk berhenti): ").trim();
  if (input.toLowerCase() === "selesai") break;
  if (!input) {
    console.log("Input tidak boleh kosong!");
    continue;
  }
  // proses data valid...
}

// 2. Konversi pilihan menu 1-based ke indeks array 0-based
const idx = Number(prompt("Pilih nomor (1-" + daftar.length + "): ")) - 1;
if (Number.isNaN(idx) || idx < 0 || idx >= daftar.length) {
  console.log("Nomor pilihan tidak valid");
  return;
}
```

---

## 4. Rumus Helper Populer di Studi Kasus OM-05

| Studi Kasus | Pola Kunci |
| --- | --- |
| Booking Bioskop | Validasi `jumlah > 0 && jumlah <= film.kursiTersedia`, baru `film.kursiTersedia -= jumlah` |
| Kuis Interaktif | Poin per soal `Math.round(100 / soalList.length)`, bandingkan `.trim().toUpperCase()` |
| Denda Perpustakaan | `const hariTelat = Math.max(0, jumlahHari - batasHari); const denda = hariTelat * 2000;` |
| Antrian Prioritas | `[...antrian].sort((a, b) => a.getPrioritas() - b.getPrioritas())` |
| Parkir Bertingkat | Factory mapping `"mobil" -> new Mobil(jam)`, `"motor" -> new Motor(jam)` |

---

## 5. Factory Pattern Singkat untuk Polimorfisme di Controller

```js
function buatPasien(nama, kategori) {
  switch (kategori.toLowerCase()) {
    case "darurat": return new PasienDarurat(nama);
    case "bpjs":    return new PasienBPJS(nama);
    case "umum":    return new Pasien(nama);
    default:        return null;
  }
}
```

---

[← Kembali ke Daftar Resources](./README.md)
