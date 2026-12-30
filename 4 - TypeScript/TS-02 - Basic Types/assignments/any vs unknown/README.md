# Assignment 6 - any vs unknown

## Gambaran Tugas

Saat menerima data dari luar sistem seperti hasil `JSON.parse(...)`, kita tidak bisa langsung yakin atas bentuk datanya. Latihan ini membandingkan perlakuan tipe `any` (yang langsung mengizinkan akses properti tanpa pengecekan) dengan `unknown` (yang mewajibkan validasi bentuk data terlebih dahulu).

## Persiapan & File Kerja

- Buat file `json-any-unknown.ts`.
- Validasi dengan `npx tsc json-any-unknown.ts --strict --noEmit` dan jalankan dengan `npx tsx json-any-unknown.ts`.

## Spesifikasi & Aturan

- Siapkan string JSON: `const rawJson = '{"nama":"Vincent"}';`.
- Parse pertama ke variabel bertipe `any`: `const dataAny: any = JSON.parse(rawJson);`, lalu cetak `dataAny.nama`.
- Parse kedua ke variabel bertipe `unknown`: `const dataUnknown: unknown = JSON.parse(rawJson);`.
- Sebelum mengakses properti `nama` pada `dataUnknown`, lakukan pengecekan (*type narrowing*) untuk memastikan `dataUnknown` adalah object tidak `null`, memiliki key `"nama"`, dan bertipe `string` (`typeof ... === "string"`), lalu cetak nilainya.

**Contoh Pola Type Guard untuk unknown:**

```ts
const rawJson = '{"nama":"Vincent"}';

const dataAny: any = JSON.parse(rawJson);
console.log(dataAny.nama);

const dataUnknown: unknown = JSON.parse(rawJson);
// Lakukan narrowing: cek typeof === "object", !== null, "nama" in dataUnknown
```

## Langkah Pengerjaan

1. Buat file `json-any-unknown.ts` dan definisikan `rawJson`.
2. Parse `rawJson` ke `dataAny: any` dan tampilkan `dataAny.nama`.
3. Parse `rawJson` ke `dataUnknown: unknown`.
4. Tulis pengecekan `if (typeof dataUnknown === "object" && dataUnknown !== null && "nama" in dataUnknown)` lalu pastikan `(dataUnknown as { nama: unknown }).nama` bertipe `string` sebelum mencetaknya dengan `console.log`.
5. Validasi dengan `npx tsc json-any-unknown.ts --strict --noEmit` dan jalankan kode.

## Hasil yang Diharapkan

Output di terminal (baris 1 dari `dataAny`, baris 2 dari `dataUnknown` yang sudah divalidasi):

```text
Vincent
Vincent
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Jika `rawJson` suatu saat berubah menjadi `"null"` atau `"{}"`, kode `dataAny.nama.toUpperCase()` akan crash saat runtime, sedangkan kode `unknown` yang dijaga *type guard* tetap aman dan tidak melempar `TypeError`.

## Checklist Pengumpulan

- [ ] Menggunakan `JSON.parse` pada kedua contoh (`any` dan `unknown`).
- [ ] Akses properti pada `dataUnknown` dilindungi pengecekan runtime (type narrowing).
- [ ] Lolos `tsc --strict --noEmit` dan mencetak `Vincent` dua kali.

---

[← Kembali ke Daftar Assignment](../README.md)
