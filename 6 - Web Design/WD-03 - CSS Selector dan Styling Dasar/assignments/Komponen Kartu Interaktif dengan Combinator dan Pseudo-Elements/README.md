# Assignment 4 - Komponen Kartu Interaktif dengan Combinator dan Pseudo-Elements

## Gambaran Tugas

Banyak interaksi antarmuka mikro yang sering dikira membutuhkan JavaScript sebenarnya dapat dibangun **100% menggunakan CSS murni** jika kamu menguasai kombinasi *state pseudo-classes*, *sibling combinators*, *attribute selectors*, dan *pseudo-elements*. Teknik ini menghasilkan komponen yang ringan, bebas beban script, dan berjalan sangat mulus.

Pada tugas ini, kamu akan merancang halaman **UI Micro-Components Showcase** yang menampilkan tiga komponen kreatif: *Custom Toggle Switch* murni CSS (`input:checked + label`), *Auto External Link Indicator* (`a[href^="https://"]::after`), serta *Interactive Feature Cards* dengan garis aksen animasi menggunakan `::before`.

## Prasyarat & Struktur Folder

Siapkan struktur folder proyek berikut:

```txt
assignment-4-interactive-cards-pseudo/
├── index.html
├── css/
│   └── styles.css
└── images/
```

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan Token Dasar & Layout Halaman**: Di `css/styles.css`, definisikan CSS Variables untuk warna aksen, border, dan surface, serta container utama `max-width: 960px` agar ketiga komponen tertata rapi.
2. **Langkah 2 — Buat Custom Toggle Switch Tanpa JavaScript**:
   - Di HTML, buat pasangan `<input type="checkbox" id="notif-toggle" class="sr-only-input">` yang diikuti langsung oleh `<label for="notif-toggle" class="switch-label">Aktifkan Notifikasi Mingguan</label>`.
   - Sembunyikan kotak checkbox bawaan secara aksesibel (tetap bisa difokuskan dengan `Tab`, jangan memakai `display: none`), gambar kapsul switch memakai `::before` dan lingkaran knob memakai `::after` (atau span di dalam label), lalu geser posisi knob menggunakan `input:checked + .switch-label` serta tampilkan focus ring saat `input:focus-visible + .switch-label`.
3. **Langkah 3 — Buat Indikator Link Eksternal & Dokumen Otomatis**:
   - Buat daftar sumber referensi berisi campuran tautan internal (`#komponen`), tautan eksternal (`https://...`), dan tautan unduhan PDF (`./panduan.pdf`).
   - Gunakan `a[href^="https://"]::after { content: " ↗"; }` untuk penanda link luar, serta `a[href$=".pdf"]::after { content: " (PDF)"; }` untuk penanda dokumen otomatis.
4. **Langkah 4 — Bangun 3 Kartu Interaktif dengan Dekorasi `::before`**:
   - Buat 3 `<article class="interactive-card">` dengan `position: relative; overflow: hidden;`.
   - Tambahkan garis aksen gradien di tepi atas kartu menggunakan `.interactive-card::before` yang melebar halus (`transform: scaleX(0)` menjadi `scaleX(1)`) saat kartu di-`:hover` atau salah satu elemen di dalamnya menerima fokus (`:focus-within`).
5. **Langkah 5 — Uji Filter Kartu dengan Checkbox/Radio Combinator (Bonus Terintegrasi)**: Pastikan ketika toggle switch di atas dicentang, kartu menampilkan atau menyorot badge tambahan bila diletakkan dalam struktur sibling yang sesuai, atau pastikan minimal 2 toggle preferensi berfungsi penuh lewat keyboard.

## Spesifikasi Elemen & Panduan Kode

| Komponen UI | Teknik Selector Utama | Pseudo-Element / State | Kriteria Keberhasilan |
| --- | --- | --- | --- |
| Custom Toggle Switch | `.sr-only-input:checked + .switch-label` | `::before` (track) & `::after` (knob), `:focus-visible` | Bisa diklik mouse maupun ditekan tombol `Space` via keyboard |
| Auto Link Indicator | `a[href^="https://"]`, `a[href$=".pdf"]` | `::after { content: "..." }` | Ikon/label muncul otomatis berdasarkan pola URL `href` |
| Interactive Card | `.interactive-card:hover`, `:focus-within` | `::before` garis aksen animasi | Animasi mulus `transform: scaleX()` dan kartu terangkat halus |

**Contoh Pola Custom Toggle Switch Aksesibel (Murni CSS):**

```html
<div class="preference-item">
  <input type="checkbox" id="toggle-email" class="sr-only-input" />
  <label for="toggle-email" class="switch-label">
    Terima ringkasan desain setiap Senin
  </label>
</div>
```

```css
/* Menyembunyikan checkbox asli secara visual namun tetap dapat difokuskan Tab */
.sr-only-input {
  position: absolute;
  width: 1px;
  height: 1px;
  opacity: 0;
}

.switch-label {
  position: relative;
  display: inline-flex;
  align-items: center;
  padding-left: 56px;
  min-height: 28px;
  cursor: pointer;
  user-select: none;
}

.switch-label::before {
  content: "";
  position: absolute;
  left: 0;
  width: 44px;
  height: 24px;
  border-radius: 999px;
  background-color: #cbd5e1;
  transition: background-color 0.2s ease;
}

.switch-label::after {
  content: "";
  position: absolute;
  left: 3px;
  width: 18px;
  height: 18px;
  border-radius: 50%;
  background-color: #ffffff;
  transition: transform 0.2s ease;
}

.sr-only-input:checked + .switch-label::before {
  background-color: #2563eb;
}

.sr-only-input:checked + .switch-label::after {
  transform: translateX(20px);
}

.sr-only-input:focus-visible + .switch-label::before {
  outline: 2px solid #2563eb;
  outline-offset: 3px;
}
```

## Panduan Pengujian Mandiri

1. **Uji Aksesibilitas Keyboard pada Toggle**: Jangan sentuh mouse; tekan `Tab` hingga fokus berada pada toggle switch, lalu tekan tombol `Space` di keyboard. Pastikan knob bergeser dan focus ring terlihat jelas di sekeliling track switch.
2. **Inspeksi Elemen `::before` dan `::after` di DevTools**: Buka panel **Elements**, bentangkan segitiga di samping `<label class="switch-label">` dan `<a href="https://...">`, lalu klik node `::before` dan `::after` untuk memeriksa dimensi serta animasinya.
3. **Pastikan Nol JavaScript**: Pastikan seluruh halaman `index.html` tidak memuat tag `<script>` sama sekali sehingga murni membuktikan kekuatan CSS selector.

## Checklist Pengumpulan

- [ ] Custom Toggle Switch berfungsi penuh menggunakan `input:checked + label` tanpa JavaScript
- [ ] Toggle Switch tetap dapat dioperasikan dengan keyboard (`Tab` + `Space`) dan menampilkan indikator `:focus-visible`
- [ ] Indikator link eksternal (`https://`) dan link dokumen ditambahkan otomatis menggunakan attribute selector + `::after`
- [ ] Minimal 3 kartu interaktif memiliki animasi garis aksen `::before` saat `:hover` dan `:focus-within`
- [ ] Kode CSS rapi menggunakan CSS Variables di `:root` tanpa `!important`

---

[← Kembali ke Daftar Assignment](../README.md)
