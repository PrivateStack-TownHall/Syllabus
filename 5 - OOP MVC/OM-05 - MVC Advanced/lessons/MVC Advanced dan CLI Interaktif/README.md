# MVC Advanced: Aplikasi CLI Interaktif dengan prompt-sync & Polimorfisme

## Tujuan Pembelajaran

- Mampu memasang dan menggunakan package eksternal `prompt-sync` untuk membangun aplikasi CLI interaktif multi-langkah
- Mampu mengelola *state* dinamis dalam sesi aplikasi menggunakan loop `while (true)` hingga kata kunci berhenti (`"selesai"`)
- Mampu menggabungkan **Inheritance + Polimorfisme** dengan **MVC** pada studi kasus nyata (Antrian Rumah Sakit, Sistem Parkir, Perpustakaan, Bioskop, Kuis)
- Mampu menangani validasi input interaktif berulang dan menghasilkan laporan/ringkasan akhir yang rapi melalui View

## Gambaran & Alur Konsep

Tidak seperti `process.argv` yang hanya menerima satu perintah lalu program langsung selesai, aplikasi CLI interaktif memakai **`prompt-sync`** dan loop **`while (true)`** di Controller agar pengguna dapat memasukkan banyak data secara berulang, mengelola state sementara di Model, dan mencetak laporan akhir begitu sesi selesai.

```mermaid
flowchart TD
    START["Mulai Controller (Inisialisasi Model)"] --> ASK["prompt(): Minta Input Pengguna"]
    ASK --> EXIT{"Input == selesai?"}
    EXIT -- "Ya" --> REPORT["View: Cetak Ringkasan / Laporan Akhir"]
    EXIT -- "Tidak" --> VAL{"Validasi Input?"}
    VAL -- "Tidak Valid" --> ERR["View: Tampilkan Error -> Ulangi"]
    ERR --> ASK
    VAL -- "Valid" --> SAVE["Buat Instance Subclass (Polimorfisme) -> Simpan ke Model"]
    SAVE --> ASK
```

## Pembahasan Materi Inti

### 1. Setup & Penggunaan `prompt-sync` di Node.js

Berbeda dari `readline` bawaan Node.js yang berbasis callback/async, **`prompt-sync`** membaca input pengguna secara sinkron sehingga sangat cocok untuk alur interaktif di dalam loop `while`:

```bash
npm init -y
npm install prompt-sync
```

```js
const prompt = require("prompt-sync")({ sigint: true });

const nama = prompt("Masukkan nama: ").trim();
const jumlah = Number(prompt("Masukkan jumlah: "));
```

Menambahkan opsi `{ sigint: true }` memastikan pengguna selalu bisa keluar paksa dengan `Ctrl+C` kapan saja.

### 2. Mengelola State Dinamis dengan Loop `while (true)` di Controller

Pada aplikasi multi-input (seperti kasir parkir, peminjaman perpustakaan, atau antrian pasien), Controller menjalankan loop `while (true)` yang berhenti saat pengguna mengetik `"selesai"` (`input.toLowerCase() === "selesai"`). Jika input tidak valid, tampilkan pesan error dan gunakan `continue;` agar pengguna diminta mengulang tanpa merusak data yang sudah masuk.

### 3. Menggabungkan Polimorfisme OOP ke Dalam Model MVC

Kekuatan terbesar OOP + MVC muncul ketika sebuah domain memiliki beberapa varian entitas dengan perilaku berbeda:
- **Sistem Parkir**: `Mobil extends Kendaraan` (Rp5.000/jam) dan `Motor extends Kendaraan` (Rp2.000/jam) sama-sama meng-override `hitungTarif()`.
- **Antrian Rumah Sakit**: `PasienDarurat` (prioritas `1`), `PasienBPJS` (prioritas `2`), dan `Pasien` umum (prioritas `3`) sama-sama meng-override `getPrioritas()`, sehingga antrian tinggal diurutkan satu baris: `antrian.sort((a, b) => a.getPrioritas() - b.getPrioritas())`!

### 4. Validasi State (Kursi Bioskop, Denda, & Skor Kuis)

Selalu perbarui state Model **hanya setelah seluruh validasi lolos** — misalnya kurangi `film.kursiTersedia -= jumlah` hanya setelah memastikan nomor film valid dan `jumlah <= film.kursiTersedia`. Gunakan pula `Math.max(0, jumlahHari - batasHari)` agar perhitungan denda keterlambatan tidak pernah negatif.

## Contoh Implementasi Lengkap

Contoh utuh aplikasi CLI **Sistem Parkir Bertingkat** yang menggabungkan `prompt-sync`, Inheritance + Polimorfisme (`Kendaraan` → `Mobil`, `Motor`), validasi interaktif, dan pemisahan MVC:

```js
const prompt = require("prompt-sync")({ sigint: true });

// === MODEL (OOP + Polimorfisme) ===
class Kendaraan {
  constructor(jenis, durasi) {
    this.jenis = jenis;
    this.durasi = durasi;
  }
  hitungTarif() { return 0; }
}

class Mobil extends Kendaraan {
  constructor(durasi) { super("mobil", durasi); }
  hitungTarif() { return this.durasi * 5000; }
}

class Motor extends Kendaraan {
  constructor(durasi) { super("motor", durasi); }
  hitungTarif() { return this.durasi * 2000; }
}

class ParkirModel {
  constructor() { this.daftar = []; }
  tambah(kendaraan) { this.daftar.push(kendaraan); }
  totalPendapatan() {
    return this.daftar.reduce((sum, k) => sum + k.hitungTarif(), 0);
  }
}

// === VIEW ===
const ParkirView = {
  strukItem(k) {
    console.log(`${k.jenis} (${k.durasi} jam): Rp${k.hitungTarif()}`);
  },
  ringkasan(total) {
    console.log(`Total Pendapatan Parkir: Rp${total}`);
  },
};

// === CONTROLLER ===
function ParkirController() {
  const model = new ParkirModel();

  while (true) {
    const jenis = prompt("Jenis kendaraan (mobil/motor, atau 'selesai'): ").trim().toLowerCase();
    if (jenis === "selesai") break;
    if (jenis !== "mobil" && jenis !== "motor") {
      console.log("Jenis tidak valid, masukkan mobil atau motor.");
      continue;
    }

    const durasi = Number(prompt("Durasi parkir (jam): "));
    if (Number.isNaN(durasi) || durasi <= 0) {
      console.log("Durasi harus berupa angka positif.");
      continue;
    }

    const kendaraan = jenis === "mobil" ? new Mobil(durasi) : new Motor(durasi);
    model.tambah(kendaraan);
    ParkirView.strukItem(kendaraan);
  }

  ParkirView.ringkasan(model.totalPendapatan());
}

ParkirController();
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Lupa opsi `{ sigint: true }` pada `prompt-sync`:**
  *Penyebab:* Menekan `Ctrl+C` saat program menunggu input kadang tidak langsung menghentikan proses.
  *Solusi:* Inisialisasi dengan `const prompt = require("prompt-sync")({ sigint: true });`.
- **Lupa konversi nomor pilihan user (1-based) ke indeks array (0-based):**
  *Penyebab:* Pengguna memilih film `1`, tetapi `films[1]` mengambil film kedua, bukan film pertama!
  *Solusi:* Gunakan `const index = Number(pilihan) - 1;` lalu cek `if (Number.isNaN(index) || index < 0 || index >= films.length)`.
- **Tidak menormalisasi huruf besar/kecil pada input teks (`"Selesai"`, `"DARURAT"`, `"a"`):**
  *Penyebab:* Perbandingan ketat `"Selesai" === "selesai"` menghasilkan `false` sehingga loop tidak mau berhenti.
  *Solusi:* Selalu bersihkan input teks dengan `.trim().toLowerCase()` (atau `.toUpperCase()` untuk pilihan jawaban kuis A/B/C/D).
- **Mengurangi stok/kursi sebelum validasi jumlah selesai:**
  *Penyebab:* Jika validasi gagal setelah stok dikurangi, state Model menjadi rusak/negatif.
  *Solusi:* Lakukan semua pengecekan validasi dulu (*guard clause*), baru ubah state Model di akhir.

## Checklist Pemahaman

- [ ] Berhasil memasang dan menggunakan `prompt-sync` dengan `{ sigint: true }`
- [ ] Mampu mengelola loop interaktif `while (true)` dengan validasi input ulang (`continue`) dan kondisi keluar (`break`)
- [ ] Mampu menerapkan polimorfisme subclass (`getPrioritas()`, `hitungTarif()`) di dalam Model MVC
- [ ] Mampu memvalidasi indeks pilihan, batas stok/kursi, dan menampilkan ringkasan akhir melalui View

---

[← Kembali ke Daftar Lessons](../README.md)
