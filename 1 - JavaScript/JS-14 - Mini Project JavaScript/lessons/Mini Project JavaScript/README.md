# Membangun Mini Project JavaScript End-to-End

## Tujuan Pembelajaran

- Mampu mengintegrasikan variabel, percabangan, perulangan, function, array, object, ES6, dan array methods dalam satu proyek utuh
- Mampu merancang validasi input, penanganan edge case, dan pemisahan fungsi berbasis tanggung jawab (*modular thinking*)
- Mampu membangun fitur pencarian (*case-insensitive*), CRUD Data Buku, To-Do List, dan Kalkulator Kasir lengkap dengan diskon & struk
- Mampu menguji seluruh skenario normal maupun skenario error sebelum menyerahkan aplikasi

## Gambaran & Alur Konsep

Di modul puncak ini, kamu bertransisi dari mengerjakan soal-soal kecil yang terpisah menjadi membangun **program utuh** (To-Do List, CRUD & Pencarian Buku, Kalkulator Kasir). Kuncinya adalah memecah masalah besar menjadi fungsi-fungsi kecil yang masing-masing mudah dibaca, divalidasi, dan diuji.

```mermaid
flowchart TD
    REQ["1. Pahami Spesifikasi & Edge Case"] --> DATA["2. Rancang Struktur Data (Array of Objects)"]
    DATA --> FN["3. Pecah Jadi Fungsi Kecil (CRUD, Validasi, Hitung, Format)"]
    FN --> TEST["4. Uji Kasus Normal + Kasus Error"]
    TEST -- "Ada Bug" --> FN
    TEST -- "Semua Lulus" --> DONE["Mini Project Siap!"]
```

## Pembahasan Materi Inti

### 1. Dekomposisi Masalah: Pecah Jadi Fungsi Kecil

Jangan menaruh seluruh logika aplikasi kasir atau CRUD buku di dalam satu fungsi sepanjang 150 baris. Pisahkan setiap tanggung jawab:
- **Fungsi Validasi**: memeriksa tipe data, string kosong, atau angka negatif sejak awal (*guard clause*).
- **Fungsi Data (CRUD & Pencarian)**: `tambahBuku`, `cariBuku`, `editBuku`, `hapusBuku`.
- **Fungsi Perhitungan**: `hitungSubtotal`, `hitungDiskon`, `hitungTotalAkhir`.
- **Fungsi Presentasi**: `cetakStruk` / `tampilkanDaftar`.

### 2. Validasi Input & Pencarian Case-Insensitive

Fitur pencarian buku atau produk di dunia nyata wajib **case-insensitive** dan mengabaikan spasi berlebih agar pengguna yang mengetik `"  laskar "` tetap menemukan `"Laskar Pelangi"`:

```js
function cariBuku(daftar, keyword) {
  if (typeof keyword !== "string" || !keyword.trim()) return [];
  const q = keyword.trim().toLowerCase();
  return daftar.filter(
    (b) => b.judul.toLowerCase().includes(q) || b.penulis.toLowerCase().includes(q)
  );
}
```

### 3. Merancang Alur Kalkulator Kasir & Diskon Bertingkat

Dalam aplikasi kasir, selalu hitung **subtotal item** (`harga * jumlah`) terlebih dahulu, jumlahkan seluruh keranjang memakai `.reduce()`, lalu hitung potongan diskon dan total akhir. Pisahkan nilai angka mentah (untuk perhitungan) dari format teks tampilan (seperti `Rp76.500`) agar tidak terjadi bug `NaN` saat menjumlahkan string berformat mata uang.

### 4. Menguji Kasus Normal dan Edge Case

Sebelum menganggap mini project selesai, uji minimal 4 kategori skenario: (1) **happy path** (data normal), (2) **batas tepi** (keranjang kosong, diskon `0%` atau `100%`, nilai batas `75`/`100`), (3) **input tidak valid** (string kosong, angka negatif, `null`), dan (4) **ID tidak ditemukan** saat edit/hapus.

## Contoh Implementasi Lengkap

Contoh mini project **Kalkulator Kasir Sederhana** yang bersih, tervalidasi, menggunakan ES6 + array methods, dan memisahkan perhitungan dari pencetakan struk:

```js
const formatRupiah = (angka) => `Rp${angka.toLocaleString("id-ID")}`;

function buatKasir() {
  let keranjang = [];

  function tambahBarang(nama, harga, jumlah) {
    if (typeof nama !== "string" || !nama.trim()) throw new Error("Nama barang wajib diisi");
    if (typeof harga !== "number" || harga < 0) throw new Error("Harga tidak valid");
    if (typeof jumlah !== "number" || jumlah <= 0) throw new Error("Jumlah harus > 0");
    keranjang = [...keranjang, { nama: nama.trim(), harga, jumlah }];
  }

  function hitungRingkasan(persenDiskon = 0) {
    const subtotal = keranjang.reduce((sum, item) => sum + item.harga * item.jumlah, 0);
    const diskon = (subtotal * persenDiskon) / 100;
    const totalAkhir = subtotal - diskon;
    return { subtotal, diskon, totalAkhir };
  }

  function cetakStruk(persenDiskon = 0) {
    const { subtotal, diskon, totalAkhir } = hitungRingkasan(persenDiskon);
    console.log("=== STRUK BELANJA ===");
    keranjang.forEach(({ nama, harga, jumlah }) => {
      console.log(`${nama} x${jumlah} = ${formatRupiah(harga * jumlah)}`);
    });
    console.log(`Subtotal   : ${formatRupiah(subtotal)}`);
    console.log(`Diskon ${persenDiskon}% : -${formatRupiah(diskon)}`);
    console.log(`Total Akhir: ${formatRupiah(totalAkhir)}`);
  }

  return { tambahBarang, hitungRingkasan, cetakStruk };
}

const kasir = buatKasir();
kasir.tambahBarang("Kopi", 20000, 2);
kasir.tambahBarang("Roti", 15000, 3);
kasir.cetakStruk(10);
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Memformat angka menjadi `"Rp40.000"` terlalu dini sebelum dijumlahkan:**
  *Penyebab:* Menjumlahkan string `"Rp40.000" + "Rp45.000"` menghasilkan gabungan string, bukan `85000`.
  *Solusi:* Simpan dan hitung seluruh nominal sebagai `number` murni; format menjadi `"Rp..."` hanya di lapisan tampilan/struk.
- **Lupa membuat pencarian *case-insensitive*:**
  *Penyebab:* `"Laskar Pelangi".includes("laskar")` bernilai `false` karena perbedaan huruf kapital.
  *Solusi:* Ubah kedua sisi menjadi `.toLowerCase()` dan bersihkan spasi dengan `.trim()`.
- **Menggunakan indeks array sebagai ID permanen saat hapus item:**
  *Penyebab:* Jika item indeks `0` dihapus, indeks semua item setelahnya bergeser sehingga ID lama menunjuk ke data yang salah.
  *Solusi:* Simpan field `id` unik (misalnya `let nextId = 1; id: nextId++`) pada setiap object item.
- **Tidak menguji skenario data kosong atau input salah:**
  *Penyebab:* Aplikasi berjalan baik untuk 1 contoh saja, namun crash saat keranjang kosong atau keyword pencarian kosong.
  *Solusi:* Tambahkan guard clause di setiap fungsi dan uji minimal 1 skenario error untuk setiap fitur.

## Checklist Pemahaman

- [ ] Mampu memecah spesifikasi mini project menjadi struktur data dan fungsi-fungsi kecil yang rapi
- [ ] Menerapkan validasi input (*guard clause*) untuk angka negatif, tipe salah, dan string kosong
- [ ] Mampu menggabungkan CRUD, pencarian case-insensitive, dan perhitungan diskon/total memakai array methods + ES6
- [ ] Semua fungsi dan skenario uji (normal + edge case) teruji tanpa error di Node.js

---

[← Kembali ke Daftar Lessons](../README.md)
