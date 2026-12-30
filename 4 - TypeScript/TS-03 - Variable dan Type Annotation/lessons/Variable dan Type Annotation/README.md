# Variable, Type Annotation, dan Literal Type

## Tujuan Pembelajaran

- Mampu mendeklarasikan variabel dengan *type annotation* eksplisit termasuk variabel tanpa nilai awal
- Memahami perbedaan perilaku *type inference* antara `let` dan `const`
- Mampu menggunakan *literal type* dan kombinasinya dengan *union* untuk membatasi nilai yang sah
- Mampu menggunakan `as const` (*const assertion*) dan inline object annotation

## Gambaran & Alur Konsep

Memilih antara `let` vs `const`, kapan menulis anotasi eksplisit, kapan membiarkan compiler melakukan inferensi, dan kapan mengunci nilai dengan *literal type* atau `as const` adalah kunci menulis TypeScript yang ringkas sekaligus super ketat.

```mermaid
flowchart LR
    VAR["Deklarasi Variabel"] --> INIT{"Ada Nilai Awal?"}
    INIT -- "Tidak (let x: number;)" --> EXPLICIT["Wajib Type Annotation"]
    INIT -- "Ya" --> KW{"let atau const?"}
    KW -- "let" --> WIDE["Inferensi Lebar (string / number)"]
    KW -- "const + as const" --> LIT["Literal Type & Readonly"]
```

## Pembahasan Materi Inti

### 1. Type Annotation Eksplisit vs Deklarasi Tanpa Nilai Awal

Type annotation ditulis dengan format `keyword nama: Tipe = nilai;`. Saat sebuah variabel langsung diinisialisasi, TypeScript sebenarnya bisa menebak tipenya. Namun saat kamu mendeklarasikan variabel **tanpa nilai awal** (`let nilai: number;`), anotasi tipe menjadi wajib agar variabel tidak jatuh menjadi `any`.

```ts
let nilaiUjian: number; // Wajib diberi : number karena belum ada nilai awal
// console.log(nilaiUjian); // Error TS2454: digunakan sebelum diisi!
nilaiUjian = 90;
console.log(nilaiUjian); // 90
```

### 2. Perbedaan Type Inference pada `let` vs `const`

Karena variabel `let` masih dapat diubah nilainya di masa depan, TypeScript melakukan *type widening* (memperlebar tipe ke `string` atau `number`). Sebaliknya, `const` pada nilai primitif tidak bisa di-reassign, sehingga TypeScript langsung menginfer-nya sebagai **literal type** yang presisi:

```ts
let peran = "admin";     // Tipe hasil inferensi: string
const appName = "VICA";  // Tipe hasil inferensi: "VICA" (literal type!)
```

### 3. Literal Type dan Kombinasi Literal Union

*Literal type* membatasi variabel agar hanya menerima nilai konstan tertentu, bukan sembarang string atau angka. Ketika digabungkan dengan union (`|`), kita bisa memodelkan pilihan terbatas seperti ukuran baju atau status pesanan tanpa khawatir typo:

```ts
let ukuran: "small" | "medium" | "large" = "medium";
// ukuran = "extra-large"; // Error TS2322!

function pesanStatus(status: "pending" | "diproses" | "selesai"): string {
  switch (status) {
    case "pending":  return "Pesanan menunggu konfirmasi";
    case "diproses": return "Pesanan sedang diproses";
    case "selesai":  return "Pesanan telah selesai";
  }
}
```

### 4. `as const` (Const Assertion) dan Object Annotation Inline

Pada array dan object, kata kunci `const` biasa tidak mencegah perubahan isi properti atau elemen (`const warna = ["merah"]` tetap bertipe `string[]`). Menambahkan `as const` mengubah seluruh isi array/object menjadi **readonly** sekaligus mengunci setiap elemennya sebagai **literal type**:

```ts
const warna = ["merah", "hijau", "biru"] as const;
// Tipe: readonly ["merah", "hijau", "biru"]
// warna.push("kuning"); // Error TS2339: readonly!

// Inline object annotation sebelum memakai type/interface
const profil: { nama: string; umur: number } = {
  nama: "Vincent",
  umur: 25,
};
```

## Contoh Implementasi Lengkap

Contoh berikut menggabungkan `as const`, literal union untuk status pesanan, delayed initialization yang aman, dan object annotation inline:

```ts
const DAFTAR_STATUS = ["pending", "diproses", "selesai"] as const;
type StatusPesanan = (typeof DAFTAR_STATUS)[number]; // "pending" | "diproses" | "selesai"

const pembeli: { nama: string; umur: number; isMember: boolean } = {
  nama: "Vincent",
  umur: 25,
  isMember: true,
};

let pesanAkhir: string; // Deklarasi tanpa nilai awal

function cekStatusPesanan(status: StatusPesanan): string {
  if (status === "pending") return "Pesanan menunggu konfirmasi";
  if (status === "diproses") return "Pesanan sedang diproses";
  return "Pesanan telah selesai";
}

pesanAkhir = cekStatusPesanan("diproses");
console.log(`${pembeli.nama}: ${pesanAkhir}`);
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Mendeklarasikan `let data;` tanpa tipe dan tanpa nilai awal:**
  *Penyebab:* TypeScript menganggap tipe variabel itu `any` (evolving any) sehingga kehilangan keamanan tipe.
  *Solusi:* Selalu berikan anotasi tipe eksplisit saat mendeklarasikan variabel tanpa nilai awal: `let data: number;`.
- **Mengira `const arr = ["a", "b"]` otomatis tidak bisa di-`push`:**
  *Penyebab:* `const` di JavaScript hanya mengunci referensi variabel, bukan isi array/object.
  *Solusi:* Tambahkan `as const` (`const arr = ["a", "b"] as const`) atau beri tipe `readonly string[]`.
- **Menulis anotasi tipe berlebihan di setiap variabel sederhana:**
  *Penyebab:* Menulis `const isReady: boolean = true` secara berulang membuat kode berisik tanpa manfaat tambahan.
  *Solusi:* Gunakan anotasi eksplisit pada kontrak penting (parameter, return value, object literal, delayed init) dan biarkan *type inference* bekerja pada variabel lokal sederhana.
- **Typo huruf besar/kecil pada literal union (`"Diproses"` vs `"diproses"`):**
  *Penyebab:* Literal type bersifat *case-sensitive*; `"Diproses"` dianggap berbeda dari `"diproses"`.
  *Solusi:* Manfaatkan autocomplete editor (`Ctrl+Space`) saat mengisi variabel bertipe literal union.

## Checklist Pemahaman

- [ ] Mampu mendeklarasikan variabel dengan type annotation eksplisit termasuk tanpa nilai awal
- [ ] Memahami perbedaan hasil inferensi antara `let` (lebar) dan `const` (literal)
- [ ] Mampu membatasi nilai parameter dan variabel menggunakan literal union (`"a" | "b" | "c"`)
- [ ] Mampu memakai `as const` untuk membuat array/object bersifat readonly literal

---

[← Kembali ke Daftar Lessons](../README.md)
