# Cheatsheet — Pengenalan MVC & CLI (process.argv)

## 1. Pembagian Tugas MVC (Aturan Emas)

| Lapisan | Tugas Utama | BOLEH Dilakukan | DILARANG Dilakukan |
| --- | --- | --- | --- |
| **Model** | Data & logika bisnis | Simpan state, hitung diskon/saldo, kelola koleksi | Membaca `process.argv`, mencetak format UI |
| **View** | Tampilan & format output | `console.log`, format tabel/struk/pesan error | Menghitung rumus bisnis, validasi command |
| **Controller** | Pengatur alur & validasi input | Baca `process.argv`, validasi, panggil Model & View | Menyimpan rumus bisnis rumit atau template panjang |

---

## 2. Anatomi `process.argv` di Node.js

Perintah terminal: `node index.js diskon Laptop 10000000 10`

| Ekspresi | Nilai | Tipe |
| --- | --- | --- |
| `process.argv[0]` | Path `node` | `string` |
| `process.argv[1]` | Path `index.js` | `string` |
| `process.argv[2]` | `"diskon"` (`command`) | `string` |
| `process.argv.slice(3)` | `["Laptop", "10000000", "10"]` (`params`) | `string[]` |

```js
const command = process.argv[2];
const params = process.argv.slice(3);
const [nama, hargaRaw, diskonRaw] = params;
const harga = Number(hargaRaw);
```

---

## 3. Template Validasi Cepat di Controller

```js
if (!command) {
  return View.error("Command wajib diisi");
}
if (params.length < 2) {
  return View.error("Params tidak lengkap");
}
const angka = Number(params[1]);
if (Number.isNaN(angka) || angka <= 0) {
  return View.error("Angka harus bernilai positif");
}
```

---

## 4. Struktur Folder MVC Modular (Jika Dipecah ke Banyak File)

```text
app-mvc/
├── models/
│   └── ProdukModel.js
├── views/
│   └── ProdukView.js
├── controllers/
│   └── ProdukController.js
└── index.js   (entry point: panggil ProdukController)
```

---

## 5. Tips Uji CLI di Terminal

- Gunakan tanda kutip untuk argumen berspasi: `node index.js tambah "Mouse Wireless" 150000`.
- Selalu uji minimal 4 kasus: (1) command valid, (2) command tak dikenal, (3) params kurang, (4) angka negatif / bukan angka (`abc`).

---

[← Kembali ke Daftar Resources](./README.md)
