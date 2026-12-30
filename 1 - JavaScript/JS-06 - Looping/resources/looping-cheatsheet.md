# Cheatsheet — Looping (Perulangan)

## 1. Perbandingan 3 Jenis Loop Dasar

| Jenis Loop | Kapan Dicek | Minimal Eksekusi | Kapan Dipilih |
| --- | --- | --- | --- |
| `for (init; cond; step)` | Di awal | 0 kali | Jumlah iterasi diketahui (`1..N`, indeks array) |
| `while (cond)` | Di awal | 0 kali | Jumlah iterasi dinamis tergantung kondisi |
| `do { ... } while (cond)` | Di akhir | **1 kali** | Perlu jalan minimal sekali sebelum cek ulang |

---

## 2. Pola Akumulator & Filtering dalam Loop

```js
// Total 1..N
let total = 0;
for (let i = 1; i <= n; i++) total += i;

// Total kelipatan 3 atau 5 di bawah N
let sum = 0;
for (let i = 1; i <= n; i++) {
  if (i % 3 === 0 || i % 5 === 0) sum += i;
}

// Mencari nilai maksimum dari beberapa angka
let maks = angka[0];
for (let i = 1; i < angka.length; i++) {
  if (angka[i] > maks) maks = angka[i];
}
```

---

## 3. Resep Cepat Pola Nested Loop (`n = 5`)

```js
// 1. Kotak n x n
for (let i = 0; i < n; i++) {
  let baris = "";
  for (let j = 0; j < n; j++) baris += "* ";
  console.log(baris.trim());
}

// 2. Segitiga siku-siku naik
for (let i = 1; i <= n; i++) {
  let baris = "";
  for (let j = 1; j <= i; j++) baris += "*";
  console.log(baris);
}

// 3. Segitiga siku-siku terbalik
for (let i = n; i >= 1; i--) {
  let baris = "";
  for (let j = 1; j <= i; j++) baris += "*";
  console.log(baris);
}
```

---

## 4. `break` vs `continue`

| Keyword | Efek pada Loop | Contoh Penggunaan |
| --- | --- | --- |
| `break` | Keluar total dari loop saat ini | Berhenti begitu target ditemukan / pembagi prima ketemu |
| `continue` | Lompat ke iterasi berikutnya (abaikan sisa body) | Lewati angka genap atau data kosong |

---

## 5. `let` vs `var` pada Loop Async

```js
// Dengan var -> mencetak: 3, 3, 3 (BUG!)
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log("var:", i), 10);
}

// Dengan let -> mencetak: 0, 1, 2 (BENAR!)
for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log("let:", j), 10);
}
```

---

## 6. Tips Anti-Bug Looping

1. Selalu cek 3 elemen: **nilai awal**, **kondisi berhenti**, dan **perubahan counter**.
2. Untuk `while` yang memakai `continue`, pastikan `i++` tetap dieksekusi **sebelum** `continue` agar tidak infinite loop.
3. Tekan `Ctrl+C` di terminal jika program macet karena infinite loop.

---

[← Kembali ke Daftar Resources](./README.md)
