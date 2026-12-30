# Assignment 6 - Tuple dengan Optional Element

## Gambaran Tugas

Tidak semua data dalam tuple selalu terisi lengkap — misalnya profil pengguna mungkin belum memiliki alamat email. TypeScript mengizinkan elemen opsional di akhir tuple menggunakan tanda `?`, seperti `[string, number, string?]`.

## Persiapan & File Kerja

- Buat file `tuple-optional.ts`.
- Validasi dengan `npx tsc tuple-optional.ts --noEmit` dan jalankan dengan `npx tsx tuple-optional.ts`.

## Spesifikasi & Aturan

- Definisikan tipe tuple `[string, number, string?]` (boleh pakai `type DataUser = [string, number, string?];` agar tidak menulis ulang).
- Buat variabel `user1` tanpa email: `["Vincent", 25]`.
- Buat variabel `user2` lengkap dengan email: `["Budi", 22, "budi@email.com"]`.
- Cetak `user1` dan `user2` masing-masing pada baris terpisah.

## Langkah Pengerjaan

1. Buat file `tuple-optional.ts`.
2. Deklarasikan tipe tuple `[string, number, string?]`.
3. Buat `const user1: [string, number, string?] = ["Vincent", 25];`.
4. Buat `const user2: [string, number, string?] = ["Budi", 22, "budi@email.com"];`.
5. Cetak keduanya dengan `console.log(user1)` dan `console.log(user2)`, lalu validasi dan jalankan.

## Hasil yang Diharapkan

Output di terminal:

```text
[ 'Vincent', 25 ]
[ 'Budi', 22, 'budi@email.com' ]
```

### Hal yang Perlu Diperhatikan

- Elemen opsional (`string?`) tidak boleh diikuti elemen wajib di belakangnya — seluruh elemen opsional harus berada di posisi akhir tuple.

## Checklist Pengumpulan

- [ ] Tuple memakai elemen ketiga opsional `string?`.
- [ ] Kedua variabel (2 elemen dan 3 elemen) lolos `tsc --noEmit`.
- [ ] Output mencetak kedua tuple sesuai ekspektasi.

---

[← Kembali ke Daftar Assignment](../README.md)
