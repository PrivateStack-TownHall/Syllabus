# Pengenalan JavaScript & Cara Kerjanya

## Tujuan Pembelajaran

- Memahami peran JavaScript pada sisi client (browser) maupun sisi server (Node.js)
- Mampu menulis, mengomentari, dan menjalankan script JavaScript dasar dengan `console.log()`
- Memahami perbedaan variabel `var`, `let`, dan `const`, serta perbedaan *statement* dan *expression*
- Memahami pengecekan tipe dengan `typeof` dan konsep dasar eksekusi *single-threaded asynchronous* (`setTimeout`)

## Gambaran & Alur Konsep

JavaScript adalah bahasa pemrograman utama web yang berjalan di dalam **JavaScript Engine** (seperti V8 di Chrome dan Node.js). Meski berjalan pada satu jalur eksekusi utama (*single-threaded*), JavaScript mampu menangani tugas asinkron tanpa membekukan aplikasi melalui **Call Stack**, **Web/Node APIs**, **Task Queue**, dan **Event Loop**.

```mermaid
flowchart LR
    CODE["Kode JS (.js)"] --> CS["Call Stack (Eksekusi Sinkron)"]
    CS -- "setTimeout / fetch" --> API["Web / Node APIs (Timer & I/O)"]
    API -- "Selesai" --> TQ["Task Queue (Callback)"]
    TQ -- "Event Loop (Saat Stack Kosong)" --> CS
```

## Pembahasan Materi Inti

### 1. Client-Side (Browser) vs Server-Side (Node.js)

Awalnya JavaScript dibuat untuk membuat halaman web interaktif di browser (**client-side**) — memanipulasi HTML/CSS lewat DOM (`document`), merespons klik tombol, dan menampilkan dialog seperti `alert()`.

Sejak kehadiran **Node.js**, engine V8 dibawa keluar dari browser sehingga JavaScript bisa dijalankan langsung di terminal dan server (**server-side**) untuk membaca file, terhubung ke database, dan membangun REST API. Ingat: API khusus browser seperti `window` dan `alert()` tidak tersedia di Node.js, sedangkan modul sistem seperti `fs` tidak tersedia di browser.

### 2. Sintaks Dasar, Komentar, dan `var` vs `let` vs `const`

JavaScript mendukung komentar satu baris (`//`) dan multi-baris (`/* ... */`) untuk mendokumentasikan kode. Untuk menyimpan nilai, gunakan aturan modern:
- **`const`**: pilihan default untuk nilai yang referensinya tidak akan diubah ulang (mencoba reassign memicu `TypeError: Assignment to constant variable`).
- **`let`**: gunakan hanya bila variabel memang perlu diubah nilainya (misalnya counter loop atau total akumulasi).
- **`var`**: gaya lama (*function-scoped*, rawan bug hoisting) — hindari di kode modern.

```js
/* Profil dasar pengguna */
const nama = "Vincent"; // tidak diubah
let umur = 25;          // bisa bertambah setiap tahun
const isMember = true;
console.log(nama, umur, isMember);
```

### 3. Statement vs Expression dan Operator `typeof`

- **Expression**: segala potongan kode yang **dievaluasi menjadi suatu nilai**, misalnya `5 + 3`, `"Halo"`, `umur >= 18`, atau pemanggilan fungsi yang mengembalikan nilai.
- **Statement**: instruksi lengkap yang melakukan aksi atau mengontrol alur program, misalnya deklarasi `const x = 8;`, percabangan `if (...) { ... }`, dan perulangan `for (...) { ... }`.

Karena JavaScript bertipe dinamis, kamu dapat memeriksa tipe data suatu nilai kapan saja memakai operator `typeof`:

```js
console.log(typeof "Halo");     // "string"
console.log(typeof 25);         // "number"
console.log(typeof true);       // "boolean"
console.log(typeof undefined);  // "undefined"
```

### 4. Single-Threaded & Asynchronous Dasar (`setTimeout`)

JavaScript mengeksekusi kode sinkron baris demi baris di satu *Call Stack*. Saat bertemu operasi asinkron seperti `setTimeout(callback, 1000)`, JavaScript **tidak berhenti menunggu** 1 detik; ia menitipkan timer ke environment (browser/Node) dan langsung melanjutkan baris sinkron berikutnya. Setelah *Call Stack* kosong dan timer selesai, Event Loop baru menjalankan callback tersebut.

```js
console.log("Mulai");
setTimeout(() => {
  console.log("Proses async selesai");
}, 1000);
console.log("Selesai");
// Urutan output: "Mulai" -> "Selesai" -> "Proses async selesai"
```

## Contoh Implementasi Lengkap

Contoh program Node.js yang menggabungkan deklarasi variabel modern, komentar, `typeof`, expression/statement, dan eksekusi asinkron sederhana:

```js
/*
 * Demo Pengenalan JavaScript (Node.js)
 * Menunjukkan variabel, typeof, expression vs statement, dan async setTimeout.
 */

const namaAplikasi = "Sekolah Stack";
let jumlahPeserta = 30;
const sedangAktif = true;
let catatanTambahan; // undefined

// Expression: jumlahPeserta + 5 menghasilkan nilai 35
jumlahPeserta = jumlahPeserta + 5;

// Statement if menggunakan expression boolean (sedangAktif)
if (sedangAktif) {
  console.log(`Selamat datang di ${namaAplikasi} (${jumlahPeserta} peserta)`);
}

console.log(
  "Tipe data:",
  typeof namaAplikasi,
  typeof jumlahPeserta,
  typeof sedangAktif,
  typeof catatanTambahan
);

console.log("1. Mulai proses");
setTimeout(() => {
  console.log("3. Timer async selesai setelah stack kosong");
}, 500);
console.log("2. Baris sinkron selesai lebih dulu");
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Mencoba menjalankan `alert()` atau `document.getElementById()` di Node.js:**
  *Penyebab:* `alert` dan `document` adalah API milik browser (client-side), bukan bagian inti JavaScript di Node.js.
  *Solusi:* Gunakan `console.log()` di Node.js, dan gunakan `<script>` di file `.html` (dibuka di browser) untuk demo DOM/alert.
- **Mengira `setTimeout(fn, 0)` berjalan sebelum baris kode di bawahnya:**
  *Penyebab:* Durasi `0` ms tetap memasukkan callback ke *Task Queue*, sehingga harus menunggu seluruh kode sinkron selesai dulu.
  *Solusi:* Pahami bahwa semua callback asinkron baru dijalankan setelah *Call Stack* benar-benar kosong.
- **Mengubah ulang nilai variabel `const` (`TypeError: Assignment to constant variable`):**
  *Penyebab:* Variabel dideklarasikan dengan `const`, padahal nilainya memang direncanakan berubah.
  *Solusi:* Ganti deklarasi menjadi `let` hanya pada variabel yang memang perlu di-reassign.
- **Terkecoh oleh hasil `typeof null === "object"`:**
  *Penyebab:* Bug historis spesifikasi JavaScript sejak versi pertama yang dipertahankan demi kompatibilitas web lama.
  *Solusi:* Untuk mengecek nilai `null`, selalu gunakan perbandingan ketat `nilai === null`.

## Checklist Pemahaman

- [ ] Mampu menjalankan file `.js` menggunakan Node.js (`node file.js`) dan membedakan client-side vs server-side JS
- [ ] Memahami kapan memilih `const` vs `let` dan alasan menghindari `var`
- [ ] Dapat membedakan *statement* dan *expression* serta mengecek tipe data dengan `typeof`
- [ ] Memahami mengapa baris setelah `setTimeout` tercetak lebih dulu daripada callback di dalamnya

---

[← Kembali ke Daftar Lessons](../README.md)
