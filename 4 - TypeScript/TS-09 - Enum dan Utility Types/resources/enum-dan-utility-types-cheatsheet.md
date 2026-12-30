# Cheatsheet — Enum & Utility Types

## 1. Perbandingan Numeric Enum, String Enum, dan Literal Union

| Pola | Contoh | Kelebihan | Kekurangan |
| --- | --- | --- | --- |
| Numeric Enum | `enum Hari { Senin, Selasa }` | Ringkas, auto-increment | Sulit dibaca saat log (`0`, `1`), rawan geser indeks |
| String Enum | `enum Status { Pending = "PENDING" }` | Jelas di log/DB, aman refactoring | Menghasilkan objek JS tambahan di runtime |
| Literal Union (`type`) | `type Status = "PENDING" \| "SELESAI"` | 0 byte di JS, bisa terima string literal langsung | Tidak punya objek runtime untuk iterasi (kecuali pakai `as const`) |

---

## 2. Tabel Lengkap Utility Types Bawaan TypeScript

Misalkan kita memiliki tipe dasar:
```ts
interface Produk {
  id: number;
  nama: string;
  harga: number;
  stok?: number;
}
```

| Utility Type | Hasil Transformasi | Contoh Kasus Nyata |
| --- | --- | --- |
| `Partial<Produk>` | Semua properti jadi opsional (`?`) | Payload `PATCH /produk/:id` |
| `Required<Produk>` | Semua properti jadi wajib (hapus `?`) | Konfigurasi lengkap setelah diisi default |
| `Readonly<Produk>` | Semua properti jadi `readonly` | State immutable, props komponen |
| `Pick<Produk, "nama" \| "harga">` | Hanya `{ nama: string; harga: number }` | Kartu katalog / tampilan ringkas |
| `Omit<Produk, "id">` | Semua properti kecuali `id` | Form create data baru (ID dibuat DB) |
| `Record<string, Produk>` | `{ [key: string]: Produk }` | Lookup map / cache berdasarkan ID |
| `Exclude<A \| B \| C, C>` | Menghapus `C` dari union -> `A \| B` | Membuang satu status dari union |
| `Extract<A \| B, A \| C>` | Mengambil irisan union -> `A` | Memilih subset union |
| `NonNullable<string \| null \| undefined>` | Menghapus `null` & `undefined` -> `string` | Membersihkan tipe nullable |
| `ReturnType<typeof fn>` | Mengambil tipe return dari function `fn` | Menyinkronkan tipe tanpa duplikasi |

---

## 3. Resep Komposisi Utility Types di Proyek Nyata

```ts
enum StatusPesanan {
  Pending = "PENDING",
  Diproses = "DIPROSES",
  Selesai = "SELESAI",
}

interface Pesanan {
  id: number;
  userId: number;
  total: number;
  status: StatusPesanan;
  catatan: string;
}

// 1. Hanya boleh update 'status' dan/atau 'catatan' (opsional)
type UpdatePesanan = Partial<Pick<Pesanan, "status" | "catatan">>;

// 2. Field 'id' wajib, sisanya opsional
type PatchDenganId = Pick<Pesanan, "id"> & Partial<Omit<Pesanan, "id">>;

// 3. Peta label untuk setiap anggota enum (wajib lengkap semua status!)
const LABEL_STATUS: Record<StatusPesanan, string> = {
  [StatusPesanan.Pending]: "Menunggu Konfirmasi",
  [StatusPesanan.Diproses]: "Sedang Diproses",
  [StatusPesanan.Selesai]: "Selesai",
};
```

---

## 4. Enum + Switch Exhaustive Pattern

```ts
function tampilkanStatus(status: StatusPesanan): void {
  switch (status) {
    case StatusPesanan.Pending:
      console.log("Pesanan menunggu konfirmasi");
      break;
    case StatusPesanan.Diproses:
      console.log("Pesanan sedang diproses");
      break;
    case StatusPesanan.Selesai:
      console.log("Pesanan telah selesai");
      break;
  }
}
```

---

## 5. Kode Error Umum Enum & Utility Types

| Kode | Penyebab | Solusi |
| --- | --- | --- |
| `TS2345` | Mengirim string mentah `"DIPROSES"` ke tipe enum `StatusPesanan` | Gunakan `StatusPesanan.Diproses` |
| `TS2344` | Key pada `Pick<T, K>` tidak ada di interface `T` | Cek ulang nama properti pada `T` |
| `TS2540` | Mengubah properti object bertipe `Readonly<T>` | Buat object baru dengan spread `{ ...obj, field: baru }` |
| `TS2739` | Lupa mendaftarkan salah satu key enum di `Record<StatusPesanan, string>` | Lengkapi semua anggota enum di object mapping |

---

## 6. Tips Cepat

1. Utamakan **String Enum** atau **`as const` object + union** dibanding numeric enum untuk data API/DB.
2. Jangan pernah menulis ulang interface `ProdukUpdate`, `ProdukSummary`, `ProdukCreate` secara manual jika bisa diturunkan dengan `Partial`, `Pick`, dan `Omit`.

---

[← Kembali ke Daftar Resources](./README.md)
