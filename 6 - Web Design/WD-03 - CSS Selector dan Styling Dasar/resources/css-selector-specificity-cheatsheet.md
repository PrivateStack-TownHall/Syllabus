# Cheatsheet — CSS Selectors, Specificity & Variables

Referensi lengkap untuk menargetkan elemen HTML secara presisi, menghitung bobot prioritas Cascade/Specificity, memanfaatkan state interaktif, serta mengelola design tokens dengan CSS Custom Properties.

---

## 1. Tabel Lengkap CSS Selectors & Combinators

| Kategori | Pola Sintaks | Contoh Nyata | Elemen yang Ditargetkan |
| --- | --- | --- | --- |
| Universal | `*` | `*, *::before, *::after` | Seluruh elemen (umumnya untuk reset `box-sizing`) |
| Type / Element | `tag` | `body`, `h1`, `p`, `img` | Semua tag HTML dengan nama tersebut |
| Class | `.nama-class` | `.card`, `.btn-primary` | Semua elemen yang memiliki class tersebut (reusable) |
| ID | `#nama-id` | `#hero`, `#modal-login` | Satu elemen unik dengan `id` tersebut |
| Grouping | `A, B` | `h1, h2, h3` | Menerapkan blok deklarasi yang sama ke beberapa selector |
| Descendant | `A B` | `.article p` | Semua `B` di dalam `A` pada level kedalaman berapa pun |
| Child | `A > B` | `.nav-list > li` | Hanya `B` yang merupakan anak langsung (*direct child*) dari `A` |
| Adjacent Sibling | `A + B` | `h2 + p` | Satu elemen `B` tepat setelah `A` dengan induk yang sama |
| General Sibling | `A ~ B` | `input:checked ~ .panel` | Semua saudara `B` setelah `A` dengan induk yang sama |

### Attribute Selectors Penting

| Sintaks | Arti Pencocokan | Contoh Penggunaan Praktis |
| --- | --- | --- |
| `[attr]` | Memiliki atribut `attr` | `button[disabled]`, `details[open]` |
| `[attr="val"]` | Nilai sama persis dengan `val` | `input[type="email"]`, `[data-theme="dark"]` |
| `[attr^="val"]` | Nilai **diawali** dengan `val` | `a[href^="https://"]` (tautan eksternal), `a[href^="mailto:"]` |
| `[attr$="val"]` | Nilai **diakhiri** dengan `val` | `a[href$=".pdf"]` (tautan unduhan dokumen PDF) |
| `[attr*="val"]` | Nilai **mengandung** teks `val` | `a[href*="github.com"]` |

---

## 2. Rumus Menghitung CSS Specificity `(A, B, C)`

Bayangkan skor tiga kolom `(ID, Class/Attr/Pseudo-Class, Element/Pseudo-Element)`. Kolom sebelah kiri selalu mengalahkan berapa pun jumlah angka di kolom sebelah kanannya:

| Contoh Selector | Kolom A (`#id`) | Kolom B (`.class`, `[attr]`, `:pseudo`) | Kolom C (`tag`, `::pseudo`) | Skor Akhir |
| --- | :---: | :---: | :---: | :---: |
| `*` | 0 | 0 | 0 | `(0, 0, 0)` |
| `p` | 0 | 0 | 1 | `(0, 0, 1)` |
| `ul > li::before` | 0 | 0 | 3 | `(0, 0, 3)` |
| `.btn` | 0 | 1 | 0 | `(0, 1, 0)` |
| `.btn:hover` | 0 | 2 | 0 | `(0, 2, 0)` |
| `input[type="email"]:focus` | 0 | 2 | 1 | `(0, 2, 1)` |
| `#navbar .nav-link` | 1 | 1 | 0 | `(1, 1, 0)` |

- **Selector Modern Pengendali Specificity**:
  - `:where(.card, .panel)` selalu berbobot **`(0, 0, 0)`** — sangat ideal untuk CSS reset atau gaya dasar komponen agar mudah di-override.
  - `:is(header, footer) a` mengambil bobot argumen tertinggi di dalam tanda kurung.
  - `:not(.active)` sendiri tidak menambah bobot, melainkan mengikuti bobot selector di dalam kurungnya.

---

## 3. Referensi Pseudo-Classes & Pseudo-Elements

### A. Interactive & Form Pseudo-Classes

| Pseudo-Class | Kapan Aktif? | Praktik Terbaik Aksesibilitas |
| --- | --- | --- |
| `:hover` | Pointer mouse berada di atas elemen | Jangan jadikan satu-satunya cara menampilkan info penting (layar sentuh tidak punya hover) |
| `:active` | Tombol sedang ditekan | Beri sedikit perubahan skala/warna untuk efek tombol fisik |
| `:focus-visible` | Elemen difokuskan lewat keyboard (`Tab`) | **Wajib ada** pada semua `<a>`, `<button>`, dan `<input>` |
| `:focus-within` | Elemen itu sendiri atau salah satu anaknya sedang fokus | Berguna menyorot kartu pembungkus atau grup search bar |
| `:checked` | Checkbox atau radio sedang terpilih | Dipadukan dengan `+ label` untuk membuat custom switch/card |
| `:disabled` | Kontrol form menyandang atribut `disabled` | Gunakan `cursor: not-allowed` dan turunkan kontras tombol |

### B. Structural Pseudo-Classes & Pseudo-Elements

```css
/* Zebra striping baris tabel atau daftar */
.list-item:nth-child(even) { background-color: #f8fafc; }

/* Menghapus garis bawah pada item paling akhir */
.list-item:last-child { border-bottom: none; }

/* Pseudo-element dekoratif wajib menyertakan properti content */
.badge-hot::before {
  content: "★ ";
  color: #f59e0b;
}

/* Menata warna teks petunjuk di dalam input */
.input-field::placeholder {
  color: #94a3b8;
}
```

---

## 4. Pola Copy-Paste: Sistem Design Token & Dark Mode

```css
:root {
  /* Color Tokens */
  --color-bg: #f8fafc;
  --color-surface: #ffffff;
  --color-text: #0f172a;
  --color-muted: #475569;
  --color-primary: #2563eb;
  --color-border: #e2e8f0;

  /* Radius & Spacing Tokens */
  --radius-sm: 8px;
  --radius-md: 12px;
  --space-2: 0.5rem;   /* 8px */
  --space-4: 1rem;     /* 16px */
  --space-6: 1.5rem;   /* 24px */
}

[data-theme="dark"] {
  --color-bg: #0f172a;
  --color-surface: #1e293b;
  --color-text: #f8fafc;
  --color-muted: #94a3b8;
  --color-primary: #60a5fa;
  --color-border: #334155;
}

/* Nilai fallback kedua pada var() dipakai bila variabel belum terdefinisi */
.card {
  background-color: var(--color-surface, #ffffff);
  color: var(--color-text, #0f172a);
  border: 1px solid var(--color-border);
  border-radius: var(--radius-md);
  padding: var(--space-6);
}
```

---

## 5. Aturan Visual, Aksesibilitas & Tips DevTools

1. **Jangan Pernah Menghapus Outline Tanpa Pengganti**: Menulis `outline: none` tanpa memberikan `box-shadow` atau `outline` kustom pada `:focus-visible` membuat pengguna keyboard buta posisi kursornya.
2. **Simulasi State di Chrome DevTools**: Buka panel **Styles**, klik tombol **`:hov`** di kanan atas untuk memaksa state `:hover`, `:active`, `:focus`, dan `:focus-visible` tetap menyala saat kamu mengedit warnanya.
3. **Melacak Nilai Variabel CSS**: Di panel **Styles** DevTools, arahkan kursor ke teks `var(--color-primary)` untuk melihat nilai warna aktualnya saat ini, atau buka tab **Computed** untuk melihat hasil akhir resolusi Cascade.

---

[← Kembali ke Daftar Resource](./README.md)
