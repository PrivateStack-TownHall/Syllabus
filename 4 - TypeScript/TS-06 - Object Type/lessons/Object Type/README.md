# Object Type di TypeScript

## Tujuan Pembelajaran

- Mampu mendeklarasikan struktur *object type* secara inline pada variabel dan parameter function
- Mampu menggunakan *optional property* (`?`), *readonly property*, dan function sebagai properti object
- Mampu memodelkan *nested object* dan nested *array of objects* untuk data kompleks
- Mampu menggunakan *index signature* (`{ [key: string]: T }`) untuk object ber-key dinamis

## Gambaran & Alur Konsep

Sebagian besar data aplikasi web berbentuk object JSON — mulai dari profil pengguna, katalog produk, hingga keranjang pesanan. *Object type* di TypeScript memvalidasi **bentuk (*shape*)** sebuah object: nama properti, tipe nilainya, sifat opsional (`?`), hingga sifat tidak boleh diubah (`readonly`).

```mermaid
flowchart LR
    OBJ["Object Type { ... }"] --> MOD["Modifier Properti"]
    OBJ --> NEST["Nested Object & Array of Objects"]
    OBJ --> IDX["Index Signature [key: string]: T"]
    MOD --> OPT["Optional: email?: string"]
    MOD --> RO["Readonly: readonly id: number"]
    MOD --> FN["Method: tambah(a: number, b: number): number"]
```

## Pembahasan Materi Inti

### 1. Object Type Inline, Optional (`?`), dan `readonly`

Bentuk paling dasar adalah menuliskan daftar properti beserta tipenya di dalam kurung kurawal `{ ... }`. Kamu dapat memadukan modifier `readonly` (nilai terkunci setelah inisialisasi) dan `?` (properti boleh tidak diisi) pada object yang sama:

```ts
const produk: {
  readonly id: number;
  nama: string;
  deskripsi?: string;
} = {
  id: 1,
  nama: "Laptop",
};

// produk.id = 2; // Error TS2540: Cannot assign to 'id' because it is a read-only property.
produk.nama = "Laptop Pro"; // Boleh
```

### 2. Function / Method sebagai Properti Object

Sebuah object juga bisa memiliki properti bertipe function. Kamu boleh menuliskannya dengan gaya properti arrow (`tambah: (a: number, b: number) => number`) atau gaya method (`tambah(a: number, b: number): number`):

```ts
const kalkulator: {
  tambah: (a: number, b: number) => number;
  kali(a: number, b: number): number;
} = {
  tambah: (a, b) => a + b,
  kali(a, b) {
    return a * b;
  },
};

console.log(kalkulator.tambah(3, 5)); // 8
```

### 3. Nested Object dan Nested Array of Objects

Data nyata jarang berbentuk datar (*flat*). Properti object dapat berisi object lain (*nested object*) maupun array berisi object (*array of objects*), seperti payload pesanan e-commerce:

```ts
const pesanan: {
  readonly idPesanan: number;
  pelanggan: { nama: string; kota: string };
  items: { nama: string; jumlah: number; harga: number }[];
} = {
  idPesanan: 1,
  pelanggan: { nama: "Vincent", kota: "Bekasi" },
  items: [
    { nama: "Kopi", jumlah: 2, harga: 20000 },
    { nama: "Roti", jumlah: 1, harga: 15000 },
  ],
};
```

### 4. Index Signature untuk Key Dinamis

Ketika nama properti tidak diketahui secara statis di awal — misalnya daftar harga produk atau kamus terjemahan di mana key-nya bisa bertambah dinamis — gunakan **index signature** `{ [key: string]: TipeNilai }`:

```ts
const daftarHarga: { [namaProduk: string]: number } = {
  Mouse: 150000,
  Keyboard: 300000,
};

daftarHarga["Monitor"] = 2500000;
console.log(daftarHarga["Mouse"]); // 150000
```

Sebagai catatan, TypeScript juga memiliki utility bawaan `Record<string, number>` yang merupakan bentuk singkat dari `{ [key: string]: number }`.

## Contoh Implementasi Lengkap

Contoh berikut menggabungkan object bertipe lengkap (readonly, optional, nested array of objects, method, dan index signature) dalam skenario manajemen keranjang belanja:

```ts
const katalogHarga: { [produk: string]: number } = {
  Kopi: 20000,
  Roti: 15000,
  Matcha: 28000,
};

const pesanan: {
  readonly idPesanan: number;
  catatan?: string;
  items: { nama: string; jumlah: number; harga: number }[];
  hitungTotal: () => number;
} = {
  idPesanan: 101,
  items: [
    { nama: "Kopi", jumlah: 2, harga: katalogHarga["Kopi"] },
    { nama: "Roti", jumlah: 1, harga: katalogHarga["Roti"] },
  ],
  hitungTotal() {
    return this.items.reduce((sum, item) => sum + item.harga * item.jumlah, 0);
  },
};

console.log(`Pesanan #${pesanan.idPesanan} -> Total: Rp${pesanan.hitungTotal()}`);
console.log("Catatan:", pesanan.catatan ?? "Tidak ada catatan");
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Excess Property Checking saat mengisi object literal:**
  *Penyebab:* Menambahkan properti tambahan yang tidak ada di tipe object (misal `{ nama: "Vincent", hobi: "Coding" }` untuk `{ nama: string }`) langsung ditolak dengan `TS2353`.
  *Solusi:* Tambahkan properti tersebut ke definisi tipe (atau tandai opsional dengan `?`) jika memang valid digunakan.
- **Menganggap `readonly` pada object otomatis membekukan properti di dalamnya (*deep readonly*):**
  *Penyebab:* `readonly alamat: { kota: string }` hanya mencegah mengganti referensi `user.alamat = ...`, bukan `user.alamat.kota = "Bandung"`.
  *Solusi:* Tambahkan `readonly` juga pada properti di dalam nested object (`{ readonly kota: string }`) jika ingin sifat immutable penuh.
- **Mengakses properti opsional tanpa pengecekan `undefined`:**
  *Penyebab:* `user.email.toLowerCase()` menimbulkan error `TS18048` saat `email?: string`.
  *Solusi:* Gunakan optional chaining `user.email?.toLowerCase()` atau fallback `user.email ?? "belum diisi"`.
- **Mencampur properti bertipe beda dengan index signature:**
  *Penyebab:* Di `{ [key: string]: number; nama: string }`, properti `nama: string` bentrok dengan aturan index signature yang mewajibkan semua key string bernilai `number`.
  *Solusi:* Sesuaikan tipe nilai index signature (`number | string`) atau pisahkan struktur datanya.

## Checklist Pemahaman

- [ ] Mampu menulis inline object type dengan properti wajib, opsional (`?`), dan `readonly`
- [ ] Mampu mendefinisikan function/method sebagai properti object dengan tipe parameter dan return jelas
- [ ] Mampu memodelkan nested object dan array of objects untuk data berstruktur kompleks
- [ ] Memahami kegunaan index signature `{ [key: string]: T }` untuk data kamus ber-key dinamis

---

[← Kembali ke Daftar Lessons](../README.md)
