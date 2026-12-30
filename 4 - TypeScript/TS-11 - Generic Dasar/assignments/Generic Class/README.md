# Assignment 6 - Generic Class

## Gambaran Tugas

Struktur data seperti *Stack* (LIFO: Last-In, First-Out) tidak peduli apakah ia menyimpan angka, string, atau object. Dengan membuat `class Stack<T>`, satu implementasi class bisa dipakai ulang untuk semua tipe data dengan jaminan tipe penuh.

## Persiapan & File Kerja

- Buat file `generic-stack.ts`.
- Validasi dengan `npx tsc generic-stack.ts --strict --noEmit` dan jalankan dengan `npx tsx generic-stack.ts`.

## Spesifikasi & Aturan

- Buat `class Stack<T>` dengan penyimpanan internal `private items: T[] = [];`.
- Tambahkan method `push(item: T): void` yang memasukkan `item` ke akhir `this.items`.
- Tambahkan method `pop(): T | undefined` yang mengeluarkan dan mengembalikan elemen terakhir dari `this.items`.
- Buat instance `const stackAngka = new Stack<number>();`, lakukan `stackAngka.push(1);`, `stackAngka.push(2);`, lalu cetak hasil `stackAngka.pop()` (harus mencetak `2`).

## Langkah Pengerjaan

1. Buat file `generic-stack.ts`.
2. Definisikan `class Stack<T>` dengan `private items: T[] = [];`.
3. Implementasikan `push(item: T): void { this.items.push(item); }` dan `pop(): T | undefined { return this.items.pop(); }`.
4. Instansiasi `const stackAngka = new Stack<number>();`, push `1` dan `2`, lalu cetak `console.log(stackAngka.pop());`.
5. Validasi dengan `--strict --noEmit` dan jalankan program.

## Hasil yang Diharapkan

Output di terminal:

```text
2
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba lakukan `stackAngka.push("tiga")` sementara — TypeScript langsung menolak karena instance `stackAngka` sudah dikunci sebagai `Stack<number>`.

## Checklist Pengumpulan

- [ ] Class `Stack<T>` menyimpan `private items: T[]` dan menyediakan method `push` serta `pop`.
- [ ] Instance `Stack<number>` mengeluarkan elemen terakhir (`2`) sesuai aturan LIFO.
- [ ] Lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
