# Tujuan Pembelajaran
- Memahami tipe data primitif di JavaScript
- Mampu melakukan pengecekan tipe data menggunakan typeof
- Memahami konsep implicit type coercion
- Memahami perbedaan perbandingan == dan ===
- Memahami penggunaan let, const, dan var beserta scope-nya
- Memahami konsep hoisting
- Mampu mendeklarasikan variabel dengan baik dan benar
- Memahami temporal dead zone (TDZ)

---

# Assignment 1 - Tipe Data Primitif (Easy)
Buat variabel untuk masing-masing tipe data primitif: string, number, boolean, null, undefined.

```js
let namaTipe = "string";
let angka = 10;
let statusAktif = false;
let kosong = null;
let belumDiisi;

console.log(namaTipe, angka, statusAktif, kosong, belumDiisi);
```

**Hasil yang diharapkan:**
```
string 10 false null undefined
```

---

# Assignment 2 - Deklarasi Bertipe Data (Easy)
Deklarasikan variabel `nama` (string), `harga` (number), dan `tersedia` (boolean) untuk sebuah produk.

```js
let nama = "Keyboard Mechanical";
let harga = 750000;
let tersedia = true;

console.log(nama, harga, tersedia);
```

**Hasil yang diharapkan:**
```
Keyboard Mechanical 750000 true
```

---

# Assignment 3 - Cek typeof (Easy)
Cek hasil dari `typeof "Sekolah Stack"`.

```js
console.log(typeof "Sekolah Stack");
```

**Hasil yang diharapkan:**
```
string
```

---

# Assignment 4 - null vs undefined (Easy)
Buat variabel dengan nilai `null` dan variabel yang belum diberi nilai (undefined), lalu bandingkan keduanya.

```js
let a = null;
let b;

console.log(a, b);
console.log(a == b);
console.log(a === b);
```

**Hasil yang diharapkan:**
```
null undefined
true
false
```

---

# Assignment 5 - Mengecek Tipe Data (Easy)
Buat function untuk mengecek dan menampilkan tipe data dari sebuah variabel yang diberikan.

```js
function cekTipe(value) {
  console.log(typeof value);
}

cekTipe(100);
cekTipe("teks");
cekTipe(true);
```

**Hasil yang diharapkan:**
```
number
string
boolean
```

---

# Assignment 6 - Implicit Type Coercion (Medium)
Buat beberapa contoh operasi yang menunjukkan implicit type coercion, lalu jelaskan hasilnya dalam komentar.

```js
console.log("5" + 3);   // string + number
console.log("5" - 3);   // string - number
console.log(true + 1);  // boolean + number
```

**Hasil yang diharapkan:**
```
53
2
2
```

---

# Assignment 7 - Operasi Campuran Tipe Data (Medium)
Prediksi dan buktikan hasil dari operasi `"5" + 3` dan `"5" - 3` menggunakan console.log, lalu jelaskan alasannya dalam komentar.

```js
console.log("5" + 3); // digabung jadi string karena operator + dengan string
console.log("5" - 3); // dikonversi ke number karena operator -
```

**Hasil yang diharapkan:**
```
53
2
```

---

# Assignment 8 - Perbandingan == vs === (Hard)
Buat beberapa perbandingan menggunakan console.log untuk kombinasi nilai berbeda dengan `==` dan `===`, lalu simpulkan kenapa `===` lebih disarankan.

```js
console.log(0 == "0");           // ?
console.log(0 === "0");          // ?
console.log(null == undefined);  // ?
console.log(null === undefined); // ?
console.log(NaN == NaN);         // ?
```

**Hasil yang diharapkan:**
```
true
false
true
false
false
```

---

# Assignment 9 - let vs const (Easy)
Buat variabel dengan `let` dan `const`, lalu coba ubah nilainya untuk melihat perbedaannya.

```js
let umur = 20;
umur = 21;

const nama = "Vincent";
// nama = "Budi"; // akan error jika baris ini dijalankan

console.log(umur, nama);
```

**Hasil yang diharapkan:**
```
21 Vincent
```

---

# Assignment 10 - Deklarasi Variabel Nama & Umur (Easy)
Buat variabel `nama` dan `umur`, lalu tampilkan ke console dalam satu kalimat.

```js
let nama = "Vincent";
let umur = 25;

console.log(`Nama saya ${nama}, umur ${umur} tahun.`);
```

**Hasil yang diharapkan:**
```
Nama saya Vincent, umur 25 tahun.
```

---

# Assignment 11 - Tipe Data Objek (Easy)
Sebutkan dan buat contoh dari tipe data reference (object, array, function).

```js
let obj = { nama: "Vincent" };
let arr = [1, 2, 3];
let fn = function () {};

console.log(typeof obj, typeof arr, typeof fn);
```

**Hasil yang diharapkan:**
```
object object function
```

---

# Assignment 12 - Hoisting var (Easy)
Buktikan konsep hoisting pada `var` dengan memanggil variabel sebelum dideklarasikan.

```js
console.log(pesan); // apa hasilnya?
var pesan = "Halo Sekolah Stack";
console.log(pesan);
```

**Hasil yang diharapkan:**
```
undefined
Halo Sekolah Stack
```

---

# Assignment 13 - Multi Deklarasi (Easy)
Deklarasikan 3 variabel sekaligus dalam satu baris menggunakan `let`.

```js
let kota = "Bekasi", provinsi = "Jawa Barat", negara = "Indonesia";

console.log(kota, provinsi, negara);
```

**Hasil yang diharapkan:**
```
Bekasi Jawa Barat Indonesia
```

---

# Assignment 14 - Scope var, let, const (Medium)
Buat contoh kode yang menunjukkan perbedaan scope antara `var` dan `let` di dalam block `if`.

```js
if (true) {
  var a = "var di dalam block";
  let b = "let di dalam block";
}

console.log(a); // bisa diakses
console.log(b); // error, cek di console
```

**Hasil yang diharapkan:**
```
var di dalam block
ReferenceError: b is not defined
```

---

# Assignment 15 - Temporal Dead Zone (Medium)
Buktikan temporal dead zone dengan mengakses variabel `let` sebelum dideklarasikan.

```js
console.log(skor); // apa hasilnya?
let skor = 100;
```

**Hasil yang diharapkan:**
```
ReferenceError: Cannot access 'skor' before initialization
```

---

# Assignment 16 - Block Scope dalam Loop (Hard)
Buat dua buah loop `for`, satu menggunakan `var` dan satu menggunakan `let`, lalu simpan function di dalam array pada tiap iterasi. Jelaskan mengapa hasil akhirnya berbeda.

```js
let fnVar = [];
for (var i = 0; i < 3; i++) {
  fnVar.push(() => console.log("var:", i));
}
fnVar.forEach((fn) => fn());

let fnLet = [];
for (let j = 0; j < 3; j++) {
  fnLet.push(() => console.log("let:", j));
}
fnLet.forEach((fn) => fn());
```

**Hasil yang diharapkan:**
```
var: 3
var: 3
var: 3
let: 0
let: 1
let: 2
```
