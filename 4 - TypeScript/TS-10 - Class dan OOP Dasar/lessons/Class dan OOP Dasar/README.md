# Class dan OOP Dasar di TypeScript

## Tujuan Pembelajaran

- Mampu membuat `class`, properti bertipe, `constructor`, dan method instance di TypeScript
- Memahami enkapsulasi menggunakan access modifier `public`, `private`, dan `protected`, serta anggota `static`
- Mampu menerapkan pewarisan (`extends`) dan pemanggilan constructor parent dengan `super()`
- Mampu menerapkan kontrak `implements` interface dan kerangka `abstract class`

## Gambaran & Alur Konsep

TypeScript membawa pengalaman Pemrograman Berorientasi Objek (*OOP*) yang lengkap di atas class JavaScript: access modifier (`public`, `private`, `protected`), `readonly` property, `static` member, `implements` interface, hingga `abstract class` untuk merancang arsitektur aplikasi yang modular.

```mermaid
classDiagram
    class Bentuk {
        <<abstract>>
        +hitungLuas()* number
    }
    class Lingkaran {
        -radius: number
        +hitungLuas() number
    }
    class Persegi {
        -sisi: number
        +hitungLuas() number
    }
    Bentuk <|-- Lingkaran
    Bentuk <|-- Persegi
```

## Pembahasan Materi Inti

### 1. Class, Constructor, Method, dan Parameter Properties

Setiap properti class di TypeScript wajib dideklarasikan tipenya dan diinisialisasi di dalam `constructor` (aturan `strictPropertyInitialization`). TypeScript juga punya shorthand keren bernama *parameter properties* dengan menaruh access modifier langsung di parameter constructor:

```ts
class Siswa {
  // Cara standar:
  nama: string;
  umur: number;

  constructor(nama: string, umur: number) {
    this.nama = nama;
    this.umur = umur;
  }

  sapa(): void {
    console.log(`Halo, nama saya ${this.nama}`);
  }
}

// Shorthand ekuivalen menggunakan parameter properties:
class SiswaRingkas {
  constructor(public nama: string, public umur: number) {}
}
```

### 2. Access Modifier (`public`, `private`, `protected`) dan `static`

- **`public`** (default): dapat diakses dari mana saja (dalam class, turunan, maupun luar class).
- **`private`**: hanya dapat diakses di **dalam class itu sendiri** — melindungi data sensitif seperti `saldo` rekening.
- **`protected`**: tidak bisa diakses dari luar class, namun **tetap bisa diakses oleh child class** (`extends`).
- **`static`**: menempel langsung pada **class** (`Akun.totalAkun`), bukan pada masing-masing instance.

```ts
class Akun {
  private saldo: number;
  private static jumlahAkun = 0;

  constructor(saldoAwal: number) {
    this.saldo = saldoAwal;
    Akun.jumlahAkun++;
  }

  public getSaldo(): number {
    return this.saldo;
  }

  public static getJumlahAkun(): number {
    return Akun.jumlahAkun;
  }
}
```

### 3. Inheritance (`extends`), `super()`, dan `implements` Interface

Gunakan `extends` untuk mewarisi properti dan method dari parent class (wajib memanggil `super(...)` di constructor child sebelum memakai `this`). Gunakan `implements` ketika sebuah class berjanji memenuhi seluruh kontrak dari satu atau beberapa `interface`:

```ts
interface Kendaraan {
  merk: string;
  nyalakanMesin(): void;
}

class Motor implements Kendaraan {
  constructor(public merk: string) {}
  nyalakanMesin(): void {
    console.log(`${this.merk}: Mesin menyala!`);
  }
}
```

### 4. Abstract Class untuk Kerangka Polimorfisme

`abstract class` tidak dapat diinstansiasi langsung dengan `new`, tetapi bisa memuat kombinasi implementasi bersama (method biasa) sekaligus method `abstract` yang **wajib** diimplementasikan oleh setiap class turunannya:

```ts
abstract class Bentuk {
  abstract hitungLuas(): number;
}

class Lingkaran extends Bentuk {
  constructor(private radius: number) { super(); }
  hitungLuas(): number {
    return Math.PI * this.radius * this.radius;
  }
}

class Persegi extends Bentuk {
  constructor(private sisi: number) { super(); }
  hitungLuas(): number {
    return this.sisi * this.sisi;
  }
}
```

## Contoh Implementasi Lengkap

Contoh sistem kepegawaian & penggajian ini menyatukan `interface`, `abstract class`, `protected`, `private`, `static`, `extends`, `super()`, dan `implements`:

```ts
interface BisaDigaji {
  hitungGaji(): number;
}

abstract class Pegawai implements BisaDigaji {
  private static totalPegawai = 0;

  constructor(protected nama: string, protected gajiPokok: number) {
    Pegawai.totalPegawai++;
  }

  public static getTotalPegawai(): number {
    return Pegawai.totalPegawai;
  }

  public info(): string {
    return `${this.nama} -> Gaji: Rp${this.hitungGaji()}`;
  }

  abstract hitungGaji(): number;
}

class Developer extends Pegawai {
  constructor(nama: string, gajiPokok: number, private bonusProyek: number) {
    super(nama, gajiPokok);
  }

  hitungGaji(): number {
    return this.gajiPokok + this.bonusProyek;
  }
}

const dev1 = new Developer("Vincent", 8000000, 1500000);
const dev2 = new Developer("Budi", 7500000, 1000000);
console.log(dev1.info());
console.log(dev2.info());
console.log("Total pegawai:", Pegawai.getTotalPegawai());
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Mengakses `this` sebelum memanggil `super()` di child constructor:**
  *Penyebab:* Menimbulkan error `TS17009: 'super' must be called before accessing 'this'`.
  *Solusi:* Selalu letakkan `super(...)` pada baris pertama constructor class turunan.
- **Mencoba membuat instance dari `abstract class` (`new Bentuk()`):**
  *Penyebab:* `abstract class` hanya cetakan induk yang belum lengkap implementasinya (`TS2511`).
  *Solusi:* Buat subclass konkret (`class Persegi extends Bentuk`) lalu instansiasi subclass tersebut (`new Persegi(5)`).
- **Memanggil static property/method lewat instance (`akun1.getJumlah()`):**
  *Penyebab:* Anggota `static` milik class, bukan instance (`TS2576`).
  *Solusi:* Panggil lewat nama class: `Akun.getJumlah()`.
- **Lupa menginisialisasi properti class di constructor:**
  *Penyebab:* Mode `strict` mengaktifkan `strictPropertyInitialization` dan melaporkan `TS2564`.
  *Solusi:* Beri nilai default saat deklarasi (`private items: string[] = []`) atau inisialisasi di `constructor`.

## Checklist Pemahaman

- [ ] Mampu membuat class bertipe dengan constructor, properti, dan method
- [ ] Memahami perbedaan ruang lingkup `public`, `private`, `protected`, dan `static`
- [ ] Mampu menerapkan pewarisan (`extends`) dengan `super()` serta kontrak `implements` interface
- [ ] Memahami kapan memakai `abstract class` dibandingkan `interface` biasa

---

[← Kembali ke Daftar Lessons](../README.md)
