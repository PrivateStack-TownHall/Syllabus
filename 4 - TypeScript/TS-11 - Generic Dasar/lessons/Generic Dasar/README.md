# Generic Dasar di TypeScript

## Tujuan Pembelajaran

- Memahami konsep *generic* (`<T>`) sebagai parameter tipe untuk menulis kode reusable yang tetap type-safe
- Mampu membuat function generic dengan satu (`<T>`) maupun dua (`<T, U>`) parameter tipe termasuk pada array
- Mampu membuat *generic interface* (`Kotak<T>`), *generic type alias* (`Respons<T>`), dan *generic class* (`Stack<T>`)
- Mampu menerapkan *generic constraint* (`extends`) dan *default type parameter* (`<T = string>`)

## Gambaran & Alur Konsep

Jika parameter function biasa menerima *nilai* saat runtime, maka **Generic (`<T>`)** adalah parameter yang menerima **tipe data** saat compile-time. Dengan generic, satu function, interface, atau class bisa bekerja untuk tipe apa pun tanpa kehilangan autocomplete dan tanpa mengorbankan keamanan tipe seperti `any`.

```mermaid
flowchart LR
    DEF["Generic: Kotak(T) / fn(x: T): T"] --> C1["Dipakai dengan string"]
    DEF --> C2["Dipakai dengan number"]
    DEF --> CON["Constraint: T extends length"]
    DEF --> DFLT["Default Type: T = string"]
```

## Pembahasan Materi Inti

### 1. Function Generic Satu & Dua Parameter Tipe (`<T>`, `<T, U>`)

Tanpa generic, function yang mengembalikan inputnya harus memakai `any` sehingga informasi tipe hasilnya hilang. Dengan `<T>`, TypeScript melacak tipe input secara otomatis dan meneruskannya ke return value:

```ts
function identitas<T>(nilai: T): T {
  return nilai;
}

function ambilPertama<T>(arr: T[]): T | undefined {
  return arr[0];
}

function buatPasangan<T, U>(pertama: T, kedua: U): [T, U] {
  return [pertama, kedua];
}

const nama = identitas("Vincent");           // tipe otomatis: "Vincent" / string
const pertama = ambilPertama([10, 20, 30]);  // tipe otomatis: number | undefined
const pasangan = buatPasangan("Vincent", 25);// tipe otomatis: [string, number]
```

### 2. Generic Interface, Type Alias, dan Class (`Stack<T>`)

Generic sangat populer untuk membungkus struktur wadah (*container*), response API, dan struktur data seperti `Stack<T>` atau `Repository<T>`:

```ts
interface Kotak<T> {
  isi: T;
}

type Respons<T> = {
  success: boolean;
  data: T;
};

class Stack<T> {
  private items: T[] = [];
  push(item: T): void { this.items.push(item); }
  pop(): T | undefined { return this.items.pop(); }
}

const stackAngka = new Stack<number>();
stackAngka.push(1);
stackAngka.push(2);
console.log(stackAngka.pop()); // 2 (bertipe number | undefined)
```

### 3. Generic Constraint (`<T extends ...>`)

Secara default, `<T>` bisa berupa tipe apa saja — termasuk `number` yang tidak memiliki properti `.length`. Jika logic function kamu perlu membaca `item.length`, tambahkan **constraint** dengan kata kunci `extends` untuk mensyaratkan struktur minimal pada `T`:

```ts
function hitungPanjang<T extends { length: number }>(item: T): number {
  return item.length;
}

console.log(hitungPanjang("Sekolah Stack")); // 13 (string punya .length)
console.log(hitungPanjang([1, 2, 3, 4]));    // 4  (array punya .length)
// hitungPanjang(123); // Error TS2345: number tidak memiliki properti length!
```

### 4. Default Type Parameter (`<T = string>`)

Seperti default value pada parameter function, generic juga mendukung tipe bawaan. Jika pengguna tidak menuliskan argumen tipe secara eksplisit, tipe default otomatis dipakai:

```ts
interface ResponsApi<T = string> {
  success: boolean;
  data: T;
}

const resPesan: ResponsApi = { success: true, data: "OK" };
const resList: ResponsApi<number[]> = { success: true, data: [1, 2, 3] };
```

## Contoh Implementasi Lengkap

Contoh sistem antrean & pembungkus response API berikut menggabungkan generic interface dengan default type, generic constraint, dan generic class `Stack<T>`:

```ts
interface Respons<T = string> {
  success: boolean;
  data: T;
}

class Stack<T> {
  private items: T[] = [];
  push(item: T): void { this.items.push(item); }
  pop(): T | undefined { return this.items.pop(); }
  get length(): number { return this.items.length; }
}

function buatResponsSukses<T>(data: T): Respons<T> {
  return { success: true, data };
}

function cekPanjang<T extends { length: number }>(target: T): number {
  return target.length;
}

const riwayat = new Stack<string>();
riwayat.push("/home");
riwayat.push("/modules");
console.log("Jumlah riwayat:", cekPanjang(riwayat)); // 2 (Stack punya getter length!)

const resDefault: Respons = { success: true, data: "OK" };
const resPop = buatResponsSukses(riwayat.pop() ?? "/");
console.log(resDefault);
console.log(resPop);
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Mengakses properti spesifik (seperti `.length` atau `.id`) pada `<T>` tanpa constraint:**
  *Penyebab:* Compiler tidak bisa menjamin semua tipe `T` punya properti tersebut (`TS2339`).
  *Solusi:* Tambahkan constraint `<T extends { length: number }>` atau `<T extends { id: number }>`.
- **Menulis generic `<T>` yang sebenarnya hanya dipakai sekali di parameter:**
  *Penyebab:* Contoh buruk: `function cetak<T>(x: T): void { console.log(x); }` — `<T>` tidak menghubungkan input ke output atau parameter lain.
  *Solusi:* Jika tipe parameter tidak dipakai ulang di return type atau parameter lain, cukup gunakan `unknown` atau tipe union konkret.
- **Terlalu sering menuliskan `<string>` secara manual saat pemanggilan function generic:**
  *Penyebab:* Sebenarnya TypeScript sudah sangat pintar melakukan *type argument inference* dari argumen yang dikirim.
  *Solusi:* Cukup panggil `ambilPertama([10, 20])`; tuliskan argumen tipe eksplisit (`ambilPertama<number>([])`) hanya ketika compiler tidak bisa menebaknya (misalnya array kosong).
- **Syntax `<T>` bentrok di file React `.tsx` pada arrow function:**
  *Penyebab:* Di file `.tsx`, `const fn = <T>(x: T) => x` kadang disalahartikan parser sebagai tag JSX `<T>`.
  *Solusi:* Tambahkan koma di belakang (`const fn = <T,>(x: T) => x`) atau `extends unknown` (`<T extends unknown>`) khusus di file `.tsx`.

## Checklist Pemahaman

- [ ] Memahami mengapa generic lebih baik daripada `any` untuk fungsi/struktur data reusable
- [ ] Mampu menulis function generic dengan `<T>`, `<T, U>`, dan array `T[]`
- [ ] Mampu membuat generic interface, generic type alias, dan generic class (`Stack<T>`)
- [ ] Mampu membatasi tipe dengan *generic constraint* (`extends`) dan memberi *default type* (`<T = string>`)

---

[← Kembali ke Daftar Lessons](../README.md)
