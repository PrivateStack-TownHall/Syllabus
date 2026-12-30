# Cheatsheet — Type Alias

## 1. Semua Jenis `type` Alias yang Sering Dipakai

```ts
// 1. Primitive & Union alias
type ID = string | number;

// 2. Literal Union alias
type StatusPesanan = "pending" | "diproses" | "selesai";

// 3. Object alias
type Siswa = {
  nama: string;
  umur: number;
};

// 4. Array alias
type DaftarSiswa = Siswa[];

// 5. Function alias
type Operasi = (a: number, b: number) => number;

// 6. Tuple alias
type Koordinat = [x: number, y: number];

// 7. Intersection alias (gabungan properti)
type Manusia = { nama: string; umur: number };
type Pekerjaan = { jabatan: string; gaji: number };
type Karyawan = Manusia & Pekerjaan;
```

---

## 2. Union (`|`) vs Intersection (`&`)

| Operator | Nama | Makna pada Object | Properti yang Boleh Diakses Langsung |
| --- | --- | --- | --- |
| `A \| B` | Union | Nilai boleh berbentuk `A` **atau** `B` | Hanya properti yang sama-sama ada di `A` dan `B` (kecuali setelah narrowing) |
| `A & B` | Intersection | Nilai **harus** memenuhi semua properti `A` **dan** `B` | Seluruh properti dari `A` dan `B` sekaligus |

---

## 3. Template Discriminated Union (Pola Industri)

Pola ini dipakai luas untuk state UI (`loading | success | error`), metode pembayaran, dan event handler:

```ts
type ApiState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; message: string };

function renderState(state: ApiState<string[]>): string {
  switch (state.status) {
    case "idle":    return "Siap memuat data";
    case "loading": return "Sedang memuat...";
    case "success": return `Ditemukan ${state.data.length} item`;
    case "error":   return `Gagal: ${state.message}`;
  }
}
```

---

## 4. Perbandingan Lengkap: `type` vs `interface`

| Kemampuan | `type` Alias | `interface` |
| --- | --- | --- |
| Mendeskripsikan object | Ya | Ya |
| Mendeskripsikan function | Ya (`=>`) | Ya (call signature) |
| Union (`A \| B`) & Literal Union | **Ya** | Tidak |
| Primitive & Tuple alias | **Ya** | Tidak |
| Pewarisan / penggabungan | Intersection (`&`) | `extends` |
| Declaration merging (nama sama digabung) | Tidak (`TS2300`) | **Ya** |
| Bisa di-`implements` oleh `class` | Ya (jika berbentuk object tetap) | Ya |

---

## 5. Hati-hati Konflik Properti pada Intersection

```ts
type A = { id: number };
type B = { id: string };
type Konflik = A & B;
// Properti 'id' menjadi (number & string) = never! Object valid tidak mungkin dibuat.
```

Jika ingin menimpa tipe satu properti dari tipe lama, gunakan `Omit` terlebih dahulu:
```ts
type BOverride = Omit<A, "id"> & { id: string }; // { id: string } -> Valid!
```

---

## 6. Kode Error Umum Type Alias

| Kode | Penyebab | Solusi |
| --- | --- | --- |
| `TS2300` | Mendeklarasikan dua `type` dengan nama sama | Ubah nama salah satu atau gabungkan dengan `&` |
| `TS2339` | Mengakses properti spesifik varian union tanpa cek diskriminator | Tambahkan `if (x.metode === ...)` atau `switch (x.metode)` |
| `TS2741` | Lupa mengisi salah satu properti hasil intersection `A & B` | Lengkapi properti dari kedua tipe penyusun |

---

[← Kembali ke Daftar Resources](./README.md)
