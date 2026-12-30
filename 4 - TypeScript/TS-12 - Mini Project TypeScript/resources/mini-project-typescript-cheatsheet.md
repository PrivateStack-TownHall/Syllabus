# Cheatsheet — Arsitektur & Mini Project TypeScript

## 1. Struktur Folder Proyek TypeScript Standar

```text
mini-project-kasir/
├── src/
│   ├── types/
│   │   └── kasir.types.ts       # Interface, Type Alias, Enum
│   ├── repositories/
│   │   └── repository.ts        # Generic Repository<T>
│   ├── services/
│   │   └── kasir.service.ts     # Class Kasir & logika perhitungan
│   └── index.ts                 # Entry point aplikasi
├── package.json
└── tsconfig.json
```

---

## 2. Script `package.json` Standar Proyek TypeScript

```json
{
  "name": "mini-project-ts",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "typecheck": "tsc --noEmit",
    "build": "tsc",
    "start": "node dist/index.js"
  },
  "devDependencies": {
    "@types/node": "^22.0.0",
    "tsx": "^4.19.0",
    "typescript": "^5.7.0"
  }
}
```

---

## 3. Peta Ringkas Pemilihan Fitur TypeScript (TS-01 s/d TS-12)

| Kebutuhan di Mini Project | Fitur TypeScript yang Tepat |
| --- | --- |
| Daftar pilihan tetap (diskon, status) | `enum` atau literal union (`"PENDING" \| "SELESAI"`) |
| Blueprint entitas domain (Produk, Buku, Item) | `interface` (dengan `readonly` & `?` seperlunya) |
| Payload update sebagian field | `Partial<T>` atau `Partial<Pick<T, K>>` |
| Payload create tanpa `id` | `Omit<T, "id">` |
| Enkapsulasi state & logika bisnis | `class` dengan `private` / `protected` |
| Kontrak lintas class yang seragam | `class X implements InterfaceY` |
| Wadah / penyimpanan reusable berbagai entitas | Generic `class Repository<T>` & `function filterData<T>` |
| Data dari luar (JSON / input user / `catch`) | `unknown` + type narrowing (`typeof`, `instanceof`) |

---

## 4. Template Cepat CRUD & Generic Repository

```ts
// CRUD helper dengan Partial<T>
interface Buku {
  judul: string;
  penulis: string;
  tahun: number;
}

let daftarBuku: Buku[] = [];

function tambahBuku(buku: Buku): void {
  daftarBuku.push(buku);
}

function editBuku(judul: string, dataBaru: Partial<Buku>): void {
  const idx = daftarBuku.findIndex((b) => b.judul === judul);
  if (idx !== -1) {
    daftarBuku[idx] = { ...daftarBuku[idx], ...dataBaru };
  }
}

function hapusBuku(judul: string): void {
  daftarBuku = daftarBuku.filter((b) => b.judul !== judul);
}
```

```ts
// Generic Repository<T> siap pakai
export class Repository<T> {
  private data: T[] = [];

  tambah(item: T): void {
    this.data.push(item);
  }

  semua(): T[] {
    return [...this.data];
  }

  cari(predicate: (item: T) => boolean): T | undefined {
    return this.data.find(predicate);
  }

  hapus(predicate: (item: T) => boolean): void {
    this.data = this.data.filter((item) => !predicate(item));
  }
}
```

---

## 5. Checklist Quality Gate Sebelum Mengumpulkan Proyek TS

1. **`npm run typecheck` (`npx tsc --noEmit`)**: wajib lulus dengan **0 error**.
2. **Bebas `any`**: pastikan tidak ada `any` implisit maupun eksplisit.
3. **Mode `strict: true` aktif** di `tsconfig.json`.
4. **Static typing + validasi runtime**: tipe memastikan bentuk data, validasi `if` memastikan aturan bisnis (misal harga tidak negatif, jumlah `> 0`).
5. **Output & alur skenario teruji**: jalankan `npx tsx src/index.ts` dan pastikan hasil perhitungan akurat.

---

[← Kembali ke Daftar Resources](./README.md)
