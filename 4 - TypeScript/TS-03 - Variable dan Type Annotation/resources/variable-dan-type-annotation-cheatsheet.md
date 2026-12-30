# Cheatsheet — Variable & Type Annotation

## 1. Perbandingan Gaya Deklarasi Variabel

| Pola | Contoh Kode | Tipe Hasil TypeScript | Bisa Diubah? |
| --- | --- | --- | --- |
| Anotasi eksplisit | `let umur: number = 25;` | `number` | Ya (hanya `number`) |
| Type inference (`let`) | `let kota = "Bekasi";` | `string` | Ya (hanya `string`) |
| Type inference (`const`) | `const kota = "Bekasi";` | `"Bekasi"` (literal) | Tidak |
| Tanpa nilai awal | `let skor: number;` | `number` | Wajib diisi dulu sebelum dibaca |
| Literal union | `let size: "S" \| "M" \| "L" = "M";` | `"S" \| "M" \| "L"` | Ya (hanya 3 nilai tsb) |
| Const assertion array | `const c = ["R", "G"] as const;` | `readonly ["R", "G"]` | Tidak bisa di-`push` / ubah indeks |

---

## 2. Literal Type dalam Praktik

```ts
// String literal union
type Ukuran = "small" | "medium" | "large";
type StatusHttp = 200 | 201 | 400 | 404 | 500;
type Arah = "atas" | "bawah" | "kiri" | "kanan";

let ukuranBaju: Ukuran = "medium";
const kodeSukses: StatusHttp = 200;

// Mencegah kesalahan pada fungsi bisnis
function formatStatus(status: "pending" | "diproses" | "selesai"): string {
  switch (status) {
    case "pending":  return "Menunggu konfirmasi";
    case "diproses": return "Sedang diproses";
    case "selesai":  return "Sudah selesai";
  }
}
```

---

## 3. Kekuatan `as const` (Const Assertion)

```ts
// Tanpa as const -> tipe: string[] (masih bisa .push)
const warnaBiasa = ["merah", "hijau", "biru"];

// Dengan as const -> tipe: readonly ["merah", "hijau", "biru"]
const warnaTetap = ["merah", "hijau", "biru"] as const;

// Trik pro: ekstrak union type otomatis dari array as const!
type Warna = (typeof warnaTetap)[number]; // "merah" | "hijau" | "biru"

// Pada object konfigurasi -> semua properti otomatis readonly literal
const CONFIG = {
  apiUrl: "https://api.example.com",
  timeoutMs: 5000,
  retries: 3,
} as const;
```

---

## 4. Inline Object Type Annotation

```ts
const siswa: { nama: string; umur: number; aktif?: boolean } = {
  nama: "Vincent",
  umur: 25,
};

// Nested inline object
const pengiriman: { penerima: string; tujuan: { kota: string; kodePos: string } } = {
  penerima: "Vincent",
  tujuan: { kota: "Bekasi", kodePos: "17111" },
};
```

---

## 5. Kapan Wajib Menulis Type Annotation?

| Situasi | Wajib Anotasi? | Alasan |
| --- | --- | --- |
| Variabel lokal langsung diberi nilai (`const x = 10`) | Opsional | Inferensi sudah tepat |
| Variabel tanpa nilai awal (`let x: number;`) | **Wajib** | Menghindari tipe `any` |
| Parameter function (`fn(a: number)`) | **Wajib** | Compiler tidak bisa menebak argumen pemanggil |
| Array kosong (`const items: string[] = []`) | **Wajib** | Tanpa anotasi, tipenya menjadi `never[]` atau `any[]` |
| Nilai union/literal (`let s: "on" \| "off" = "on"`) | **Wajib** | Agar tidak melebar ke `string` biasa |

---

## 6. Kode Error Umum di Modul Ini

| Kode | Penyebab | Solusi |
| --- | --- | --- |
| `TS2454` | Membaca variabel sebelum diberi nilai | Pastikan variabel sudah diisi di semua cabang `if/else` |
| `TS2322` | Mengisi nilai di luar literal union | Sesuaikan dengan salah satu nilai literal yang diizinkan |
| `TS2339` | Memanggil `.push()` pada array `as const` | Hapus mutasi atau buat salinan baru `[...arr, item]` |
| `TS2540` | Mengubah properti object yang `as const` | Buat object baru dengan spread `{ ...obj, key: val }` |

---

[← Kembali ke Daftar Resources](./README.md)
