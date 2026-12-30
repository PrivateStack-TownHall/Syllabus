# Object, Method, Iterasi Properti, dan Reference Type

## Tujuan Pembelajaran

- Mampu membuat *object literal*, mengakses, menambah, mengubah, dan menghapus properti dengan *dot* maupun *bracket notation*
- Mampu menulis method pada object menggunakan kata kunci `this`
- Mampu mengiterasi properti object menggunakan `for...in`, `Object.keys()`, `Object.values()`, dan `Object.entries()`
- Memahami sifat *reference type* pada object serta perbedaan *shallow copy* dan *deep clone*

## Gambaran & Alur Konsep

**Object** menyimpan data dalam pasangan `key: value` yang merepresentasikan entitas dunia nyata (pengguna, produk, transaksi). Memahami cara akses properti dinamis, method dengan `this`, dan mekanisme *reference copy* mencegah bug mutasi state yang paling sering terjadi di aplikasi web.

```mermaid
flowchart LR
    OBJ["Object { key: value }"] --> ACC["Akses: obj.key (Dot) vs obj[key] (Bracket)"]
    OBJ --> ITER["Iterasi: for...in, keys(), values(), entries()"]
    OBJ --> METH["Method & Kata Kunci this"]
    OBJ --> REF["Reference Type: Shallow Copy vs Deep Clone"]
```

## Pembahasan Materi Inti

### 1. Object Literal, Dot Notation vs Bracket Notation, dan `delete`

Properti object dapat diakses lewat **dot notation** (`user.nama`) untuk key statis yang valid sebagai identifier, atau **bracket notation** (`user["nama lengkap"]` / `user[namaKey]`) saat key disimpan di dalam variabel, mengandung spasi, atau berupa angka:

```js
const user = { nama: "Vincent", umur: 25 };
const field = "nama";
console.log(user.nama);    // "Vincent" (dot)
console.log(user[field]);  // "Vincent" (bracket dinamis)

user.kota = "Bekasi";      // tambah properti
delete user.umur;          // hapus properti
```

### 2. Method pada Object dan Perilaku `this`

Sebuah properti object bisa berisi function (*method*). Di dalam method standar (`sapa() { ... }`), `this` merujuk ke object pemilik method tersebut. **Hindari memakai arrow function sebagai method object** bila membutuhkan `this`, karena arrow function tidak mengikat `this` ke object:

```js
const mobil = {
  merk: "Toyota",
  kecepatan: 0,
  gas(tambah) {
    this.kecepatan += tambah;
    return `${this.merk} melaju ${this.kecepatan} km/jam`;
  },
};
console.log(mobil.gas(60)); // "Toyota melaju 60 km/jam"
```

### 3. Iterasi Object: `for...in`, `Object.keys()`, `Object.values()`, `Object.entries()`

Object tidak memiliki method `.map()` atau `.forEach()` secara langsung, namun JavaScript menyediakan tiga helper statis yang mengonversi object menjadi array sehingga mudah diproses:
- `Object.keys(obj)` → array seluruh nama key (`["nama", "harga"]`).
- `Object.values(obj)` → array seluruh nilai (`["Mouse", 150000]`).
- `Object.entries(obj)` → array pasangan `[key, value]` (`[["nama", "Mouse"], ["harga", 150000]]`).

### 4. Reference Type: Shallow Copy vs Deep Clone

Berbeda dari primitif yang disalin nilainya (*pass by value*), object disimpan dan disalin berdasarkan **alamat referensi memori** (*pass by reference*). Menulis `const b = a` membuat keduanya menunjuk ke object yang sama persis!

Spread `{ ...a }` membuat **shallow copy** (aman untuk properti level 1, tetapi nested object di dalamnya masih berbagi referensi). Untuk menyalin object bersarang secara menyeluruh (**deep clone**), gunakan `structuredClone(obj)` (bawaan JS modern) atau fungsi rekursif manual:

```js
function deepClone(nilai) {
  if (nilai === null || typeof nilai !== "object") return nilai;
  if (Array.isArray(nilai)) return nilai.map(deepClone);
  const salinan = {};
  for (const key in nilai) {
    if (Object.hasOwn(nilai, key)) {
      salinan[key] = deepClone(nilai[key]);
    }
  }
  return salinan;
}
```

## Contoh Implementasi Lengkap

Contoh program manajemen profil pengguna yang memperlihatkan akses dinamis, method dengan `this`, `Object.entries()`, dan deep clone yang menjaga object asli tetap utuh:

```js
const profilAsli = {
  nama: "Vincent",
  pekerjaan: "Frontend Developer",
  alamat: { kota: "Bekasi", provinsi: "Jawa Barat" },
  ringkasan() {
    return `${this.nama} (${this.pekerjaan}) - ${this.alamat.kota}`;
  },
};

// Iterasi properti data dengan Object.entries()
for (const [key, val] of Object.entries(profilAsli)) {
  if (typeof val !== "function") {
    console.log(`${key}:`, val);
  }
}

// Deep clone memakai fungsi rekursif agar nested object terpisah total
const salinan = structuredClone({ nama: profilAsli.nama, alamat: profilAsli.alamat });
salinan.alamat.kota = "Bandung";

console.log("Kota asli   :", profilAsli.alamat.kota); // Bekasi (tetap aman!)
console.log("Kota salinan:", salinan.alamat.kota);    // Bandung
console.log(profilAsli.ringkasan());
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Menggunakan dot notation `obj.key` saat nama properti disimpan di variabel `const key = "nama"`:**
  *Penyebab:* `obj.key` mencari properti literal bernama `"key"`, bukan `"nama"`, sehingga hasilnya `undefined`.
  *Solusi:* Gunakan bracket notation `obj[key]` untuk akses properti dinamis.
- **Mengira `{ ...obj }` sudah memisahkan nested object di dalamnya:**
  *Penyebab:* Spread `{ ...obj }` hanya melakukan *shallow copy*; mengubah `salinan.alamat.kota` tetap mengubah `asli.alamat.kota`.
  *Solusi:* Gunakan `structuredClone(obj)` atau fungsi rekursif `deepClone` untuk data bersarang.
- **Memakai arrow function untuk method yang mengakses `this`:**
  *Penyebab:* `sapa: () => console.log(this.nama)` menghasilkan `undefined` karena `this` tidak terikat ke object.
  *Solusi:* Gunakan method shorthand `sapa() { console.log(this.nama); }`.
- **Memakai `JSON.parse(JSON.stringify(obj))` untuk object yang berisi `Date`, `undefined`, atau function:**
  *Penyebab:* `JSON.stringify` membuang properti `undefined`/function dan mengubah `Date` menjadi string.
  *Solusi:* Gunakan `structuredClone(obj)` untuk data murni (termasuk `Date`, `Map`, `Set`) atau tulis fungsi `deepClone` rekursif.

## Checklist Pemahaman

- [ ] Mampu memilih antara dot notation (`obj.prop`) dan bracket notation (`obj[key]`)
- [ ] Mampu membuat method pada object yang memanfaatkan `this` dengan benar
- [ ] Mampu membaca dan mengiterasi object lewat `for...in`, `Object.keys()`, `Object.values()`, dan `Object.entries()`
- [ ] Memahami perbedaan *pass by reference*, *shallow copy* (`{ ...obj }`), dan *deep clone*

---

[← Kembali ke Daftar Lessons](../README.md)
