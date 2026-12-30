# Looping (Perulangan & Pola Nested Loop)

## Tujuan Pembelajaran

- Mampu memilih dan menulis perulangan `for`, `while`, dan `do...while` sesuai kebutuhan masalah
- Mampu mengontrol alur perulangan menggunakan `break` dan `continue`
- Memahami *block scope* variabel `let` vs `var` di dalam loop
- Mampu merancang *nested loop* untuk pola 2D (kotak, segitiga bintang, piramida angka) dan algoritma numerik (prima, faktor, akumulasi)

## Gambaran & Alur Konsep

Perulangan (*looping*) memungkinkan komputer mengulangi instruksi ratusan hingga jutaan kali secara otomatis. Menguasai pola akumulator, `break`/`continue`, dan *nested loop* (baris × kolom) adalah fondasi penting sebelum bekerja dengan array dan algoritma.

```mermaid
flowchart TD
    INIT["Inisialisasi (let i = 1)"] --> COND{"Kondisi (i <= n)?"}
    COND -- "True" --> BODY["Jalankan Body Loop"]
    BODY --> CTRL{"break / continue?"}
    CTRL -- "break" --> DONE["Keluar Loop"]
    CTRL -- "continue / selesai" --> UPD["Update (i++)"]
    UPD --> COND
    COND -- "False" --> DONE
```

## Pembahasan Materi Inti

### 1. Memilih `for`, `while`, atau `do...while`

- **`for`**: gunakan ketika **jumlah iterasi sudah diketahui** (misalnya 1 sampai 20, atau menyusuri indeks array).
- **`while`**: gunakan ketika perulangan terus berjalan **selama kondisi masih benar** dan jumlah langkahnya belum pasti (mengecek kondisi *sebelum* masuk body).
- **`do...while`**: mirip `while`, namun menjamin body loop dijalankan **minimal 1 kali** karena kondisi baru diperiksa di akhir.

```js
// Akumulasi total 1 hingga N
let total = 0;
for (let i = 1; i <= 5; i++) {
  total += i;
}
console.log(total); // 15
```

### 2. Kontrol Alur dengan `break` dan `continue`

- **`break`**: langsung **menghentikan seluruh perulangan** dan keluar dari loop (misalnya berhenti saat menemukan pembagi pertama pada pengecekan bilangan prima).
- **`continue`**: **melewati sisa kode pada iterasi saat ini** lalu langsung melompat ke iterasi berikutnya (misalnya melewati angka kelipatan 3).

```js
for (let i = 1; i <= 10; i++) {
  if (i % 2 === 0) continue; // lewati bilangan genap
  if (i > 7) break;          // hentikan loop setelah 7
  console.log(i);            // 1, 3, 5, 7
}
```

### 3. Nested Loop untuk Pola 2D (Kotak, Segitiga, Piramida)

Pada *nested loop*, **loop luar (`i`)** mengendalikan baris, dan **loop dalam (`j`)** membangun isi kolom pada baris tersebut dalam sebuah variabel string `let baris = ""` sebelum dicetak sekali per baris:

```js
// Segitiga siku-siku 5 baris
for (let i = 1; i <= 5; i++) {
  let baris = "";
  for (let j = 1; j <= i; j++) {
    baris += "*";
  }
  console.log(baris);
}
```

### 4. Block Scope dalam Loop (`let` vs `var`) & Algoritma Prima

Menggunakan `let i = 0` pada `for` membuat **salinan variabel `i` baru di setiap iterasi** (block-scoped), sehingga aman dipakai bersama callback asinkron (`setTimeout`). Sebaliknya, `var i = 0` berbagi satu variabel yang sama di seluruh iterasi.

Sementara untuk mengecek bilangan prima `n > 1`, cukup uji pembagi dari `2` hingga `Math.sqrt(n)` — jika ada satu saja yang membagi habis (`n % i === 0`), langsung set `isPrima = false` dan `break;`.

## Contoh Implementasi Lengkap

Contoh program yang memadukan pencarian faktor bilangan, cek bilangan prima dengan `break`, dan pencetakan piramida angka memakai nested loop:

```js
function cekPrima(n) {
  if (n < 2) return false;
  for (let i = 2; i <= Math.sqrt(n); i++) {
    if (n % i === 0) return false;
  }
  return true;
}

function cariFaktor(n) {
  const faktor = [];
  for (let i = 1; i <= n; i++) {
    if (n % i === 0) faktor.push(i);
  }
  return faktor;
}

console.log("Prima 17?", cekPrima(17));     // true
console.log("Faktor 12:", cariFaktor(12));  // [1, 2, 3, 4, 6, 12]

// Piramida angka 4 baris
const tinggi = 4;
for (let i = 1; i <= tinggi; i++) {
  let baris = " ".repeat(tinggi - i);
  for (let j = 1; j <= i; j++) {
    baris += j + (j < i ? " " : "");
  }
  console.log(baris);
}
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Infinite Loop (perulangan tidak pernah berhenti):**
  *Penyebab:* Kondisi loop selalu `true` karena lupa memperbarui counter (`i++`) di dalam `while` atau salah arah tanda (`i >= 0` padahal `i++`).
  *Solusi:* Pastikan setiap jalur di dalam `while` menggerakkan variabel menuju kondisi berhenti (tekan `Ctrl+C` di terminal jika terlanjur infinite loop).
- **Off-by-one Error (`<` vs `<=`):**
  *Penyebab:* Menulis `for (let i = 1; i < 10; i++)` saat soal meminta angka `1` hingga `10` (angka `10` tertinggal).
  *Solusi:* Cek nilai pertama dan nilai terakhir iterasi: gunakan `<=` untuk batas atas inklusif (`1..10`) dan `<` untuk indeks array (`0..arr.length - 1`).
- **Meletakkan `let baris = ""` di luar loop luar saat membuat pola bintang:**
  *Penyebab:* Bintang dari baris sebelumnya terus menumpuk ke baris berikutnya sehingga polanya rusak.
  *Solusi:* Selalu deklarasikan `let baris = ""` **di dalam** loop luar agar di-reset tiap baris baru.
- **Memakai `var i` pada loop yang berisi `setTimeout`:**
  *Penyebab:* Semua callback mencetak nilai akhir `i` yang sama (mis. `3, 3, 3`) karena `var` bukan block-scoped.
  *Solusi:* Selalu gunakan `let i` pada header `for (let i = 0; ...)`.

## Checklist Pemahaman

- [ ] Mampu memilih antara `for`, `while`, dan `do...while` secara tepat
- [ ] Mampu mengendalikan iterasi menggunakan `break` dan `continue`
- [ ] Memahami perbedaan perilaku `let` dan `var` di dalam block scope perulangan
- [ ] Mampu menyusun nested loop untuk pola 2D serta algoritma numerik (prima, faktor, total akumulasi)

---

[← Kembali ke Daftar Lessons](../README.md)
