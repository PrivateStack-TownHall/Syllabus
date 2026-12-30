# Type Alias, Union, dan Intersection

## Tujuan Pembelajaran

- Mampu membuat *type alias* untuk tipe primitif, union, literal union, function, object, dan array
- Mampu menggabungkan beberapa tipe menggunakan *intersection type* (`&`)
- Mampu membangun *discriminated union* dengan menggabungkan union (`|`) dan intersection (`&`)
- Memahami persamaan serta perbedaan praktis antara `type` alias dan `interface`

## Gambaran & Alur Konsep

`type` alias memberi nama yang bersih dan dapat dipakai ulang pada tipe apa pun — baik tipe sederhana seperti union `string | number`, kontrak function, struktur object, hingga kombinasi kompleks union dan intersection.

```mermaid
flowchart TD
    TA["type NamaTipe = ..."] --> U["Union (A | B): Salah Satu"]
    TA --> I["Intersection (A & B): Gabungan Keduanya"]
    TA --> OBJ["Object / Array / Function / Tuple"]
    U --> DU["Discriminated Union (Transfer | CreditCard)"]
    I --> DU
```

## Pembahasan Materi Inti

### 1. Membuat Type Alias untuk Union, Object, Function, dan Array

Berbeda dari `interface` yang hanya mendeskripsikan bentuk object/class, `type` dapat memberi alias untuk **semua jenis tipe** di TypeScript. Konvensinya adalah memakai `PascalCase` untuk nama tipe:

```ts
type ID = string | number;
type StatusPesanan = "pending" | "diproses" | "selesai";
type Operasi = (a: number, b: number) => number;

type Siswa = {
  nama: string;
  umur: number;
};

const daftarSiswa: Siswa[] = [
  { nama: "Vincent", umur: 25 },
  { nama: "Budi", umur: 22 },
];
```

### 2. Menggabungkan Tipe dengan Intersection (`&`)

Operator intersection (`&`) menggabungkan dua atau lebih tipe object sehingga tipe hasilnya mewajibkan **seluruh properti** dari masing-masing tipe penyusunnya:

```ts
type Manusia = { nama: string; umur: number };
type Pekerjaan = { jabatan: string; gaji: number };

type Karyawan = Manusia & Pekerjaan;

const karyawan1: Karyawan = {
  nama: "Vincent",
  umur: 25,
  jabatan: "Frontend Developer",
  gaji: 8000000,
};
```

### 3. Discriminated Union: Kombinasi Union (`|`) dan Intersection (`&`)

Salah satu pola desain terbaik di TypeScript adalah *discriminated union*: setiap varian memiliki satu properti literal pembeda (*discriminant*, misalnya `metode: "transfer"` vs `metode: "credit_card"`). Saat kita memeriksa `bayar.metode`, TypeScript otomatis mempersempit properti spesifik varian tersebut!

```ts
type PembayaranDasar = { jumlah: number };
type Transfer = PembayaranDasar & { metode: "transfer"; bank: string };
type CreditCard = PembayaranDasar & { metode: "credit_card"; nomorKartu: string };

type MetodePembayaran = Transfer | CreditCard;

function prosesPembayaran(bayar: MetodePembayaran): string {
  if (bayar.metode === "transfer") {
    return `Transfer via ${bayar.bank} sebesar ${bayar.jumlah}`;
  }
  return `Credit Card (${bayar.nomorKartu}) sebesar ${bayar.jumlah}`;
}
```

### 4. Kapan Memilih `type` vs `interface`?

Untuk object sederhana, `type` dan `interface` sering kali bisa saling menggantikan. Namun masing-masing punya keunggulan unik:
- Pilih **`type`** untuk: union (`A | B`), literal union, tuple, primitive alias, intersection kompleks, dan utility types.
- Pilih **`interface`** untuk: kontrak object/class (`implements`), pewarisan bersih (`extends`), atau ketika membutuhkan *declaration merging* (ekstensi tipe library).

## Contoh Implementasi Lengkap

Contoh sistem checkout singkat yang menyatukan type alias primitif, literal union, intersection, dan discriminated union:

```ts
type ID = string | number;
type StatusPesanan = "pending" | "diproses" | "selesai";

type Item = { nama: string; harga: number };
type PembayaranDasar = { idTransaksi: ID; jumlah: number };
type TransferBank = PembayaranDasar & { metode: "transfer"; bank: string };
type KartuKredit = PembayaranDasar & { metode: "credit_card"; empatDigitAkhir: string };
type MetodePembayaran = TransferBank | KartuKredit;

type Pesanan = {
  id: ID;
  status: StatusPesanan;
  items: Item[];
  pembayaran: MetodePembayaran;
};

function ringkasPembayaran(p: MetodePembayaran): string {
  switch (p.metode) {
    case "transfer":
      return `Transfer via ${p.bank} sebesar ${p.jumlah}`;
    case "credit_card":
      return `Kartu kredit (*${p.empatDigitAkhir}) sebesar ${p.jumlah}`;
  }
}

const order: Pesanan = {
  id: "ORD-101",
  status: "diproses",
  items: [{ nama: "Mouse", harga: 150000 }],
  pembayaran: { idTransaksi: 101, jumlah: 150000, metode: "transfer", bank: "BCA" },
};

console.log(order.id, order.status, "->", ringkasPembayaran(order.pembayaran));
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Tertukar antara Union (`|`) dan Intersection (`&`):**
  *Penyebab:* Secara intuitif, orang sering mengira `A | B` berarti "gabungan A dan B", padahal pada tipe data `A | B` berarti "salah satu dari A atau B", sedangkan `A & B` yang menggabungkan seluruh properti keduanya.
  *Solusi:* Ingat patokan: `|` = pilihan (*OR*), `&` = gabungan wajib (*AND*).
- **Intersection dua tipe primitif yang saling bertolak belakang (`string & number`):**
  *Penyebab:* Tidak ada nilai yang bisa menjadi `string` sekaligus `number`, sehingga TypeScript mereduksinya menjadi tipe `never`.
  *Solusi:* Gunakan union `string | number` untuk primitif; gunakan intersection `&` untuk menggabungkan tipe object.
- **Mencoba mendeklarasikan `type` dengan nama sama dua kali dalam satu scope:**
  *Penyebab:* Berbeda dengan `interface`, `type` tidak mendukung declaration merging dan langsung error `TS2300: Duplicate identifier`.
  *Solusi:* Beri nama berbeda atau gabungkan dengan intersection `&`.
- **Lupa menambahkan properti diskriminator pada union object:**
  *Penyebab:* Tanpa field penanda seperti `metode` atau `jenis`, TypeScript sulit membedakan anggota union secara bersih.
  *Solusi:* Tambahkan properti literal unik (mis. `type: "success" | "error"` atau `metode: "transfer" | "credit_card"`) di setiap varian union.

## Checklist Pemahaman

- [ ] Mampu membuat `type` alias untuk union, literal union, function, object, dan array
- [ ] Mampu menggabungkan beberapa tipe object menggunakan operator intersection (`&`)
- [ ] Mampu merancang *discriminated union* dan melakukan narrowing melalui properti diskriminatornya
- [ ] Dapat menjelaskan perbedaan praktis antara `type` alias dan `interface`

---

[← Kembali ke Daftar Lessons](../README.md)
