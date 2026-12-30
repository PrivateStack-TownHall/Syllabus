# Cheatsheet — Study Case MVC (Keuangan CLI)

## 1. Blueprint Merancang Studi Case MVC dalam 4 Langkah

1. **Analisis Command & Params**: daftar seluruh perintah CLI (`tambah-transaksi`, `hitung-saldo`) beserta urutan argumennya.
2. **Rancang Model**: tentukan properti entitas (`jenis`, `jumlah`, `keterangan`) dan method logika bisnis (`hitungSaldoAkhir`).
3. **Rancang View**: tentukan format tepat setiap output (`[jenis] keterangan: Rp...`, `Saldo akhir: Rp...`, pesan error).
4. **Rancang Controller**: sambungkan `process.argv` → validasi berlapis → Model → View.

---

## 2. Daftar Validasi Standar di Controller CLI

| Urutan | Yang Divalidasi | Contoh Cek | Pesan Error Khas |
| --- | --- | --- | --- |
| 1 | Nama `command` | `command !== "tambah-transaksi"` | `"Command tidak dikenali"` |
| 2 | Jumlah `params` | `params.length < 3` | `"Params tidak lengkap"` |
| 3 | Nilai whitelist / enum | `!["Pemasukan", "Pengeluaran"].includes(jenis)` | `"Jenis transaksi tidak valid"` |
| 4 | Angka positif | `Number.isNaN(jumlah) \|\| jumlah <= 0` | `"Jumlah harus berupa angka positif"` |

---

## 3. Contoh Kumpulan Perintah Uji Terminal (Test Suite Manual)

```bash
# 1. Happy path Pengeluaran
node index.js tambah-transaksi Pengeluaran 250000 Belanja

# 2. Happy path Pemasukan dengan keterangan berspasi
node index.js tambah-transaksi Pemasukan 500000 "Gaji Bulanan"

# 3. Command tidak dikenali
node index.js cek Pengeluaran 250000 Belanja

# 4. Jenis transaksi tidak valid
node index.js tambah-transaksi Investasi 100000 Saham

# 5. Nominal negatif / bukan angka
node index.js tambah-transaksi Pemasukan -50000 Bonus
node index.js tambah-transaksi Pemasukan seratus Bonus
```

---

## 4. Prinsip Single Responsibility pada Studi Kasus MVC

- Satu **Model** mewakili satu domain entitas (mis. `TransaksiModel`, `AkunModel`).
- Satu **View** fokus pada satu jenis tampilan (baris transaksi vs ringkasan saldo).
- Satu **Controller** mengoordinasikan satu alur fitur tanpa menduplikasi rumus bisnis.

---

[← Kembali ke Daftar Resources](./README.md)
