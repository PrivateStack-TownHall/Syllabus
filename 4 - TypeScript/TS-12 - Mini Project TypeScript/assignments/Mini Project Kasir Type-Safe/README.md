# Assignment 8 - Mini Project Kasir Type-Safe

## Gambaran Tugas

Mini project puncak ini menggabungkan seluruh konsep utama TypeScript yang telah kamu pelajari — `enum`, `interface`, `class`, access modifier `private`, method bertipe, dan array of objects — untuk membangun aplikasi kasir sederhana yang sepenuhnya type-safe mulai dari input item sampai pencetakan struk belanja.

## Persiapan & File Kerja

- Buat file `kasir-app.ts` (atau pecah ke folder proyek `mini-project-kasir/` dengan `tsconfig.json` dan file utama `src/index.ts`).
- Validasi dengan `npx tsc kasir-app.ts --strict --noEmit` dan jalankan dengan `npx tsx kasir-app.ts`.

## Spesifikasi & Aturan

- Buat `enum TipeDiskon` (atau `enum KategoriMember`) untuk menentukan besaran diskon secara type-safe, misalnya:
  - `enum TipeDiskon { TanpaDiskon = 0, Member = 10, VIP = 20 }` (dalam persen).
- Buat `interface ItemBelanja { nama: string; harga: number; jumlah: number; }`.
- Buat `class Kasir` dengan penyimpanan `private keranjang: ItemBelanja[] = [];` dan `private diskon: TipeDiskon;` (default `TipeDiskon.TanpaDiskon`).
- Implementasikan method pada `class Kasir`:
  - `tambahItem(item: ItemBelanja): void` — menambahkan item ke `this.keranjang`.
  - `setDiskon(diskon: TipeDiskon): void` — menetapkan tipe diskon transaksi.
  - `hitungSubtotal(): number` — menjumlahkan `item.harga * item.jumlah` untuk semua item di keranjang.
  - `hitungTotalAkhir(): number` — mengurangi subtotal dengan persentase `this.diskon` (`subtotal - (subtotal * this.diskon) / 100`).
  - `cetakStruk(): void` — mencetak header `=== STRUK BELANJA ===`, daftar tiap item dengan format `<nama> x<jumlah> = <subtotalItem>`, dan baris `Total Akhir: <totalAkhir>`.
- Jalankan skenario transaksi berikut untuk verifikasi perhitungan:
  1. Tambah `{ nama: "Kopi", harga: 20000, jumlah: 2 }` (subtotal item: `40000`).
  2. Tambah `{ nama: "Roti", harga: 15000, jumlah: 3 }` (subtotal item: `45000`).
  3. Terapkan diskon 10% (`kasir.setDiskon(TipeDiskon.Member)`): subtotal `85000` dikurangi 10% (`8500`) = `76500`.
  4. Panggil `kasir.cetakStruk()`.

**Kerangka Awal (Struktur yang Disarankan):**

```ts
enum TipeDiskon {
  TanpaDiskon = 0,
  Member = 10,
  VIP = 20,
}

interface ItemBelanja {
  nama: string;
  harga: number;
  jumlah: number;
}

class Kasir {
  private keranjang: ItemBelanja[] = [];
  private diskon: TipeDiskon = TipeDiskon.TanpaDiskon;

  // Implementasikan: tambahItem, setDiskon, hitungSubtotal, hitungTotalAkhir, cetakStruk
}
```

## Langkah Pengerjaan

1. Buat file `kasir-app.ts` lalu tuliskan `enum TipeDiskon` dan `interface ItemBelanja`.
2. Implementasikan `class Kasir` dengan `private keranjang: ItemBelanja[] = []` dan `private diskon: TipeDiskon = TipeDiskon.TanpaDiskon`.
3. Tulis method `tambahItem(item: ItemBelanja): void` (opsional: validasi jika `jumlah <= 0` atau `harga < 0` melempar error) dan `setDiskon(diskon: TipeDiskon): void`.
4. Tulis `hitungSubtotal(): number` memakai `.reduce()` dan `hitungTotalAkhir(): number` yang menerapkan potongan `this.diskon`.
5. Tulis `cetakStruk(): void` untuk mencetak header, rincian setiap item (`Kopi x2 = 40000`, `Roti x3 = 45000`), dan `Total Akhir: 76500`.
6. Buat instance `const kasir = new Kasir();`, masukkan Kopi (`20000`, x2), Roti (`15000`, x3), set diskon `TipeDiskon.Member` (10%), lalu panggil `kasir.cetakStruk();`.
7. Validasi dengan `npx tsc kasir-app.ts --strict --noEmit` (pastikan 0 error, 0 penggunaan `any`) dan jalankan file.

## Hasil yang Diharapkan

Output struk belanja di terminal:

```text
=== STRUK BELANJA ===
Kopi x2 = 40000
Roti x3 = 45000
Total Akhir: 76500
```

### Eksperimen Type-Checking (Uji Keamanan Tipe)

Coba uji dua hal: (1) masukkan item tanpa properti `harga` ke `tambahItem(...)`, dan (2) kirim angka sembarangan seperti `kasir.setDiskon(50)` — keduanya harus langsung ditolak compiler jika menggunakan `interface` dan `enum` dengan benar.

## Checklist Pengumpulan

- [ ] Menggabungkan `enum` (`TipeDiskon`), `interface` (`ItemBelanja`), dan `class` (`Kasir`) dengan properti `private`.
- [ ] Seluruh parameter, properti, dan return value memiliki tipe jelas tanpa `any`.
- [ ] Perhitungan subtotal (`40000 + 45000 = 85000`) dan diskon 10% (`76500`) akurat.
- [ ] Format struk yang dicetak persis sesuai spesifikasi dan lolos `tsc --strict --noEmit`.

---

[← Kembali ke Daftar Assignment](../README.md)
