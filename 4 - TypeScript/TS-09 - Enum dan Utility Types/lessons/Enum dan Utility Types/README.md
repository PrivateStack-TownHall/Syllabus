# Enum dan Utility Types

## Tujuan Pembelajaran

- Memahami konsep `enum` dan perbedaan antara *numeric enum* dan *string enum*
- Mampu menggunakan `enum` secara aman pada parameter function dan properti `interface`
- Mampu menerapkan utility types utama: `Partial<T>`, `Readonly<T>`, `Pick<T, K>`, dan `Omit<T, K>`
- Mampu mengombinasikan beberapa utility types (misalnya `Partial<Pick<Pesanan, "status" | "catatan">>`) untuk aturan bisnis nyata

## Gambaran & Alur Konsep

Modul ini memperkenalkan dua alat produktivitas besar di TypeScript: **`enum`** untuk menamai sekumpulan konstanta bisnis agar kode bebas *magic string/number*, serta **Utility Types** bawaan yang memungkinkan kita menurunkan tipe baru dari tipe lama tanpa menyalin ulang definisi properti.

```mermaid
flowchart LR
    SRC["Interface Produk / Pesanan"] --> P["Partial (Semua Opsional)"]
    SRC --> R["Readonly (Semua Readonly)"]
    SRC --> PK["Pick (Pilih Sebagian)"]
    SRC --> OM["Omit (Buang Sebagian)"]
    PK --> COMBO["Partial + Pick (Update Aman)"]
```

## Pembahasan Materi Inti

### 1. Numeric Enum vs String Enum

Enum mengelompokkan nilai konstan terkait dalam satu namespace. Pada **numeric enum**, nilai dimulai dari `0` secara otomatis (`Senin = 0, Selasa = 1, Rabu = 2`). Pada **string enum**, setiap anggota diberi teks eksplisit yang jauh lebih mudah dibaca saat debugging maupun disimpan ke database:

```ts
// Numeric Enum
enum Hari {
  Senin,  // 0
  Selasa, // 1
  Rabu,   // 2
  Kamis,  // 3
}

// String Enum (lebih direkomendasikan untuk status bisnis & API)
enum StatusPesanan {
  Pending = "PENDING",
  Diproses = "DIPROSES",
  Selesai = "SELESAI",
}
```

### 2. Menggunakan Enum pada Function dan Interface

Saat `StatusPesanan` dipakai sebagai tipe parameter function atau properti interface, TypeScript memastikan pemanggil hanya boleh mengirim anggota enum yang sah (`StatusPesanan.Diproses`), bukan sembarang string typo:

```ts
function pesanStatus(status: StatusPesanan): string {
  switch (status) {
    case StatusPesanan.Pending:  return "Pesanan menunggu konfirmasi";
    case StatusPesanan.Diproses: return "Pesanan sedang diproses";
    case StatusPesanan.Selesai:  return "Pesanan telah selesai";
  }
}
```

### 3. Empat Utility Types Paling Sering Dipakai

TypeScript menyediakan utility types bawaan untuk mentransformasi tipe secara otomatis agar tetap sinkron (*Single Source of Truth*):
- **`Partial<T>`**: menjadikan semua properti `T` opsional (`?`) — ideal untuk payload update (`PATCH`).
- **`Readonly<T>`**: menjadikan semua properti `T` bersifat `readonly` — ideal untuk state immutable atau konfigurasi.
- **`Pick<T, K>`**: mengambil hanya properti yang disebut di `K` — ideal untuk kartu ringkasan atau DTO terbatas.
- **`Omit<T, K>`**: menyalin semua properti `T` kecuali yang disebut di `K` — ideal untuk membuang `password` atau `stok`.

```ts
interface Produk { id: number; nama: string; harga: number; stok: number; }

type UpdateProduk = Partial<Produk>;
type ProdukImmutable = Readonly<Produk>;
type KartuProduk = Pick<Produk, "nama" | "harga">;
type ProdukPublik = Omit<Produk, "stok">;
```

### 4. Komposisi Utility Types untuk Aturan Bisnis Presisi

Kekuatan penuh utility types muncul saat kita menggabungkannya. Contohnya, pada endpoint update pesanan, sistem hanya mengizinkan admin mengubah `status` dan/atau `catatan` (keduanya opsional), sementara `id` dan `total` tidak boleh ikut dikirim:

```ts
interface Pesanan {
  id: number;
  total: number;
  status: StatusPesanan;
  catatan: string;
}

type UpdatePesanan = Partial<Pick<Pesanan, "status" | "catatan">>;

const payload: UpdatePesanan = { status: StatusPesanan.Selesai }; // Valid!
// const ilegal: UpdatePesanan = { total: 0 }; // Error TS2353!
```

## Contoh Implementasi Lengkap

Contoh manajemen pesanan lengkap berikut menggabungkan string `enum`, `Readonly<T>`, `Omit<T, K>`, dan kombinasi `Partial<Pick<T, K>>`:

```ts
enum StatusPesanan {
  Pending = "PENDING",
  Diproses = "DIPROSES",
  Selesai = "SELESAI",
}

interface Pesanan {
  readonly id: number;
  pelanggan: string;
  total: number;
  status: StatusPesanan;
  catatan: string;
}

type BuatPesananDTO = Omit<Pesanan, "id" | "status">;
type UpdatePesananDTO = Partial<Pick<Pesanan, "status" | "catatan">>;

function buatPesanan(id: number, input: BuatPesananDTO): Readonly<Pesanan> {
  return { id, status: StatusPesanan.Pending, ...input };
}

function perbaruiPesanan(lama: Readonly<Pesanan>, patch: UpdatePesananDTO): Readonly<Pesanan> {
  return { ...lama, ...patch };
}

const orderAwal = buatPesanan(1, { pelanggan: "Vincent", total: 150000, catatan: "Bungkus rapi" });
const orderUpdate = perbaruiPesanan(orderAwal, { status: StatusPesanan.Selesai });
console.log(orderUpdate);
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Mengirim string mentah `"DIPROSES"` ke parameter bertipe enum `StatusPesanan`:**
  *Penyebab:* Berbeda dari literal union, enum TypeScript bersifat *nominal*: `"DIPROSES"` tidak dianggap sama dengan `StatusPesanan.Diproses` (`TS2345`).
  *Solusi:* Selalu kirim lewat anggota enum (`StatusPesanan.Diproses`), atau gunakan string literal union bila memang ingin menerima string mentah langsung.
- **Menulis key yang salah ketik di `Pick<Produk, "hargaa">`:**
  *Penyebab:* Compiler segera menolak `Pick` dengan `TS2344`, namun pada `Omit<Produk, "hargaa">` TypeScript versi standar **tidak selalu** melaporkan typo key yang tidak ada!
  *Solusi:* Periksa ejaan nama properti dengan cermat saat memakai `Omit<T, K>` dan manfaatkan autocomplete editor.
- **Mengira `Partial<T>` dan `Readonly<T>` bekerja rekursif pada nested object:**
  *Penyebab:* Baik `Partial<T>` maupun `Readonly<T>` hanya berlaku pada level properti teratas (*shallow*).
  *Solusi:* Bungkus juga tipe nested-nya jika diperlukan, atau gunakan tipe helper `DeepReadonly<T>` / `DeepPartial<T>`.
- **Menggunakan `numeric enum` untuk data yang disimpan ke database/API:**
  *Penyebab:* Jika seseorang menyisipkan anggota baru di tengah numeric enum, seluruh angka di bawahnya bergeser dan merusak makna data lama di database.
  *Solusi:* Selalu gunakan **string enum** (atau `as const` literal union) untuk nilai yang dikirim lewat API atau disimpan ke database.

## Checklist Pemahaman

- [ ] Mampu membuat dan membedakan *numeric enum* serta *string enum*
- [ ] Mampu menggunakan `enum` pada parameter function dan properti `interface`
- [ ] Memahami perbedaan fungsi `Partial<T>`, `Readonly<T>`, `Pick<T, K>`, dan `Omit<T, K>`
- [ ] Mampu menggabungkan beberapa utility types sekaligus seperti `Partial<Pick<T, K>>`

---

[← Kembali ke Daftar Lessons](../README.md)
