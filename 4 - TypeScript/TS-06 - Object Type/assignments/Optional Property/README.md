# Assignment 2 - Optional Property

## Gambaran Tugas

Tidak semua properti pada sebuah object selalu tersedia — misalnya pengguna mendaftar tanpa mengisi email. Tambahkan tanda `?` setelah nama properti (`email?: string`) agar properti tersebut boleh tidak diisi saat membuat object.

## Persiapan & File Kerja

- Buat file `object-optional.ts`.
- Validasi dengan `npx tsc object-optional.ts --strict --noEmit` dan jalankan dengan `npx tsx object-optional.ts`.

## Spesifikasi & Aturan

- Deklarasikan variabel `user` bertipe `{ nama: string; email?: string }`.
- Isi object **tanpa** menyertakan properti `email`: `{ nama: "Vincent" }`.
- Cetak `user` menggunakan `console.log(user)`.

## Langkah Pengerjaan

1. Buat file `object-optional.ts`.
2. Tulis `const user: { nama: string; email?: string } = { nama: "Vincent" };`.
3. Cetak `console.log(user);`.
4. Validasi dengan `npx tsc object-optional.ts --strict --noEmit` lalu jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
{ nama: 'Vincent' }
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Saat kamu membaca `user.email`, tipenya adalah `string | undefined`. Jadi kalau ingin memanggil method string seperti `.toLowerCase()`, kamu perlu menggunakan optional chaining `user.email?.toLowerCase()` atau pengecekan `if (user.email)`.

## Checklist Pengumpulan

- [ ] Properti `email` ditandai opsional menggunakan `?`.
- [ ] Object dibuat tanpa mengisi `email` dan tetap lolos `tsc --strict --noEmit`.
- [ ] Output menampilkan `{ nama: 'Vincent' }`.

---

[← Kembali ke Daftar Assignment](../README.md)
