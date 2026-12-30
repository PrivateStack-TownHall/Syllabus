# Cheatsheet — Algoritma & Pseudocode

## 1. Kata Kunci Standar Pseudocode

| Kata Kunci | Makna | Padanan di JavaScript |
| --- | --- | --- |
| `START` / `END` | Awal & akhir algoritma | Awal & akhir file / function |
| `INPUT x` / `READ x` | Menerima data masukan | Parameter function / variabel input |
| `x <- nilai` / `SET x = nilai` | Menyimpan nilai ke variabel | `let x = nilai;` / `const x = nilai;` |
| `OUTPUT x` / `PRINT x` | Menampilkan hasil | `console.log(x);` / `return x;` |
| `IF ... THEN ... ELSE ... ENDIF` | Percabangan kondisi | `if (...) { ... } else { ... }` |
| `FOR i <- 1 TO n ... ENDFOR` | Perulangan terhitung | `for (let i = 1; i <= n; i++) { ... }` |
| `WHILE kondisi ... ENDWHILE` | Perulangan bersyarat | `while (kondisi) { ... }` |
| `a MOD b` | Sisa bagi (modulus) | `a % b` |

---

## 2. Simbol Standar Flowchart

| Simbol | Nama | Fungsi |
| --- | --- | --- |
| Oval / Kapsul | Terminator | Menandai titik **Start** (Mulai) dan **End** (Selesai) |
| Jajaran Genjang | Input / Output | Membaca masukan pengguna atau menampilkan hasil |
| Persegi Panjang | Process | Operasi perhitungan atau assignment variabel |
| Belah Ketupat | Decision | Percabangan kondisi Ya (`True`) / Tidak (`False`) |
| Panah | Flowline | Menunjukkan arah urutan eksekusi langkah |

---

## 3. Rumus Geometri yang Sering Muncul di Latihan

| Bangun | Rumus | Pseudocode Proses | Contoh (`π = 3.14`) |
| --- | --- | --- | --- |
| Keliling Lingkaran | `K = 2 × π × r` | `K <- 2 * 3.14 * r` | `r = 7` -> `43.96` |
| Luas Segitiga | `L = 1/2 × a × t` | `L <- 0.5 * alas * tinggi` | `a = 10, t = 8` -> `40` |
| Luas Permukaan Kubus | `L = 6 × s²` | `L <- 6 * sisi * sisi` | `s = 5` -> `150` |
| Volume Tabung | `V = π × r² × t` | `V <- 3.14 * r * r * t` | `r = 7, t = 10` -> `1538.6` |
| Volume Bola | `V = 4/3 × π × r³` | `V <- (4 / 3) * 3.14 * r * r * r` | `r = 7` -> `1436.03` |

---

## 4. Template 3 Pola Dasar Pseudocode

### Pola A — Sekuensial (Input → Proses → Output)
```text
START
  INPUT a, b
  hasil <- a + b
  OUTPUT hasil
END
```

### Pola B — Percabangan (Selection)
```text
START
  INPUT nilai
  IF nilai >= 75 THEN
    OUTPUT "Lulus"
  ELSE
    OUTPUT "Tidak Lulus"
  ENDIF
END
```

### Pola C — Perulangan Akumulasi (Looping)
```text
START
  INPUT n
  total <- 0
  FOR i <- 1 TO n DO
    total <- total + i
  ENDFOR
  OUTPUT total
END
```

---

## 5. Cara Melakukan Trace Table (Dry-Run)

Buat tabel dengan kolom **Langkah**, setiap **Variabel**, dan **Output**. Isi baris demi baris memakai input dari Test Case (mis. `n = 3`: `i=1 -> total=1`, `i=2 -> total=3`, `i=3 -> total=6`). Jika hasil akhir tabel sama dengan Test Case, algoritmamu siap diterjemahkan ke JavaScript!

---

[← Kembali ke Daftar Resources](./README.md)
