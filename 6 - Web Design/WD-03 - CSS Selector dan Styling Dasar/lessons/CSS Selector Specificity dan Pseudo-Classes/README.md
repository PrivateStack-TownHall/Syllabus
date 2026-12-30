# CSS Selectors, Specificity, dan CSS Variables

## Tujuan Pembelajaran

- Mampu menggunakan berbagai jenis CSS Selector (element, class, ID, attribute, combinator, pseudo-class, dan pseudo-element) secara tepat sasaran.
- Memahami aturan **Cascade, Inheritance, & Specificity** untuk menyelesaikan konflik gaya tanpa bergantung pada `!important`.
- Mampu membangun sistem token desain terpusat menggunakan **CSS Custom Properties (`:root`)** yang mudah dirawat dan diubah temanya.

## Gambaran & Alur Konsep

Dalam sebuah stylesheet nyata, satu elemen HTML sering kali ditargetkan oleh lebih dari satu aturan CSS sekaligus. Browser menentukan aturan mana yang menang melalui mekanisme **Cascade** dan perhitungan bobot **Specificity**.

```mermaid
flowchart LR
    UNIV["Universal * (0, 0, 0)"] --> TAG["Element & ::pseudo-element (0, 0, 1)"]
    TAG --> CLS[".class, [attr], :pseudo-class (0, 1, 0)"]
    CLS --> ID["#id Selector (1, 0, 0)"]
    ID --> INL["Inline style='' (1, 0, 0, 0)"]
```

Semakin ke kanan pada bagan di atas, semakin tinggi bobot prioritasnya. Apabila dua selector memiliki bobot specificity yang **sama persis**, maka aturan yang ditulis **paling bawah** di dalam file CSS akan menang. Prinsip terbaik dalam arsitektur CSS modern adalah menjaga specificity tetap rendah dan datar dengan mengutamakan **class selector** (`.card`, `.btn-primary`), serta menyimpan `#id` untuk navigasi anchor atau pengait JavaScript.

## Pembahasan Materi Inti

### 1. Ragam CSS Selector, Combinator, dan Attribute Selector

Selain memilih tag dasar (`p`, `h2`) dan class (`.card`), CSS menyediakan **combinator** serta **attribute selector** agar kita tidak perlu menempelkan class berlebih pada setiap elemen anak:

| Jenis Selector | Sintaks | Target Elemen |
| --- | --- | --- |
| Descendant | `.card p` | Semua `<p>` di dalam `.card` pada kedalaman berapa pun |
| Child Combinator | `.nav-list > li` | Hanya `<li>` yang menjadi anak langsung dari `.nav-list` |
| Adjacent Sibling | `h2 + p` | Satu `<p>` yang berada tepat setelah `<h2>` pada induk yang sama |
| General Sibling | `h2 ~ p` | Semua saudara `<p>` setelah `<h2>` pada induk yang sama |
| Attribute Exact / Prefix | `a[target="_blank"]`, `a[href^="https://"]` | Elemen berdasarkan nilai atribut tertentu atau awalan nilai atribut |

```css
/* Memberi jarak antar item menu tanpa memberi margin pada item pertama */
.nav-list > li + li {
  margin-left: 1.25rem;
}

/* Menargetkan input email secara spesifik tanpa class tambahan */
input[type="email"] {
  border-color: #3b82f6;
}
```

### 2. Interaktivitas dengan Pseudo-Classes & Pseudo-Elements

- **Pseudo-class (`:`)** menargetkan elemen berdasarkan **kondisi atau posisinya**, misalnya `:hover` (kursor di atas elemen), `:active` (sedang ditekan), `:focus-visible` (fokus navigasi keyboard `Tab`), `:disabled` (tombol nonaktif), dan `:nth-child(even)` (baris genap).
- **Pseudo-element (`::`)** menciptakan **sub-elemen virtual** untuk dekorasi visual tanpa mengotori HTML, seperti `::before`, `::after`, `::first-letter`, dan `::placeholder`. Ingat bahwa `::before` dan `::after` **wajib** memiliki properti `content` (minimal `content: ""`) agar dirender oleh browser.

```css
.external-link[href^="https://"]::after {
  content: " ↗";
  font-size: 0.85em;
}

.menu-item:hover {
  background-color: #eff6ff;
}

.menu-item:focus-visible {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}
```

### 3. Design Tokens Terpusat dengan CSS Custom Properties (`:root`)

Menyalin kode warna HEX yang sama di puluhan baris CSS membuat perubahan desain menjadi lambat dan rawan salah. Dengan mendeklarasikan **CSS Variables** di `:root`, seluruh komponen membaca satu sumber kebenaran (*single source of truth*) dan bahkan bisa berganti ke mode gelap hanya dengan meng-override nilai variabelnya:

```css
:root {
  --bg-page: #f8fafc;
  --bg-surface: #ffffff;
  --text-main: #0f172a;
  --color-primary: #2563eb;
  --radius-md: 12px;
}

[data-theme="dark"] {
  --bg-page: #0f172a;
  --bg-surface: #1e293b;
  --text-main: #f8fafc;
  --color-primary: #60a5fa;
}
```

## Contoh Implementasi Lengkap

Berikut contoh komponen kartu layanan yang memadukan CSS Variables, combinator, pseudo-classes aksesibel, dan dekorasi garis aksen menggunakan `::before`:

```html
<!-- index.html -->
<!DOCTYPE html>
<html lang="id">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Katalog Layanan — CSS Selectors</title>
    <link rel="stylesheet" href="./style.css" />
  </head>
  <body>
    <main class="wrapper">
      <article class="service-card">
        <span class="tag">Populer</span>
        <h2>Audit UI & Design System</h2>
        <p>Merapikan konsistensi komponen, kontras warna, dan token desain produk digitalmu.</p>
        <ul class="perk-list">
          <li>Dokumentasi CSS Variables lengkap</li>
          <li>Standarisasi state interaktif tombol</li>
          <li>Review aksesibilitas keyboard</li>
        </ul>
        <a href="https://example.com/audit" target="_blank" rel="noopener noreferrer" class="btn-action">
          Pelajari Selengkapnya
        </a>
      </article>
    </main>
  </body>
</html>
```

```css
/* style.css */
:root {
  --surface: #ffffff;
  --bg: #f1f5f9;
  --ink: #0f172a;
  --muted: #475569;
  --brand: #2563eb;
  --brand-dark: #1d4ed8;
  --border: #e2e8f0;
}

body {
  margin: 0;
  font-family: system-ui, -apple-system, sans-serif;
  background-color: var(--bg);
  color: var(--ink);
  line-height: 1.6;
}

.wrapper {
  max-width: 480px;
  margin: 48px auto;
  padding: 0 16px;
}

.service-card {
  position: relative;
  overflow: hidden;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 28px;
}

.service-card::before {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  width: 100%;
  height: 4px;
  background: var(--brand);
  transform: scaleX(0.25);
  transform-origin: left;
  transition: transform 0.25s ease;
}

.service-card:hover::before {
  transform: scaleX(1);
}

.service-card h2 + p {
  color: var(--muted);
  margin-top: 8px;
}

.perk-list > li:nth-child(odd) {
  background-color: #f8fafc;
}

.btn-action {
  display: inline-block;
  margin-top: 12px;
  padding: 10px 18px;
  border-radius: 10px;
  background: var(--brand);
  color: #ffffff;
  text-decoration: none;
  font-weight: 600;
  transition: background-color 0.2s ease;
}

.btn-action:hover {
  background: var(--brand-dark);
}

.btn-action:focus-visible {
  outline: 3px solid var(--brand);
  outline-offset: 3px;
}

.btn-action[target="_blank"]::after {
  content: " ↗";
}
```

## Kesalahan Umum & Solusinya

| Kesalahan Umum | Dampak pada Proyek | Solusi yang Benar |
| --- | --- | --- |
| Menulis rantai selector terlalu dalam (`body div.main ul li a.link`) | Sulit di-override di komponen lain dan memicu perang `!important` | Gunakan 1–2 level class yang deskriptif seperti `.nav-link` |
| Memasang efek `:hover` tetapi melupakan `:focus-visible` | Pengguna keyboard tidak tahu elemen mana yang sedang aktif saat menekan `Tab` | Selalu sediakan pasangan gaya `:hover` dan `:focus-visible` |
| Lupa properti `content: ""` pada `::before` atau `::after` | Elemen dekoratif tidak muncul sama sekali di layar maupun DOM | Tambahkan `content: "";` sebagai baris pertama di setiap dekorasi pseudo-element |
| Memakai `!important` setiap kali aturan CSS tidak teraplikasi | Merusak urutan alami Cascade sehingga debugging semakin rumit | Buka panel **Styles** di DevTools, cek selector yang menang, lalu samakan/rapikan level class-nya |

## Checklist Pemahaman

- [ ] Saya dapat menghitung perbandingan bobot specificity antara tag, class, attribute, pseudo-class, dan ID
- [ ] Saya mampu memilih combinator (` `, `>`, `+`, `~`) yang tepat tanpa membanjiri HTML dengan class berlebih
- [ ] Semua tautan dan tombol yang saya buat memiliki umpan balik visual untuk `:hover`, `:active`, dan `:focus-visible`
- [ ] Saya dapat membuat elemen dekoratif atau indikator otomatis menggunakan `::before` dan `::after`
- [ ] Saya mampu mendefinisikan token warna dan ukuran menggunakan CSS Custom Properties di `:root`

---

[← Kembali ke Daftar Lessons](../README.md)
