# Cheatsheet — Object Type

## 1. Referensi Sintaks Object Type

| Fitur | Sintaks | Keterangan |
| --- | --- | --- |
| Inline object | `{ nama: string; umur: number }` | Semua properti wajib diisi dengan tipe persis |
| Optional property | `{ nama: string; email?: string }` | `email` bertipe `string \| undefined` |
| Readonly property | `{ readonly id: number; nama: string }` | `id` tidak bisa diubah setelah inisialisasi |
| Method property | `{ tambah(a: number, b: number): number }` | Function sebagai properti object |
| Nested object | `{ user: { nama: string; kota: string } }` | Object di dalam object |
| Array of objects | `{ items: { nama: string; harga: number }[] }` | Koleksi object terstruktur |
| Index signature | `{ [key: string]: number }` | Key string dinamis, semua value wajib `number` |

---

## 2. Contoh Lengkap Modifier & Akses Aman

```ts
const produk: {
  readonly id: number;
  nama: string;
  deskripsi?: string;
  readonly tags: readonly string[];
} = {
  id: 1,
  nama: "Mouse Wireless",
  tags: ["aksesoris", "kantor"],
};

// Akses aman properti opsional:
const ringkas = produk.deskripsi?.trim() ?? "Belum ada deskripsi";
console.log(ringkas);
```

---

## 3. Index Signature vs `Record<K, V>`

```ts
// Cara 1: Index signature
const harga1: { [produk: string]: number } = {
  Mouse: 150000,
  Keyboard: 300000,
};

// Cara 2: Utility type Record (lebih ringkas, makna sama!)
const harga2: Record<string, number> = {
  Mouse: 150000,
  Keyboard: 300000,
};

// Hati-hati saat akses key yang mungkin tidak ada:
const hargaMonitor: number | undefined = harga1["Monitor"];
if (hargaMonitor !== undefined) {
  console.log(`Harga Monitor: Rp${hargaMonitor}`);
}
```

---

## 4. Object Type pada Parameter & Destructuring Function

```ts
// Memberi tipe pada parameter object yang langsung di-destructure
function cetakAlamat({
  nama,
  alamat: { kota, provinsi },
}: {
  nama: string;
  alamat: { kota: string; provinsi: string };
}): void {
  console.log(`${nama} tinggal di ${kota}, ${provinsi}`);
}
```

> **Tip:** Jika tipe object mulai dipakai lebih dari sekali atau memiliki lebih dari 3 properti, segera pindahkan ke `type` alias atau `interface` (dipelajari di TS-07 & TS-08).

---

## 5. Kamus Error Compiler Object Type

| Kode | Contoh Pesan | Penyebab & Solusi |
| --- | --- | --- |
| `TS2741` | `Property 'umur' is missing in type '{ nama: string }'` | Properti wajib lupa diisi saat membuat object |
| `TS2353` | `Object literal may only specify known properties` | Ada properti ekstra yang tidak dikenal atau typo nama key |
| `TS2540` | `Cannot assign to 'id' because it is a read-only property` | Mencoba mengubah properti `readonly` |
| `TS18048` | `'user.email' is possibly 'undefined'` | Mengakses method pada properti opsional tanpa `?.` atau `if` |
| `TS2411` | `Property 'nama' of type 'string' is not assignable to 'string' index type 'number'` | Properti tetap bentrok dengan tipe nilai index signature |

---

## 6. Perbedaan `object` vs `{}` vs `Record<string, unknown>`

- **Hindari `{}`**: di TypeScript, `{}` menerima semua nilai kecuali `null` dan `undefined` (termasuk `number` dan `string`!).
- **Hindari `Object`**: sama longgarnya dengan `{}`.
- **Gunakan bentuk eksplisit `{ key: Tipe }`** atau **`Record<string, unknown>`** untuk object bebas yang tetap aman.

---

[← Kembali ke Daftar Resources](./README.md)
