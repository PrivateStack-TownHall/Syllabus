# Assignment 4 - Arrow Function dengan Tipe

## Gambaran Tugas

Arrow function sangat lazim dipakai pada JavaScript modern, React, dan callback array. Di TypeScript, penulisan anotasi tipe pada arrow function mengikuti pola `const nama = (param: Tipe): ReturnTipe => ...`.

## Persiapan & File Kerja

- Buat file `arrow-fn.ts`.
- Validasi dengan `npx tsc arrow-fn.ts --strict --noEmit` dan jalankan dengan `npx tsx arrow-fn.ts`.

## Spesifikasi & Aturan

- Konversikan function biasa pada starter code di bawah menjadi arrow function `const kali`.
- Beri anotasi tipe `: number` pada parameter `a`, `b`, dan return value-nya.
- Panggil `kali(4, 5)` dan cetak hasilnya (`20`).

**Function Biasa (untuk diubah menjadi Arrow Function):**

```ts
function kali(a: number, b: number): number {
  return a * b;
}

console.log(kali(4, 5));
```

## Langkah Pengerjaan

1. Buat file `arrow-fn.ts`.
2. Ubah deklarasi `function kali(...)` menjadi `const kali = (a: number, b: number): number => a * b;`.
3. Panggil `console.log(kali(4, 5));`.
4. Validasi dengan `npx tsc arrow-fn.ts --strict --noEmit` lalu jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
20
```

## Checklist Pengumpulan

- [ ] Function ditulis menggunakan syntax arrow function (`=>`).
- [ ] Parameter dan return type bertipe `number`.
- [ ] Output menampilkan `20` tanpa error kompilasi.

---

[← Kembali ke Daftar Assignment](../README.md)
