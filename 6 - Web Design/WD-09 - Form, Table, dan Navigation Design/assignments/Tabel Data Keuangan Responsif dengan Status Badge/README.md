# Assignment 2 - Tabel Data Keuangan Responsif dengan Status Badge

## Gambaran Tugas

Menampilkan tabel riwayat transaksi pembayaran adalah ujian nyata ketelitian seorang web designer. Tanpa struktur semantik dan perataan kolom yang tepat, deretan kode invoice, tanggal, status pembayaran, dan angka rupiah akan terlihat berantakan serta merusak tampilan mobile.

Pada tugas ini kamu akan merancang komponen **Tabel Riwayat Transaksi Keuangan** berisi minimal 8 baris data lengkap dengan `<thead>`, `<tbody>`, dan baris rekapitulasi total pada `<tfoot>`, tiga warna *Status Pill Badge* (`Paid`, `Pending`, `Canceled`), perataan angka presisi `tabular-nums`, serta pembungkus `overflow-x: auto`.

## Prasyarat & Struktur Folder

Siapkan struktur folder kerja berikut:

```txt
assignment-2-tabel-data-keuangan/
├── index.html
├── css/
│   └── styles.css
└── images/
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Kartu Header Ringkasan & Wrapper Responsif**: Di `index.html`, buat judul halaman *"Laporan Transaksi Bulanan"* dan pembungkus `<div class="table-container" tabindex="0" role="region" aria-labelledby="judul-tabel">` dengan properti CSS `width: 100%; overflow-x: auto;`.
2. **Langkah 2 — Bangun Tabel Semantik (`<caption>`, `<thead>`, `<tbody>`, `<tfoot>`)**:
   - Sertakan `<caption id="judul-tabel">` (boleh ditata rapi di bagian atas tabel).
   - Di dalam `<thead>`, buat 5 kolom `<th scope="col">`: **Invoice ID**, **Tanggal**, **Pelanggan**, **Status**, dan **Nominal (Rp)**.
   - Di dalam `<tbody>`, isi minimal **8 baris transaksi** realistis dengan variasi ketiga status pembayaran.
   - Di dalam `<tfoot>`, buat baris rekapitulasi **Total Pembayaran Lunas** menggunakan `colspan="4"` pada label kiri dan total nominal rata kanan di kolom kelima.
3. **Langkah 3 — Tata Garis Tabel, Zebra Striping & Hover Baris**: Terapkan `border-collapse: collapse; width: 100%; min-width: 680px;` pada `.finance-table`. Gunakan `tbody tr:nth-child(even)` untuk zebra striping halus dan `tbody tr:hover` untuk menyorot baris yang sedang dibaca kursor.
4. **Langkah 4 — Sejajarkan Kolom Angka & Kode Monospace/Tabular**: Berikan class `.col-num` pada `<th>` maupun `<td>` kolom **Nominal** dengan `text-align: right; font-variant-numeric: tabular-nums; font-weight: 600;` sehingga digit titik ribuan dari baris pertama hingga baris total sejajar lurus vertikal!
5. **Langkah 5 — Buat 3 Varian Status Badge**: Desain pill badge kompak (`.badge-paid` hijau, `.badge-pending` amber, `.badge-canceled` merah/abu) yang kontras dan tidak terpotong ke baris baru (`white-space: nowrap`).

## Spesifikasi Elemen & Panduan Kode

| Elemen Tabel | Struktur / Selector | Aturan CSS Wajib |
| --- | --- | --- |
| Pembungkus Tabel | `.table-container` | `width: 100%; overflow-x: auto; border: 1px solid #e2e8f0; border-radius: 16px` |
| Elemen `<table>` | `.finance-table` | `width: 100%; min-width: 680px; border-collapse: collapse` |
| Sel Header | `thead th[scope="col"]` | Latar lembut `#f8fafc`, huruf kapital kecil/tegas, border bawah |
| Kolom Nominal | `th.col-num, td.col-num` | `text-align: right; font-variant-numeric: tabular-nums; white-space: nowrap` |
| Baris Data | `tbody tr:nth-child(even)` & `:hover` | Zebra striping lembut & sorotan baris saat disorot mouse |
| Baris Total | `tfoot th, tfoot td` | Font tebal `700`, `border-top: 2px solid #cbd5e1`, latar pembeda halus |

**Contoh Kerangka Awal HTML & CSS Tabel:**

```html
<div class="table-container" tabindex="0" role="region" aria-labelledby="table-heading">
  <table class="finance-table">
    <caption id="table-heading">Daftar Transaksi Masuk — Kuartal II 2026</caption>
    <thead>
      <tr>
        <th scope="col">Invoice ID</th>
        <th scope="col">Tanggal</th>
        <th scope="col">Pelanggan</th>
        <th scope="col">Status</th>
        <th scope="col" class="col-num">Nominal</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="mono">INV-2026-101</td>
        <td><time datetime="2026-04-02">02 Apr 2026</time></td>
        <td>PT Mahakarya Digital</td>
        <td><span class="badge badge-paid">Paid</span></td>
        <td class="col-num">Rp12.500.000</td>
      </tr>
      <!-- Lengkapi hingga minimal 8 baris transaksi -->
    </tbody>
    <tfoot>
      <tr>
        <th scope="row" colspan="4">Total Transaksi Terverifikasi (Paid)</th>
        <td class="col-num">Rp38.750.000</td>
      </tr>
    </tfoot>
  </table>
</div>
```

```css
.table-container {
  width: 100%;
  overflow-x: auto;
  background-color: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 16px;
}

.finance-table {
  width: 100%;
  min-width: 680px;
  border-collapse: collapse;
}

.finance-table caption {
  padding: 18px 20px;
  text-align: left;
  font-weight: 700;
  font-size: 1.05rem;
  border-bottom: 1px solid #e2e8f0;
}

.finance-table th,
.finance-table td {
  padding: 14px 20px;
  text-align: left;
  border-bottom: 1px solid #f1f5f9;
}

.finance-table .col-num {
  text-align: right;
  font-variant-numeric: tabular-nums;
  white-space: nowrap;
}
```

## Panduan Pengujian Mandiri

1. **Uji Scroll Horizontal Terisolasi di Mobile `375px`**: Buka Chrome DevTools Device Toolbar pada ukuran `375px`. Geser area tabel ke kiri dan kanan: pastikan **hanya isi di dalam kotak `.table-container` yang bergulir**, sedangkan judul halaman dan padding luar halaman tetap diam terkunci rapi!
2. **Periksa Kelurusan Digit Angka**: Bandingkan baris transaksi bernilai jutaan (`Rp1.250.000`) dan puluhan juta (`Rp12.500.000`); pastikan posisi titik pemisah ribuan lurus vertikal dari atas sampai ke baris `<tfoot>`.
3. **Cek Kontras Ketiga Badge**: Verifikasi kontras teks `Paid`, `Pending`, dan `Canceled` di DevTools Color Picker (`>= 4.5:1`).

## Checklist Pengumpulan

- [ ] Struktur semantik tabel lengkap menggunakan `<caption>`, `<thead>`, `<tbody>`, `<tfoot>`, dan atribut `scope` pada `<th>`
- [ ] Memuat minimal 8 baris data transaksi dengan ketiga varian status badge (`Paid`, `Pending`, `Canceled`)
- [ ] Kolom nominal rata kanan (`text-align: right`) baik pada header, isi, maupun footer, serta memakai `font-variant-numeric: tabular-nums`
- [ ] Memiliki efek zebra striping halus dan hover highlight pada baris `<tbody>`
- [ ] Dibungkus container `overflow-x: auto` sehingga halaman utama bebas rusak/bocor pada lebar `375px`

---

[← Kembali ke Daftar Assignment](../README.md)
