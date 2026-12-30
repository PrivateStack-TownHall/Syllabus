# Cheatsheet — Empat Pilar OOP

## 1. Ringkasan 4 Pilar Utama OOP

| Pilar | Inti Konsep | Cara Penerapan di JS | Manfaat Utama |
| --- | --- | --- | --- |
| **Enkapsulasi** | Lindungi state internal dari akses liar | Private field `#saldo`, getter/setter, validasi | Mencegah data korup (mis. saldo negatif) |
| **Abstraksi** | Sembunyikan kerumitan internal di balik antarmuka sederhana | Method publik `nyalakan()` memanggil `#prosesInternal()` | Pengguna cukup tahu *apa*, bukan *bagaimana* |
| **Inheritance** | Pewarisan atribut & method antar class sejenis | `class Child extends Parent` + `super()` | Mengurangi duplikasi kode |
| **Polimorfisme** | Satu nama method, banyak perilaku sesuai subclass | Method overriding (`luas()`, `hitungBonus()`) | Kode fleksibel tanpa `if/else` panjang per tipe |

---

## 2. Syntax Private Field (`#`) & Private Method (`#fn()`)

```js
class Suhu {
  #celsius; // WAJIB dideklarasikan di body class

  constructor(celsius) {
    this.#celsius = celsius;
  }

  #bulatkan(val) {
    return Number(val.toFixed(2));
  }

  get fahrenheit() {
    return this.#bulatkan((this.#celsius * 9) / 5 + 32);
  }
}

const s = new Suhu(30);
console.log(s.fahrenheit); // 86
// console.log(s.#celsius); // SyntaxError: Private field must be declared in an enclosing class
```

---

## 3. Inheritance + `super()` + Memanggil Method Parent (`super.method()`)

```js
class Hewan {
  constructor(nama) { this.nama = nama; }
  bersuara() { return `${this.nama} mengeluarkan suara`; }
}

class Kucing extends Hewan {
  constructor(nama, ras) {
    super(nama); // panggil constructor Hewan
    this.ras = ras;
  }

  // Override total
  bersuara() { return "Meong!"; }

  // Atau perluas perilaku parent:
  infoLengkap() { return `${super.bersuara()} (Ras: ${this.ras})`; }
}
```

---

## 4. Pola Polimorfisme pada Array of Objects

```js
const daftarKendaraan = [new Mobil(3), new Motor(2)];
const totalPendapatan = daftarKendaraan.reduce((sum, k) => sum + k.hitungTarif(), 0);
// Setiap object otomatis menjalankan hitungTarif() versi class-nya sendiri!
```

---

## 5. Perbedaan Enkapsulasi vs Abstraksi (Sering Ditanyakan di Interview)

- **Enkapsulasi** (*Information Hiding*): fokus pada **keamanan data** — membungkus `#saldo` agar hanya bisa berubah melalui aturan validasi `tarikSaldo()`.
- **Abstraksi** (*Complexity Hiding*): fokus pada **kesederhanaan penggunaan** — menyembunyikan 10 langkah teknis di balik 1 tombol `nyalakan()`.

---

[← Kembali ke Daftar Resources](./README.md)
