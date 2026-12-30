# Assignment 3 - Sistem Warna dan Token Desain dengan CSS Variables

## Gambaran Tugas

Di tim desain produk modern, seorang web designer tidak pernah menulis angka warna HEX atau radius sudut secara berulang-ulang di tiap komponen. Sebaliknya, mereka membangun **Design Tokens** menggunakan CSS Custom Properties (`--nama-token`) di dalam selector `:root`. Pendekatan ini menjamin konsistensi visual sekaligus memungkinkan fitur **Light Mode & Dark Mode** bekerja secara instan.

Pada tugas ini, kamu akan mendefinisikan minimal 10 token desain di `:root`, menyiapkan nilai override untuk mode gelap pada selector atribut `[data-theme="dark"]`, lalu menerapkannya ke seluruh komponen di halaman profil kreator digital.

## Prasyarat & Struktur Folder

Siapkan folder proyek dengan susunan file berikut:

```txt
assignment-3-design-tokens-variables/
├── index.html
├── css/
│   └── styles.css
└── images/
    └── avatar.jpg
```

## Langkah Pengerjaan

1. **Langkah 1 — Deklarasikan Minimal 10 CSS Variables di `:root`**: Buka `css/styles.css` dan definisikan variabel token untuk tema terang (*Light Mode*): `--bg`, `--surface`, `--text`, `--text-muted`, `--primary`, `--primary-hover`, `--border`, `--radius`, `--space-sm`, dan `--space-md` (boleh menambahkan token bayangan `--shadow`).
2. **Langkah 2 — Buat Override Tema Gelap**: Tepat di bawah `:root`, tulis blok selector `[data-theme="dark"]` yang memperbarui variabel warna (`--bg`, `--surface`, `--text`, `--text-muted`, `--primary`, `--primary-hover`, `--border`) dengan palet gelap yang tetap memiliki kontras baca tinggi.
3. **Langkah 3 — Bangun Antarmuka Halaman menggunakan Variabel**: Di `index.html`, bangun header berisi judul halaman dan tombol `<button type="button" id="theme-toggle">Ganti Tema</button>`, diikuti kartu profil kreator, 3 kartu statistik karya, dan kotak berlangganan info.
4. **Langkah 4 — Hubungkan Seluruh Komponen ke `var(--...)`**: Pastikan di dalam aturan CSS komponen (`body`, `.card`, `.stat-box`, `.btn-primary`) tidak ada warna HEX yang ditulis langsung (*hardcoded*), melainkan semuanya memanggil `var(--surface)`, `var(--text)`, `var(--radius)`, dan seterusnya.
5. **Langkah 5 — Pasang Script Toggle Tema Singkat**: Di bagian paling bawah sebelum `</body>`, tambahkan script 6 baris sederhana yang mengubah nilai `document.documentElement.dataset.theme` antara `"light"` dan `"dark"` saat tombol `#theme-toggle` diklik.

## Spesifikasi Elemen & Panduan Kode

| Nama CSS Variable | Contoh Nilai Light (`:root`) | Contoh Nilai Dark (`[data-theme="dark"]`) | Pemakaian Utama |
| --- | --- | --- | --- |
| `--bg` | `#f8fafc` | `#0b1120` | Warna latar utama `<body>` |
| `--surface` | `#ffffff` | `#1e293b` | Warna latar kartu, navbar, dan panel |
| `--text` | `#0f172a` | `#f1f5f9` | Judul dan teks utama |
| `--text-muted` | `#475569` | `#94a3b8` | Subjudul, caption, dan metadata |
| `--primary` / `--primary-hover` | `#2563eb` / `#1d4ed8` | `#60a5fa` / `#93c5fd` | Tombol CTA utama dan badge aksen |
| `--border` | `#e2e8f0` | `#334155` | Garis tepi kartu dan pemisah |
| `--radius`, `--space-sm`, `--space-md` | `14px`, `12px`, `24px` | *(diwarisi dari `:root`)* | Konsistensi sudut membulat & ruang dalam |

**Contoh Kerangka Awal CSS & Toggle Tema:**

```css
:root {
  --bg: #f8fafc;
  --surface: #ffffff;
  --text: #0f172a;
  --text-muted: #475569;
  --primary: #2563eb;
  --primary-hover: #1d4ed8;
  --border: #e2e8f0;
  --radius: 14px;
  --space-sm: 12px;
  --space-md: 24px;
}

[data-theme="dark"] {
  --bg: #0b1120;
  --surface: #1e293b;
  --text: #f1f5f9;
  --text-muted: #94a3b8;
  --primary: #3b82f6;
  --primary-hover: #60a5fa;
  --border: #334155;
}

body {
  background-color: var(--bg);
  color: var(--text);
  transition: background-color 0.25s ease, color 0.25s ease;
}

.profile-card {
  background-color: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--radius);
  padding: var(--space-md);
}
```

```html
<script>
  const btn = document.getElementById("theme-toggle");
  btn.addEventListener("click", () => {
    const root = document.documentElement;
    root.dataset.theme = root.dataset.theme === "dark" ? "light" : "dark";
  });
</script>
```

## Panduan Pengujian Mandiri

1. **Uji Satu Titik Perubahan di DevTools**: Buka Chrome DevTools → klik elemen `<html>` → di panel **Styles** ubah nilai `--primary` pada `:root` menjadi warna hijau `#059669`. Pastikan seluruh tombol, badge, dan aksen di halaman ikut berubah serentak.
2. **Uji Pergantian Tema & Kontras**: Klik tombol **Ganti Tema** untuk beralih ke mode gelap. Periksa jangan sampai ada teks gelap yang tertinggal di atas kartu gelap karena lupa memakai `var(--text)`.
3. **Audit Lighthouse Accessibility**: Jalankan Lighthouse dalam keadaan Light Mode lalu ulangi dalam keadaan Dark Mode; pastikan kedua tema bebas dari peringatan kontras warna rendah.

## Checklist Pengumpulan

- [ ] Minimal 10 CSS Custom Properties didefinisikan secara rapi di dalam `:root`
- [ ] Terdapat blok `[data-theme="dark"]` yang meng-override token warna permukaan, latar, border, dan teks
- [ ] Seluruh komponen halaman memanggil `var(--...)` (tidak ada warna komponen yang terlewat *hardcoded*)
- [ ] Tombol toggle tema berhasil mengubah tampilan Light/Dark Mode dengan mulus
- [ ] Teks utama dan teks sekunder tetap terbaca jelas pada kedua mode tema

---

[← Kembali ke Daftar Assignment](../README.md)
