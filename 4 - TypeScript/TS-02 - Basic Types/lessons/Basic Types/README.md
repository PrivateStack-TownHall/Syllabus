# Basic Types di TypeScript

## Tujuan Pembelajaran

- Memahami tipe primitif dasar di TypeScript (`string`, `number`, `boolean`, `null`, `undefined`)
- Mampu mendeklarasikan array bertipe (`T[]`) dan tuple sederhana (`[T, U]`)
- Memahami kegunaan tipe khusus `void`, `any`, dan `unknown`
- Mampu menggunakan *union type* (`|`) beserta *type narrowing* menggunakan `typeof`

## Gambaran & Alur Konsep

Sistem tipe TypeScript dibangun di atas tipe-tipe dasar (*basic types*) yang mencerminkan seluruh tipe nilai di JavaScript ditambah beberapa tipe khusus compiler seperti `void`, `unknown`, tuple, dan union type.

```mermaid
flowchart TD
    ROOT["TypeScript Basic Types"] --> PRIM["Primitif: string, number, boolean"]
    ROOT --> EMPTY["Nilai Kosong: null, undefined, void"]
    ROOT --> COLL["Koleksi: Array T[] & Tuple [T, U]"]
    ROOT --> FLEX["Fleksibel: Union (A | B), unknown, any"]
    FLEX --> NARROW["Type Narrowing (typeof / in)"]
```

## Pembahasan Materi Inti

### 1. Tipe Primitif: `string`, `number`, dan `boolean`

Tiga tipe primitif utama di TypeScript selalu ditulis dengan **huruf kecil**: `string`, `number` (mencakup bilangan bulat, desimal, negatif, maupun heksadesimal), dan `boolean` (`true`/`false`).

```ts
const nama: string = "Vincent";
const umur: number = 25;
const ipk: number = 3.85;
const isAktif: boolean = true;
```

Hindari menulis `String`, `Number`, atau `Boolean` dengan huruf kapital karena merujuk pada wrapper object JavaScript yang tidak kompatibel dengan tipe primitif standar.

### 2. Tipe `null`, `undefined`, dan `void`

Saat `"strictNullChecks": true` aktif, `null` dan `undefined` berdiri sebagai tipe terpisah. Variabel `let pesan: string` tidak bisa tiba-tiba diisi `null` kecuali kamu menuliskannya secara eksplisit sebagai `string | null`.

Sementara itu, `void` digunakan khusus sebagai **return type function** yang tidak mengembalikan nilai (misalnya hanya mencetak log atau menyimpan data):

```ts
const kosong: null = null;
const belumAda: undefined = undefined;

function logAktivitas(aksi: string): void {
  console.log(`[LOG] ${aksi}`);
}
```

### 3. Array Bertipe vs Tuple Sederhana

Array bertipe (`number[]`, `string[]`) cocok untuk daftar dengan **panjang dinamis** di mana semua elemen bertipe sama. Sebaliknya, **tuple** (`[number, number]`) memiliki **jumlah elemen tetap** dan setiap posisi indeks memiliki tipe masing-masing.

```ts
const skor: number[] = [85, 90, 95];
const koordinat: [number, number] = [10, 20];
const userSingkat: [string, boolean] = ["Vincent", true];
```

### 4. Union Type (`|`) dan Type Narrowing

Ketika sebuah variabel atau parameter boleh menerima lebih dari satu tipe (misalnya `id` bisa `string` atau `number`), gunakan operator union `|`. Namun, sebelum memanggil method yang hanya dimiliki salah satu tipe, lakukan *type narrowing* dengan `typeof`:

```ts
function formatNilai(input: string | number): string {
  if (typeof input === "string") {
    return input.toUpperCase(); // TypeScript tahu input pasti string
  }
  return input.toFixed(2);      // TypeScript tahu input pasti number
}
```

Pola *narrowing* yang sama juga dipakai saat memvalidasi hasil `JSON.parse()` yang ditampung dalam tipe `unknown` agar aplikasi tidak crash ketika struktur JSON berubah.

## Contoh Implementasi Lengkap

Contoh program berikut menggabungkan seluruh tipe dasar, tuple koordinat, union type + narrowing, dan parsing JSON aman dengan `unknown`:

```ts
const namaPeserta: string = "Vincent";
const usia: number = 25;
const lulus: boolean = true;
const daftarNilai: number[] = [88, 92, 95];
const titikLokasi: [number, number] = [-6.2383, 106.9756];

function tampilkanRingkasan(id: string | number): void {
  const labelId = typeof id === "string" ? id.toUpperCase() : `USR-${id}`;
  console.log(`${labelId} | ${namaPeserta} (${usia}) | Lulus: ${lulus}`);
  console.log("Nilai:", daftarNilai, "Koordinat:", titikLokasi);
}

tampilkanRingkasan(101);
tampilkanRingkasan("adm-09");

// Validasi hasil JSON.parse secara aman menggunakan unknown
const rawPayload: unknown = JSON.parse('{"nama":"Vincent"}');
if (
  typeof rawPayload === "object" &&
  rawPayload !== null &&
  "nama" in rawPayload &&
  typeof (rawPayload as { nama: unknown }).nama === "string"
) {
  console.log("Nama dari JSON:", (rawPayload as { nama: string }).nama);
}
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Langsung memanggil `.toUpperCase()` pada parameter `string | number`:**
  *Penyebab:* Compiler menolak (`TS2339`) karena `number` tidak memiliki method `.toUpperCase()`.
  *Solusi:* Tambahkan pengecekan `if (typeof input === "string")` terlebih dahulu sebelum memanggil method khusus string.
- **Memakai `typeof data === "object"` tanpa mengecek `data !== null`:**
  *Penyebab:* Di JavaScript, `typeof null` secara historis mengembalikan `"object"`, sehingga `data.nama` tetap bisa error saat `data` bernilai `null`.
  *Solusi:* Selalu kombinasikan `typeof data === "object" && data !== null`.
- **Salah memakai tipe wrapper `String` / `Number` / `Boolean` (huruf besar):**
  *Penyebab:* Huruf kapital merujuk ke konstruktor object JS, bukan tipe primitif TypeScript.
  *Solusi:* Selalu gunakan `string`, `number`, dan `boolean` dengan huruf kecil.
- **Menganggap `number[]` sama dengan tuple `[number, number]`:**
  *Penyebab:* Array `number[]` mengizinkan 0, 1, atau 100 elemen; jika data selalu berpasangan (x, y), jumlah elemen tidak terjaga.
  *Solusi:* Gunakan tuple `[number, number]` saat jumlah dan posisi elemen bersifat tetap.

## Checklist Pemahaman

- [ ] Menggunakan tipe primitif huruf kecil (`string`, `number`, `boolean`) secara tepat
- [ ] Memahami perbedaan perilaku `null`, `undefined`, dan `void` pada mode `strict`
- [ ] Mampu memilih antara `T[]` (array dinamis) dan `[T, U]` (tuple panjang tetap)
- [ ] Mampu melakukan *type narrowing* pada union type (`string | number`) dan `unknown`

---

[← Kembali ke Daftar Lessons](../README.md)
