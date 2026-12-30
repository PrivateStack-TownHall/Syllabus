# Assignment 1 - Form Kontak Aksesibel dengan Focus dan Validation States

## Gambaran Tugas

Formulir kontak adalah jembatan komunikasi langsung antara pengunjung dan pemilik layanan. Banyak formulir ditinggalkan pengguna di tengah jalan karena ukuran kotak terlalu sempit, label tidak jelas, tidak ada penanda fokus saat menekan `Tab`, atau pesan error muncul membingungkan sebelum pengguna selesai mengetik.

Pada tugas ini kamu akan merancang halaman **Form Hubungi Tim Kami** yang rapi, aksesibel, ramah perangkat mobile (`min-height: 44px`), serta memanfaatkan validasi bawaan HTML5 yang dipadukan dengan styling state CSS (`:focus`, `:user-invalid`, `:user-valid`, dan `:disabled`).

## Prasyarat & Struktur Folder

Siapkan struktur folder kerja berikut:

```txt
assignment-1-form-kontak-aksesibel/
├── index.html
├── css/
│   └── styles.css
└── images/
```

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan Reset Form & Container Kartu Form**: Di `css/styles.css`, pasang `box-sizing: border-box` serta aturan `input, select, textarea, button { font: inherit; }`. Buat container kartu form terpusat (`max-width: 580px`) dengan padding nyaman dan permukaan kontras bersih.
2. **Langkah 2 — Bangun Field Input Lengkap dengan `<label for>`**: Di dalam `<form class="contact-form" action="#" method="post">`, susun kontrol berikut yang masing-masing dibungkus `.form-group`:
   - **Nama Lengkap**: `<input type="text" id="full-name" name="fullName" autocomplete="name" required minlength="3">`
   - **Alamat Email**: `<input type="email" id="email" name="email" autocomplete="email" required>` disertai teks petunjuk kecil `<small id="email-hint">` yang dihubungkan lewat `aria-describedby="email-hint"`
   - **Topik Keperluan**: `<select id="topic" name="topic" required>` dengan opsi awal kosong `<option value="">-- Pilih topik --</option>` dan minimal 3 pilihan topik
   - **Pesan Detail**: `<textarea id="message" name="message" rows="4" required minlength="15"></textarea>`
   - **Persetujuan Privasi**: checkbox `<input type="checkbox" id="consent" required>` + `<label for="consent">`
3. **Langkah 3 — Tambahkan Tombol Kirim & Contoh Tombol Disabled**: Buat baris aksi di bagian bawah form berisi tombol utama `<button type="submit" class="btn-primary">Kirim Pesan</button>` serta satu tombol sekunder nonaktif `<button type="button" class="btn-secondary" disabled>Jadwal Penuh (Contoh Disabled)</button>` untuk mempraktikkan state `:disabled`.
4. **Langkah 4 — Tata Focus Ring & State Validasi CSS**:
   - Berikan state `:focus` yang jelas (`border-color: #2563eb` + `box-shadow: 0 0 0 3px rgb(37 99 235 / 0.2)`).
   - Gunakan `:user-invalid` untuk memberi border merah `#dc2626`, latar merah tipis `#fef2f2`, serta menampilkan pesan bantuan error di bawah input yang salah (`input:user-invalid ~ .error-text { display: block; }`).
   - Gunakan `:user-valid` untuk memberi aksen border hijau halus `#16a34a` setelah isian valid.

## Spesifikasi Elemen & Panduan Kode

| Kontrol / State | Elemen & Atribut HTML Wajib | Panduan Styling CSS |
| --- | --- | --- |
| Semua Kontrol Teks | `<label for="...">` + `id` cocok | `width: 100%; min-height: 44px; padding: 10px 14px; font: inherit` |
| State Fokus | `:focus` / `:focus-visible` | Border warna brand + `box-shadow` ring `3px` lembut |
| State Tidak Valid | `:user-invalid` + pesan `.error-text` | Border `#dc2626` + teks pesan kesalahan merah kontras (`>= 4.5:1`) |
| Textarea Pesan | `<textarea rows="4" required>` | `resize: vertical` (cegah pengguna menarik melebar keluar kartu!) |
| Tombol Nonaktif | `<button disabled>` / `:disabled` | `opacity: 0.6; cursor: not-allowed` |

**Contoh Pola Field dengan Pesan Validasi CSS Murni:**

```html
<div class="form-group">
  <label for="email">Alamat Email Kerja <span aria-hidden="true">*</span></label>
  <input
    type="email"
    id="email"
    name="email"
    class="form-control"
    placeholder="contoh@domain.com"
    aria-describedby="email-hint"
    required
  />
  <small id="email-hint" class="hint-text">Kami akan membalas dalam maksimal 1×24 jam kerja.</small>
  <span class="error-text">Masukkan format alamat email yang valid (menyertakan @).</span>
</div>
```

```css
.form-control {
  width: 100%;
  min-height: 44px;
  padding: 10px 14px;
  border: 1px solid #cbd5e1;
  border-radius: 10px;
  background-color: #ffffff;
  transition: border-color 0.15s ease, box-shadow 0.15s ease;
}

textarea.form-control {
  resize: vertical;
}

.error-text {
  display: none;
  margin-top: 6px;
  color: #b91c1c;
  font-size: 0.85rem;
  font-weight: 500;
}

.form-control:user-invalid {
  border-color: #dc2626;
  background-color: #fef2f2;
}

.form-control:user-invalid ~ .error-text {
  display: block;
}
```

## Panduan Pengujian Mandiri

1. **Uji Klik Label**: Klik tepat pada teks kata *"Nama Lengkap"*, *"Alamat Email"*, dan teks persetujuan checkbox; pastikan kursor otomatis masuk/mencentang input pasangannya (bukti `for` dan `id` tersambung benar).
2. **Uji Validasi `:user-invalid`**: Saat halaman baru dimuat, pastikan form tampil bersih (belum merah). Ketik email yang salah seperti `budi#gmail` lalu tekan `Tab` pindah ke kolom berikutnya; pastikan border merah dan pesan `.error-text` langsung muncul!
3. **Uji Operasi Penuh via Keyboard & Lighthouse**: Isi seluruh form dari atas sampai tombol Kirim hanya memakai keyboard (`Tab`, panah atas/bawah pada `<select>`, dan `Space` pada checkbox), lalu jalankan audit **Lighthouse Accessibility** (target skor `>= 95`).

## Checklist Pengumpulan

- [ ] Memuat lengkap field Nama Lengkap, Email, Topik (`<select>`), Pesan (`<textarea>`), Checkbox persetujuan, dan tombol Kirim
- [ ] Setiap kontrol input terhubung dengan `<label for="...">` dan memakai `font: inherit`
- [ ] Memiliki focus ring yang jelas serta styling validasi `:user-invalid` dan state `:disabled`
- [ ] `<textarea>` dibatasi `resize: vertical` sehingga tidak bisa ditarik merusak lebar kartu form
- [ ] Nyaman diakses lewat keyboard maupun layar mobile `375px` dengan tinggi kontrol minimal `44px`

---

[← Kembali ke Daftar Assignment](../README.md)
