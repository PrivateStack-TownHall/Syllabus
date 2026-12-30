# Assignment 1 - Setup Shadcn UI dan Form Validasi React Hook Form Zod

## Gambaran Tugas

Pada tugas pertama ini, kamu akan memasang fondasi stack UI dan manajemen form modern (**Shadcn/ui + React Hook Form + Zod**) pada sebuah halaman **Registrasi Akun Developer**.

Kamu akan mempelajari cara menambahkan komponen `Button`, `Input`, `Card`, dan `Badge` dari Shadcn/ui ke folder `src/components/ui/`, menyusun schema validasi **Zod** lengkap dengan aturan pencocokan lintas field (`password === confirmPassword` memakai `.refine()`), serta menampilkan pesan kesalahan spesifik per field tanpa memicu re-render berlebih di setiap ketikan.

---

## Prasyarat & Struktur Folder

Inisialisasi proyek Vite React + Tailwind CSS, konfigurasikan alias `@/`, lalu pasang paket form dan Shadcn/ui:

```bash
npm create vite@latest fe09-shadcn-rhf-zod -- --template react
cd fe09-shadcn-rhf-zod
npm install tailwindcss @tailwindcss/vite react-hook-form zod @hookform/resolvers
npx shadcn@latest init
npx shadcn@latest add button input label card badge
npm run dev
```

Susun struktur folder di dalam `src/` seperti berikut:

```txt
src/
├── components/
│   ├── ui/
│   │   ├── badge.jsx
│   │   ├── button.jsx
│   │   ├── card.jsx
│   │   ├── input.jsx
│   │   └── label.jsx
│   └── RegisterCard.jsx
├── schemas/
│   └── auth.schema.js
├── App.jsx
├── index.css
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan Alias `@/` & Komponen Shadcn/ui**
   - Pastikan `vite.config.js` dan `jsconfig.json` memiliki pemetaan `"@/*": ["./src/*"]`, lalu jalankan `npx shadcn@latest add button input label card badge`.
2. **Langkah 2 — Buat Schema Validasi Registrasi (`src/schemas/auth.schema.js`)**
   - Definisikan `registerSchema` memakai `z.object({ ... })` untuk 4 field: `name`, `email`, `password`, dan `confirmPassword`.
   - Pasang `.refine((data) => data.password === data.confirmPassword, { path: ["confirmPassword"], message: "Konfirmasi password harus sama dengan password" })`.
3. **Langkah 3 — Bangun `RegisterCard` dengan `useForm` & `zodResolver`**
   - Hubungkan `useForm({ resolver: zodResolver(registerSchema), defaultValues: ... })`.
   - Gunakan komponen `Card`, `Input`, `Label`, `Badge`, dan `Button` dari `@/components/ui/...`.
   - Tampilkan pesan `errors.<field>?.message` berwarna merah tepat di bawah input yang bermasalah beserta atribut `aria-invalid={Boolean(errors.<field>)}`.
4. **Langkah 4 — Tampilkan Ringkasan Sukses & Reset Form**
   - Simulasikan proses submit asinkron (`await new Promise((r) => setTimeout(r, 600))`) agar state `isSubmitting` dari `formState` terlihat mengunci tombol submit.
   - Setelah lolos validasi, tampilkan kartu ringkasan akun terdaftar (tanpa mencetak password mentah ke layar!) dan panggil `reset()`.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Kontrak Schema Zod `registerSchema`

| Field | Aturan Validasi Zod | Pesan Error Contoh |
| --- | --- | --- |
| `name` | `z.string().trim().min(3)` | `"Nama lengkap minimal 3 karakter"` |
| `email` | `z.string().trim().email()` | `"Masukkan alamat email yang valid"` |
| `password` | `z.string().min(8)` | `"Password minimal 8 karakter"` |
| `confirmPassword` | `z.string().min(1)` + `.refine(...)` | `"Konfirmasi password harus sama dengan password"` |

### Contoh `src/schemas/auth.schema.js` & Integrasi `useForm`

```js
import { z } from "zod";

export const registerSchema = z
  .object({
    name: z.string().trim().min(3, "Nama lengkap minimal 3 karakter"),
    email: z.string().trim().email("Masukkan alamat email yang valid"),
    password: z.string().min(8, "Password minimal 8 karakter"),
    confirmPassword: z.string().min(1, "Konfirmasi password wajib diisi"),
  })
  .refine((values) => values.password === values.confirmPassword, {
    path: ["confirmPassword"],
    message: "Konfirmasi password harus sama dengan password",
  });
```

```jsx
const {
  register,
  handleSubmit,
  reset,
  formState: { errors, isSubmitting },
} = useForm({
  resolver: zodResolver(registerSchema),
  defaultValues: { name: "", email: "", password: "", confirmPassword: "" },
});
```

### Aturan Perilaku UI

- **Validasi Akurat:** Menekan tombol **Daftar Akun** saat form kosong menampilkan pesan error spesifik di bawah masing-masing input, bukan alert browser bawaan.
- **Pencocokan Password:** Mengisi `password: "rahasia123"` dan `confirmPassword: "rahasia999"` memunculkan pesan error tepat di bawah kolom `confirmPassword`.
- **State Submit:** Selama `isSubmitting === true`, tombol `Button` Shadcn terkunci (`disabled`) dan bertuliskan `"Memproses..."`.

---

## Panduan Pengujian Mandiri

1. Buka `http://localhost:5173` dan langsung klik **Daftar Akun** tanpa mengisi apa pun: pastikan keempat pesan validasi Zod tampil rapi di bawah tiap input.
2. Uji kasus batas: isi `name` 2 huruf (`"Al"`), `email` tanpa domain (`"budi@"`), `password` 5 huruf, dan `confirmPassword` yang berbeda — periksa apakah setiap pesan berganti/hilang segera setelah input diperbaiki.
3. Isi seluruh field dengan valid dan cocok, lalu klik **Daftar Akun**: pastikan tombol sempat berubah menjadi `"Memproses..."`, ringkasan akun terdaftar muncul dengan komponen `Badge` Shadcn, dan seluruh input form ter-reset bersih.

---

## Checklist Pengumpulan

- [ ] Komponen `Button`, `Input`, `Card`, dan `Badge` dari Shadcn/ui terpasang dan digunakan di antarmuka.
- [ ] Schema Zod memvalidasi `name` (min 3), `email`, `password` (min 8), serta `confirmPassword` memakai `.refine()`.
- [ ] Form dikelola sepenuhnya dengan `useForm` + `zodResolver` tanpa `useState` manual untuk nilai tiap field.
- [ ] Pesan error tampil di bawah tiap input dan tombol submit terkunci saat `isSubmitting`.

---

[← Kembali ke Daftar Assignment](../README.md)
