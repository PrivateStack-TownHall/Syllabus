# Assignment 3 - Kumpulan Alert Badge dan Callout Box Konsisten

## Gambaran Tugas

Ketika membangun aplikasi web atau dokumentasi produk, desainer membutuhkan satu keluarga komponen status yang seragam untuk menyampaikan empat jenis pesan sistem: **Info** (informasi netral/tips), **Success** (aksi berhasil), **Warning** (peringatan hati-hati), dan **Danger** (kesalahan/aksi berisiko).

Pada tugas ini kamu akan merancang halaman pustaka komponen mini (*UI Notification & Badge Kit*) yang memuat **4 varian Callout / Alert Box** serta **4 varian Pill Badge** yang berbagi arsitektur Box Model tunggal (base class + modifier class) sehingga ukuran padding, ketebalan border, dan radius sudutnya 100% konsisten.

## Prasyarat & Struktur Folder

Siapkan struktur folder kerja berikut:

```txt
assignment-3-alert-badge-callout/
├── index.html
├── css/
│   └── styles.css
└── images/
```

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan Token Warna & Spacing Semantik di `:root`**: Buka `css/styles.css`, pasang reset `box-sizing: border-box`, lalu buat token CSS Variables untuk keempat tema status (*info: biru, success: hijau, warning: amber, danger: merah*) yang masing-masing terdiri dari warna latar lembut (`--*-bg`), warna border aksen (`--*-border`), dan warna teks pekat (`--*-text`).
2. **Langkah 2 — Buat Base Class `.callout` & 4 Modifier Class**:
   - Atur seluruh properti Box Model bersama pada satu class dasar `.callout` (`padding: 16px 20px`, `border: 1px solid transparent`, `border-left-width: 4px`, `border-radius: 12px`, `margin-bottom: 16px`).
   - Buat 4 modifier class (`.callout-info`, `.callout-success`, `.callout-warning`, `.callout-danger`) yang **hanya** mengganti warna latar, warna border, dan warna teks tanpa menulis ulang angka padding!
3. **Langkah 3 — Buat Base Class `.badge` & 4 Varian Pill Badge**:
   - Buat komponen label kompak `<span class="badge badge-success">Aktif</span>` menggunakan `display: inline-block` (atau `inline-flex`), `padding: 4px 12px`, `border-radius: 9999px`, `font-size: 0.75rem`, `font-weight: 700`, dan `border: 1px solid`.
   - Sediakan keempat varian status (*Info, Success, Warning, Danger*) ditambah opsi variasi *outline badge*.
4. **Langkah 4 — Gabungkan dalam Konteks Pemakaian Nyata**: Selain menampilkan katalog keempat Callout dan keempat Pill Badge, buat 1 panel simulasi *"Status Pengaturan Akun"* di bawahnya yang memadukan Callout Box dengan Pill Badge di dalam satu tampilan antarmuka nyata.

## Spesifikasi Elemen & Panduan Kode

| Komponen | Class Dasar + Modifier | Spesifikasi Box Model Wajib |
| --- | --- | --- |
| Callout / Alert Box | `.callout` + `.callout-info` / `success` / `warning` / `danger` | `padding: 16px 20px`, `border-left: 4px solid`, `border-radius: 12px` |
| Judul & Isi Callout | `.callout-title`, `.callout-body` | Margin `<p>` terakhir di dalam callout di-reset (`margin-bottom: 0`) agar padding bawah tidak bengkak |
| Pill Badge | `.badge` + `.badge-info` / `success` / `warning` / `danger` | `padding: 4px 12px`, `border-radius: 9999px`, `border: 1px solid` |

**Contoh Pola Base + Modifier Class yang Bersih:**

```html
<div class="callout callout-info" role="status">
  <div class="callout-header">
    <strong class="callout-title">Pembaruan Sistem Terjadwal</strong>
    <span class="badge badge-info">Info</span>
  </div>
  <p class="callout-body">
    Pemeliharaan server akan berlangsung Sabtu pukul 23.00 WIB selama 15 menit tanpa menghapus data draf.
  </p>
</div>
```

```css
:root {
  --info-bg: #eff6ff;
  --info-border: #2563eb;
  --info-text: #1e3a8a;

  --success-bg: #f0fdf4;
  --success-border: #16a34a;
  --success-text: #14532d;

  --warning-bg: #fffbeb;
  --warning-border: #d97706;
  --warning-text: #78350f;

  --danger-bg: #fef2f2;
  --danger-border: #dc2626;
  --danger-text: #7f1d1d;
}

.callout {
  padding: 16px 20px;
  border: 1px solid #e2e8f0;
  border-left-width: 4px;
  border-radius: 12px;
  margin-bottom: 16px;
}

.callout-body {
  margin: 6px 0 0;
}

.callout-info {
  background-color: var(--info-bg);
  border-color: #bfdbfe;
  border-left-color: var(--info-border);
  color: var(--info-text);
}

.badge {
  display: inline-block;
  padding: 4px 12px;
  border-radius: 9999px;
  font-size: 0.75rem;
  font-weight: 700;
  line-height: 1.4;
  border: 1px solid currentColor;
}
```

## Panduan Pengujian Mandiri

1. **Cek Kesimetrisan Padding Atas & Bawah Callout**: Inspect elemen `.callout` di DevTools. Pastikan ruang kosong dari teks baris pertama ke tepi atas sama seimbangnya dengan ruang kosong dari teks baris terakhir ke tepi bawah (sering kali `<p>` terakhir menyisakan `margin-bottom: 16px` bawaan browser jika lupa di-reset!).
2. **Verifikasi Dimensi Seragam Keempat Varian**: Klik keempat Callout satu per satu di panel **Elements**; pastikan ukuran padding dan ketebalan border kiri (`4px`) sama persis di keempatnya.
3. **Cek Kontras Keempat Tema Warna**: Pastikan keempat varian (khususnya *Warning* kuning/amber) memiliki kontras teks `>= 4.5:1` di DevTools Color Picker.

## Checklist Pengumpulan

- [ ] Menggunakan pola arsitektur CSS *base class + modifier class* (`.callout` + `.callout-*` dan `.badge` + `.badge-*`)
- [ ] Lengkap menampilkan 4 varian Callout Box (*Info, Success, Warning, Danger*) dengan aksen `border-left: 4px solid`
- [ ] Lengkap menampilkan 4 varian Pill Badge dengan `border-radius: 9999px`
- [ ] Margin bawaan paragraf di dalam Callout sudah dirapikan sehingga padding atas dan bawah simetris
- [ ] Seluruh komponen menggunakan `box-sizing: border-box`, CSS Variables, dan lolos kontras WCAG AA

---

[← Kembali ke Daftar Assignment](../README.md)
