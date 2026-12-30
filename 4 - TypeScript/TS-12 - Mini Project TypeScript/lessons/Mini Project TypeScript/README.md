# Arsitektur & Mini Project TypeScript

## Tujuan Pembelajaran

- Mampu menggabungkan `type`, `interface`, `enum`, `class`, utility types, dan generic dalam satu aplikasi terpadu
- Mampu merancang modul CRUD in-memory yang type-safe dengan pola *Repository* (`Repository<T>`)
- Mampu membangun fungsi utilitas generic seperti `filterData<T>` dan layanan kalkulasi bisnis yang bebas `any`
- Mampu menyusun mini project akhir (Kasir Type-Safe) dengan struktur folder dan validasi `tsc --strict` yang rapi

## Gambaran & Alur Konsep

Di modul puncak ini, seluruh konsep TypeScript dari `TS-01` hingga `TS-11` disatukan menjadi arsitektur aplikasi nyata: **Model Data** (`interface` & `enum`), **Layer Penyimpanan Generik** (`Repository<T>`), **Logika Bisnis** (`class` + method bertipe), dan **Entry Point** yang mudah diuji.

```mermaid
flowchart TD
    TYPES["1. Kontrak Data (interface & enum)"] --> REPO["2. Data Layer (Generic Repository / CRUD)"]
    TYPES --> SVC["3. Business Logic (Class Kasir / Service)"]
    REPO --> SVC
    SVC --> CLI["4. Entry Point & Output Struk"]
    TSC["tsc --strict --noEmit"] -. "Verifikasi 0 Error" .-> CLI
```

## Pembahasan Materi Inti

### 1. Merancang Model Domain Dahulu (*Type-First Design*)

Kebiasaan terbaik engineer TypeScript adalah **merancang tipe data sebelum menulis implementasi**. Dengan menuliskan `enum` dan `interface` lebih dulu, seluruh tim langsung sepakat atas bentuk data yang mengalir di sistem:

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
```

### 2. Membangun Layer CRUD Type-Safe dan Generic `Repository<T>`

Pada fitur manajemen data (seperti CRUD Buku atau User), kita memadukan `interface`, `Partial<T>` untuk operasi update, dan callback predicate `(item: T) => boolean` di dalam `class Repository<T>` agar satu class penyimpanan bisa dipakai ulang untuk entitas apa pun:

```ts
class Repository<T> {
  private data: T[] = [];

  tambah(item: T): void {
    this.data.push(item);
  }

  semua(): T[] {
    return [...this.data];
  }

  cari(kondisi: (item: T) => boolean): T | undefined {
    return this.data.find(kondisi);
  }

  hapus(kondisi: (item: T) => boolean): void {
    this.data = this.data.filter((item) => !kondisi(item));
  }
}
```

### 3. Menulis Helper Generic yang Reusable (`filterData<T>`)

Higher-order function yang dikombinasikan dengan generic membuat kode utilitas sangat fleksibel tanpa perlu menduplikasi logic untuk setiap tipe array:

```ts
function filterData<T>(data: T[], kondisi: (item: T) => boolean): T[] {
  const hasil: T[] = [];
  for (const item of data) {
    if (kondisi(item)) hasil.push(item);
  }
  return hasil;
}

const genap = filterData([1, 2, 3, 4, 5, 6], (n) => n % 2 === 0); // [2, 4, 6]
```

### 4. Menyatukan Semua Konsep dalam Mini Project Kasir Type-Safe

Pada mini project akhir, `class Kasir` menjaga state keranjang dengan `private`, membatasi pilihan potongan harga dengan `enum TipeDiskon`, memvalidasi setiap item dengan `interface ItemBelanja`, dan memisahkan tanggung jawab antar method (`tambahItem`, `setDiskon`, `hitungSubtotal`, `hitungTotalAkhir`, `cetakStruk`). Pemisahan ini memudahkan pengujian otomatis maupun pengembangan fitur baru seperti pajak atau metode pembayaran di masa depan.

## Contoh Implementasi Lengkap

Berikut contoh utuh arsitektur aplikasi **Kasir Type-Safe** yang menyatukan `enum`, `interface`, `class`, `private`, dan `Repository<T>` dengan `0` penggunaan `any`:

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

class Repository<T> {
  private items: T[] = [];
  tambah(item: T): void { this.items.push(item); }
  semua(): T[] { return [...this.items]; }
  hapus(kondisi: (item: T) => boolean): void {
    this.items = this.items.filter((item) => !kondisi(item));
  }
}

class Kasir {
  private keranjang = new Repository<ItemBelanja>();
  private diskon: TipeDiskon = TipeDiskon.TanpaDiskon;

  tambahItem(item: ItemBelanja): void {
    if (item.harga < 0 || item.jumlah <= 0) {
      throw new Error("Harga dan jumlah item harus valid");
    }
    this.keranjang.tambah(item);
  }

  setDiskon(diskon: TipeDiskon): void {
    this.diskon = diskon;
  }

  hitungSubtotal(): number {
    return this.keranjang
      .semua()
      .reduce((total, item) => total + item.harga * item.jumlah, 0);
  }

  hitungTotalAkhir(): number {
    const subtotal = this.hitungSubtotal();
    return subtotal - (subtotal * this.diskon) / 100;
  }

  cetakStruk(): void {
    console.log("=== STRUK BELANJA ===");
    for (const item of this.keranjang.semua()) {
      console.log(`${item.nama} x${item.jumlah} = ${item.harga * item.jumlah}`);
    }
    console.log(`Total Akhir: ${this.hitungTotalAkhir()}`);
  }
}

const kasir = new Kasir();
kasir.tambahItem({ nama: "Kopi", harga: 20000, jumlah: 2 });
kasir.tambahItem({ nama: "Roti", harga: 15000, jumlah: 3 });
kasir.setDiskon(TipeDiskon.Member);
kasir.cetakStruk();
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Mengembalikan array internal `this.data` secara langsung dari `Repository.semua()`:**
  *Penyebab:* Kode di luar class bisa memanggil `repo.semua().push(...)` dan memodifikasi state internal secara diam-diam.
  *Solusi:* Kembalikan salinan dangkal (`return [...this.data]`) atau tipe `readonly T[]` untuk menjaga enkapsulasi.
- **Menumpuk seluruh tipe, repository, dan logika bisnis dalam satu function besar:**
  *Penyebab:* Sulit dibaca, sulit dites, dan rawan bug saat fitur bertambah.
  *Solusi:* Pisahkan kontrak (`types.ts`), penyimpanan (`repository.ts`), logika layanan (`kasir.ts`), dan titik masuk (`index.ts`).
- **Menggunakan `as any` untuk "mempercepat" perbaikan error tipe di mini project:**
  *Penyebab:* Menyembunyikan bug desain tipe yang biasanya berujung pada kesalahan hitung atau `NaN` di runtime.
  *Solusi:* Perbaiki akar kontrak tipenya menggunakan `Partial<T>`, `Pick<T, K>`, union narrowing, atau generic constraint.
- **Lupa memvalidasi input runtime seperti angka negatif atau pembagian nol:**
  *Penyebab:* TypeScript memastikan `harga` bertipe `number`, tetapi tidak melarang nilai `-5000` atau `NaN` saat runtime.
  *Solusi:* Kombinasikan static typing TypeScript dengan validasi nilai bisnis sederhana (`if (item.jumlah <= 0) throw ...`).

## Checklist Pemahaman

- [ ] Mampu merancang mini project TypeScript dari awal dengan pendekatan *Type-First Design*
- [ ] Mampu membangun fitur CRUD lengkap menggunakan `interface` dan `Partial<T>`
- [ ] Mampu mengimplementasikan generic class `Repository<T>` dan helper generic `filterData<T>`
- [ ] Mampu menggabungkan `enum`, `interface`, dan `class` dalam mini project Kasir yang lolos `tsc --strict --noEmit` tanpa `any`

---

[← Kembali ke Daftar Lessons](../README.md)
