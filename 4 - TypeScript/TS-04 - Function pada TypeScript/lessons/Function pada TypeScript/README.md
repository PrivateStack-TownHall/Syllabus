# Function pada TypeScript

## Tujuan Pembelajaran

- Mampu menambahkan *type annotation* pada parameter dan return value function biasa maupun arrow function
- Memahami perbedaan *optional parameter* (`?`), *default parameter*, dan *rest parameter* (`...args: T[]`)
- Mampu mendefinisikan *function type* menggunakan `type` alias serta membedakan `void` dan `never`
- Mampu menerapkan *function overload* untuk mendukung beberapa kombinasi tipe input/output secara presisi

## Gambaran & Alur Konsep

Function adalah unit logika utama di setiap aplikasi. Di TypeScript, signature function berfungsi sebagai **kontrak resmi** antara pembuat function dan pemanggilnya: parameter apa yang diterima, mana yang opsional, dan tipe nilai apa yang pasti dikembalikan.

```mermaid
flowchart LR
    CALL["Pemanggil Function"] --> SIG["Signature Kontrak: (a: T, b?: U) => R"]
    SIG --> OPT["Optional (?) / Default / Rest (...T[])"]
    SIG --> OVER["Function Overloads"]
    SIG --> RET["Return Type: T / void / never"]
```

## Pembahasan Materi Inti

### 1. Parameter, Return Type, dan Arrow Function

Setiap parameter function wajib diberi tipe ketika `"strict": true` aktif. Menuliskan return type secara eksplisit juga sangat disarankan agar kamu langsung mendapat peringatan jika tidak sengaja lupa menulis `return` di salah satu cabang percabangan.

```ts
// Function declaration
function tambah(a: number, b: number): number {
  return a + b;
}

// Arrow function dengan anotasi lengkap
const kali = (a: number, b: number): number => a * b;

// Function type sebagai type alias
type OperasiMatematika = (a: number, b: number) => number;
const kurang: OperasiMatematika = (a, b) => a - b;
```

### 2. Optional (`?`), Default, dan Rest Parameter (`...`)

TypeScript menyediakan tiga pola fleksibel untuk parameter function:
- **Optional parameter (`salam?: string`)**: boleh tidak dikirim saat dipanggil; di dalam function tipenya adalah `string | undefined` dan wajib ditaruh setelah parameter wajib.
- **Default parameter (`diskon: number = 10`)**: otomatis opsional saat dipanggil, dan langsung memiliki nilai bawaan jika tidak dikirim (jangan digabung dengan `?`).
- **Rest parameter (`...angka: number[]`)**: menerima jumlah argumen tak terbatas dan selalu bertipe array.

```ts
function sapa(nama: string, salam?: string): string {
  return `${salam ?? "Halo"}, ${nama}!`;
}

function hitungHarga(harga: number, diskon: number = 10): number {
  return harga - (harga * diskon) / 100;
}

function jumlahkan(...angka: number[]): number {
  return angka.reduce((acc, n) => acc + n, 0);
}
```

### 3. Perbedaan `void` vs `never`

Keduanya sering tampak mirip karena sama-sama tidak mengembalikan nilai bisnis, tetapi maknanya sangat berbeda:
- **`void`**: function **selesai berjalan secara normal** hingga akhir baris, hanya saja tidak mengembalikan nilai berguna (`undefined`).
- **`never`**: function **tidak pernah mencapai akhir baris** — selalu melempar `throw new Error(...)` atau berada dalam infinite loop.

```ts
function logInfo(pesan: string): void {
  console.log(pesan);
}

function gagalFatal(pesan: string): never {
  throw new Error(pesan);
}
```

### 4. Function Overload untuk Return Type Presisi

Jika sebuah function menerima `(a: number | string, b: number | string): number | string`, pemanggil bisa secara keliru mengirim campuran `gabungkan(5, "Halo")`, dan return type-nya pun kurang spesifik (`number | string`). Dengan **function overload**, kita menulis daftar signature publik terlebih dahulu, diikuti satu *implementation signature* di bawahnya:

```ts
// 1. Overload signatures (yang dilihat oleh pemanggil)
function gabungkan(a: number, b: number): number;
function gabungkan(a: string, b: string): string;

// 2. Implementation signature (harus kompatibel dengan semua overload di atas)
function gabungkan(a: number | string, b: number | string): number | string {
  if (typeof a === "number" && typeof b === "number") {
    return a + b;
  }
  return `${a}${b}`;
}

const hasilAngka = gabungkan(7, 8);          // Tipe otomatis: number
const hasilTeks = gabungkan("Hi, ", "TS!");  // Tipe otomatis: string
// gabungkan(7, "TS!"); // Error TS2769: tidak ada overload yang cocok!
```

## Contoh Implementasi Lengkap

Contoh modul utilitas kalkulator & pemformatan yang menggabungkan function type alias, default/optional/rest parameter, `never`, dan function overload:

```ts
type Formatter = (nilai: number) => string;
const formatRupiah: Formatter = (nilai) => `Rp${nilai.toLocaleString("id-ID")}`;

function lemparValidasi(pesan: string): never {
  throw new Error(`Validasi gagal: ${pesan}`);
}

function hitungDiskon(harga: number, persenDiskon: number = 10): number {
  if (harga < 0 || persenDiskon < 0 || persenDiskon > 100) {
    lemparValidasi("Harga atau persentase diskon tidak valid");
  }
  return harga - (harga * persenDiskon) / 100;
}

function totalBelanja(...hargaItem: number[]): number {
  return hargaItem.reduce((total, harga) => total + harga, 0);
}

function gabung(a: number, b: number): number;
function gabung(a: string, b: string): string;
function gabung(a: number | string, b: number | string): number | string {
  return typeof a === "number" && typeof b === "number" ? a + b : `${a}${b}`;
}

const subtotal = totalBelanja(40000, 35000, 25000);
const hargaAkhir = hitungDiskon(subtotal); // diskon default 10%
console.log(gabung("Total bayar: ", formatRupiah(hargaAkhir)));
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Menggabungkan `?` dan nilai default sekaligus (`diskon?: number = 10`):**
  *Penyebab:* Compiler menolak dengan `TS1015: Parameter cannot have question mark and initializer`.
  *Solusi:* Hapus tanda `?` karena parameter dengan nilai default (`diskon: number = 10`) otomatis sudah opsional.
- **Menaruh parameter wajib setelah parameter opsional (`fn(a?: string, b: number)`):**
  *Penyebab:* Menimbulkan error `TS1016: A required parameter cannot follow an optional parameter`.
  *Solusi:* Selalu letakkan semua parameter wajib di sebelah kiri dan parameter opsional di sebelah kanan.
- **Memanggil implementation signature secara langsung pada function overload:**
  *Penyebab:* Implementation signature tidak terlihat oleh pemanggil — hanya overload signature di atasnya yang boleh dicocokkan.
  *Solusi:* Pastikan setiap kombinasi argumen valid yang dibutuhkan pemanggil sudah didaftarkan sebagai overload signature terpisah.
- **Lupa menangani `undefined` pada optional parameter di dalam body function:**
  *Penyebab:* Pada `strictNullChecks`, parameter `salam?: string` bertipe `string | undefined`.
  *Solusi:* Gunakan fallback `salam ?? "Halo"` atau guard `if (salam)` sebelum memanggil method string.

## Checklist Pemahaman

- [ ] Mampu memberi anotasi tipe pada function biasa, arrow function, dan callback via function type alias
- [ ] Memahami aturan posisi dan perbedaan optional (`?`), default (`=`), dan rest parameter (`...args: T[]`)
- [ ] Dapat menjelaskan perbedaan perilaku runtime dan compile-time antara `void` dan `never`
- [ ] Mampu menulis overload signature dan implementation signature yang saling kompatibel

---

[← Kembali ke Daftar Lessons](../README.md)
