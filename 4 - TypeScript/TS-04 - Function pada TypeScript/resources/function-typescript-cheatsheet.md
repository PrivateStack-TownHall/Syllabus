# Cheatsheet — Function pada TypeScript

## 1. Sintaks Dasar Function di TypeScript

```ts
// 1. Function declaration
function tambah(a: number, b: number): number {
  return a + b;
}

// 2. Arrow function
const kali = (a: number, b: number): number => a * b;

// 3. Function type alias (untuk variabel & callback)
type Kalkulasi = (a: number, b: number) => number;
const bagi: Kalkulasi = (a, b) => a / b;

// 4. Function yang menerima callback bertipe
function jalankanOperasi(x: number, y: number, op: Kalkulasi): number {
  return op(x, y);
}
```

---

## 2. Perbandingan Jenis Parameter

| Jenis Parameter | Sintaks | Tipe di Dalam Body | Contoh Pemanggilan |
| --- | --- | --- | --- |
| Wajib | `(nama: string)` | `string` | `fn("Ani")` |
| Optional | `(nama: string, gelar?: string)` | `string \| undefined` | `fn("Ani")` atau `fn("Ani", "Dr.")` |
| Default | `(harga: number, diskon: number = 10)` | `number` | `fn(1000)` atau `fn(1000, 20)` |
| Rest | `(...angka: number[])` | `number[]` | `fn(1, 2, 3, 4)` |

---

## 3. Perbandingan Return Type: `T` vs `void` vs `never`

| Return Type | Kapan Dipakai | Contoh |
| --- | --- | --- |
| Tipe spesifik (`number`, `string`, dll.) | Function menghitung dan mengembalikan hasil | `function luas(s: number): number { return s * s; }` |
| `void` | Function selesai normal tanpa return nilai berguna | `function cetak(s: string): void { console.log(s); }` |
| `never` | Function selalu `throw` error / tidak pernah selesai | `function fail(m: string): never { throw new Error(m); }` |

### Bonus: Exhaustiveness Check Menggunakan `never`

```ts
type Status = "pending" | "diproses" | "selesai";

function assertNever(x: never): never {
  throw new Error(`Status tidak tertangani: ${x}`);
}

function deskripsi(status: Status): string {
  switch (status) {
    case "pending":  return "Menunggu";
    case "diproses": return "Diproses";
    case "selesai":  return "Selesai";
    default:         return assertNever(status); // Error otomatis jika ada status baru yang lupa ditangani!
  }
}
```

---

## 4. Template Function Overload

```ts
// Overload signatures (urutan dari yang paling spesifik ke paling umum)
function parseInput(val: string): number;
function parseInput(val: number): string;

// Implementation signature (tidak bisa dipanggil langsung dari luar)
function parseInput(val: string | number): number | string {
  if (typeof val === "string") {
    return Number(val);
  }
  return String(val);
}

const n = parseInput("42"); // tipe: number
const s = parseInput(42);   // tipe: string
```

---

## 5. Kode Error Umum Function di TypeScript

| Kode | Pesan Khas | Penyebab & Perbaikan |
| --- | --- | --- |
| `TS7006` | `Parameter 'x' implicitly has an 'any' type` | Tambahkan anotasi tipe pada parameter |
| `TS2366` | `Function lacks ending return statement` | Ada cabang `if` yang lupa mengembalikan nilai |
| `TS1015` | `Parameter cannot have question mark and initializer` | Pilih salah satu: `x?: number` ATAU `x: number = 0` |
| `TS1016` | `A required parameter cannot follow an optional parameter` | Pindahkan parameter wajib ke depan |
| `TS2534` | `A function returning 'never' cannot have a reachable end point` | Pastikan setiap jalur di function `never` berakhir dengan `throw` |
| `TS2769` | `No overload matches this call` | Argumen tidak cocok dengan salah satu overload signature |

---

## 6. Best Practices Function TypeScript

1. **Selalu tulis return type eksplisit** untuk function yang di-export atau dipakai lintas file agar perubahan tak sengaja langsung terdeteksi.
2. **Gunakan `(...args: T[])`** alih-alih object `arguments` bawaan JS yang tidak type-safe.
3. **Pilih union parameter daripada overload** jika return type-nya sama (misal `function log(val: string | number): void` tidak perlu overload).

---

[← Kembali ke Daftar Resources](./README.md)
