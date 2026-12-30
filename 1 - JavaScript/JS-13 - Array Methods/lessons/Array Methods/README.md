# Higher-Order Array Methods (map, filter, reduce, find, forEach)

## Tujuan Pembelajaran

- Memahami perbedaan mendasar antara `.forEach()` (side-effect, return `undefined`) dan `.map()` (transformasi, return array baru)
- Mampu menyaring data dengan `.filter()`, mencari elemen dengan `.find()` / `.findIndex()`, dan menggabungkan array dengan `.concat()`
- Mampu merangkai beberapa method sekaligus (*method chaining*, seperti `.filter().map().reduce()`)
- Mampu menggunakan `.reduce()` untuk penjumlahan total maupun pengelompokan (*grouping*) data ke dalam object

## Gambaran & Alur Konsep

Higher-Order Array Methods menggantikan loop `for` yang berulang menjadi alur transformasi data deklaratif yang mudah dibaca: **saring** (`.filter`), **ubah bentuk** (`.map`), **cari** (`.find`), dan **ringkas** (`.reduce`) — semuanya tanpa mengubah array sumber.

```mermaid
flowchart LR
    IN["Array Sumber [1, 2, 3, 4, 5, 6]"] -- ".filter(genap)" --> F["[2, 4, 6]"]
    F -- ".map(x * 10)" --> M["[20, 40, 60]"]
    M -- ".reduce(sum, 0)" --> R["120"]
```

## Pembahasan Materi Inti

### 1. `forEach()` vs `map()` — Perbedaan Paling Krusial

Keduanya menyusuri setiap elemen array, namun tujuannya benar-benar berbeda:
- **`.forEach(fn)`**: hanya menjalankan efek samping (mis. `console.log` atau menyimpan ke DOM) dan **selalu mengembalikan `undefined`**.
- **`.map(fn)`**: mentransformasi setiap elemen dan **mengembalikan array baru** dengan panjang yang sama persis.

```js
const angka = [1, 2, 3];
const hasilForEach = angka.forEach((n) => n * 2); // undefined!
const hasilMap = angka.map((n) => n * 2);         // [2, 4, 6]
```

### 2. `filter()`, `find()`, `findIndex()`, dan `concat()`

- **`.filter(fn)`**: mengembalikan **array baru** berisi *semua* elemen yang lolos kondisi (bisa kosong `[]`).
- **`.find(fn)`**: berhenti seketika dan mengembalikan **1 elemen pertama** yang cocok (atau `undefined` jika tidak ada).
- **`.findIndex(fn)`**: mengembalikan **indeks** elemen pertama yang cocok (atau `-1` jika tidak ditemukan).
- **`.concat(arr2)`**: menggabungkan dua atau lebih array menjadi array baru tanpa memutasi array asal.

### 3. Method Chaining (`filter` + `map`)

Karena `.filter()` dan `.map()` keduanya mengembalikan array baru, kita dapat menyambungkannya secara berurutan seperti pipa pemrosesan data (*pipeline*):

```js
const angka = [1, 2, 3, 4, 5, 6];
const genapKaliDua = angka
  .filter((n) => n % 2 === 0)
  .map((n) => n * 2);
console.log(genapKaliDua); // [4, 8, 12]
```

### 4. Menguasai `.reduce()` untuk Total dan Grouping

`.reduce((accumulator, current) => ..., initialValue)` adalah method paling fleksibel karena bisa menghasilkan nilai tunggal (`number`, `string`), array baru, maupun object hasil pengelompokan:

```js
// 1. Menjumlahkan angka
const total = [10, 20, 30].reduce((acc, n) => acc + n, 0); // 60

// 2. Grouping array of objects berdasarkan kategori
const grup = items.reduce((acc, item) => {
  const key = item.kategori;
  if (!acc[key]) acc[key] = [];
  acc[key].push(item);
  return acc;
}, {});
```

## Contoh Implementasi Lengkap

Contoh pemrosesan data pesanan restoran yang menggabungkan `concat`, `filter`, `map`, `find`, `findIndex`, dan `reduce` dalam satu alur bersih:

```js
const orderPagi = [
  { id: 1, menu: "Kopi", kategori: "minuman", harga: 20000, status: "selesai" },
  { id: 2, menu: "Roti", kategori: "makanan", harga: 15000, status: "batal" },
];
const orderSiang = [
  { id: 3, menu: "Matcha", kategori: "minuman", harga: 28000, status: "selesai" },
  { id: 4, menu: "Nasi Goreng", kategori: "makanan", harga: 35000, status: "selesai" },
];

const semuaOrder = orderPagi.concat(orderSiang);
const orderValid = semuaOrder.filter((o) => o.status === "selesai");

const daftarMenuValid = orderValid.map((o) => `${o.menu} (Rp${o.harga})`);
const totalOmzet = orderValid.reduce((sum, o) => sum + o.harga, 0);
const omzetPerKategori = orderValid.reduce((acc, o) => {
  acc[o.kategori] = (acc[o.kategori] || 0) + o.harga;
  return acc;
}, {});

console.log("Menu terjual:", daftarMenuValid);
console.log("Total omzet :", totalOmzet);
console.log("Per kategori:", omzetPerKategori);
console.log("Cari id 3   :", semuaOrder.find((o) => o.id === 3)?.menu);
console.log("Index id 3  :", semuaOrder.findIndex((o) => o.id === 3));
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Menggunakan `.map()` hanya untuk `console.log()` tanpa memakai array hasilnya:**
  *Penyebab:* Menciptakan array `[undefined, undefined, ...]` yang terbuang percuma dan membingungkan pembaca kode.
  *Solusi:* Gunakan `.forEach()` untuk efek samping murni, dan `.map()` hanya saat kamu butuh array hasil transformasi.
- **Lupa memberi `initialValue` pada `.reduce()`:**
  *Penyebab:* Jika array kosong (`[]`), `.reduce(fn)` tanpa nilai awal langsung melempar `TypeError: Reduce of empty array with no initial value`!
  *Solusi:* Selalu sertakan argumen kedua `initialValue` (`0`, `[]`, atau `{}`).
- **Mencoba memakai `break` atau `continue` di dalam `.forEach()`:**
  *Penyebab:* `.forEach()` menerima callback function, sehingga `break` tidak sah (`SyntaxError`) dan `return` hanya berlaku seperti `continue`.
  *Solusi:* Gunakan `for...of`, `.find()`, atau `.some()` bila butuh berhenti lebih awal.
- **Mengira `.find()` mengembalikan array seperti `.filter()`:**
  *Penyebab:* Memanggil `hasilFind.length` akan error jika hasil `.find()` berupa object tunggal atau `undefined`.
  *Solusi:* Ingat: `.filter()` → selalu **Array**; `.find()` → **1 Item atau `undefined`**.

## Checklist Pemahaman

- [ ] Memahami perbedaan `.forEach()` (return `undefined`) vs `.map()` (return array baru)
- [ ] Mampu memilih dengan tepat antara `.filter()`, `.find()`, `.findIndex()`, dan `.concat()`
- [ ] Mampu merangkai `.filter()` dan `.map()` secara berurutan (*method chaining*)
- [ ] Mampu menggunakan `.reduce()` lengkap dengan `initialValue` untuk penjumlahan dan grouping

---

[← Kembali ke Daftar Lessons](../README.md)
