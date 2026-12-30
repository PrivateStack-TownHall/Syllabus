# Cheatsheet — Basic Types

## 1. Tabel Referensi Cepat Basic Types

| Tipe | Contoh Nilai | Keterangan |
| --- | --- | --- |
| `string` | `"Halo"`, `'TS'`, `\`Hi ${n}\`` | Semua data teks |
| `number` | `42`, `3.14`, `-7`, `0xff` | Integer & floating-point (tidak ada `int`/`float` terpisah) |
| `boolean` | `true`, `false` | Nilai logika benar/salah |
| `null` | `null` | Nilai yang sengaja dikosongkan |
| `undefined` | `undefined` | Nilai yang belum diinisialisasi |
| `void` | (return function tanpa nilai) | Dipakai untuk function side-effect |
| `number[]` | `[1, 2, 3]` | Array berisi hanya angka (panjang bebas) |
| `[number, number]` | `[10, 20]` | Tuple tepat 2 angka sesuai posisi indeks |
| `string \| number` | `101` atau `"A101"` | Union type: boleh salah satu tipe |
| `unknown` | hasil `JSON.parse(...)` | Tipe aman untuk data belum diketahui (wajib narrowing) |
| `any` | apa saja | Mematikan type-checker (hindari di produksi) |

---

## 2. Pola Deklarasi & Penggunaan Umum

```ts
// Primitif
const nama: string = "Vincent";
const umur: number = 25;
const aktif: boolean = true;

// Nullable union (umum pada state & hasil query DB)
let namaTengah: string | null = null;
namaTengah = "Pratama";

// Array & Tuple
const nilai: number[] = [80, 90, 100];
const koordinat: [number, number] = [10, 20];

// Void function
function cetakLog(pesan: string): void {
  console.log(pesan);
}
```

---

## 3. Panduan Type Narrowing (Mempersempit Tipe)

| Teknik Narrowing | Contoh Kondisi | Cocok Untuk |
| --- | --- | --- |
| `typeof` guard | `typeof x === "string"` | Primitif (`string`, `number`, `boolean`, `undefined`) |
| Truthiness / null check | `x !== null && x !== undefined` | Union dengan `null` / `undefined` |
| `Array.isArray` | `Array.isArray(x)` | Membedakan array dari primitif/object |
| `in` operator | `"nama" in obj` | Mengecek keberadaan properti pada object/union |
| `instanceof` | `err instanceof Error` | Mengecek instance class (mis. di blok `catch`) |

```ts
function prosesInput(input: string | number | boolean): string {
  if (typeof input === "string") return input.trim().toUpperCase();
  if (typeof input === "number") return input.toFixed(2);
  return input ? "YA" : "TIDAK";
}
```

---

## 4. Pola Aman Parsing JSON dengan `unknown`

```ts
function ambilNamaDariJson(raw: string): string | null {
  const parsed: unknown = JSON.parse(raw);

  if (
    typeof parsed === "object" &&
    parsed !== null &&
    "nama" in parsed &&
    typeof (parsed as { nama: unknown }).nama === "string"
  ) {
    return (parsed as { nama: string }).nama;
  }

  return null;
}
```

---

## 5. Kesalahan Umum & Pesan Error Terkait

| Error | Contoh Penyebab | Perbaikan |
| --- | --- | --- |
| `TS2322` | `const x: number = "10"` | Samakan tipe nilai dengan anotasi |
| `TS2339` | Memanggil `.toUpperCase()` di `string \| number` | Bungkus dengan `if (typeof x === "string")` |
| `TS2531` / `TS18047` | Mengakses `user.nama` saat `user` bertipe `User \| null` | Cek `if (user !== null)` atau gunakan `user?.nama` |
| `TS18046` | Memakai variabel `unknown` tanpa guard | Lakukan `typeof` / `instanceof` narrowing dulu |

---

## 6. Kapan Pakai Apa?

- Gunakan **`string | null`** (bukan `any`) untuk nilai yang memang boleh kosong.
- Gunakan **`void`** untuk semua function yang tidak mengembalikan nilai.
- Gunakan **`unknown`** untuk hasil `JSON.parse`, payload webhook, atau parameter `catch (err: unknown)`.

---

[← Kembali ke Daftar Resources](./README.md)
