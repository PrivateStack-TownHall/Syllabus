# Interface di TypeScript

## Tujuan Pembelajaran

- Memahami konsep `interface` sebagai kontrak struktur object, method, dan array of objects
- Mampu menggunakan modifier *optional* (`?`), `readonly`, dan *call signature* untuk function pada `interface`
- Mampu mewariskan dan memperluas kontrak menggunakan `extends` (termasuk multiple extends)
- Memahami mekanisme *declaration merging* yang unik pada `interface`

## Gambaran & Alur Konsep

`interface` adalah fondasi pemodelan data berorientasi kontrak di TypeScript. Dengan `interface`, tim pengembang menyepakati struktur entitas (`Siswa`, `Produk`, `Kendaraan`) yang jelas, dapat diwarisi dengan `extends`, diimplementasikan oleh `class`, dan digabung otomatis lewat *declaration merging*.

```mermaid
flowchart LR
    BASE["interface Manusia"] -- "extends" --> CHILD["interface Karyawan"]
    INTF["interface Kendaraan"] -- "kontrak object / class" --> IMPL["Object Mobil / Class Motor"]
    DM1["interface Produk (nama)"] --> MERGE["Declaration Merging"]
    DM2["interface Produk (harga)"] --> MERGE
    MERGE --> FULL["Produk: { nama, harga }"]
```

## Pembahasan Materi Inti

### 1. Interface Dasar, Optional (`?`), `readonly`, dan Array of Objects

Interface mendefinisikan properti wajib, opsional (`?`), dan tidak bisa diubah (`readonly`). Setelah dibuat, interface dapat langsung dipakai sebagai tipe object tunggal maupun array of objects (`Produk[]`):

```ts
interface Produk {
  readonly id: number;
  nama: string;
  harga: number;
  deskripsi?: string;
}

const katalog: Produk[] = [
  { id: 1, nama: "Mouse", harga: 150000 },
  { id: 2, nama: "Keyboard", harga: 300000, deskripsi: "Mechanical 75%" },
];
```

### 2. Interface untuk Method dan Function (Call Signature)

Interface dapat mewajibkan sebuah object memiliki method tertentu (`nyalakanMesin(): void`), bahkan mendeskripsikan tipe sebuah function mandiri menggunakan *call signature*:

```ts
// Interface dengan method
interface Kendaraan {
  merk: string;
  nyalakanMesin(): void;
}

const mobil: Kendaraan = {
  merk: "Toyota",
  nyalakanMesin() {
    console.log(`${this.merk}: Mesin menyala!`);
  },
};

// Interface untuk function (call signature)
interface OperasiMatematika {
  (a: number, b: number): number;
}
const tambah: OperasiMatematika = (a, b) => a + b;
```

### 3. Pewarisan Interface dengan `extends`

Alih-alih menyalin ulang properti yang sama di beberapa interface, gunakan `extends` agar child interface mewarisi seluruh properti parent-nya. Satu interface bahkan boleh mewarisi beberapa interface sekaligus dengan pemisah koma:

```ts
interface Manusia {
  nama: string;
  umur: number;
}

interface Karyawan extends Manusia {
  jabatan: string;
  gaji: number;
}

const dev: Karyawan = {
  nama: "Vincent",
  umur: 25,
  jabatan: "Frontend Developer",
  gaji: 8000000,
};
```

### 4. Declaration Merging (Penggabungan Otomatis)

Jika dua deklarasi `interface` memiliki nama identik di scope yang sama, TypeScript otomatis menggabungkan seluruh propertinya menjadi satu interface utuh. Fitur ini dimanfaatkan oleh banyak library (seperti Express atau plugin auth) untuk menambahkan properti baru (mis. `req.user`) ke tipe bawaan tanpa mengedit source code library-nya:

```ts
interface Produk {
  nama: string;
}

interface Produk {
  harga: number;
}

// Hasil gabungan: Produk mewajibkan "nama" DAN "harga"
const item: Produk = { nama: "Mouse", harga: 150000 };
```

## Contoh Implementasi Lengkap

Contoh sistem data perusahaan berikut memperlihatkan `interface` dasar, `readonly`, optional property, `extends`, method pada interface, dan array of objects:

```ts
interface Identitas {
  readonly id: number;
  nama: string;
}

interface Karyawan extends Identitas {
  jabatan: string;
  gaji: number;
  email?: string;
  perkenalan(): string;
}

function buatKaryawan(id: number, nama: string, jabatan: string, gaji: number): Karyawan {
  return {
    id,
    nama,
    jabatan,
    gaji,
    perkenalan() {
      return `[#${this.id}] ${this.nama} - ${this.jabatan} (Rp${this.gaji})`;
    },
  };
}

const tim: Karyawan[] = [
  buatKaryawan(1, "Vincent", "Frontend Developer", 8000000),
  buatKaryawan(2, "Budi", "Backend Developer", 8500000),
];

tim.forEach((anggota) => console.log(anggota.perkenalan()));
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Konflik tipe properti saat melakukan *declaration merging*:**
  *Penyebab:* Jika `interface Produk` pertama mendefinisikan `harga: number` dan yang kedua mendefinisikan `harga: string`, compiler langsung menolak dengan `TS2717`.
  *Solusi:* Pastikan properti bernama sama pada declaration merging memiliki tipe yang identik.
- **Menggunakan arrow function di dalam object literal saat membutuhkan `this`:**
  *Penyebab:* `nyalakanMesin: () => console.log(this.merk)` membuat `this` tidak mengarah ke object pemiliknya.
  *Solusi:* Gunakan method shorthand `nyalakanMesin() { console.log(this.merk); }` ketika mengakses properti lewat `this`.
- **Mengira `interface` tetap ada di file `.js` hasil kompilasi:**
  *Penyebab:* Mencoba mengecek `if (obj instanceof Siswa)` saat `Siswa` adalah `interface` akan gagal karena `interface` dihapus total saat kompilasi.
  *Solusi:* Gunakan `class` jika butuh `instanceof`, atau buat custom type guard function (`"nama" in obj`) untuk `interface`.
- **Menulis tanda `=` pada deklarasi `interface` (`interface Siswa = { ... }`):**
  *Penyebab:* Tanda `=` hanya dipakai pada `type Siswa = { ... }`, bukan pada `interface`.
  *Solusi:* Tulis langsung `interface Siswa { ... }` tanpa tanda `=`.

## Checklist Pemahaman

- [ ] Mampu membuat `interface` dengan properti wajib, opsional (`?`), `readonly`, dan method
- [ ] Mampu menggunakan `interface` untuk array of objects (`Siswa[]`) dan call signature function
- [ ] Mampu mewariskan struktur interface menggunakan `extends`
- [ ] Memahami cara kerja dan risiko konflik tipe pada *declaration merging*

---

[← Kembali ke Daftar Lessons](../README.md)
