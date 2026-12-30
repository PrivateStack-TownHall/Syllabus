# Pengenalan TypeScript

## Tujuan Pembelajaran

- Memahami apa itu TypeScript dan kelebihannya dibanding JavaScript biasa
- Mampu memasang dan menjalankan TypeScript Compiler (`tsc`) serta mengonfigurasi `tsconfig.json`
- Memahami konsep *static typing*, *type inference*, serta perbedaan `any` dan `unknown`
- Mampu mengonversi kode JavaScript sederhana menjadi TypeScript yang aman terhadap kesalahan tipe

## Gambaran & Alur Konsep

TypeScript adalah *superset* dari JavaScript yang menambahkan pemeriksaan tipe statis (*static type checking*) pada tahap pengembangan. Sebelum kode dijalankan di browser atau Node.js, TypeScript Compiler (`tsc`) memverifikasi keamanan tipe dan menghapus seluruh anotasi tipe menjadi JavaScript standar.

```mermaid
flowchart LR
    TS["Kode Sumber (.ts)"] --> CHECK["Type Checker (tsc)"]
    CHECK -- "Error Tipe (TS2322, dll.)" --> FIX["Perbaiki di Editor"]
    FIX --> TS
    CHECK -- "0 Errors" --> EMIT["JavaScript Output (.js)"]
    EMIT --> RUN["Node.js / Browser Runtime"]
```

## Pembahasan Materi Inti

### 1. Apa Itu TypeScript dan Kenapa Digunakan?

JavaScript menggunakan *dynamic typing*: tipe sebuah variabel baru diketahui saat program benar-benar dijalankan. Akibatnya, bug sederhana seperti typo nama properti (`user.nma` alih-alih `user.nama`) atau mengirim string `"10"` ke fungsi penjumlahan (`"10" + 5 === "105"`) baru meledak saat aplikasi sudah dipakai pengguna.

TypeScript menyelesaikan masalah ini dengan menambahkan lapisan tipe di atas JavaScript. Seluruh kode JavaScript yang valid adalah dasar dari TypeScript, namun kini editor (seperti VS Code) dapat memberi peringatan real-time, autocomplete akurat, dan refactoring lintas file dengan aman. Yang terpenting, pengecekan tipe terjadi **saat kompilasi**, sehingga tidak menambah beban performa di runtime.

### 2. Alur Kompilasi `tsc`, `tsconfig.json`, dan Mode Watch

Untuk menjalankan proyek TypeScript, kita memasang paket `typescript` (secara lokal lewat `npm install -D typescript` atau global lewat `npm install -g typescript`) dan membuat file konfigurasi `tsconfig.json` dengan perintah `npx tsc --init`.

```bash
# Inisialisasi proyek TypeScript
npm init -y
npm install -D typescript tsx
npx tsc --init

# Cek tipe saja tanpa menghasilkan file .js
npx tsc --noEmit

# Kompilasi otomatis setiap file disimpan (watch mode)
npx tsc --watch
```

Opsi terpenting di `tsconfig.json` adalah `"strict": true`. Opsi ini mengaktifkan rangkaian aturan ketat sekaligus — termasuk `noImplicitAny` (melarang parameter tanpa tipe), `strictNullChecks` (memaksa pengecekan `null`/`undefined`), dan `strictPropertyInitialization`.

### 3. Static Typing vs Type Inference

Dengan *static typing*, sekali sebuah variabel diketahui bertipe `number`, variabel itu tidak boleh diisi `string` di baris berikutnya. Menariknya, kamu tidak harus selalu menuliskan tipe secara manual di setiap variabel: TypeScript memiliki *type inference* yang otomatis menebak tipe dari nilai awalnya.

```ts
// Anotasi eksplisit
let harga: number = 50000;

// Type inference: TypeScript otomatis tahu "kota" bertipe string
let kota = "Bekasi";
// kota = 123; // Error TS2322: Type 'number' is not assignable to type 'string'.
```

Prinsip praktis: manfaatkan *type inference* untuk variabel lokal yang langsung diberi nilai awal, dan wajibkan anotasi eksplisit untuk parameter function, return value API publik, dan variabel tanpa nilai awal.

### 4. Memilih `unknown` daripada `any`

Saat berhadapan dengan data eksternal yang bentuknya belum pasti, `any` dan `unknown` sama-sama bisa menampung tipe apa pun. Bedanya sangat krusial: `any` **mematikan seluruh type-checker** sehingga bug baru ketahuan saat aplikasi crash, sedangkan `unknown` **mewajibkan validasi tipe** (`typeof`, `instanceof`, dll.) sebelum nilai boleh dioperasikan.

```ts
const dariApi: unknown = "typescript";

// dariApi.toUpperCase(); // Error TS18046: 'dariApi' is of type 'unknown'.

if (typeof dariApi === "string") {
  console.log(dariApi.toUpperCase()); // Aman! Output: TYPESCRIPT
}
```

## Contoh Implementasi Lengkap

Berikut contoh migrasi kode JavaScript sederhana menjadi TypeScript yang rapi dengan anotasi tipe pada fungsi, inferensi variabel lokal, dan penanganan aman tipe `unknown`:

```ts
// Fungsi hasil konversi JS -> TS dengan tipe parameter & return jelas
function hitungTotalHarga(hargaSatuan: number, jumlah: number): number {
  return hargaSatuan * jumlah;
}

// Type inference pada variabel lokal
const namaProduk = "Keyboard Mechanical";
const total = hitungTotalHarga(350000, 2);
console.log(`${namaProduk}: Rp${total}`);

// Penanganan aman untuk data bertipe unknown
function formatLabel(input: unknown): string {
  if (typeof input === "string") {
    return input.trim().toUpperCase();
  }
  if (typeof input === "number") {
    return `KODE-${input}`;
  }
  return "TIDAK DIKENAL";
}

console.log(formatLabel("  promo merdeka ")); // PROMO MERDEKA
console.log(formatLabel(2025));               // KODE-2025
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Menjalankan file `.ts` langsung dengan `node file.ts` pada Node versi lama:**
  *Penyebab:* Node.js standar tidak selalu mengeksekusi seluruh sintaks TypeScript tanpa konfigurasi khusus.
  *Solusi:* Kompilasi terlebih dahulu menggunakan `npx tsc` lalu jalankan `node dist/file.js`, atau gunakan runner modern seperti `npx tsx file.ts`.
- **Mematikan `"strict": true` untuk menghilangkan garis merah:**
  *Penyebab:* Terasa lebih cepat di awal, tetapi menghilangkan perlindungan utama TypeScript (`noImplicitAny` dan `strictNullChecks`).
  *Solusi:* Pertahankan `"strict": true` sejak hari pertama dan selesaikan setiap pesan error compiler sebagai petunjuk desain kode yang lebih sehat.
- **Menggunakan `any` secara sembarangan untuk data JSON/API:**
  *Penyebab:* Membuat compiler diam terhadap typo properti dan operasi yang salah tipe hingga terjadi crash di runtime.
  *Solusi:* Gunakan `unknown` untuk data tak dikenal dan lakukan pengecekan `typeof` / type guard sebelum memakainya.
- **Menjalankan `tsc file.ts` saat proyek sudah punya `tsconfig.json`:**
  *Penyebab:* Jika nama file disertakan langsung di argumen `tsc hello.ts`, TypeScript sengaja **mengabaikan** `tsconfig.json`.
  *Solusi:* Jalankan `npx tsc` atau `npx tsc --noEmit` tanpa argumen nama file agar seluruh aturan di `tsconfig.json` diterapkan.

## Checklist Pemahaman

- [ ] Mampu memasang `typescript`, membuat `tsconfig.json`, dan menjalankan `npx tsc --noEmit` serta `npx tsc --watch`
- [ ] Memahami bahwa seluruh anotasi tipe dihapus saat kompilasi ke `.js` (zero runtime overhead)
- [ ] Dapat membedakan kapan cukup mengandalkan *type inference* dan kapan wajib menulis anotasi eksplisit
- [ ] Memahami mengapa `unknown` jauh lebih aman daripada `any` saat memproses input eksternal

---

[← Kembali ke Daftar Lessons](../README.md)
