# Function, Parameter, Return Value, dan Closure

## Tujuan Pembelajaran

- Mampu menulis *Function Declaration*, *Function Expression*, dan *Arrow Function* serta memahami perbedaan hoisting-nya
- Memahami perbedaan **parameter** vs **argument**, *default parameter*, dan *rest parameter* (`...args`)
- Memahami perbedaan mencetak dengan `console.log()` vs mengembalikan nilai dengan `return`
- Memahami konsep *lexical scope* dan **Closure** (seperti pola *Closure Counter*)

## Gambaran & Alur Konsep

Function membungkus sepotong logika yang dapat dipanggil berulang kali dengan input berbeda (*DRY: Don't Repeat Yourself*). Di JavaScript, function adalah *first-class citizen* — bisa disimpan di variabel, dikirim sebagai argumen, dan dikembalikan dari function lain untuk membentuk **Closure**.

```mermaid
flowchart LR
    ARG["Arguments (Input)"] --> FN["Function (Parameters)"]
    FN --> BODY["Proses Logika / State Closure"]
    BODY --> RET["return Value (Output yang Bisa Dipakai Ulang)"]
```

## Pembahasan Materi Inti

### 1. 3 Cara Menulis Function & Perbedaan Hoisting-nya

JavaScript memiliki tiga bentuk penulisan function yang umum dipakai:
- **Function Declaration** (`function tambah(a, b) { ... }`): **di-hoist penuh**, sehingga bisa dipanggil di baris atas sebelum deklarasinya.
- **Function Expression** (`const tambah = function(a, b) { ... }`): disimpan ke variabel; **tidak bisa** dipanggil sebelum baris deklarasi.
- **Arrow Function** (`const tambah = (a, b) => a + b;`): sintaks ringkas ES6 dengan *implicit return* bila hanya 1 ekspresi tanpa kurung kurawal `{}`.

```js
function jumlah(a, b) { return a + b; }          // Declaration
const kurang = function (a, b) { return a - b; }; // Expression
const kali = (a, b) => a * b;                     // Arrow Function
```

### 2. Parameter, Argument, Default Parameter, dan Rest Parameter

**Parameter** adalah nama variabel pada definisi function, sedangkan **argument** adalah nilai nyata yang dikirim saat function dipanggil.
- **Default parameter** (`nama = "Tamu"`): memberi nilai cadangan bila argumen tidak dikirim atau bernilai `undefined`.
- **Rest parameter** (`...angka`): mengumpulkan sisa argumen yang jumlahnya bebas ke dalam satu array sungguhan.

```js
function sapa(nama = "Peserta") {
  return `Halo, ${nama}!`;
}

function jumlahSemua(...angka) {
  return angka.reduce((total, n) => total + n, 0);
}
console.log(jumlahSemua(1, 2, 3, 4)); // 10
```

### 3. Kenapa `return` Lebih Penting daripada `console.log` di Dalam Function?

`console.log()` hanya menampilkan teks ke layar terminal dan membuat function mengembalikan `undefined`. Dengan **`return`**, hasil function bisa disimpan ke variabel, dikirim ke function lain, atau diuji dengan unit test secara otomatis.

Selain itu, `return` langsung mengakhiri eksekusi function — kode apa pun di bawah baris `return` yang sudah terpanggil tidak akan dijalankan.

### 4. Memahami Closure (State Privat di Dalam Function)

**Closure** terjadi ketika sebuah *inner function* tetap "mengingat" variabel milik *outer function*-nya meskipun *outer function* tersebut sudah selesai dijalankan. Ini adalah cara klasik membuat variabel privat (`count`) yang tidak bisa dimodifikasi sembarangan dari luar:

```js
function buatCounter() {
  let count = 0; // privat di dalam closure!
  return function () {
    count += 1;
    return count;
  };
}

const counterA = buatCounter();
console.log(counterA()); // 1
console.log(counterA()); // 2
```

## Contoh Implementasi Lengkap

Contoh modul helper string & counter yang menggabungkan arrow function, default/rest parameter, return value, dan closure:

```js
// 1. Function declaration dengan validasi & return value
function balikUrutanKata(kalimat = "") {
  if (typeof kalimat !== "string" || !kalimat.trim()) return "";
  return kalimat.trim().split(/\s+/).reverse().join(" ");
}

// 2. Arrow function dengan rest parameter
const hitungRataRata = (...nilai) => {
  if (nilai.length === 0) return 0;
  const total = nilai.reduce((sum, n) => sum + n, 0);
  return total / nilai.length;
};

// 3. Closure counter dengan nilai awal default
function createCounter(awal = 0) {
  let nilai = awal;
  return {
    increment: () => ++nilai,
    reset: () => { nilai = awal; return nilai; },
  };
}

console.log(balikUrutanKata("Belajar JavaScript itu seru")); // "seru itu JavaScript Belajar"
console.log("Rata-rata:", hitungRataRata(80, 90, 100));       // 90
const c = createCounter(10);
console.log(c.increment(), c.increment(), c.reset());         // 11 12 10
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Lupa menulis `return` pada arrow function yang memakai kurung kurawal `{}`:**
  *Penyebab:* `const tambah = (a, b) => { a + b; }` mengembalikan `undefined`, bukan hasil penjumlahan.
  *Solusi:* Hapus kurung kurawal (`(a, b) => a + b`) untuk implicit return, atau tulis eksplisit `return a + b;` di dalam `{}`.
- **Mengembalikan object literal di arrow function tanpa tanda kurung `()`:**
  *Penyebab:* `const buatUser = (nama) => { nama };` menganggap `{}` sebagai blok body function, bukan object.
  *Solusi:* Bungkus object dengan tanda kurung: `const buatUser = (nama) => ({ nama });`.
- **Memanggil function expression sebelum baris deklarasinya:**
  *Penyebab:* `const fn = function() {}` mengikuti aturan TDZ `const`, sehingga tidak bisa dipanggil sebelum didefinisikan.
  *Solusi:* Deklarasikan function expression / arrow function sebelum memanggilnya.
- **Menempatkan rest parameter di depan parameter lain (`(...a, b)`):**
  *Penyebab:* Menimbulkan `SyntaxError: Rest parameter must be last formal parameter`.
  *Solusi:* Selalu letakkan rest parameter di posisi paling akhir: `(b, ...a)`.

## Checklist Pemahaman

- [ ] Mampu membedakan Function Declaration, Function Expression, dan Arrow Function
- [ ] Mampu menggunakan default parameter dan rest parameter (`...args`) dengan benar
- [ ] Selalu mengembalikan hasil dengan `return` agar function reusable dan mudah dites
- [ ] Memahami bagaimana *Closure* mempertahankan variabel privat antar pemanggilan function

---

[← Kembali ke Daftar Lessons](../README.md)
