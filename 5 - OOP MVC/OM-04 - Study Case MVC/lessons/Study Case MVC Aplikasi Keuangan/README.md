# Study Case MVC: Aplikasi Keuangan CLI

## Tujuan Pembelajaran

- Mampu menerapkan arsitektur MVC + OOP pada studi kasus nyata (pencatatan transaksi dan perhitungan saldo)
- Mampu merancang Model transaksi dengan method bisnis (`hitungSaldoAkhir`) terpisah dari Controller dan View
- Mampu menyusun validasi berlapis (*command* → kelengkapan *params* → *jenis transaksi* → *nominal positif*)
- Mampu menangani argumen CLI berspasi dan menyajikan laporan ringkasan transaksi yang konsisten melalui View

## Gambaran & Alur Konsep

Pada studi kasus **Aplikasi Keuangan CLI**, kita membawa konsep MVC dari sekadar contoh mainan ke alur bisnis sesungguhnya: memvalidasi jenis transaksi (`Pemasukan` vs `Pengeluaran`), menjaga nominal selalu positif, menghitung perubahan saldo di Model, dan menampilkan ringkasan bersih lewat View.

```mermaid
flowchart TD
    CLI["node index.js tambah-transaksi Pengeluaran 250000 Belanja"] --> V1{"1. Cek Command?"}
    V1 -- "Salah" --> ERR["View.error()"]
    V1 -- "Cocok" --> V2{"2. Cek Jenis (Pemasukan/Pengeluaran)?"}
    V2 -- "Salah" --> ERR
    V2 -- "Valid" --> V3{"3. Cek Jumlah > 0?"}
    V3 -- "Salah" --> ERR
    V3 -- "Valid" --> MOD["TransaksiModel: hitungSaldoAkhir(saldoAwal)"]
    MOD --> VW["TransaksiView: Cetak Ringkasan + Saldo Akhir"]
```

## Pembahasan Materi Inti

### 1. Merancang Model Transaksi & Aturan Bisnis Saldo

Sebelum menulis Controller atau View, rancang dulu entitas datanya (`TransaksiModel`): properti apa yang wajib ada (`jenis`, `jumlah`, `keterangan`) dan perhitungan apa yang menjadi tanggung jawab Model (`hitungSaldoAkhir(saldoAwal)`). Meletakkan rumus saldo di Model membuat logika keuangan mudah diuji dan dipakai ulang oleh banyak command (`tambah-transaksi`, `hitung-saldo`, dll.).

```js
class TransaksiModel {
  constructor(jenis, jumlah, keterangan) {
    this.jenis = jenis;
    this.jumlah = jumlah;
    this.keterangan = keterangan;
  }

  hitungSaldoAkhir(saldoAwal) {
    return this.jenis === "Pemasukan"
      ? saldoAwal + this.jumlah
      : saldoAwal - this.jumlah;
  }
}
```

### 2. Menyusun Urutan Validasi Berlapis di Controller

Urutan validasi yang rapi membuat pesan error akurat dan mudah dipahami pengguna:
1. **Validasi `command`** terlebih dahulu (`"tambah-transaksi"` / `"hitung-saldo"`).
2. **Validasi kelengkapan `params`** (`jenis`, `jumlahRaw`, `keterangan`).
3. **Validasi domain `jenis`** (hanya boleh `"Pemasukan"` atau `"Pengeluaran"`).
4. **Validasi tipe & rentang `jumlah`** (`!Number.isNaN(jumlah) && jumlah > 0`).

### 3. Memisahkan View Detail Transaksi dan View Ringkasan Saldo

Dalam studi kasus dengan banyak tampilan, pecah View menjadi beberapa method fokus: `tampilkanTransaksi(transaksi)` untuk baris `[Pengeluaran] Belanja: Rp250000`, `tampilkanSaldo(saldo)` untuk `Saldo akhir: Rp750000`, dan `tampilkanError(pesan)` untuk pesan penolakan validasi.

### 4. Menguji Seluruh Skenario CLI (Positif & Negatif)

Biasakan menjalankan minimal 4 perintah uji untuk setiap studi kasus CLI: transaksi `Pemasukan`, transaksi `Pengeluaran` dengan keterangan berspasi (`"Makan siang"`), command salah (`cek`), jenis transaksi ilegal (`Investasi`), dan nominal negatif (`-50000`).

## Contoh Implementasi Lengkap

Implementasi lengkap Mini CLI Aplikasi Keuangan dengan saldo awal `1000000`, validasi berlapis, `TransaksiModel`, `TransaksiView`, dan `TransaksiController`:

```js
const SALDO_AWAL = 1000000;
const JENIS_VALID = ["Pemasukan", "Pengeluaran"];

// === MODEL ===
class TransaksiModel {
  constructor(jenis, jumlah, keterangan) {
    this.jenis = jenis;
    this.jumlah = jumlah;
    this.keterangan = keterangan;
  }

  hitungSaldoAkhir(saldoAwal) {
    return this.jenis === "Pemasukan"
      ? saldoAwal + this.jumlah
      : saldoAwal - this.jumlah;
  }
}

// === VIEW ===
const TransaksiView = {
  tampilkanRingkasan(transaksi, saldoAkhir) {
    console.log(`[${transaksi.jenis}] ${transaksi.keterangan}: Rp${transaksi.jumlah}`);
    console.log(`Saldo akhir: Rp${saldoAkhir}`);
  },
  tampilkanError(pesan) {
    console.log(pesan);
  },
};

// === CONTROLLER ===
function TransaksiController() {
  const command = process.argv[2];
  const params = process.argv.slice(3);

  if (command !== "tambah-transaksi") {
    return TransaksiView.tampilkanError("Command tidak dikenali");
  }

  const [jenis, jumlahRaw, keterangan] = params;
  if (!jenis || !jumlahRaw || !keterangan) {
    return TransaksiView.tampilkanError("Params tidak lengkap");
  }
  if (!JENIS_VALID.includes(jenis)) {
    return TransaksiView.tampilkanError("Jenis transaksi tidak valid");
  }

  const jumlah = Number(jumlahRaw);
  if (Number.isNaN(jumlah) || jumlah <= 0) {
    return TransaksiView.tampilkanError("Jumlah harus berupa angka positif");
  }

  const transaksi = new TransaksiModel(jenis, jumlah, keterangan);
  const saldoAkhir = transaksi.hitungSaldoAkhir(SALDO_AWAL);
  TransaksiView.tampilkanRingkasan(transaksi, saldoAkhir);
}

TransaksiController();
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Menerima nilai `0` atau `-50000` karena hanya mengecek `!Number.isNaN(jumlah)`:**
  *Penyebab:* Angka negatif dan `0` bukan `NaN`, sehingga lolos jika tidak dicek `jumlah <= 0`.
  *Solusi:* Gabungkan keduanya: `if (Number.isNaN(jumlah) || jumlah <= 0)`.
- **Mencampur perhitungan saldo di dalam Controller alih-alih Model:**
  *Penyebab:* Jika ada command kedua yang juga butuh hitung saldo, rumus harus disalin ulang dan rawan tidak konsisten.
  *Solusi:* Pindahkan `hitungSaldoAkhir(saldoAwal)` ke dalam `TransaksiModel`.
- **Lupa tanda kutip saat menguji keterangan dua kata (`Makan siang`):**
  *Penyebab:* `params[2]` hanya menangkap `"Makan"` dan `"siang"` terbuang ke `params[3]`.
  *Solusi:* Jalankan di terminal dengan kutip: `node index.js tambah Pengeluaran 20000 "Makan siang"`.
- **Salah urutan validasi (mengecek `jumlah` dulu sebelum mengecek `command`):**
  *Penyebab:* Saat pengguna mengetik command salah `node index.js cek`, pesan yang muncul malah `"Params tidak lengkap"` alih-alih `"Command tidak dikenali"`.
  *Solusi:* Selalu validasi dari lapisan terluar ke terdalam: `command` → kelengkapan `params` → nilai domain (`jenis`, `jumlah`).

## Checklist Pemahaman

- [ ] Mampu merancang `TransaksiModel` lengkap dengan method perhitungan saldo
- [ ] Mampu menyusun urutan validasi berlapis (`command` → `params` → `jenis` → `jumlah > 0`) di Controller
- [ ] Mampu memisahkan tampilan transaksi, saldo akhir, dan pesan error di `TransaksiView`
- [ ] Terbiasa menguji semua Test Case valid maupun invalid di terminal

---

[← Kembali ke Daftar Lessons](../README.md)
