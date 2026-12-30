# Assignment 5 - Static Property dan Method

## Gambaran Tugas

Properti dan method biasa dimiliki oleh masing-masing instance (`this.nama`), sedangkan anggota `static` dimiliki langsung oleh **class itu sendiri** dan dipakai bersama oleh seluruh instance — sangat ideal untuk counter global atau fungsi utilitas.

## Persiapan & File Kerja

- Buat file `class-static.ts`.
- Validasi dengan `npx tsc class-static.ts --strict --noEmit` dan jalankan dengan `npx tsx class-static.ts`.

## Spesifikasi & Aturan

- Buat `class Counter` (atau `class User`) dengan `private static jumlah: number = 0;` (atau `static jumlah: number = 0;`).
- Di dalam `constructor`, naikkan nilainya setiap kali object baru dibuat: `Counter.jumlah++;`.
- Tambahkan static method `static getJumlah(): number` yang mengembalikan `Counter.jumlah`.
- Buat 2 instance object baru (misalnya `new Counter(); new Counter();`), lalu cetak `Counter.getJumlah()`.

## Langkah Pengerjaan

1. Buat file `class-static.ts`.
2. Definisikan `class User` (atau `Counter`) dengan `private static jumlah = 0;`.
3. Di dalam `constructor`, tambahkan `User.jumlah++;`.
4. Tambahkan `static getJumlah(): number { return User.jumlah; }`.
5. Buat dua instance `new User()` dan cetak `console.log(User.getJumlah());`.

## Hasil yang Diharapkan

Output di terminal:

```text
2
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Perhatikan cara pemanggilannya: static property/method diakses lewat **nama class** (`User.getJumlah()`), bukan lewat variabel instance (`user1.getJumlah()` akan error `TS2576`).

## Checklist Pengumpulan

- [ ] Memiliki `static` property untuk menghitung total instance yang dibuat.
- [ ] Memiliki `static` method untuk membaca jumlah instance.
- [ ] Setelah membuat 2 instance, `console.log` mencetak `2` dan lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
