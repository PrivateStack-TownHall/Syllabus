# Assignment 1 - Eksperimen Selector dan Specificity CSS

## Gambaran Tugas

Pada tugas ini kamu akan membangun halaman laboratorium mini (*CSS Specificity Playground*) untuk membuktikan secara langsung bagaimana browser memilih aturan CSS yang menang ketika beberapa selector menargetkan elemen HTML yang sama. Kemampuan membaca dan mengendalikan specificity akan menyelamatkanmu dari kebiasaan buruk menempelkan `!important` di mana-mana.

Kamu akan mempraktikkan minimal enam jenis selector berbeda—mulai dari element selector, class, ID, attribute selector, child combinator (`>`), hingga adjacent sibling combinator (`+`)—lalu mendokumentasikan cara menyelesaikan konflik specificity secara bersih.

## Prasyarat & Struktur Folder

Siapkan VS Code dengan Live Server dan buat struktur folder kerja berikut:

```txt
assignment-1-selector-specificity/
├── index.html
├── css/
│   └── styles.css
└── images/
```

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan Dokumen HTML5 Valid**: Buat `index.html` lengkap dengan `<!DOCTYPE html>`, `<html lang="id">`, meta `charset`, meta `viewport`, `<title>`, dan tautkan `./css/styles.css`.
2. **Langkah 2 — Bangun Section Demo 6 Jenis Selector**: Di dalam `<main class="container">`, buat sebuah kartu artikel yang memuat judul `<h1>`, subjudul `<h2>` diikuti dua paragraf `<p>`, daftar fitur `<ul class="feature-list">` (dengan sub-list bersarang di salah satu item untuk menguji perbedaan descendant vs child `>`), serta dua tautan `<a>` (satu link internal dan satu link eksternal ber-atribut `target="_blank"`).
3. **Langkah 3 — Terapkan 6 Jenis Selector di `styles.css`**:
   - Gunakan **element selector** pada `body`, `h1`, dan `p`.
   - Gunakan **class selector** pada `.container` dan `.demo-card`.
   - Gunakan **child combinator** (`.feature-list > li`) agar styling item utama tidak bocor ke sub-list di dalamnya.
   - Gunakan **adjacent sibling** (`h2 + p`) agar hanya paragraf pembuka tepat di bawah `<h2>` yang memiliki teks pengantar lebih tebal/besar.
   - Gunakan **attribute selector** (`a[target="_blank"]`) untuk memberi warna aksen khusus dan garis bawah pada tautan tab baru.
   - Gunakan **ID selector** (`#promo-banner`) pada satu kotak pengumuman khusus di bagian bawah halaman.
4. **Langkah 4 — Simulasikan & Selesaikan Konflik Specificity**: Buat sebuah komponen tombol `<a id="cta-main" class="btn btn-highlight" href="#daftar">Daftar Kelas</a>`. Tuliskan tiga aturan warna latar berbeda yang saling berkonflik (lewat tag `a`, satu class `.btn`, dan gabungan class), lalu atur agar warna varian `.btn-highlight` tampil sesuai rencana **tanpa** menggunakan `!important` (misalnya dengan melepaskan ketergantungan styling warna pada `#cta-main` atau menyelaraskan selector class).
5. **Langkah 5 — Tambahkan Catatan Hasil Inspeksi**: Di bagian bawah halaman HTML, tambahkan kotak ringkasan `<section class="notes">` berisi 3 poin penjelasan singkat mengenai bobot specificity dari selector yang kamu uji.

## Spesifikasi Elemen & Panduan Kode

| Jenis Selector | Contoh Penulisan Wajib | Bobot Specificity | Efek Visual yang Diharapkan |
| --- | --- | --- | --- |
| Element | `p`, `h2` | `(0, 0, 1)` | Tipografi dasar dan jarak teks |
| Class | `.demo-card`, `.btn` | `(0, 1, 0)` | Warna permukaan kartu, padding, border |
| Attribute | `a[target="_blank"]` | `(0, 1, 0)` | Gaya khusus untuk tautan eksternal |
| Child Combinator | `.feature-list > li` | `(0, 1, 1)` | Hanya berlaku pada `<li>` level pertama |
| Adjacent Sibling | `h2 + p` | `(0, 0, 2)` | Paragraf pertama setelah `<h2>` tampil sebagai *lead text* |
| ID Selector | `#promo-banner` | `(1, 0, 0)` | Banner pengumuman unik satu kali per halaman |

**Contoh Kerangka Awal HTML & CSS:**

```html
<section class="demo-card">
  <h2>Eksperimen Combinator & Attribute</h2>
  <p>Paragraf pembuka ini otomatis terkena aturan h2 + p.</p>
  <p>Paragraf kedua ini kembali menggunakan ukuran teks paragraf normal.</p>

  <ul class="feature-list">
    <li>
      Item Utama 1
      <ul>
        <li>Sub-item bersarang (tidak ikut terkena border .feature-list &gt; li)</li>
      </ul>
    </li>
    <li>Item Utama 2</li>
  </ul>

  <div class="links">
    <a href="#catatan">Link Internal</a>
    <a href="https://developer.mozilla.org" target="_blank" rel="noopener noreferrer">
      Dokumentasi MDN
    </a>
  </div>
</section>
```

```css
.demo-card h2 + p {
  font-size: 1.125rem;
  font-weight: 600;
  color: #1e3a8a;
}

.feature-list > li {
  padding: 8px 12px;
  border-left: 3px solid #2563eb;
  margin-bottom: 8px;
}

a[target="_blank"] {
  color: #1d4ed8;
  font-weight: 600;
}
```

## Panduan Pengujian Mandiri

1. **Verifikasi Rule yang Dicoret di DevTools**: Buka halaman di Chrome, klik kanan elemen paragraf pertama setelah `<h2>` dan tombol konflik specificity → pilih **Inspect**. Di panel **Styles**, perhatikan aturan mana yang aktif dan aturan mana yang dicoret (*strikethrough*).
2. **Cek Tooltip Bobot Specificity di VS Code**: Arahkan kursor mouse ke masing-masing selector di file `styles.css` pada VS Code untuk memverifikasi angka `Selector Specificity: (a, b, c)`.
3. **Uji Kebocoran Child Combinator**: Pastikan sub-list `<ul>` di dalam item pertama tidak ikut mendapatkan `border-left` milik `.feature-list > li`.
4. **Pastikan Nol `!important`**: Tekan `Ctrl + F` di `styles.css` dan pastikan kata `!important` tidak muncul satu kali pun.

## Checklist Pengumpulan

- [ ] Halaman memuat minimal 6 jenis selector (element, class, ID, attribute, child `>`, dan adjacent sibling `+`)
- [ ] Sub-list bersarang membuktikan perbedaan nyata antara descendant selector dan child combinator `>`
- [ ] Terdapat simulasi konflik specificity yang diselesaikan secara rapi tanpa `!important`
- [ ] Nol penggunaan inline style (`style="..."`) di dalam `index.html`
- [ ] Seluruh tautan eksternal menggunakan `target="_blank" rel="noopener noreferrer"`

---

[← Kembali ke Daftar Assignment](../README.md)
