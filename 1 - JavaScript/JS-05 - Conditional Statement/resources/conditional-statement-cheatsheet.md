# Cheatsheet — Conditional Statement

## 1. Perbandingan `if/else`, `switch`, dan Ternary

| Struktur | Kapan Paling Cocok | Contoh Kasus |
| --- | --- | --- |
| `if / else if / else` | Kondisi rentang (`>=`, `<`), kondisi gabungan (`&&`, `\|\|`) | Grade nilai, skala pH, promo belanja |
| `switch...case` | Mencocokkan 1 variabel terhadap banyak nilai eksak (`===`) | Nomor hari `1–7`, nama bulan, kode menu |
| Ternary (`? :`) | Assignment 2 pilihan sederhana dalam 1 ekspresi | `umur >= 17 ? "Dewasa" : "Anak"` |

---

## 2. Template Sintaks Percabangan

```js
// 1. if / else if / else
if (angka > 0) {
  console.log("Positif");
} else if (angka < 0) {
  console.log("Negatif");
} else {
  console.log("Nol");
}

// 2. switch...case dengan grouping & default
switch (hari) {
  case 1: console.log("Senin"); break;
  case 2: console.log("Selasa"); break;
  case 6:
  case 7: console.log("Akhir Pekan"); break;
  default: console.log("Hari tidak valid");
}

// 3. Ternary operator
const label = angka % 2 === 0 ? "Genap" : "Ganjil";
```

---

## 3. Rumus Kondisi Klasik yang Sering Muncul

| Kasus | Kondisi JavaScript |
| --- | --- |
| Bilangan genap | `n % 2 === 0` |
| Bilangan ganjil | `n % 2 !== 0` |
| Kelipatan 3 dan 5 sekaligus | `n % 3 === 0 && n % 5 === 0` (taruh paling atas!) |
| Dalam rentang inklusif `min..max` | `x >= min && x <= max` |
| Tahun kabisat | `(t % 4 === 0 && t % 100 !== 0) || t % 400 === 0` |
| Skala pH larutan | `< 7` Asam, `=== 7` Netral, `> 7` Basa (valid `0..14`) |

---

## 4. Pola Guard Clause (Membersihkan Nested `if`)

```js
// Sebelum (nested sulit dibaca):
function daftar(umur, punyaKtp) {
  if (umur >= 17) {
    if (punyaKtp) {
      return "Berhasil daftar";
    } else {
      return "Wajib punya KTP";
    }
  } else {
    return "Umur belum cukup";
  }
}

// Sesudah (flat & bersih dengan guard clause):
function daftarBersih(umur, punyaKtp) {
  if (umur < 17) return "Umur belum cukup";
  if (!punyaKtp) return "Wajib punya KTP";
  return "Berhasil daftar";
}
```

---

## 5. Checklist Debugging Percabangan

1. Cek batas tepi (*boundary*): apakah pakai `>` atau `>=`? Uji tepat di angka batas (mis. `75`, `0`, `100`).
2. Cek urutan cabang: pastikan kondisi gabungan (`&&`) ada di atas kondisi tunggal.
3. Cek `switch`: pastikan tidak lupa `break;` dan selalu sertakan `default:`.
4. Cek perbandingan: `switch` menggunakan perbandingan ketat (`===`), jadi `"1"` tidak cocok dengan `case 1:`.

---

[← Kembali ke Daftar Resources](./README.md)
