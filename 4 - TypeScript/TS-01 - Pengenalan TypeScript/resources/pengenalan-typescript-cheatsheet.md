# Cheatsheet — Pengenalan TypeScript

## 1. Perintah CLI Esensial (`tsc` & `tsx`)

```bash
# Cek versi TypeScript Compiler
tsc -v
npx tsc -v

# Setup proyek TypeScript lokal (rekomendasi terbaik untuk proyek nyata)
npm init -y
npm install -D typescript tsx @types/node
npx tsc --init

# Kompilasi & Validasi
npx tsc                     # Kompilasi semua file sesuai tsconfig.json
npx tsc --noEmit            # Cek tipe saja tanpa menghasilkan file .js
npx tsc --watch             # Kompilasi otomatis setiap file disimpan (alias: -w)
npx tsc file.ts --strict    # Cek 1 file tunggal dengan mode strict aktif

# Menjalankan file TypeScript langsung saat development
npx tsx src/index.ts
npx tsx watch src/index.ts  # Auto-restart saat file berubah
```

---

## 2. Konfigurasi `tsconfig.json` Rekomendasi

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "rootDir": "./src",
    "outDir": "./dist",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

### Arti Opsi Kunci di `tsconfig.json`

| Opsi | Nilai Umum | Fungsi |
| --- | --- | --- |
| `target` | `"ES2022"` | Versi JavaScript keluaran setelah kompilasi |
| `rootDir` | `"./src"` | Folder sumber file `.ts` proyek |
| `outDir` | `"./dist"` | Folder tujuan file `.js` hasil kompilasi |
| `strict` | `true` | Mengaktifkan seluruh pengecekan tipe ketat sekaligus |
| `noEmit` | `true` | Hanya cek tipe tanpa menulis file `.js` (umum di Next.js/Vite) |
| `noImplicitAny` | Aktif via `strict` | Error jika parameter/variabel jatuh ke tipe `any` tanpa ditulis |
| `strictNullChecks` | Aktif via `strict` | Memisahkan `null` dan `undefined` dari tipe lain |

---

## 3. Perbandingan JavaScript vs TypeScript

| Aspek | JavaScript (`.js`) | TypeScript (`.ts`) |
| --- | --- | --- |
| Sistem Tipe | Dynamic typing (cek saat runtime) | Static typing (cek saat compile-time) |
| Deteksi Typo Properti | Baru error saat baris dieksekusi | Langsung merah di editor sebelum dijalankan |
| Autocomplete & Refactor | Terbatas | Sangat akurat lintas file |
| Eksekusi Langsung | Langsung oleh Node.js / Browser | Perlu kompilasi (`tsc`) atau runner (`tsx`) |
| Beban Runtime | Standar JS | Sama dengan JS (anotasi tipe dihapus total) |

---

## 4. Perbandingan `any` vs `unknown`

| Kriteria | `any` | `unknown` |
| --- | --- | --- |
| Bisa menerima nilai tipe apa pun? | Ya | Ya |
| Boleh langsung panggil `.toUpperCase()`? | Ya (berisiko crash runtime!) | Tidak (compiler menolak `TS18046`) |
| Boleh dimasukkan ke `let x: string`? | Ya (membocorkan ketidakamanan tipe) | Tidak (wajib narrowing dulu) |
| Rekomendasi penggunaan | Hindari sebisa mungkin | Gunakan untuk data API, `JSON.parse`, `catch (err)` |

```ts
// Pola aman menangani unknown
function cetakTeksAman(data: unknown): void {
  if (typeof data === "string") {
    console.log(data.toUpperCase());
  } else {
    console.log("Bukan string:", data);
  }
}
```

---

## 5. Kamus Kode Error Compiler (`TSxxxx`) yang Paling Sering Muncul

| Kode | Contoh Pesan | Penyebab & Cara Cepat Memperbaiki |
| --- | --- | --- |
| `TS2322` | `Type 'string' is not assignable to type 'number'` | Tipe nilai yang diberikan tidak cocok dengan tipe variabel/return |
| `TS2345` | `Argument of type 'string' is not assignable to parameter of type 'number'` | Argumen yang dikirim ke function salah tipe |
| `TS7006` | `Parameter 'a' implicitly has an 'any' type` | Parameter function lupa diberi anotasi tipe saat `strict` aktif |
| `TS18046` | `'data' is of type 'unknown'` | Mengakses properti/method pada `unknown` tanpa pengecekan `typeof` |
| `TS2554` | `Expected 2 arguments, but got 1` | Jumlah argumen saat memanggil function kurang atau berlebih |
| `TS6071` | `Successfully created a tsconfig.json file` | Pesan sukses dari `tsc --init` (bukan error) |

---

## 6. Checklist Migrasi Cepat File `.js` ke `.ts`

1. Ubah ekstensi file dari `.js` menjadi `.ts`.
2. Tambahkan anotasi tipe pada seluruh parameter dan return value function.
3. Ganti tipe `any` implisit dengan tipe spesifik atau `unknown` + narrowing.
4. Jalankan `npx tsc --noEmit` sampai muncul `0 errors`.
5. Jalankan ulang dengan `npx tsx <file>.ts` untuk memastikan perilaku runtime identik.

---

[← Kembali ke Daftar Resources](./README.md)
