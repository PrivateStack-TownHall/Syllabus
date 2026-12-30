# Assignment 3 - Navbar Modal dan Accordion Interaktif dengan Bootstrap

## Gambaran Tugas

Salah satu alasan tim engineering memilih **Bootstrap 5** adalah ketersediaan komponen antarmuka interaktif berbasis JavaScript yang sudah teruji aksesibilitasnya—seperti fokus terkunci di dalam dialog pop-up, penutupan otomatis dengan tombol `Esc`, dan atribut ARIA lengkap—cukup dengan merangkai atribut HTML `data-bs-*`.

Pada tugas ini kamu akan merancang halaman **Pusat Informasi & Pendaftaran Workshop Web Design** yang memadukan tiga komponen interaktif andalan Bootstrap 5: **Offcanvas Mobile Drawer Navbar**, **FAQ Accordion** (5 pertanyaan), serta **Registration Modal Dialog** berisi formulir pendaftaran lengkap.

## Prasyarat & Struktur Folder

Siapkan struktur folder proyek berikut:

```txt
assignment-3-bootstrap-interaktif/
├── index.html
└── images/
```

## Langkah Pengerjaan

1. **Langkah 1 — Pasang Bootstrap 5.3 CSS & JS Bundle**: Buat dokumen HTML5 valid di `index.html` dengan CDN Bootstrap 5.3 CSS di `<head>` dan `bootstrap.bundle.min.js` sebelum `</body>`.
2. **Langkah 2 — Bangun Navbar dengan Offcanvas Drawer untuk Mobile**:
   - Gunakan `<nav class="navbar navbar-expand-lg bg-white border-bottom sticky-top">`.
   - Hubungkan tombol `.navbar-toggler` ke komponen **Offcanvas** (`data-bs-toggle="offcanvas" data-bs-target="#mobileDrawer"`) sehingga ketika dibuka di layar ponsel `375px`, menu meluncur elegan dari sisi kanan (`.offcanvas.offcanvas-end`) lengkap dengan judul drawer dan tombol silang penutup (`.btn-close`).
3. **Langkah 3 — Bangun Hero Pengantar & Tombol Pemicu Modal**: Buat section informasi acara workshop yang memuat detail jadwal, highlight materi, serta tombol CTA utama *"Daftar Sekarang"* yang menyandang atribut `data-bs-toggle="modal" data-bs-target="#registerModal"`.
4. **Langkah 4 — Bangun Section FAQ dengan Komponen Accordion (5 Pertanyaan)**:
   - Buat `<div class="accordion" id="faqWorkshop">` berisi minimal **5 `.accordion-item`** seputar pelaksanaan workshop.
   - Pastikan pertanyaan pertama terbuka secara default (`.accordion-collapse.collapse.show` dengan `aria-expanded="true"`), sedangkan 4 pertanyaan lainnya tertutup rapi (`aria-expanded="false"`) dan terhubung lewat `data-bs-parent="#faqWorkshop"`.
5. **Langkah 5 — Bangun Modal Formulir Pendaftaran Aksesibel**:
   - Di bagian bawah sebelum `</body>`, buat `<div class="modal fade" id="registerModal" tabindex="-1" aria-labelledby="registerModalLabel" aria-hidden="true">`.
   - Di dalam `.modal-body`, susun form pendaftaran rapi memakai class form Bootstrap (`.form-label`, `.form-control`, `.form-select`, `.form-check-input`) untuk Nama, Email, Pilihan Sesi, serta tombol Batal (`data-bs-dismiss="modal"`) dan Konfirmasi Daftar di `.modal-footer`.

## Spesifikasi Elemen & Panduan Kode

| Komponen Bootstrap 5 | Atribut Pemicu Wajib | Elemen & Struktur Kunci |
| --- | --- | --- |
| Offcanvas Navbar | `data-bs-toggle="offcanvas" data-bs-target="#mobileDrawer"` | `.offcanvas.offcanvas-end` + `.offcanvas-header` + `.btn-close` |
| FAQ Accordion | `data-bs-toggle="collapse" data-bs-target="#faq-1"` | Minimal 5 `.accordion-item` dengan `data-bs-parent="#faqWorkshop"` |
| Registration Modal | `data-bs-toggle="modal" data-bs-target="#registerModal"` | `.modal.fade` > `.modal-dialog.modal-dialog-centered` > `.modal-content` |
| Form di Dalam Modal | `<label class="form-label" for="...">` | Input dengan `.form-control`, select `.form-select`, tombol tutup `data-bs-dismiss="modal"` |

**Contoh Kerangka Accordion Item & Modal Trigger Bootstrap 5:**

```html
<!-- Tombol Pemicu Modal -->
<button
  type="button"
  class="btn btn-primary btn-lg px-4"
  data-bs-toggle="modal"
  data-bs-target="#registerModal"
>
  Daftar Sekarang
</button>

<!-- Contoh 1 dari 5 Item Accordion -->
<div class="accordion" id="faqWorkshop">
  <div class="accordion-item">
    <h3 class="accordion-header">
      <button
        class="accordion-button"
        type="button"
        data-bs-toggle="collapse"
        data-bs-target="#faqOne"
        aria-expanded="true"
        aria-controls="faqOne"
      >
        Apakah peserta pemula boleh mengikuti workshop ini?
      </button>
    </h3>
    <div id="faqOne" class="accordion-collapse collapse show" data-bs-parent="#faqWorkshop">
      <div class="accordion-body text-secondary">
        Tentu! Materi disusun bertahap mulai dari dasar struktur HTML hingga publikasi halaman responsif.
      </div>
    </div>
  </div>
</div>
```

## Panduan Pengujian Mandiri

1. **Cek Nol Error di Tab Console**: Buka Chrome DevTools → tab **Console**, lalu klik seluruh interaksi (Offcanvas, ke-5 Accordion, dan Modal). Pastikan tidak ada satu pun pesan error merah di Console.
2. **Uji Aksesibilitas Keyboard & Tombol `Esc`**:
   - Klik tombol **Daftar Sekarang** untuk membuka Modal, tekan `Tab` beberapa kali (perhatikan fokus terkunci aman di dalam dialog Modal), lalu tekan tombol **`Esc`** di keyboard—Modal wajib menutup mulus dan fokus kembali ke tombol pemicu!
   - Perkecil layar ke `375px`, buka **Offcanvas Drawer**, lalu tekan **`Esc`** atau klik area backdrop gelap di luar drawer untuk memastikan drawer menutup rapi.
3. **Cek Keunikan ID Accordion**: Pastikan kelima item Accordion memiliki pasangan `id` dan `data-bs-target` yang unik (`#faqOne` s.d. `#faqFive`) sehingga mengklik pertanyaan ke-4 tidak salah membuka jawaban ke-1!

## Checklist Pengumpulan

- [ ] Navbar menggunakan komponen **Offcanvas** yang meluncur rapi saat dibuka pada layar mobile `375px`
- [ ] Section FAQ memuat minimal **5 pertanyaan Accordion** dengan ID unik yang saling menutup otomatis (`data-bs-parent`)
- [ ] Tombol *"Daftar Sekarang"* membuka **Modal** terpusat berisi form pendaftaran ber-`.form-label` lengkap
- [ ] Modal maupun Offcanvas dapat ditutup melalui tombol `.btn-close`, klik backdrop, maupun tombol keyboard `Esc`
- [ ] Nol error di Console DevTools dan bebas horizontal scroll di mobile maupun desktop

---

[← Kembali ke Daftar Assignment](../README.md)
