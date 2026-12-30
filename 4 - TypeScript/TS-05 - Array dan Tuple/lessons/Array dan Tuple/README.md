# Array dan Tuple di TypeScript

## Tujuan Pembelajaran

- Mampu mendeklarasikan array bertipe menggunakan notasi shorthand (`T[]`) dan generic (`Array<T>`)
- Memahami perbedaan `const` array biasa dengan `readonly T[]` / `ReadonlyArray<T>`
- Mampu menggunakan *tuple* sederhana dan *array of tuple* untuk data terstruktur berposisi tetap
- Mampu menggunakan *optional tuple element* (`?`) dan *rest element* (`...T[]`) pada tuple

## Gambaran & Alur Konsep

Di JavaScript, array bisa berisi tipe campuran dan panjangnya berubah bebas kapan saja. TypeScript memperketat struktur koleksi ini menjadi dua pilihan utama: **Array bertipe** untuk daftar homogen berpanjang dinamis, dan **Tuple** untuk rekaman berposisi tetap dengan tipe spesifik di tiap indeks.

```mermaid
flowchart TD
    COL["Koleksi di TypeScript"] --> ARR["Array Bertipe"]
    COL --> TUP["Tuple (Posisi & Tipe Tetap)"]
    ARR --> A1["T[] atau Array(T)"]
    ARR --> A2["readonly T[] / ReadonlyArray(T)"]
    TUP --> T1["Dasar: [string, number]"]
    TUP --> T2["Optional: [string, number, string?]"]
    TUP --> T3["Rest Element: [string, ...number[]]"]
```

## Pembahasan Materi Inti

### 1. Deklarasi Array: `T[]` vs `Array<T>`

TypeScript menyediakan dua sintaks yang maknanya 100% identik untuk mendefinisikan array: bentuk ringkas `number[]` / `string[]` dan bentuk generic `Array<number>` / `Array<string>`.

```ts
const angka: number[] = [1, 2, 3];
angka.push(4);

const buah: string[] = ["Apel", "Jeruk", "Mangga"];
const nilai: Array<number> = [80, 90, 100];
const campuran: Array<string | number> = ["A1", 100];
```

Aturan praktis: gunakan `T[]` untuk tipe sederhana agar ringkas, dan pertimbangkan `Array<...>` saat elemennya berupa union atau tipe kompleks agar lebih mudah dibaca.

### 2. Immutability dengan `readonly T[]` dan `ReadonlyArray<T>`

Mendeklarasikan `const warna: string[] = ["merah"]` **tidak** melarang `warna.push("kuning")` atau `warna[0] = "putih"`. Untuk mencegah mutasi tidak sengaja — misalnya pada daftar konstanta atau props React — gunakan `readonly string[]` atau `ReadonlyArray<string>`:

```ts
const warnaUtama: readonly string[] = ["merah", "hijau", "biru"];
// warnaUtama.push("kuning"); // Error TS2339: Property 'push' does not exist
// warnaUtama[0] = "hitam";   // Error TS2542: Index signature only permits reading

// Method non-mutating (.map, .filter, .slice) tetap aman digunakan!
const warnaKapital = warnaUtama.map((w) => w.toUpperCase());
```

### 3. Tuple Dasar, Labeled Tuple, dan Array of Tuple

Tuple menentukan tipe setiap elemen berdasarkan **urutan indeksnya**. Indeks `0` harus cocok dengan tipe pertama, indeks `1` dengan tipe kedua, dan seterusnya. Kamu juga bisa memberi label nama pada elemen tuple agar tooltip editor lebih deskriptif:

```ts
type DataSiswa = [nama: string, umur: number];
const siswa1: DataSiswa = ["Vincent", 25];

// Array of Tuple: daftar beberapa siswa
const daftarNilai: [string, number][] = [
  ["Vincent", 90],
  ["Budi", 85],
];
```

### 4. Tuple dengan Optional Element (`?`) dan Rest Element (`...`)

Tuple modern di TypeScript sangat fleksibel berkat dua fitur lanjutan:
- **Optional element (`string?`)**: elemen di posisi akhir boleh tidak diisi, misalnya data kontak `[nama, umur, email?]`.
- **Rest element (`...number[]`)**: menggabungkan elemen wajib di depan dengan jumlah elemen fleksibel di belakang, misalnya `[nama, ...nilaiUjian]`.

```ts
type ProfilSingkat = [string, number, string?];
const p1: ProfilSingkat = ["Vincent", 25];
const p2: ProfilSingkat = ["Budi", 22, "budi@email.com"];

type RekapUjian = [nama: string, ...nilai: number[]];
const rekapVincent: RekapUjian = ["Vincent", 90, 85, 88];
```

## Contoh Implementasi Lengkap

Program rekap nilai kelas berikut memadukan `readonly` array, tuple opsional, array of tuple, dan tuple dengan rest element secara type-safe:

```ts
const MATA_PELAJARAN: readonly string[] = ["TypeScript", "Algorithms", "Web"];

type ProfilSiswa = [nama: string, umur: number, email?: string];
type NilaiUjian = [nama: string, ...skor: number[]];

const daftarSiswa: ProfilSiswa[] = [
  ["Vincent", 25, "vincent@email.com"],
  ["Budi", 22],
];

const rekapSkor: NilaiUjian[] = [
  ["Vincent", 90, 85, 88],
  ["Budi", 80, 84, 86],
];

function hitungRataRata([nama, ...skor]: NilaiUjian): [string, number] {
  const total = skor.reduce((acc, n) => acc + n, 0);
  const rata = skor.length > 0 ? Number((total / skor.length).toFixed(2)) : 0;
  return [nama, rata];
}

console.log("Mapel:", MATA_PELAJARAN.join(", "));
console.log("Siswa terdaftar:", daftarSiswa.length);
const ringkasan: [string, number][] = rekapSkor.map(hitungRataRata);
console.log("Rata-rata:", ringkasan);
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Memanggil `.push()` pada tuple biasa (`[string, number]`):**
  *Penyebab:* Secara historis TypeScript mengizinkan `.push()` pada tuple non-readonly karena di runtime tuple adalah array JS, sehingga panjang tuple bisa bocor tanpa disadari.
  *Solusi:* Gunakan `readonly [string, number]` jika tuple tidak boleh dimutasi sama sekali.
- **Menulis elemen wajib setelah elemen opsional pada tuple (`[string?, number]`):**
  *Penyebab:* Compiler menolak dengan `TS1257: A required element cannot follow an optional element`.
  *Solusi:* Tempatkan seluruh elemen wajib di depan dan elemen opsional di posisi paling akhir.
- **Lupa memberi tipe pada array kosong (`const items = []`):**
  *Penyebab:* Dalam mode `strict`, array kosong tanpa anotasi tidak punya petunjuk tipe elemen sehingga mudah menimbulkan error atau `any[]`.
  *Solusi:* Selalu beri anotasi tipe saat inisialisasi array kosong: `const items: string[] = [];`.
- **Menggunakan tuple untuk data dengan 6–10 field berbeda:**
  *Penyebab:* Mengakses `data[4]` dan `data[5]` sulit dibaca dan rawan salah indeks.
  *Solusi:* Gunakan tuple hanya untuk 2–3 nilai berpasangan yang jelas (koordinat, `[key, value]`, return React `useState`); untuk data berfield banyak gunakan `interface` / object.

## Checklist Pemahaman

- [ ] Mampu mendeklarasikan array dengan `T[]` maupun generic `Array<T>`
- [ ] Memahami mengapa `readonly T[]` dibutuhkan untuk mencegah mutasi `.push()` / assignment indeks
- [ ] Mampu membuat tuple dasar, labeled tuple, dan array of tuple (`[string, number][]`)
- [ ] Mampu memanfaatkan optional element (`?`) dan rest element (`...number[]`) pada tuple

---

[← Kembali ke Daftar Lessons](../README.md)
