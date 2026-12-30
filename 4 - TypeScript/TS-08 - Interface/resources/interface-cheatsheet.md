# Cheatsheet — Interface

## 1. Pola Deklarasi `interface` Esensial

```ts
// 1. Interface dasar + readonly + optional
interface Produk {
  readonly id: number;
  nama: string;
  harga: number;
  deskripsi?: string;
}

// 2. Interface dengan method
interface Kendaraan {
  merk: string;
  nyalakanMesin(): void;
}

// 3. Interface untuk function (call signature)
interface Pembanding {
  (a: number, b: number): boolean;
}

// 4. Interface dengan index signature
interface KamusTerjemahan {
  [kode: string]: string;
}

// 5. Interface untuk array of objects
const daftarProduk: Produk[] = [
  { id: 1, nama: "Mouse", harga: 150000 },
];
```

---

## 2. Pewarisan (`extends`) — Single & Multiple

```ts
interface PunyaId {
  readonly id: number;
}

interface PunyaTimestamp {
  createdAt: Date;
}

// Multiple extends dengan pemisah koma
interface Artikel extends PunyaId, PunyaTimestamp {
  judul: string;
  konten: string;
}
```

### Mengubah Tipe Properti Saat `extends` (Subtyping)

- Diperbolehkan **mempersempit** tipe (misal `status: string` di parent menjadi `status: "aktif" | "arsip"` di child).
- **Dilarang** mengubah ke tipe yang tidak kompatibel (misal `id: number` menjadi `id: string` akan error `TS2430`; gunakan `Omit<Parent, "id">` dengan `type` jika benar-benar perlu).

---

## 3. Declaration Merging (Unik Milik `interface`)

```ts
interface KonfigurasiApp {
  namaApp: string;
}

interface KonfigurasiApp {
  versi: string;
}

// Kedua deklarasi otomatis menyatu menjadi:
// { namaApp: string; versi: string }
const appConfig: KonfigurasiApp = {
  namaApp: "VICA",
  versi: "1.0.0",
};
```

---

## 4. Structural Typing (Duck Typing) pada Interface

TypeScript memakai *structural typing*: sebuah object dianggap cocok dengan `interface Siswa` selama memiliki seluruh properti yang disyaratkan, meski tidak diberi anotasi eksplisit saat dibuat:

```ts
interface Siswa {
  nama: string;
  umur: number;
}

function cetakSiswa(s: Siswa): void {
  console.log(`${s.nama} (${s.umur})`);
}

const dataMentah = { nama: "Vincent", umur: 25, kota: "Bekasi" };
cetakSiswa(dataMentah); // Sah! Karena dataMentah memiliki 'nama' dan 'umur'.
```

---

## 5. Kode Error Umum `interface`

| Kode | Pesan Khas | Penyebab & Solusi |
| --- | --- | --- |
| `TS2430` | `Interface 'B' incorrectly extends interface 'A'` | Properti di child punya tipe yang bertabrakan dengan parent |
| `TS2717` | `Subsequent property declarations must have the same type` | Declaration merging menulis tipe berbeda untuk properti bernama sama |
| `TS2693` | `'Siswa' only refers to a type, but is being used as a value here` | Mencoba memakai `interface` saat runtime (mis. `new Siswa()` atau `instanceof`) |
| `TS2540` | `Cannot assign to 'id' because it is a read-only property` | Mengubah nilai properti `readonly` |

---

## 6. Best Practices Penulisan Interface

1. Gunakan **`PascalCase`** tanpa prefiks `I` (tulis `Produk`, bukan `IProduk` — sesuai konvensi resmi TypeScript modern).
2. Pisahkan interface besar menjadi beberapa interface kecil yang saling `extends` agar mudah dipakai ulang.
3. Ingat bahwa `interface` murni ada di compile-time (0 byte di output JavaScript).

---

[← Kembali ke Daftar Resources](./README.md)
