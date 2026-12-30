# Conditional Statement (Percabangan Logika)

## Tujuan Pembelajaran

- Mampu menyusun percabangan `if`, `if...else`, `else if`, dan *nested `if`* dengan urutan kondisi yang benar
- Mampu menggunakan `switch...case` beserta `break` dan `default` untuk pencocokan nilai diskret
- Mampu menggunakan operator *ternary* (`kondisi ? A : B`) secara ringkas dan mudah dibaca
- Mampu menerapkan pola *early return* / *guard clause* agar kode bercabang tetap bersih

## Gambaran & Alur Konsep

Program nyata harus mengambil keputusan berdasarkan data input — mulai dari menentukan kelulusan siswa, menghitung promo Harbolnas, sampai menghitung jumlah hari pada tahun kabisat. JavaScript menyediakan `if/else`, `switch...case`, dan *ternary operator* untuk mengendalikan alur cabang tersebut.

```mermaid
flowchart TD
    IN["Input Nilai"] --> C1{"nilai >= 90?"}
    C1 -- "Ya" --> A["Grade A"]
    C1 -- "Tidak" --> C2{"nilai >= 80?"}
    C2 -- "Ya" --> B["Grade B"]
    C2 -- "Tidak" --> C3{"nilai >= 70?"}
    C3 -- "Ya" --> C["Grade C"]
    C3 -- "Tidak" --> D["Grade D / Tidak Lulus"]
```

## Pembahasan Materi Inti

### 1. `if`, `else if`, `else`, dan Urutan Kondisi Rentang

Pada rantai `if / else if / else`, JavaScript mengevaluasi kondisi **dari atas ke bawah** dan langsung berhenti begitu menemukan cabang pertama yang `true`. Oleh karena itu, untuk pengecekan rentang (seperti nilai ujian atau skala pH), urutkan batas secara konsisten — misalnya dari yang **paling spesifik/tinggi** ke yang lebih rendah:

```js
function cekKategoriNilai(nilai) {
  if (nilai < 0 || nilai > 100) return "Nilai tidak valid";
  if (nilai >= 85) return "Sangat Baik";
  if (nilai >= 70) return "Baik";
  if (nilai >= 55) return "Cukup";
  return "Kurang";
}
```

Contoh khusus: pada pengecekan **Kelipatan 3 dan 5** (pola *FizzBuzz*), kondisi gabungan `n % 3 === 0 && n % 5 === 0` **wajib diletakkan paling atas** sebelum mengecek `n % 3 === 0` atau `n % 5 === 0` secara terpisah!

### 2. Nested `if` vs Guard Clause (Early Return)

*Nested `if`* (percabangan di dalam percabangan) cocok ketika kondisi kedua hanya relevan jika kondisi pertama terpenuhi (misal cek umur dulu, baru cek kepemilikan SIM). Namun hindari bersarang lebih dari 2–3 level agar kode tidak membentuk "piramida miring". Di dalam function, gunakan **guard clause** (validasi kegagalan dulu lalu `return`) agar alur utama tetap rata dan mudah dibaca:

```js
function cekAkses(isLogin, role) {
  if (!isLogin) return "Silakan login terlebih dahulu";
  if (role !== "admin") return "Akses terbatas untuk admin";
  return "Selamat datang di Dashboard Admin";
}
```

### 3. `switch...case`, `break`, dan Grouping Case

Gunakan `switch` ketika membandingkan **satu ekspresi** terhadap beberapa nilai pasti (`===`). Kamu bahkan bisa mengelompokkan beberapa `case` yang punya hasil sama — contoh klasik: menentukan jumlah hari dalam satu bulan:

```js
function jumlahHari(bulan, tahun) {
  const isKabisat = (tahun % 4 === 0 && tahun % 100 !== 0) || tahun % 400 === 0;
  switch (bulan) {
    case 1: case 3: case 5: case 7: case 8: case 10: case 12:
      return 31;
    case 4: case 6: case 9: case 11:
      return 30;
    case 2:
      return isKabisat ? 29 : 28;
    default:
      return "Bulan tidak valid";
  }
}
```

### 4. Ternary Operator (`kondisi ? nilaiTrue : nilaiFalse`)

Operator ternary adalah bentuk ringkas dari `if...else` yang menghasilkan nilai (*expression*), sangat cocok untuk assignment sederhana satu baris:

```js
const umur = 20;
const status = umur >= 17 ? "Dewasa" : "Belum Dewasa";
console.log(status); // "Dewasa"
```

Hindari menumpuk ternary bersarang 3–4 tingkat karena sangat sulit dibaca; kembalilah ke `if / else if` bila cabang lebih dari dua.

## Contoh Implementasi Lengkap

Contoh sistem perhitungan promo belanja Harbolnas yang menggabungkan guard clause, `else if`, logika gabungan, dan ternary:

```js
function hitungPromoHarbolnas(totalBelanja, isMember) {
  if (typeof totalBelanja !== "number" || totalBelanja < 0) {
    return "Total belanja tidak valid";
  }

  let diskonPersen = 0;
  if (totalBelanja >= 500000) {
    diskonPersen = isMember ? 25 : 20;
  } else if (totalBelanja >= 250000) {
    diskonPersen = isMember ? 15 : 10;
  } else if (isMember) {
    diskonPersen = 5;
  }

  const potongan = (totalBelanja * diskonPersen) / 100;
  const totalBayar = totalBelanja - potongan;
  return { totalBelanja, diskonPersen, potongan, totalBayar };
}

console.log(hitungPromoHarbolnas(600000, true));
console.log(hitungPromoHarbolnas(300000, false));
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Lupa menulis `break;` di dalam `switch...case`:**
  *Penyebab:* Tanpa `break;` atau `return`, eksekusi akan meluncur terus ke `case` berikutnya (*fall-through*).
  *Solusi:* Akhiri setiap `case` dengan `break;` (atau `return` jika berada di dalam function), kecuali saat sengaja mengelompokkan beberapa case.
- **Salah urutan cabang pada kondisi bertumpuk (misal FizzBuzz):**
  *Penyebab:* Menaruh `if (n % 3 === 0)` di atas `if (n % 3 === 0 && n % 5 === 0)` membuat angka `15` selalu berhenti di cabang pertama.
  *Solusi:* Selalu letakkan kondisi yang paling spesifik / gabungan di baris paling atas.
- **Salah rumus tahun kabisat (hanya cek `tahun % 4 === 0`):**
  *Penyebab:* Tahun abad seperti `1900` habis dibagi 4 tetapi **bukan** tahun kabisat; hanya kelipatan `400` (seperti `2000`) yang kabisat.
  *Solusi:* Gunakan rumus lengkap: `(tahun % 4 === 0 && tahun % 100 !== 0) || tahun % 400 === 0`.
- **Membuat ternary bersarang terlalu dalam (`a ? b : c ? d : e ? f : g`):**
  *Penyebab:* Membuat logika hampir mustahil dibaca saat debugging.
  *Solusi:* Gunakan ternary hanya untuk 2 pilihan sederhana; gunakan `if / else if` atau `switch` untuk 3+ cabang.

## Checklist Pemahaman

- [ ] Mampu menyusun `if / else if / else` dengan urutan rentang dan kondisi paling spesifik di atas
- [ ] Mampu menulis `switch...case` lengkap dengan `break`, `default`, dan grouping case
- [ ] Mampu memakai operator ternary untuk kondisi dua cabang yang ringkas
- [ ] Mampu memvalidasi input dan menjaga percabangan tetap bersih dengan *guard clause*

---

[← Kembali ke Daftar Lessons](../README.md)
