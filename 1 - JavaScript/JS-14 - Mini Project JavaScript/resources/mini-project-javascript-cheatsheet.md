# Cheatsheet — Mini Project JavaScript

## 1. Peta Materi JS-00 s/d JS-13 yang Dipakai di Mini Project

| Kebutuhan di Mini Project | Materi & Fitur JavaScript |
| --- | --- |
| Simpan versi & progress proyek | Git (`init`, `add`, `commit`, `branch`, `.gitignore`) |
| Simpan data & konstanta | `const`, `let`, tipe data primitif, validasi `typeof` |
| Rumus konversi suhu, diskon, prima | Operator aritmatika, `%`, `Math.sqrt`, precedence |
| Konversi nilai ke grade & validasi | `if / else if`, `switch`, ternary, guard clause |
| Cek prima, ulangi item, render daftar | `for`, `for...of`, `.forEach()` |
| Struktur data buku, todo, keranjang | Array of Objects `[{ id, ... }]` |
| CRUD & Pencarian | `find`, `filter`, `map`, `reduce`, `includes`, `toLowerCase()` |
| Kode bersih & modular | Arrow function, destructuring, spread `...`, template literal, ES Modules |

---

## 2. Kumpulan Helper Siap Pakai untuk Mini Project

```js
// 1. Format Rupiah
const formatRp = (n) => `Rp${Number(n).toLocaleString("id-ID")}`;

// 2. Validasi string tidak kosong
const isStringValid = (s) => typeof s === "string" && s.trim().length > 0;

// 3. Validasi angka non-negatif
const isAngkaValid = (n) => typeof n === "number" && !Number.isNaN(n) && n >= 0;

// 4. Generator ID auto-increment (closure)
const buatIdGenerator = (mulai = 1) => {
  let id = mulai;
  return () => id++;
};
const nextId = buatIdGenerator(); // nextId() -> 1, 2, 3, ...
```

---

## 3. Rumus Cepat Soal-Soal Mini Project

| Soal | Rumus / Pola Inti |
| --- | --- |
| Konversi Celsius -> Fahrenheit | `(c * 9) / 5 + 32` |
| Konversi Fahrenheit -> Celsius | `((f - 32) * 5) / 9` |
| Cek Bilangan Prima (`n`) | `n >= 2` dan tidak ada pembagi dari `2` s/d `Math.sqrt(n)` |
| Total Belanja + Diskon (`%`) | `subtotal - (subtotal * diskonPersen) / 100` |
| Pencarian Case-Insensitive | `item.judul.toLowerCase().includes(keyword.trim().toLowerCase())` |

---

## 4. Checklist Pengujian Mandiri (QA Checklist)

- [ ] **Happy Path**: seluruh contoh input di Test Case menghasilkan output yang tepat.
- [ ] **Empty State**: program tetap rapi saat daftar buku / todo / keranjang masih kosong (`[]`).
- [ ] **Invalid Input**: string kosong `""`, angka negatif `-100`, `null`, atau tipe salah ditolak dengan pesan jelas.
- [ ] **Not Found**: edit/hapus/cari ID yang tidak ada tidak membuat program crash.
- [ ] **Kode Bersih**: tidak ada variabel global liar, tidak ada `var`, dan setiap fungsi punya 1 tanggung jawab jelas.

---

[← Kembali ke Daftar Resources](./README.md)
