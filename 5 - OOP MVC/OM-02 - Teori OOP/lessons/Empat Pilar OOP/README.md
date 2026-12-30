# Empat Pilar OOP: Enkapsulasi, Inheritance, Polimorfisme, dan Abstraksi

## Tujuan Pembelajaran

- Memahami 4 pilar utama OOP (**Enkapsulasi**, **Inheritance**, **Polimorfisme**, **Abstraksi**) dan tujuan masing-masing
- Mampu melindungi state internal menggunakan **private field (`#`)**, validasi method, dan getter/setter
- Mampu menerapkan pewarisan tunggal maupun bertingkat menggunakan `extends` dan `super()`
- Mampu menerapkan **Polimorfisme** lewat *method overriding* pada banyak subclass berbeda

## Gambaran & Alur Konsep

Empat pilar OOP bekerja saling melengkapi: **Enkapsulasi** melindungi data, **Abstraksi** menyembunyikan kerumitan internal, **Inheritance** mencegah duplikasi kode lintas class sejenis, dan **Polimorfisme** memungkinkan satu antarmuka method yang sama menjalankan perilaku berbeda sesuai jenis object-nya.

```mermaid
classDiagram
    class Karyawan {
        -#gaji: number
        +nama: string
        +getGaji() number
        +hitungBonus() number
    }
    class Manager {
        +hitungBonus() number
    }
    Karyawan <|-- Manager : extends
```

## Pembahasan Materi Inti

### 1. Pilar 1: Enkapsulasi dengan Private Field (`#`)

**Enkapsulasi** membungkus data dan melarang akses/modifikasi liar dari luar class. Di JavaScript modern (ES2022), properti berawalan tanda **`#`** (seperti `#saldo`) benar-benar **private sampai level runtime** — mencoba menulis `akun.#saldo = 999999` dari luar class langsung melempar `SyntaxError`!

```js
class Akun {
  #saldo = 100000;

  cekSaldo() {
    return this.#saldo;
  }

  tarikSaldo(jumlah) {
    if (jumlah > this.#saldo) {
      console.log("Saldo tidak cukup");
      return;
    }
    this.#saldo -= jumlah;
    console.log(`Penarikan berhasil, sisa saldo: ${this.#saldo}`);
  }
}
```

### 2. Pilar 2: Abstraksi (Menyembunyikan Detail Kompleks)

**Abstraksi** berfokus pada *apa yang bisa dilakukan object*, bukan *bagaimana detail teknis di dalamnya*. Seperti menyalakan mobil cukup dengan memutar kunci (`kendaraan.nyalakan()`) tanpa perlu tahu urutan injeksi bahan bakar dan percikan busi (`#cekBaterai()`, `#nyalakanStarter()`).

Perbedaan singkat: **Enkapsulasi** = *melindungi data* dengan kontrol akses (`#field`), sedangkan **Abstraksi** = *menyederhanakan antarmuka* dengan menyembunyikan langkah teknis internal.

### 3. Pilar 3: Inheritance (`extends` dan `super()`)

**Inheritance** memungkinkan subclass mewarisi properti dan method dari parent class memakai `extends`, bahkan secara bertingkat (`Hewan` → `Mamalia` → `Kucing`). Jika subclass memiliki `constructor` sendiri, **`super(...)` wajib dipanggil terlebih dahulu** sebelum mengakses `this`:

```js
class Manusia {
  constructor(nama) {
    this.nama = nama;
  }
}

class Karyawan extends Manusia {
  constructor(nama, jabatan) {
    super(nama); // wajib sebelum this!
    this.jabatan = jabatan;
  }
}
```

### 4. Pilar 4: Polimorfisme & Method Overriding

**Polimorfisme** ("banyak bentuk") terjadi saat beberapa subclass meng-**override** (menulis ulang) method bernama sama dari parent-nya (`luas()` atau `bersuara()`). Pemanggil cukup memanggil `bentuk.luas()` pada seluruh elemen array tanpa perlu `if (bentuk instanceof Lingkaran)` berulang-ulang:

```js
class Bentuk { luas() { return 0; } }
class Lingkaran extends Bentuk {
  constructor(r) { super(); this.r = r; }
  luas() { return Math.PI * this.r * this.r; }
}
class Persegi extends Bentuk {
  constructor(s) { super(); this.s = s; }
  luas() { return this.s * this.s; }
}

[new Lingkaran(7), new Persegi(5)].forEach((b) => console.log(b.luas().toFixed(2)));
```

## Contoh Implementasi Lengkap

Contoh sistem kepegawaian yang memadukan keempat pilar OOP sekaligus — Enkapsulasi (`#gaji`), Inheritance (`Manager extends Karyawan`), Polimorfisme (`hitungBonus()`), dan Abstraksi:

```js
class Karyawan {
  #gaji;

  constructor(nama, gaji) {
    this.nama = nama;
    this.#gaji = gaji;
  }

  getGaji() {
    return this.#gaji;
  }

  // Abstraksi & Polymorphic method (default bonus 5%)
  hitungBonus() {
    return this.#gaji * 0.05;
  }
}

class Manager extends Karyawan {
  // Method overriding: Manager mendapat bonus 15%
  hitungBonus() {
    return this.getGaji() * 0.15;
  }
}

const tim = [
  new Karyawan("Budi", 5000000),
  new Manager("Vincent", 10000000),
];

for (const orang of tim) {
  console.log(`${orang.nama} -> Bonus: Rp${orang.hitungBonus()}`);
}
// Budi -> Bonus: Rp250000
// Vincent -> Bonus: Rp1500000
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Mencoba mengakses private field parent (`this.#gaji`) dari child class `Manager`:**
  *Penyebab:* Private field `#` di JavaScript bersifat *strictly private* hanya untuk class yang mendeklarasikannya — **tidak diwariskan** ke subclass.
  *Solusi:* Akses lewat method getter publik milik parent (misalnya `this.getGaji()`).
- **Lupa memanggil `super()` di constructor class turunan:**
  *Penyebab:* Menimbulkan `ReferenceError: Must call super constructor in derived class before accessing 'this'`.
  *Solusi:* Selalu panggil `super(...)` sebagai baris pertama sebelum menulis `this.properti = ...`.
- **Membuat hierarki inheritance terlalu dalam (5–6 tingkat):**
  *Penyebab:* Perubahan kecil di parent teratas bisa merusak puluhan subclass di bawahnya (*fragile base class problem*).
  *Solusi:* Batasi inheritance maksimal 2–3 tingkat; untuk berbagi perilaku lintas domain, utamakan *composition* (menyimpan object helper di dalam class).
- **Lupa mendeklarasikan `#field` di body class sebelum mengisinya di constructor:**
  *Penyebab:* Berbeda dengan `this.nama`, private field `#saldo` **wajib dideklarasikan** dulu di luar constructor (`#saldo;`).
  *Solusi:* Tulis `#saldo = 0;` atau `#saldo;` di bagian atas body class.

## Checklist Pemahaman

- [ ] Mampu menjelaskan dan membedakan 4 pilar OOP (Enkapsulasi, Abstraksi, Inheritance, Polimorfisme)
- [ ] Mampu menerapkan private field `#` beserta validasi method dan getter konversi
- [ ] Mampu menerapkan pewarisan `extends` + `super()` tunggal maupun bertingkat
- [ ] Mampu mempraktikkan polimorfisme melalui method overriding pada koleksi object berbeda class

---

[← Kembali ke Daftar Lessons](../README.md)
