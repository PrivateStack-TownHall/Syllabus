# Assignment 4 - Literal Type

## Gambaran Tugas

Kadang tipe `string` terlalu luas — misalnya ukuran baju hanya boleh `"small"`, `"medium"`, atau `"large"`, bukan teks sembarangan seperti `"extra-large"`. Dengan *literal type*, kamu membatasi variabel agar hanya menerima daftar nilai spesifik tersebut.

## Persiapan & File Kerja

- Buat file `literal-type.ts`.
- Validasi dengan `npx tsc literal-type.ts --noEmit` dan jalankan dengan `npx tsx literal-type.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `ukuran` dengan tipe `"small" | "medium" | "large"`.
- Isi dengan nilai valid `"medium"` dan cetak dengan `console.log(ukuran)`.
- Uji compile error dengan mencoba `ukuran = "extra-large";` lalu jalankan `npx tsc literal-type.ts --noEmit` untuk memverifikasi munculnya error `TS2322`.
- Setelah memastikan error muncul, jadikan baris salah tersebut komentar dokumentasi agar program tetap bisa dijalankan dan mencetak `medium`.

## Langkah Pengerjaan

1. Buat file `literal-type.ts`.
2. Tulis `let ukuran: "small" | "medium" | "large" = "medium";` dan `console.log(ukuran);`.
3. Tambahkan baris uji `ukuran = "extra-large";` lalu jalankan `npx tsc literal-type.ts --noEmit`.
4. Verifikasi pesan error `TS2322` yang menyebutkan bahwa `"extra-large"` tidak bisa dimasukkan ke tipe `"small" | "medium" | "large"`.
5. Komentari baris uji error tersebut, lalu jalankan `npx tsx literal-type.ts` untuk melihat output `medium`.

## Hasil yang Diharapkan

Output saat valid (baris 1) dan pesan error compiler saat diisi nilai di luar pilihan (baris 2):

```text
medium
error TS2322: Type '"extra-large"' is not assignable to type '"small" | "medium" | "large"'.
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Literal type sangat membantu mencegah typo! Di VS Code, saat mengetik `ukuran = ""`, tekan `Ctrl+Space` untuk melihat daftar pilihan otomatis (`small`, `medium`, `large`).

## Checklist Pengumpulan

- [ ] Variabel `ukuran` dibatasi dengan literal union `"small" | "medium" | "large"`.
- [ ] Berhasil mereproduksi error `TS2322` saat mengisi `"extra-large"`.
- [ ] Program mencetak `medium` ketika dijalankan dalam kondisi valid.

---

[← Kembali ke Daftar Assignment](../README.md)
