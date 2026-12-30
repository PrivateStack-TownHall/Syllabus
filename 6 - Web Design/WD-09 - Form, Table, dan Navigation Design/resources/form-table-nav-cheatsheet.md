# Cheatsheet — Form, Table & Navigation CSS

Referensi teknis merancang formulir HTML5 yang aksesibel, tabel data yang mudah dipindai serta responsif di layar HP, dan pola komponen navigasi standar industri.

---

## 1. Referensi Tipe Input & Atribut UX Form HTML5

Selalu pasangkan `<label for="id-input">` pada setiap kontrol dan tambahkan `input, button, select, textarea { font: inherit; }` di CSS reset.

| Kebutuhan Data | Elemen & Tipe HTML Terbaik | Atribut Pendukung Mobile & Validasi |
| --- | --- | --- |
| Nama Lengkap | `<input type="text">` | `autocomplete="name" required minlength="2"` |
| Alamat Email | `<input type="email">` | `autocomplete="email" required` (memunculkan tombol `@` di keyboard HP) |
| Nomor Telepon / WA | `<input type="tel">` | `autocomplete="tel" inputmode="tel"` (memunculkan keypad angka telepon) |
| Kode Pos / OTP | `<input type="text">` | `inputmode="numeric" pattern="[0-9]{5}"` |
| Angka Kuantitas | `<input type="number">` | `min="1" max="99" step="1"` |
| Tanggal | `<input type="date">` | `min="2026-01-01"` |
| Pilihan Tunggal (2–4 opsi) | `<input type="radio" name="grup">` | Bungkus grup dalam `<fieldset>` + `<legend>` |
| Pilihan Tunggal (5+ opsi) | `<select>` + `<option>` | Sediakan `<option value="">Pilih...</option>` di urutan pertama |
| Pilihan Jamak / Setuju | `<input type="checkbox">` | Gunakan `name` berbeda atau grup `<fieldset>` |
| Pesan Multi-baris | `<textarea rows="4">` | Tambahkan CSS `resize: vertical;` agar tidak merusak lebar layout |

### Pseudo-Classes State Form Modern

| Pseudo-Class | Kapan Aktif? | Penggunaan Ideal |
| --- | --- | --- |
| `:focus` / `:focus-visible` | Input sedang aktif diketik / difokuskan | Ganti border ke warna aksen + `box-shadow: 0 0 0 3px ...` |
| `:user-invalid` | Isi tidak valid **setelah** pengguna berinteraksi | Border merah `#dc2626` + munculkan pesan bantuan error |
| `:user-valid` | Isi sudah valid setelah pengguna berinteraksi | Border hijau lembut `#16a34a` |
| `:disabled` | Kontrol memiliki atribut `disabled` | Latar abu-abu `#f1f5f9`, `cursor: not-allowed` |
| `:has(input:checked)` | Pembungkus `<label class="card">` saat radio/checkbox di dalamnya terpilih | Membuat *Custom Radio/Checkbox Card* tanpa bergantung urutan sibling |

---

## 2. Anatomi & Pola CSS Tabel Data Responsif

```html
<div class="table-responsive" tabindex="0" role="region" aria-label="Tabel Data">
  <table class="data-table">
    <thead>
      <tr>
        <th scope="col">Produk</th>
        <th scope="col">Status</th>
        <th scope="col" class="num">Harga</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Paket Cloud Basic</td>
        <td><span class="pill-paid">Aktif</span></td>
        <td class="num">Rp250.000</td>
      </tr>
    </tbody>
    <tfoot>
      <tr>
        <th scope="row" colspan="2">Total</th>
        <td class="num">Rp250.000</td>
      </tr>
    </tfoot>
  </table>
</div>
```

```css
.table-responsive {
  width: 100%;
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  background: #ffffff;
}

.data-table {
  width: 100%;
  min-width: 600px;
  border-collapse: collapse; /* Wajib agar garis sel menyatu tunggal */
}

.data-table th,
.data-table td {
  padding: 12px 16px;
  text-align: left;
  border-bottom: 1px solid #e2e8f0;
}

.data-table .num {
  text-align: right;
  font-variant-numeric: tabular-nums; /* Lebar setiap digit 0-9 seragam */
  white-space: nowrap;
}

.data-table tbody tr:nth-child(even) {
  background-color: #f8fafc;
}

.data-table tbody tr:hover {
  background-color: #f1f5f9;
}
```

---

## 3. Pola Komponen Navigasi & Atribut ARIA Penting

| Komponen Navigasi | Struktur HTML Semantik | Atribut Aksesibilitas Kunci |
| --- | --- | --- |
| Navbar Utama | `<header>` > `<nav>` > `<ul>` > `<li>` > `<a>` | `aria-label="Navigasi Utama"` pada `<nav>` |
| Link Halaman Aktif | `<a href="./about.html" aria-current="page">` | `aria-current="page"` (bisa langsung ditargetkan di CSS!) |
| Tombol Hamburger Mobile | `<button type="button" class="menu-btn">` | `aria-expanded="false"` (ubah ke `"true"` saat buka) + `aria-controls="id-menu"` |
| Dropdown Submenu | `<li class="has-sub">` > `<a>` + `<ul class="sub">` | Aktifkan baik pada `:hover` maupun `:focus-within` |
| Breadcrumb | `<nav aria-label="Breadcrumb">` > `<ol>` > `<li>` | Tambahkan karakter pemisah `/` melalui CSS `li + li::before` |

### Snippet CSS Breadcrumb Bersih

```css
.breadcrumb ol {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: 8px;
  list-style: none;
  padding: 0;
  margin: 0;
  font-size: 0.875rem;
}

.breadcrumb li + li::before {
  content: "/";
  margin-right: 8px;
  color: #94a3b8;
}
```

---

## 4. Checklist Pengujian Usability & DevTools

1. **Tes Klik Label**: Klik setiap teks `<label>`; jika kursor tidak masuk ke kotak inputnya, berarti nilai `for="..."` belum sama persis dengan `id="..."` input.
2. **Tes Urutan `Tab` Keyboard**: Pastikan urutan berpindah fokus mengikuti arah baca visual dari atas ke bawah, focus ring selalu terlihat jelas, dan dropdown tidak terkunci dari pengguna keyboard.
3. **Tes Layar `375px`**: Pastikan kontrol input memiliki `font-size >= 16px` (`1rem`) di layar mobile (mencegah browser iOS Safari melakukan auto-zoom paksa saat pengguna mengetuk input!) dan tabel bergulir di dalam wrapper-nya sendiri.

---

[← Kembali ke Daftar Resource](./README.md)
