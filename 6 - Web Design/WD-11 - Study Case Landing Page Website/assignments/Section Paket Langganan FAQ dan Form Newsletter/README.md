# Assignment 3 - Section Paket Langganan FAQ dan Form Newsletter

## Gambaran Tugas

Melanjutkan halaman `kopinusa-landing/` dari Assignment 2, sekarang kita melengkapi paruh bawah halaman yang bertugas mengubah minat pengunjung menjadi komitmen jangka panjang: memilih paket berlangganan kopi rutin, menuntaskan keraguan terakhir melalui daftar pertanyaan umum (FAQ), atau meninggalkan email untuk mendapatkan promo sangrai perdana.

Pada tugas ini kamu akan menambahkan tiga blok penutup halaman **KopiNusa**: **Section Paket Langganan 3 Tier (`#langganan`)**, **Section FAQ Interaktif (`#faq`)**, serta **Section CTA Newsletter + Footer 4 Kolom**.

## Prasyarat & Struktur Folder

Lanjutkan pengerjaan langsung pada folder `kopinusa-landing/` milikmu sehingga ketujuh section kini tersambung utuh dari atas ke bawah:

```txt
kopinusa-landing/
├── index.html
├── wireframe-notes.md
├── css/
│   └── styles.css
└── images/
    └── (seluruh aset Hero, 6 Menu, dan 3 Avatar)
```

## Langkah Pengerjaan

1. **Langkah 1 — Bangun Section Paket Langganan 3 Tier (`id="langganan"`)**:
   - Susun 3 kartu harga: **Explorer** (1×200g/bulan untuk pencicip baru), **Enthusiast — Paling Populer** (2×200g/bulan bebas pilih gilingan + gratis ongkir), dan **Roaster Box** (4×200g/bulan untuk rumah/kantor kecil + akses micro-lot langka).
   - Sorot kartu tengah (**Enthusiast**) secara tegas menggunakan border aksen `2px solid var(--amber-600)`, badge *"Paling Populer"*, elevasi `box-shadow` lebih dalam, dan tombol **Primary Solid CTA**, sementara kedua paket pendamping memakai tombol **Secondary Outline CTA**.
2. **Langkah 2 — Bangun Section FAQ Aksesibel (`id="faq"`)**:
   - Buat minimal **5 pertanyaan umum** yang sering ditanyakan pembeli kopi online (misalnya: *"Apakah bisa request giling halus untuk Espresso atau kasar untuk V60?"*, *"Kapan jadwal sangrai dan pengiriman dilakukan?"*, *"Bagaimana cara menjeda langganan bulanan?"*).
   - Gunakan elemen HTML5 semantik **`<details>` dan `<summary>`** (atau Accordion) dengan wadah terpusat nyaman baca (`max-width: 760px`). Tata ikon indikator `+` / `−` menggunakan pseudo-element CSS pada `details[open] summary` dan hilangkan panah bawaan browser agar selaras dengan estetika KopiNusa.
3. **Langkah 3 — Bangun Banner CTA Penutup & Form Newsletter Aksesibel**:
   - Buat banner penutup hangat (misalnya berlatar cokelat espresso `--coffee-900` dengan teks krem terang) yang mengajak pengunjung bergabung ke *Klub Seduh KopiNusa* untuk voucher diskon `15%` pesanan pertama.
   - Sertakan `<form>` yang memiliki `<label for="newsletter-email">` eksplisit (boleh ditampilkan jelas atau memakai class utilitas `.sr-only` asalkan label terhubung penuh!), `<input type="email" id="newsletter-email" required>`, state `:focus` & `:user-invalid`, serta tombol submit kontras tinggi.
4. **Langkah 4 — Bangun Footer 4 Kolom Lengkap**: Di bagian paling bawah halaman, buat `<footer>` dengan grid **4 kolom** (Brand & deskripsi singkat KopiNusa, Navigasi Cepat, Bantuan & Kebijakan Pengiriman, serta Kontak & Sosial Media) diikuti baris hak cipta di dasar footer.

## Spesifikasi Elemen & Panduan Kode

| Section Baru | Struktur HTML & Fitur Utama | Kriteria UX & Visual |
| --- | --- | --- |
| **Paket Langganan (`#langganan`)** | 3 Kartu Tier (*Explorer, Enthusiast, Roaster Box*) | Paket **Enthusiast** menonjol jelas; semua tombol CTA `min-height: 46px` & rata bawah |
| **FAQ (`#faq`)** | Minimal 5 `<details class="faq-item">` + `<summary>` | Mudah dibuka-tutup lewat klik maupun tombol `Enter`/`Space` di keyboard |
| **Newsletter CTA** | `<form>` + `<label for>` + `<input type="email" required>` | Validasi email HTML5 berfungsi, focus ring jelas di atas latar banner |
| **Footer** | `<footer>` dengan Grid 4 Kolom (`1 → 2 → 4`) | Tautan rapi, kontras teks di latar gelap lolos WCAG AA |

**Contoh Pola Styling `<details>` & `<summary>` FAQ Bersih:**

```html
<div class="faq-list">
  <details class="faq-item" open>
    <summary>Apakah saya bisa memilih tingkat gilingan kopi (biji utuh atau bubuk)?</summary>
    <div class="faq-answer">
      <p>
        Ya! Saat memesan kamu bebas memilih Biji Utuh (Whole Bean), Giling Kasar (French Press / Cold Brew), Medium (V60 / Kalita), atau Halus (Espresso / Tubruk).
      </p>
    </div>
  </details>
  <!-- Tambahkan hingga minimal 5 item pertanyaan -->
</div>
```

```css
.faq-list {
  max-width: 760px;
  margin-inline: auto;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.faq-item {
  background-color: var(--surface);
  border: 1px solid var(--cream-200);
  border-radius: 14px;
  padding: 4px 20px;
}

.faq-item summary {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding-block: 16px;
  font-weight: 700;
  cursor: pointer;
  list-style: none;
}

.faq-item summary::-webkit-details-marker {
  display: none;
}

.faq-item summary::after {
  content: "+";
  font-size: 1.35rem;
  color: var(--amber-600);
  flex-shrink: 0;
}

.faq-item[open] summary::after {
  content: "−";
}

.faq-answer {
  padding-bottom: 16px;
  color: var(--coffee-700);
}
```

## Panduan Pengujian Mandiri

1. **Uji Seluruh 4 Anchor Link di Sticky Navbar**: Klik satu per satu menu `#keunggulan`, `#menu`, `#langganan`, dan `#faq` dari puncak halaman maupun dari bawah halaman; pastikan keempatnya meluncur mulus ke section masing-masing dan berhenti dengan jarak aman `scroll-margin-top` di bawah Sticky Navbar!
2. **Uji Navigasi Keyboard pada FAQ & Form Newsletter**: Tekan `Tab` melewati kelima baris `<summary>` FAQ dan tekan `Space`/`Enter` untuk membuka dan menutup jawaban, lalu lanjutkan `Tab` ke input email newsletter dan uji validasi format email.
3. **Uji Responsivitas Footer & Pricing di `375px` dan `768px`**: Pastikan ketiga kartu paket langganan dan 4 kolom footer bertumpuk rapi tanpa ada elemen yang berhimpitan.

## Checklist Pengumpulan

- [ ] Section `#langganan` memuat 3 tier paket (*Explorer, Enthusiast — Paling Populer, Roaster Box*) dengan hierarki visual tegas pada paket tengah
- [ ] Section `#faq` memuat minimal 5 pertanyaan interaktif menggunakan `<details>` + `<summary>` (atau Accordion) yang aksesibel via keyboard
- [ ] Menyertakan Banner CTA Newsletter dengan `<label>`, `<input type="email" required>`, dan state fokus/validasi yang jelas
- [ ] Menyertakan Footer 4 kolom lengkap yang beradaptasi responsif di mobile, tablet, dan desktop
- [ ] Keempat tautan anchor di Sticky Navbar melompat presisi dengan `scroll-margin-top`

---

[← Kembali ke Daftar Assignment](../README.md)
