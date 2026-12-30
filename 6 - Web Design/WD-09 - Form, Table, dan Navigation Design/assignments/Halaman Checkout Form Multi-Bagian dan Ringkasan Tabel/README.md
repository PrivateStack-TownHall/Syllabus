# Assignment 4 - Halaman Checkout Form Multi-Bagian dan Ringkasan Tabel

## Gambaran Tugas

Halaman **Checkout E-Commerce** adalah titik temu seluruh materi modul ini dalam skenario bisnis paling kritis: navigasi langkah progres (*breadcrumb step*), formulir multi-bagian terstruktur untuk alamat pengiriman dan pilihan pembayaran, serta tabel ringkasan pesanan yang transparan di kolom samping.

Pada tugas ini kamu akan membangun halaman Checkout responsif 2 kolom (Form Pengiriman & Pembayaran di kiri + Panel Ringkasan Tabel Pesanan *sticky* di kanan pada layar desktop, serta menumpuk 1 kolom dengan tombol bayar *full-width* di layar mobile).

## Prasyarat & Struktur Folder

Siapkan struktur folder proyek berikut:

```txt
assignment-4-checkout-multibagian/
├── index.html
├── css/
│   └── styles.css
└── images/
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Header Minimalis Checkout & Jejak Langkah (Breadcrumb)**: Di bagian atas halaman, tampilkan brand toko, indikator keamanan singkat, serta `<nav aria-label="Langkah Checkout">` berisi `<ol>` 3 tahap: *1. Keranjang → **2. Pengiriman & Pembayaran** (`aria-current="step"`) → 3. Konfirmasi*.
2. **Langkah 2 — Bangun Kolom Kiri: Form Multi-Bagian dengan `<fieldset>` & `<legend>`**: Buat `<form id="checkout-form" class="checkout-form">` yang terbagi ke dalam minimal **2 blok `<fieldset>`**:
   - **Fieldset 1 — Data & Alamat Pengiriman**: Nama Penerima, Nomor Telepon (`type="tel"`), Provinsi/Kota (`<select>`), Alamat Lengkap (`<textarea rows="3">`), dan Kode Pos (`inputmode="numeric" pattern="[0-9]{5}"`).
   - **Fieldset 2 — Metode Pembayaran (Custom Radio Cards)**: Minimal 3 pilihan radio (`name="paymentMethod"`, misalnya *Virtual Account Bank*, *QRIS Instan*, *Kartu Kredit/Debit*) yang ditata sebagai kartu klik penuh menggunakan pola `input[type="radio"]:checked + label` atau `.radio-card:has(input:checked)`.
3. **Langkah 3 — Bangun Kolom Kanan: Tabel Ringkasan Pesanan Sticky**: Di dalam `<aside class="order-summary">`, pasang `position: sticky; top: 24px;` (aktif di desktop `>= 960px`). Tampilkan `<table class="summary-table">` yang memuat minimal 3 barang belanjaan (Nama Produk + qty & Subtotal rata kanan) di `<tbody>`, diikuti baris **Subtotal**, **Ongkos Kirim**, **Diskon/Pajak**, dan **Total Tagihan** di `<tfoot>` memakai `font-variant-numeric: tabular-nums`.
4. **Langkah 4 — Hubungkan Tombol Bayar Utama**: Letakkan tombol CTA utama `<button type="submit" form="checkout-form" class="btn-pay">Bayar Sekarang — Rp645.000</button>` dengan tinggi minimal `48px` dan lebar penuh `width: 100%` agar menonjol jelas baik di desktop maupun di layar mobile.
5. **Langkah 5 — Uji Responsivitas & Validasi HTML5**: Pastikan di layar `375px` kolom form dan ringkasan pesanan bertumpuk vertikal 1 kolom tanpa ada tabel atau kartu radio yang meluber.

## Spesifikasi Elemen & Panduan Kode

| Komponen Halaman | Elemen HTML Semantik | Spesifikasi CSS & UX Utama |
| --- | --- | --- |
| Navigasi Tahap | `<nav aria-label="Langkah Checkout">` + `<ol>` | Menandai langkah aktif dengan `aria-current="step"` |
| Seksi Form | `<fieldset>` + `<legend>` | Pengelompokan jelas dengan kartu bersih & validasi `:user-invalid` |
| Pilihan Pembayaran | `<input type="radio" name="payment">` + `<label>` | Seluruh kotak kartu dapat diklik & berubah border saat terpilih |
| Tabel Ringkasan | `<table>` (`<thead>`, `<tbody>`, `<tfoot>`) | Angka rata kanan, `tabular-nums`, sticky di desktop (`top: 24px`) |
| Tombol Submit | `<button type="submit" class="btn-pay">` | `width: 100%; min-height: 48px`, kontras tinggi, fokus jelas |

**Contoh Pola Custom Radio Card Pembayaran & Grid Checkout:**

```html
<fieldset class="form-section">
  <legend>2. Pilih Metode Pembayaran</legend>
  <div class="payment-options">
    <label class="radio-card">
      <input type="radio" name="payment" value="qris" checked />
      <span class="radio-content">
        <strong>QRIS Instan</strong>
        <small>Verifikasi otomatis tanpa biaya admin tambahan</small>
      </span>
    </label>

    <label class="radio-card">
      <input type="radio" name="payment" value="va" />
      <span class="radio-content">
        <strong>Transfer Virtual Account</strong>
        <small>BCA, Mandiri, BNI, BRI</small>
      </span>
    </label>
  </div>
</fieldset>
```

```css
.checkout-grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 32px;
}

@media (min-width: 960px) {
  .checkout-grid {
    grid-template-columns: minmax(0, 1.5fr) minmax(320px, 1fr);
    align-items: start;
  }

  .order-summary {
    position: sticky;
    top: 24px;
  }
}

.radio-card {
  display: flex;
  align-items: flex-start;
  gap: 12px;
  padding: 16px;
  border: 1px solid #cbd5e1;
  border-radius: 12px;
  cursor: pointer;
  transition: border-color 0.15s ease, background-color 0.15s ease;
}

.radio-card:has(input:checked) {
  border: 2px solid #2563eb;
  background-color: #eff6ff;
}

.radio-card:has(input:focus-visible) {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}
```

## Panduan Pengujian Mandiri

1. **Uji Pemilihan Radio Card via Keyboard Panah**: Fokuskan ke pilihan pembayaran pertama memakai `Tab`, lalu tekan tombol panah **Bawah** (`↓`) dan **Atas** (`↑`) di keyboard; pastikan pilihan berpindah mulus antar metode pembayaran dan border biru kartu aktif ikut berpindah.
2. **Uji Validasi Submit Kosong**: Klik tombol **Bayar Sekarang** sebelum mengisi alamat; pastikan validasi HTML5 memfokuskan otomatis ke field wajib pertama yang belum diisi dan state `:user-invalid` menandai kolom yang keliru.
3. **Uji Viewport `375px`, `768px`, dan `1280px`**: Pastikan di `1280px` panel ringkasan pesanan di kanan tetap menempel saat form kiri di-scroll, sedangkan di `375px` semuanya bertumpuk 1 kolom tanpa horizontal scroll.

## Checklist Pengumpulan

- [ ] Menyertakan navigasi langkah checkout (*step breadcrumb*) yang semantik
- [ ] Form dikelompokkan secara aksesibel menggunakan minimal 2 `<fieldset>` dan `<legend>` lengkap dengan `<label>` di tiap input
- [ ] Metode pembayaran menggunakan *Custom Radio Cards* yang menyorot kartu terpilih dan dapat dioperasikan dengan keyboard
- [ ] Panel ringkasan pesanan menggunakan `<table>` semantik dengan kolom nominal rata kanan (`tabular-nums`) dan bersifat sticky di desktop
- [ ] Responsif penuh di `375px`–`1280px` dengan tombol bayar full-width dan lolos audit Lighthouse Accessibility (`>= 95`)

---

[← Kembali ke Daftar Assignment](../README.md)
