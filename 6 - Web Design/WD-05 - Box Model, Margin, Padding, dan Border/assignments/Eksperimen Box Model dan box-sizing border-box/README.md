# Assignment 1 - Eksperimen Box Model dan box-sizing border-box

## Gambaran Tugas

Mengapa dua kotak yang sama-sama diberi `width: 300px` di CSS bisa tampil dengan lebar yang berbeda jauh di layar browser? Jawabannya terletak pada perhitungan `box-sizing`. Pada tugas ini kamu akan membangun halaman perbandingan visual (*Box Model Lab*) yang memperlihatkan secara berdampingan perilaku `content-box` vs `border-box`, sekaligus mendemonstrasikan fenomena *vertical margin collapse*.

Setelah menyelesaikan tugas ini, kamu tidak akan lagi menebak-nebak mengapa elemen input atau kartu tiba-tiba meluber keluar dari wadah induknya.

## Prasyarat & Struktur Folder

Siapkan struktur folder kerja berikut:

```txt
assignment-1-eksperimen-box-model/
├── index.html
├── css/
│   └── styles.css
└── images/
```

## Langkah Pengerjaan

1. **Langkah 1 — Buat Halaman Perbandingan `content-box` vs `border-box`**: Di `index.html`, buat section pertama dengan penggaris pembanding selebar `300px` (`.ruler-300`) sebagai patokan visual, lalu letakkan 2 kotak uji di bawahnya: `.box-content` dan `.box-border`.
2. **Langkah 2 — Berikan Properti Dimensi Identik**: Di `css/styles.css`, berikan kedua kotak aturan ukuran yang sama persis: `width: 300px; padding: 24px; border: 4px solid #1e293b;`. Bedakan hanya satu properti:
   - Pada `.box-content`, pasang `box-sizing: content-box;` (lebar aktual di layar menjadi `300 + 48 + 8 = 356px`).
   - Pada `.box-border`, pasang `box-sizing: border-box;` (lebar aktual di layar terkunci tepat `300px`, sejajar lurus dengan `.ruler-300`).
3. **Langkah 3 — Tampilkan Rincian Rumus Perhitungan di Dalam Kotak**: Tuliskan rincian ukuran area *Content*, *Padding*, *Border*, dan *Total Rendered Width* di dalam masing-masing kotak berdasarkan angka yang kamu baca dari tab **Computed** Chrome DevTools.
4. **Langkah 4 — Buat Demo Kasus Nyata Input `width: 100%`**: Buat dua kartu kecil selebar `320px`. Di kartu A, taruh `<input class="input-broken">` dengan `width: 100%; padding: 12px; box-sizing: content-box;` (terlihat menembus keluar batas kanan kartu). Di kartu B, taruh `<input class="input-fixed">` dengan `box-sizing: border-box;` (pas rapi di dalam ruang padding kartu).
5. **Langkah 5 — Buat Eksperimen Vertical Margin Collapse**: Buat section ketiga berisi dua paragraf/kotak bertumpuk vertikal: kotak atas memiliki `margin-bottom: 32px` dan kotak bawah memiliki `margin-top: 20px`. Tambahkan catatan penjelasan singkat di bawahnya mengenai berapa piksel jarak aktual yang terbentuk di antara kedua kotak tersebut dan mengapa demikian.

## Spesifikasi Elemen & Panduan Kode

| Elemen Eksperimen | Deklarasi CSS Kunci | Ukuran Total Aktual | Yang Harus Terlihat |
| --- | --- | --- | --- |
| `.ruler-300` | `width: 300px; height: 8px; background: #2563eb` | `300px` | Garis patokan lebar tepat `300px` |
| `.box-content` | `box-sizing: content-box; width: 300px; padding: 24px; border: 4px solid` | `356px` | Melebar `56px` melewati garis patokan |
| `.box-border` | `box-sizing: border-box; width: 300px; padding: 24px; border: 4px solid` | `300px` | Sejajar presisi dengan garis patokan |
| Demo Margin Collapse | Atas `margin-bottom: 32px`, Bawah `margin-top: 20px` | Jarak sela `32px` | Margin melebur ke nilai terbesar (`32px`, bukan `52px`) |

**Contoh Kerangka Awal HTML & CSS:**

```html
<section class="lab-section">
  <h2>1. Perbandingan content-box vs border-box</h2>
  <div class="ruler-300">Patokan Lebar 300px</div>

  <div class="demo-box box-content">
    <h3>content-box (Default Browser)</h3>
    <p>Content: 300px | Padding: 2×24px | Border: 2×4px = <strong>356px</strong></p>
  </div>

  <div class="demo-box box-border">
    <h3>border-box (Standar Modern)</h3>
    <p>Content: 244px | Padding: 2×24px | Border: 2×4px = <strong>300px</strong></p>
  </div>
</section>
```

```css
.ruler-300 {
  width: 300px;
  padding: 6px 12px;
  box-sizing: border-box;
  background-color: #2563eb;
  color: #ffffff;
  font-size: 0.85rem;
  font-weight: 700;
  margin-bottom: 16px;
}

.demo-box {
  width: 300px;
  padding: 24px;
  border: 4px solid #1e293b;
  background-color: #ffffff;
  margin-bottom: 20px;
}

.box-content { box-sizing: content-box; border-color: #dc2626; }
.box-border  { box-sizing: border-box;  border-color: #16a34a; }
```

## Panduan Pengujian Mandiri

1. **Inspeksi Diagram Kotak di Tab Computed DevTools**: Klik kanan `.box-content` → **Inspect** → pindah ke sub-tab **Computed** di sebelah kanan panel Styles. Amati diagram kotak berwarna: area tengah biru bertuliskan `300 × ...`. Sekarang klik `.box-border`: amati area tengah biru otomatis menyusut menjadi `244 × ...` agar total luarnya tetap `300px`!
2. **Verifikasi Warna Sorotan Margin Collapse**: Di panel **Elements**, arahkan kursor ke kotak atas lalu kotak bawah pada section *Margin Collapse*. Perhatikan area oranye (`margin`) keduanya saling bertumpuk pada jarak `32px`.

## Checklist Pengumpulan

- [ ] Menampilkan perbandingan visual langsung antara `content-box` (`356px`) dan `border-box` (`300px`) beserta garis patokan `300px`
- [ ] Mencantumkan rincian angka Content, Padding, Border, dan Total Width yang sesuai hasil DevTools
- [ ] Menyertakan demo kasus nyata input `width: 100%` di dalam kartu
- [ ] Menyertakan demo visual dan penjelasan tertulis singkat mengenai *Vertical Margin Collapse*
- [ ] Kode HTML valid dan seluruh CSS berada di `css/styles.css`

---

[← Kembali ke Daftar Assignment](../README.md)
