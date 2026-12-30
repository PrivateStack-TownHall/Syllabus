# Pengenalan Arsitektur MVC dan Input CLI (process.argv)

## Tujuan Pembelajaran

- Memahami macam-macam **Design Pattern** (*Creational*, *Structural*, *Behavioral*, dan *Architectural*) serta posisi **MVC** di antaranya
- Memahami konsep arsitektur **MVC (Model–View–Controller)** dan alasan pemisahan tanggung jawab (*Separation of Concerns*)
- Mampu membedakan tugas spesifik **Model** (data & logika bisnis), **View** (tampilan output), dan **Controller** (pengatur alur & validasi input)
- Mampu membaca argumen command-line di Node.js menggunakan pola `command` dan `params` dari `process.argv`
- Mampu membangun aplikasi CLI multi-command (`tambah`, `diskon`) lengkap dengan validasi input di Controller

## Gambaran & Alur Konsep

**MVC (Model–View–Controller)** memisahkan aplikasi menjadi tiga lapisan dengan batas tanggung jawab tegas. Dalam aplikasi CLI Node.js, pengguna mengetik perintah di terminal → **Controller** membaca `process.argv` & memvalidasi → **Model** memproses data/rumus bisnis → **View** memformat dan menampilkan hasil ke layar.

```mermaid
flowchart LR
    USER["User CLI (node index.js tambah Mouse 150000)"] --> CTRL["Controller (Baca process.argv + Validasi)"]
    CTRL -- "Buat / Olah Data" --> MODEL["Model (Class Data & Rumus Bisnis)"]
    MODEL -- "Hasil Data" --> CTRL
    CTRL -- "Kirim Data Siap Tampil" --> VIEW["View (Format & console.log)"]
    VIEW --> OUT["Output Terminal"]
```

## Pembahasan Materi Inti

### 1. Mengenal Macam-Macam Design Pattern

**Design Pattern** adalah pola solusi yang sudah teruji secara luas untuk menyelesaikan masalah desain kode dan arsitektur yang berulang di dunia pengembangan perangkat lunak. Design Pattern bukan potongan kode copy-paste, melainkan **cetak biru cara berpikir** yang membuat kode mudah dirawat, diskalakan, dan dipahami oleh tim.

Secara umum, Design Pattern terbagi ke dalam **3 kategori klasik (Gang of Four / GoF)** untuk level class/object serta **Architectural Patterns** untuk struktur tingkat aplikasi (tempat **MVC** berada):

| Kategori | Fokus Utama | Pattern Populer | Contoh Nyata di JavaScript / Node.js |
| --- | --- | --- | --- |
| **Creational** | Cara membuat object secara fleksibel & terkontrol | **Singleton**, **Factory**, **Builder** | 1 koneksi database bersama (*Singleton*); fungsi `buatKendaraan("mobil")` (*Factory*) |
| **Structural** | Cara menyusun & menghubungkan class/object jadi struktur besar | **Adapter**, **Decorator**, **Facade** | Pembungkus API pihak ketiga (*Adapter*); middleware Express (*Decorator/Chain*) |
| **Behavioral** | Cara object berkomunikasi & membagi algoritma/tanggung jawab | **Observer**, **Strategy**, **Command** | `addEventListener` / `EventEmitter` (*Observer*); rumus diskon berbeda (*Strategy*) |
| **Architectural** | Struktur tingkat aplikasi secara menyeluruh | **MVC**, **MVVM**, **Layered (Controller–Service–Repo)** | Aplikasi Express/CLI (**MVC**); Vue/UI reaktif (**MVVM**); REST API (**Layered**) |

#### Ringkasan Pattern yang Paling Sering Kamu Temui

1. **Singleton (Creational)**: memastikan sebuah class hanya memiliki **satu instance tunggal** di seluruh aplikasi (misalnya konfigurasi global atau pool koneksi database).
2. **Factory (Creational)**: menyediakan fungsi/method pembuat object sehingga pemanggil tidak perlu tahu detail `new Subclass(...)` mana yang dibuat (contoh: `buatPasien(nama, kategori)` yang mengembalikan `PasienDarurat`, `PasienBPJS`, atau `Pasien`).
3. **Observer (Behavioral)**: satu sumber (*subject*) memberi notifikasi otomatis ke banyak pendengar (*listeners*) saat terjadi perubahan — inilah dasar kerja `button.addEventListener("click", ...)` di browser dan `EventEmitter` di Node.js.
4. **Strategy (Behavioral)**: memisahkan variasi algoritma (misalnya metode pembayaran Transfer, E-Wallet, Kartu Kredit, atau tarif parkir Mobil vs Motor) agar mudah ditukar tanpa `if/else` raksasa.
5. **MVC — Model–View–Controller (Architectural)**: memisahkan aplikasi menjadi lapisan data/bisnis (**Model**), tampilan (**View**), dan pengendali alur (**Controller**) — menjadi fokus utama modul ini dan dasar banyak framework web modern.

```js
// Contoh mini Factory Pattern (Creational) di JavaScript
function buatNotifikasi(tipe) {
  if (tipe === "email") return { kirim: (msg) => console.log(`[EMAIL] ${msg}`) };
  if (tipe === "sms") return { kirim: (msg) => console.log(`[SMS] ${msg}`) };
  throw new Error("Tipe notifikasi tidak dikenali");
}

const notif = buatNotifikasi("email");
notif.kirim("Pesanan kamu sedang diproses");
```

### 2. Tanggung Jawab Tegas: Model vs View vs Controller

- **Model (`ProdukModel`)**: bertanggung jawab atas **struktur data dan logika bisnis** (misalnya menyimpan `nama`, `harga`, dan menghitung `hitungDiskon(persen)`). Model **tidak boleh** membaca `process.argv` dan idealnya tidak mencetak tampilan akhir.
- **View (`ProdukView`)**: bertanggung jawab **hanya pada presentasi/format tampilan** (`Nama: Mouse, Harga: Rp150000`). View tidak boleh menghitung diskon atau memvalidasi command.
- **Controller (`ProdukController`)**: menjadi **koordinator/penghubung** — membaca input pengguna (`process.argv`), memvalidasi command dan parameter, mengonversi tipe data (`Number(...)`), memanggil Model, lalu meneruskan hasilnya ke View.

### 3. Membaca Input CLI dengan Pola `command` & `params` (`process.argv`)

Di Node.js, `process.argv` adalah array berisi seluruh argumen baris perintah:
- `process.argv[0]` → path executable Node.js
- `process.argv[1]` → path file `.js` yang dijalankan
- **`process.argv[2]`** → `command` (aksi utama, misalnya `"tambah"` atau `"diskon"`)
- **`process.argv.slice(3)`** → `params` (array seluruh parameter setelah command)

```js
// Command: node index.js tambah Mouse 150000
const command = process.argv[2];      // "tambah"
const params = process.argv.slice(3); // ["Mouse", "150000"]
const [nama, hargaRaw] = params;      // destructuring params
const harga = Number(hargaRaw);       // WAJIB konversi string -> number!
```

### 4. Validasi Input di Controller Sebelum Masuk Model

Semua elemen `process.argv` **selalu bertipe `string`**, dan pengguna bisa saja salah mengetik command, lupa mengirim parameter, atau memasukkan harga negatif (`-1000`). Controller bertugas menjadi "satpam" di pintu depan memakai *early return*:

```js
if (!nama || !hargaRaw) {
  console.log("Params tidak lengkap. Contoh: node index.js tambah <nama> <harga>");
  return;
}
const harga = Number(hargaRaw);
if (Number.isNaN(harga) || harga <= 0) {
  console.log("Harga tidak valid");
  return;
}
```

### 5. Routing Multi-Command di Controller

Dengan `switch (command)`, satu aplikasi CLI dapat mendukung banyak perintah layaknya `git` (`tambah`, `diskon`, `hapus`, dll.) — masing-masing membaca jumlah `params` sesuai kebutuhannya dan menampilkan `"Command tidak dikenali"` pada cabang `default`.

## Contoh Implementasi Lengkap

Contoh utuh aplikasi CLI MVC Manajemen Produk yang mendukung 2 command (`tambah` dan `diskon`) lengkap dengan validasi di Controller:

```js
// === MODEL ===
class ProdukModel {
  constructor(nama, harga) {
    this.nama = nama;
    this.harga = harga;
  }

  hitungDiskon(persen) {
    return this.harga - (this.harga * persen) / 100;
  }
}

// === VIEW ===
const ProdukView = {
  tampilkanProduk(produk) {
    console.log(`Nama: ${produk.nama}, Harga: Rp${produk.harga}`);
  },
  tampilkanDiskon(produk, hargaAkhir) {
    console.log(`Nama: ${produk.nama}, Harga Setelah Diskon: Rp${hargaAkhir}`);
  },
  tampilkanError(pesan) {
    console.log(pesan);
  },
};

// === CONTROLLER ===
function ProdukController() {
  const command = process.argv[2];
  const params = process.argv.slice(3);

  switch (command) {
    case "tambah": {
      const [nama, hargaRaw] = params;
      const harga = Number(hargaRaw);
      if (!nama || !hargaRaw) return ProdukView.tampilkanError("Params tidak lengkap");
      if (Number.isNaN(harga) || harga <= 0) return ProdukView.tampilkanError("Harga tidak valid");
      const produk = new ProdukModel(nama, harga);
      return ProdukView.tampilkanProduk(produk);
    }
    case "diskon": {
      const [nama, hargaRaw, persenRaw] = params;
      const harga = Number(hargaRaw);
      const persen = Number(persenRaw);
      if (!nama || Number.isNaN(harga) || Number.isNaN(persen)) {
        return ProdukView.tampilkanError("Params diskon tidak valid");
      }
      const produk = new ProdukModel(nama, harga);
      return ProdukView.tampilkanDiskon(produk, produk.hitungDiskon(persen));
    }
    default:
      return ProdukView.tampilkanError("Command tidak dikenali");
  }
}

ProdukController();
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Lupa mengonversi elemen `params` dari `string` menjadi `number`:**
  *Penyebab:* `process.argv` selalu berisi string; menjumlahkan `"150000" + 10000` menghasilkan `"15000010000"`, bukan `160000`.
  *Solusi:* Selalu konversi memakai `Number(hargaRaw)` lalu cek `Number.isNaN(harga)`.
- **Menaruh `process.argv` di dalam Model atau menghitung diskon di dalam View:**
  *Penyebab:* Melanggar *Separation of Concerns*, sehingga Model/View tidak bisa dipakai ulang di web API atau unit test.
  *Solusi:* Hanya **Controller** yang menyentuh `process.argv`, hanya **Model** yang menghitung bisnis, hanya **View** yang mencetak tampilan.
- **Mengirim teks berspasi di terminal tanpa tanda kutip (`node index.js tambah Mouse Gaming 150000`):**
  *Penyebab:* Terminal memecah argumen berdasarkan spasi, sehingga `params[0] = "Mouse"`, `params[1] = "Gaming"`, `params[2] = "150000"`.
  *Solusi:* Bungkus argumen berspasi dengan tanda kutip: `node index.js tambah "Mouse Gaming" 150000`.
- **Lupa menulis `return` setelah pesan validasi error di Controller:**
  *Penyebab:* Program tetap melanjutkan pembuatan Model dan mencetak output yang rusak setelah mencetak pesan error.
  *Solusi:* Selalu hentikan eksekusi dengan `return` setiap kali validasi gagal.

## Checklist Pemahaman

- [ ] Memahami 4 kelompok utama Design Pattern (*Creational*, *Structural*, *Behavioral*, *Architectural*) serta posisi MVC di antaranya
- [ ] Mampu membedakan tanggung jawab Model, View, dan Controller secara tegas
- [ ] Mampu mengekstrak `command` (`process.argv[2]`) dan `params` (`process.argv.slice(3)`)
- [ ] Selalu melakukan validasi command, kelengkapan params, dan konversi `Number()` di Controller
- [ ] Mampu membangun CLI multi-command (`tambah`, `diskon`) dengan `switch (command)`

---

[← Kembali ke Daftar Lessons](../README.md)
