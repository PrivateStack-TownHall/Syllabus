# Cheatsheet — Operator & Expression

## 1. Hierarki Operator Precedence (Tertinggi → Terendah)

| Prioritas | Kategori | Operator | Contoh |
| --- | --- | --- | --- |
| 1 (Tertinggi) | Grouping | `( ... )` | `(2 + 3) * 4` -> `20` |
| 2 | Unary / Update | `!`, `typeof`, `++x`, `x++` | `!true` -> `false` |
| 3 | Eksponen | `**` (kanan ke kiri) | `2 ** 3` -> `8` |
| 4 | Perkalian / Bagi / Sisa | `*`, `/`, `%` | `10 % 3` -> `1` |
| 5 | Tambah / Kurang | `+`, `-` | `10 - 4` -> `6` |
| 6 | Relasional | `<`, `<=`, `>`, `>=` | `5 >= 5` -> `true` |
| 7 | Kesetaraan | `===`, `!==`, `==`, `!=` | `5 === "5"` -> `false` |
| 8 | Logical AND | `&&` | `true && false` -> `false` |
| 9 | Logical OR / Nullish | `\|\|`, `??` | `null ?? "default"` |
| 10 | Ternary | `kondisi ? a : b` | `x > 0 ? "Pos" : "Neg"` |
| 11 (Terendah) | Assignment | `=`, `+=`, `-=`, `*=`, `/=` | `total += 5000` |

---

## 2. Tabel Kebenaran Operator Logika

| `A` | `B` | `A && B` | `A \|\| B` | `!A` |
| --- | --- | --- | --- | --- |
| `true` | `true` | `true` | `true` | `false` |
| `true` | `false` | `false` | `true` | `false` |
| `false` | `true` | `false` | `true` | `true` |
| `false` | `false` | `false` | `false` | `true` |

---

## 3. Prefix (`++x`) vs Postfix (`x++`)

```js
let x = 10;
console.log(++x); // 11 (naik dulu, baru cetak)
console.log(x++); // 11 (cetak dulu, baru naik ke 12)
console.log(x);   // 12
```

---

## 4. Compound Assignment Shorthand

| Singkatan | Bentuk Panjang | Contoh (`x = 10`) |
| --- | --- | --- |
| `x += 5` | `x = x + 5` | `15` |
| `x -= 3` | `x = x - 3` | `7` |
| `x *= 2` | `x = x * 2` | `20` |
| `x /= 2` | `x = x / 2` | `5` |
| `x %= 3` | `x = x % 3` | `1` |
| `x **= 2` | `x = x ** 2` | `100` |

---

## 5. `||` (OR) vs `??` (Nullish Coalescing)

```js
const jumlah = 0;
console.log(jumlah || 10); // 10 (hati-hati! 0 dianggap falsy)
console.log(jumlah ?? 10); // 0  (aman! ?? hanya fallback jika null / undefined)
```

---

[← Kembali ke Daftar Resources](./README.md)
