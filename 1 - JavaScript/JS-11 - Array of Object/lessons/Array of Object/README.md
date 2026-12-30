# Mengelola Data Array of Objects

## Tujuan Pembelajaran

- Memahami struktur *array of objects* sebagai representasi standar tabel data dan response REST API
- Mampu menyaring (`.filter()`), mengurutkan (`.sort()`), dan mengekstrak properti (`.map()`) dari array of objects
- Mampu membangun operasi **CRUD** (Create, Read, Update, Delete) secara bersih dan immutable
- Mampu melakukan agregasi / pengelompokan (*grouping*) data menggunakan `.reduce()`

## Gambaran & Alur Konsep

Hampir semua data nyata di aplikasi web — daftar produk e-commerce, daftar siswa, riwayat transaksi — berbentuk **Array of Objects** (`[{ id: 1, ... }, { id: 2, ... }]`). Empat operasi utamanya adalah **Filter**, **Sort**, **Map**, dan **Reduce/Grouping**, ditambah pola **CRUD**.

```mermaid
flowchart LR
    DATA["Array of Objects ([{...}, {...}])"] --> F["filter(): Saring Baris"]
    DATA --> S["[...arr].sort(): Urutkan"]
    DATA --> M["map(): Ekstrak / Ubah Bentuk"]
    DATA --> R["reduce(): Total / Grouping Object"]
    DATA --> CRUD["CRUD: push, find, map+spread, filter"]
```

## Pembahasan Materi Inti

### 1. Filter, Map, dan Chaining pada Array of Objects

`.filter()` menyaring item berdasarkan kondisi boolean pada properti object, sedangkan `.map()` mengubah setiap object menjadi bentuk baru (misalnya mengambil hanya `nama`-nya). Keduanya mengembalikan array baru sehingga bisa dirangkai (*chaining*):

```js
const siswa = [
  { nama: "Andi", nilai: 80 },
  { nama: "Budi", nilai: 65 },
  { nama: "Citra", nilai: 90 },
];

const namaLulus = siswa
  .filter((s) => s.nilai > 75)
  .map((s) => s.nama); // ["Andi", "Citra"]
```

### 2. Sorting Aman Tanpa Memutasi Array Asli

Ingat dua hal penting tentang `.sort()`: (1) ia **memutasi** array asli, dan (2) wajib diberi *compare function* saat mengurutkan angka atau string properti:

```js
// Urutkan berdasarkan harga termurah -> termahal (tanpa mengubah array asli)
const termurah = [...produk].sort((a, b) => a.harga - b.harga);

// Urutkan berdasarkan nama A -> Z
const urutNama = [...produk].sort((a, b) => a.nama.localeCompare(b.nama));
```

### 3. Pola CRUD Lengkap pada Array of Objects

Pola CRUD immutable ini juga merupakan pola standar state management di React:
- **Create**: `[...list, itemBaru]` (atau `list.push(itemBaru)` untuk mutasi in-place).
- **Read (1 item)**: `list.find((item) => item.id === id)`.
- **Update**: `list.map((item) => (item.id === id ? { ...item, ...patch } : item))`.
- **Delete**: `list.filter((item) => item.id !== id)`.

### 4. Grouping & Agregasi dengan `.reduce()`

`.reduce()` dapat melipat array of objects menjadi satu object rekap berdasarkan kategori dengan memberikan `{}` sebagai nilai awal accumulator:

```js
const transaksi = [
  { kategori: "makanan", jumlah: 50000 },
  { kategori: "transportasi", jumlah: 20000 },
  { kategori: "makanan", jumlah: 100000 },
];

const rekap = transaksi.reduce((acc, item) => {
  acc[item.kategori] = (acc[item.kategori] || 0) + item.jumlah;
  return acc;
}, {});
// { makanan: 150000, transportasi: 20000 }
```

## Contoh Implementasi Lengkap

Contoh layanan manajemen inventaris mini yang menggabungkan CRUD, filter, sort non-mutating, map, dan grouping total nilai per kategori:

```js
let produk = [
  { id: 1, nama: "Mouse", kategori: "aksesoris", harga: 150000 },
  { id: 2, nama: "Keyboard", kategori: "aksesoris", harga: 400000 },
  { id: 3, nama: "Monitor", kategori: "layar", harga: 1200000 },
];

// CRUD helpers
const tambah = (item) => { produk = [...produk, item]; };
const cari = (id) => produk.find((p) => p.id === id);
const update = (id, patch) => {
  produk = produk.map((p) => (p.id === id ? { ...p, ...patch } : p));
};
const hapus = (id) => { produk = produk.filter((p) => p.id !== id); };

tambah({ id: 4, nama: "Mousepad", kategori: "aksesoris", harga: 50000 });
update(1, { harga: 175000 });

const urutTermurah = [...produk].sort((a, b) => a.harga - b.harga);
const totalPerKategori = produk.reduce((acc, p) => {
  acc[p.kategori] = (acc[p.kategori] || 0) + p.harga;
  return acc;
}, {});

console.log("Cari #1:", cari(1));
console.log("Nama urut murah:", urutTermurah.map((p) => p.nama));
console.log("Total per kategori:", totalPerKategori);
hapus(4);
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Memanggil `produk.sort(...)` langsung tanpa menyalin array:**
  *Penyebab:* `.sort()` mengubah urutan array `produk` asli secara permanen, sering merusak tampilan lain yang bergantung pada urutan awal.
  *Solusi:* Selalu salin dulu: `[...produk].sort(...)` atau gunakan `.toSorted(...)` di Node.js 20+.
- **Lupa `return acc;` di dalam `.reduce()` saat melakukan grouping:**
  *Penyebab:* Pada iterasi kedua, `acc` berubah menjadi `undefined` dan langsung memicu `TypeError: Cannot read properties of undefined`.
  *Solusi:* Pastikan baris terakhir callback `.reduce()` selalu mengembalikan `acc`.
- **Mengakses `buku.judul` langsung dari hasil `.find()` tanpa cek `undefined`:**
  *Penyebab:* Jika ID tidak ditemukan, `.find()` mengembalikan `undefined`.
  *Solusi:* Periksa `if (!buku) return "Tidak ditemukan";` atau gunakan `buku?.judul`.
- **Menimpa seluruh object saat update (`item.id === id ? dataBaru : item`):**
  *Penyebab:* Properti lama seperti `id` dan `penulis` ikut hilang jika `dataBaru` hanya berisi `{ judul: "..." }`.
  *Solusi:* Gabungkan object lama dengan patch: `{ ...item, ...dataBaru }`.

## Checklist Pemahaman

- [ ] Mampu menyaring, memetakan, dan mengurutkan array of objects tanpa memutasi data sumber
- [ ] Mampu mengimplementasikan keempat operasi CRUD (`tambah`, `cari`, `update`, `hapus`)
- [ ] Mampu mengelompokkan dan menjumlahkan properti berdasarkan kategori memakai `.reduce()`
- [ ] Selalu mengantisipasi hasil `undefined` dari `.find()` saat data tidak ditemukan

---

[← Kembali ke Daftar Lessons](../README.md)
