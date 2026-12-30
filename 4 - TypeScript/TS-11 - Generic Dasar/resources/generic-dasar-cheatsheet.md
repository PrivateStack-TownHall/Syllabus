# Cheatsheet — Generic Dasar

## 1. Konvensi Nama Parameter Generic

| Huruf | Makna Konvensi Umum | Contoh |
| --- | --- | --- |
| `T` | Type (tipe utama) | `function identitas<T>(x: T): T` |
| `U`, `V` | Tipe kedua / ketiga | `function pair<T, U>(a: T, b: U): [T, U]` |
| `K` | Key (kunci properti object) | `function ambil<T, K extends keyof T>(obj: T, key: K): T[K]` |
| `V` | Value (nilai dalam Map/Record) | `Record<K, V>` |
| `E` | Element (elemen array/koleksi) | `Stack<E>` |
| `R` | Return type | `(input: T) => R` |

---

## 2. Semua Bentuk Deklarasi Generic

```ts
// 1. Generic Function
function ambilPertama<T>(arr: T[]): T | undefined {
  return arr[0];
}

// 2. Generic Arrow Function
const buatPasangan = <T, U>(a: T, b: U): [T, U] => [a, b];

// 3. Generic Interface (dengan default type)
interface Respons<T = string> {
  success: boolean;
  data: T;
}

// 4. Generic Type Alias
type Kotak<T> = {
  isi: T;
  createdAt: Date;
};

// 5. Generic Class
class Stack<T> {
  private items: T[] = [];
  push(item: T): void { this.items.push(item); }
  pop(): T | undefined { return this.items.pop(); }
  peek(): T | undefined { return this.items[this.items.length - 1]; }
}
```

---

## 3. Generic Constraints (Membatasi Tipe `T`)

```ts
// Constraint 1: Wajib memiliki properti tertentu
interface PunyaPanjang {
  length: number;
}
function cetakPanjang<T extends PunyaPanjang>(item: T): number {
  return item.length;
}

// Constraint 2: Membatasi key agar PASTI milik object T (keyof)
function ambilProperti<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { nama: "Vincent", umur: 25 };
const nama = ambilProperti(user, "nama"); // tipe: string
// ambilProperti(user, "alamat");         // Error TS2345: "alamat" bukan key dari user!
```

---

## 4. Perbandingan `any` vs `unknown` vs Generic `<T>`

| Kriteria | `any` | `unknown` | Generic `<T>` |
| --- | --- | --- | --- |
| Fleksibel terima banyak tipe? | Ya | Ya | Ya |
| Menjaga tipe return sama dengan input? | Tidak (jadi `any`) | Tidak (tetap `unknown`) | **Ya (presisi penuh)** |
| Autocomplete di pemanggil? | Hilang | Perlu narrowing | **Lengkap otomatis** |
| Kapan dipakai? | Hindari | Input tak dikenal dari luar | Function/Class/Wrapper reusable |

---

## 5. Kode Error Umum Generic

| Kode | Pesan Khas | Penyebab & Solusi |
| --- | --- | --- |
| `TS2339` | `Property 'length' does not exist on type 'T'` | Tambahkan constraint `<T extends { length: number }>` |
| `TS2345` | `Argument of type 'number' is not assignable to parameter of type 'PunyaPanjang'` | Argumen tidak memenuhi constraint `extends` |
| `TS2314` | `Generic type 'Respons<T>' requires 1 type argument(s)` | Berikan argumen tipe `Respons<string>` atau tambah default `<T = string>` |
| `TS2322` | Salah tipe saat memasukkan nilai ke `Stack<number>` | Samakan nilai dengan argumen tipe class generic-nya |

---

## 6. Tips Praktis

1. Gunakan **`T | undefined`** saat mengambil elemen dari array/stack generic karena koleksi bisa kosong.
2. Kombinasikan **`K extends keyof T`** setiap kali menulis helper yang mengakses properti object secara dinamis.
3. Di file React `.tsx`, tulis arrow generic sebagai `<T,>(x: T) => x` agar tidak bentrok dengan parser JSX.

---

[← Kembali ke Daftar Resources](./README.md)
