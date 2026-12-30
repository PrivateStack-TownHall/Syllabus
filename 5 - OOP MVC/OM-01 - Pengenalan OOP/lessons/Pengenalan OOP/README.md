# Pengenalan Object-Oriented Programming (OOP) di JavaScript

## Tujuan Pembelajaran

- Memahami konsep dasar *Object-Oriented Programming (OOP)* serta perbandingan mendalam **Object vs Class** (termasuk Object Literal vs Class Instance)
- Mampu membuat `class` dengan `constructor`, default parameter, property, dan method menggunakan keyword `this`
- Mampu memanfaatkan `static` method untuk utilitas tingkat class tanpa perlu membuat instance dengan `new`
- Mampu menggunakan `get` (getter) dan `set` (setter) untuk validasi properti serta menyusun class dengan banyak method saling terkait

## Gambaran & Alur Konsep

Dalam **OOP**, data (*property*) dan perilaku yang mengolah data tersebut (*method*) dibungkus bersama ke dalam satu cetak biru bernama **`class`**. Dari satu `class`, kamu bisa mencetak puluhan hingga ribuan `object` independen menggunakan kata kunci `new`.

```mermaid
classDiagram
    class KeranjangBelanja {
        +items: Array
        +constructor()
        +tambahBarang(nama, harga, jumlah)
        +hitungTotal() number
        +tampilkanDaftar()
    }
    class Produk {
        -_harga: number
        +nama: string
        +get harga() number
        +set harga(nilaiBaru)
    }
    KeranjangBelanja --> Produk : mengelola
```

## Pembahasan Materi Inti

### 1. Object vs Class

Salah satu konsep pertama yang wajib dipahami saat belajar OOP adalah perbedaan antara **Object** dan **Class**:

- **Class** adalah **cetakan (*blueprint*)** yang mendefinisikan struktur data (*property*) dan perilaku (*method*) yang harus dimiliki suatu entitas. Class sendiri **belum menyimpan data nyata** (seperti denah rumah atau cetakan kue).
- **Object** adalah **wujud nyata (*instance*)** yang dibuat dari class tersebut menggunakan kata kunci `new`, lengkap dengan data miliknya sendiri yang terpisah di memori (seperti rumah nyata dengan warna dan alamat masing-masing).

Di JavaScript, kamu sebenarnya bisa membuat object tanpa class memakai **Object Literal (`{ ... }`)**, namun saat jumlah datanya banyak, pendekatan `class` jauh lebih rapi, konsisten, dan hemat memori:

```js
// 1. Object Literal (cocok untuk 1 data tunggal / konfigurasi, tapi boros jika diulang banyak)
const siswaA = {
  nama: "Vincent",
  umur: 25,
  sapa() { console.log(`Halo, nama saya ${this.nama}`); },
};
const siswaB = {
  nama: "Budi",
  umur: 22,
  sapa() { console.log(`Halo, nama saya ${this.nama}`); }, // method ditulis ulang!
};

// 2. Class (1 cetak biru -> cetak banyak object independen dengan struktur konsisten)
class Siswa {
  constructor(nama, umur) {
    this.nama = nama;
    this.umur = umur;
  }
  sapa() {
    console.log(`Halo, nama saya ${this.nama}`);
  }
}

const s1 = new Siswa("Vincent", 25); // Object (instance dari class Siswa)
const s2 = new Siswa("Budi", 22);    // Object (instance independen lain)
console.log(s1 instanceof Siswa);    // true
```

| Aspek | Object (Object Literal / Instance) | Class |
| --- | --- | --- |
| Peran | Wujud nyata yang menyimpan nilai data di memori | Cetakan (*blueprint*) struktur properti & method |
| Analogi | Rumah nyata / mobil Toyota warna merah | Denah rumah / cetak biru pabrik mobil |
| Jumlah | Bisa dicetak banyak (`s1`, `s2`, `s3`, ...) | Cukup didefinisikan sekali (`class Siswa`) |
| Penyimpanan Method | Pada object literal, method diduplikasi di tiap object | Method disimpan sekali di `prototype` (lebih hemat memori) |
| Pengecekan Tipe | Dicek terhadap class dengan `obj instanceof NamaClass` | Menjadi acuan tipe untuk `instanceof` |
| Kapan Dipakai | Object literal untuk konfigurasi tunggal (`const config = {}`) | Saat butuh banyak object seragam dengan perilaku/validasi sama |

### 2. Constructor, Property, dan Keyword `this`

Method khusus `constructor(...)` otomatis dipanggil saat kamu menjalankan `new NamaClass(...)`. Di dalamnya, keyword `this` menunjuk pada object (instance) baru yang sedang dibuat; kita juga bisa memberi **default value** langsung di parameter constructor (mis. `saldo = 0`):

```js
class Akun {
  constructor(nama, saldo = 0) {
    this.nama = nama;
    this.saldo = saldo;
  }

  tambahSaldo(jumlah) {
    this.saldo += jumlah;
  }
}

const akun1 = new Akun("Vincent");       // saldo default: 0
akun1.tambahSaldo(50000);                // saldo sekarang: 50000
const akun2 = new Akun("Budi", 100000);  // independen dari akun1!
```

### 3. Method Instance vs `static` Method

- **Method Instance** dipanggil pada object (`akun1.tambahSaldo(50000)`) karena bekerja dengan data spesifik milik object tersebut (`this.saldo`).
- **Static Method** ditandai keyword `static` dan dipanggil langsung dari **nama class** (`MathHelper.kuadrat(5)`) tanpa `new`, cocok untuk fungsi helper umum yang tidak butuh state instance:

```js
class MathHelper {
  static kuadrat(n) {
    return n * n;
  }
}
console.log(MathHelper.kuadrat(5)); // 25
```

### 4. Getter (`get`) dan Setter (`set`) untuk Validasi Properti

Getter dan setter membuat akses method terasa seperti membaca/menulis properti biasa (`produk.harga`), namun kamu bisa menyisipkan **logika validasi** di belakang layar agar nilai ilegal (seperti harga negatif) otomatis ditolak:

```js
class Produk {
  constructor(nama, harga) {
    this.nama = nama;
    this._harga = harga;
  }

  get harga() {
    return this._harga;
  }

  set harga(nilaiBaru) {
    if (nilaiBaru < 0) {
      console.log("Harga tidak boleh negatif");
      return;
    }
    this._harga = nilaiBaru;
  }
}
```

### 5. Merancang Class dengan Banyak Method yang Saling Terkait

Pada aplikasi nyata, satu class (misalnya `KeranjangBelanja`) menyimpan state internal (`this.items = []`) dan menyediakan beberapa method kecil dengan tanggung jawab tunggal: `tambahBarang(...)` untuk menambah state, `hitungTotal()` untuk menghitung nilai balik dengan `.reduce()`, dan `tampilkanDaftar()` untuk mencetak ringkasan.

## Contoh Implementasi Lengkap

Contoh utuh class `KeranjangBelanja` lengkap dengan validasi setter/method, static formatter, dan pemisahan tanggung jawab antar method:

```js
class KeranjangBelanja {
  constructor() {
    this.items = [];
  }

  static formatRp(angka) {
    return `Rp${angka.toLocaleString("id-ID")}`;
  }

  tambahBarang(nama, harga, jumlah) {
    if (harga < 0 || jumlah <= 0) {
      console.log("Harga atau jumlah barang tidak valid");
      return;
    }
    this.items.push({ nama, harga, jumlah });
  }

  hitungTotal() {
    return this.items.reduce((total, item) => total + item.harga * item.jumlah, 0);
  }

  tampilkanDaftar() {
    for (const item of this.items) {
      console.log(`${item.nama} x${item.jumlah} = ${item.harga * item.jumlah}`);
    }
    console.log(`Total: ${this.hitungTotal()} (${KeranjangBelanja.formatRp(this.hitungTotal())})`);
  }
}

const keranjang = new KeranjangBelanja();
keranjang.tambahBarang("Kopi", 20000, 2);
keranjang.tambahBarang("Roti", 15000, 3);
keranjang.tampilkanDaftar();
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Infinite recursion (`RangeError: Maximum call stack size exceeded`) pada Getter/Setter:**
  *Penyebab:* Menulis `this.harga = nilaiBaru` di dalam `set harga(nilaiBaru)` membuat setter memanggil dirinya sendiri terus-menerus!
  *Solusi:* Simpan nilai aktual di properti penyimpanan berbeda seperti `this._harga` atau private field `this.#harga`.
- **Lupa memakai keyword `new` saat membuat object dari class (`Mobil("Toyota", "Merah")`):**
  *Penyebab:* Class ES6 wajib dipanggil dengan `new`; tanpa `new`, JavaScript melempar `TypeError: Class constructor cannot be invoked without 'new'`.
  *Solusi:* Selalu gunakan `const mobil = new Mobil("Toyota", "Merah");`.
- **Memanggil static method lewat instance (`new MathHelper().kuadrat(5)`):**
  *Penyebab:* Static method tidak berada di prototype instance sehingga menghasilkan `TypeError: ... is not a function`.
  *Solusi:* Panggil langsung lewat class: `MathHelper.kuadrat(5)`.
- **Lupa menulis `this.` saat mengakses properti di dalam method class:**
  *Penyebab:* Menulis `saldo += jumlah` alih-alih `this.saldo += jumlah` menimbulkan `ReferenceError: saldo is not defined`.
  *Solusi:* Selalu awali akses properti/method milik instance dengan `this.`.

## Checklist Pemahaman

- [ ] Memahami perbedaan mendasar **Object vs Class** serta kapan memilih Object Literal vs Class
- [ ] Mampu membuat `constructor` dengan default parameter serta method yang mengubah state lewat `this`
- [ ] Memahami kapan menggunakan `static` method vs instance method
- [ ] Mampu menulis getter (`get`) dan setter (`set`) dengan validasi tanpa infinite recursion

---

[← Kembali ke Daftar Lessons](../README.md)
