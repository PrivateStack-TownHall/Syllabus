# Cheatsheet — Class & OOP Dasar

## 1. Tabel Aksesibilitas Access Modifiers

| Modifier | Di Dalam Class Sendiri | Di Class Turunan (`extends`) | Dari Luar Class (Instance) |
| --- | --- | --- | --- |
| `public` (default) | Ya | Ya | Ya |
| `protected` | Ya | **Ya** | Tidak (`TS2445`) |
| `private` | Ya | Tidak (`TS2341`) | Tidak (`TS2341`) |
| `#field` (JS Private) | Ya | Tidak (terproteksi sampai runtime!) | Tidak |

---

## 2. Syntax Shorthand & Fitur Penting Class

```ts
class Produk {
  // Parameter properties: otomatis mendeklarasikan & mengisi properti
  constructor(
    public readonly id: number,
    public nama: string,
    private harga: number
  ) {}

  // Getter & Setter (akses layaknya properti, namun bisa divalidasi)
  get hargaJual(): number {
    return this.harga;
  }

  set hargaJual(nilaiBaru: number) {
    if (nilaiBaru < 0) throw new Error("Harga tidak boleh negatif");
    this.harga = nilaiBaru;
  }
}
```

---

## 3. Perbandingan `interface` vs `abstract class`

| Aspek | `interface` | `abstract class` |
| --- | --- | --- |
| Bisa punya implementasi method nyata? | Tidak (hanya signature) | **Ya** (boleh campur method biasa + `abstract`) |
| Bisa punya `constructor` & `protected`/`private`? | Tidak | **Ya** |
| Jumlah yang bisa dipakai satu class | Banyak (`implements A, B`) | Hanya 1 parent (`extends Base`) |
| Eksis di output JavaScript? | Tidak (0 byte) | Ya (class JS) |
| Kapan dipilih? | Mendefinisikan kontrak perilaku/data murni | Berbagi kode/state dasar ke beberapa subclass sejenis |

---

## 4. Template Inheritance (`extends` + `super`) & `implements`

```ts
interface BisaTerbang {
  terbang(): void;
}

class Hewan {
  constructor(protected nama: string) {}
  bergerak(): void {
    console.log(`${this.nama} bergerak`);
  }
}

class Burung extends Hewan implements BisaTerbang {
  constructor(nama: string, private warna: string) {
    super(nama); // Wajib baris pertama!
  }

  terbang(): void {
    console.log(`${this.nama} (${this.warna}) sedang terbang!`);
  }
}
```

---

## 5. Static Member Pattern (Counter & Factory Method)

```ts
class User {
  private static total = 0;

  private constructor(public readonly id: number, public nama: string) {
    User.total++;
  }

  // Static factory method
  static buat(nama: string): User {
    return new User(User.total + 1, nama);
  }

  static getTotal(): number {
    return User.total;
  }
}

const u1 = User.buat("Vincent");
const u2 = User.buat("Budi");
console.log(User.getTotal()); // 2
```

---

## 6. Kamus Kode Error OOP TypeScript

| Kode | Penyebab | Solusi |
| --- | --- | --- |
| `TS2341` | Mengakses properti `private` dari luar class | Sediakan method `public` atau getter |
| `TS2445` | Mengakses properti `protected` dari luar class | Akses hanya dari dalam class atau subclass-nya |
| `TS2564` | Properti belum diinisialisasi di deklarasi/constructor | Inisialisasi di constructor atau beri nilai awal |
| `TS17009` | Memakai `this` sebelum `super()` di child constructor | Pindahkan `super(...)` ke baris pertama constructor |
| `TS2420` | Class `implements` interface tapi ada properti/method kurang | Lengkapi seluruh anggota yang diminta interface |
| `TS2511` | Menjalankan `new AbstractClass()` secara langsung | Instansiasi subclass konkretnya |
| `TS2576` | Memanggil anggota `static` lewat instance | Akses lewat nama class (`NamaClass.method()`) |

---

[← Kembali ke Daftar Resources](./README.md)
