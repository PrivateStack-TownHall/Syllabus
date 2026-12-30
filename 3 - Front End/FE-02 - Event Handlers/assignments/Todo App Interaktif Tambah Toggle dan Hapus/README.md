# Assignment 3 - Todo App Interaktif Tambah Toggle dan Hapus

## Gambaran Tugas

Pengelolaan state berbentuk **array of objects** secara *immutable* merupakan keterampilan wajib sebelum masuk ke aplikasi CRUD yang terhubung ke database. Pada tugas ini, kamu akan membangun aplikasi **Todo Manager** interaktif yang mendukung penambahan tugas, pencentangan status selesai (*toggle*), penghapusan per item, pembersihan massal tugas selesai, serta filter tampilan berdasarkan status.

Kamu juga akan menerapkan prinsip **Derived State** (state turunan): daftar tugas yang terfilter dan jumlah tugas tersisa dihitung langsung saat proses render dari array utama `todos`, tanpa membuat state array duplikat yang rawan tidak sinkron.

---

## Prasyarat & Struktur Folder

Siapkan proyek Vite React baru dengan perintah berikut:

```bash
npm create vite@latest fe02-todo-manager -- --template react
cd fe02-todo-manager
npm install
npm run dev
```

Susun struktur folder `src/` seperti berikut:

```txt
src/
├── components/
│   ├── TodoFilterTabs.jsx
│   ├── TodoForm.jsx
│   ├── TodoItem.jsx
│   └── TodoList.jsx
├── App.css
├── App.jsx
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Siapkan State Utama di `App.jsx`**
   - Buat state `todos` berisi 2–3 tugas awal contoh (`{ id, title, done }`) dan state `activeFilter` bernilai awal `"all"` (`"all" | "active" | "completed"`).
2. **Langkah 2 — Buat `TodoForm` untuk Menambah Tugas**
   - Kelola state lokal `inputTitle` di dalam `TodoForm.jsx`.
   - Saat form di-submit (`e.preventDefault()`), cek `const trimmed = inputTitle.trim()`. Jika kosong/hanya spasi, tampilkan pesan peringatan kecil dan batalkan penambahan.
   - Jika valid, panggil `onAddTodo(trimmed)` milik parent dan kosongkan `inputTitle`.
3. **Langkah 3 — Implementasikan Operasi Immutable di `App.jsx`**
   - **Tambah:** `setTodos((prev) => [{ id: crypto.randomUUID(), title, done: false }, ...prev])`
   - **Toggle Selesai:** `setTodos((prev) => prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t)))`
   - **Hapus Satu Item:** `setTodos((prev) => prev.filter((t) => t.id !== id))`
   - **Clear Completed:** `setTodos((prev) => prev.filter((t) => !t.done))`
4. **Langkah 4 — Hitung Derived State & Render Filter Tabs**
   - Hitung `filteredTodos` langsung sebelum `return` berdasarkan nilai `activeFilter`.
   - Hitung `remainingCount = todos.filter((t) => !t.done).length` dan `completedCount = todos.length - remainingCount`.
   - Tampilkan tab filter (`All`, `Active`, `Completed`), indikator `"X tugas belum selesai"`, serta tombol `"Clear Completed"` (nonaktif atau tersembunyi bila `completedCount === 0`).

---

## Spesifikasi Komponen & Contoh Data / UI

### Struktur Objek Todo & Kontrak Komponen

| Komponen / Data | Properti / Props | Tipe | Deskripsi |
| --- | --- | --- | --- |
| Objek `Todo` | `{ id, title, done }` | `{ string, string, boolean }` | Struktur satu item pekerjaan di dalam state `todos` |
| `TodoForm` | `onAddTodo(title)` | `function` | Callback untuk menambah tugas baru yang sudah di-`trim()` |
| `TodoFilterTabs` | `activeFilter`, `onFilterChange`, `remainingCount`, `completedCount`, `onClearCompleted` | Props kontrol | Baris navigasi filter status & tombol pembersih tugas selesai |
| `TodoList` / `TodoItem` | `todos`, `onToggle(id)`, `onDelete(id)` | Props list & aksi | Merender daftar tugas atau *empty state* sesuai filter aktif |

### Pola Derived State Tanpa Duplikasi (`src/App.jsx`)

```jsx
const filteredTodos = todos.filter((todo) => {
  if (activeFilter === "active") return !todo.done;
  if (activeFilter === "completed") return todo.done;
  return true;
});

const remainingCount = todos.filter((todo) => !todo.done).length;
const completedCount = todos.length - remainingCount;
```

### Aturan Perilaku UI

- **Validasi Input Spasi:** Menekan `Enter` atau klik tombol **Tambah** ketika input berisi `""` atau `"   "` tidak menambah baris kosong dan menampilkan pesan `"Judul tugas tidak boleh kosong."`.
- **Visual Tugas Selesai:** Saat `todo.done === true`, teks judul memiliki efek coret (`line-through`) dan warna teks lebih redup.
- **Empty State Kontekstual:**
  - Jika `todos.length === 0`: tampilkan `"Belum ada daftar tugas. Yuk tambahkan tugas pertamamu!"`.
  - Jika `todos.length > 0` tetapi `filteredTodos.length === 0` (misalnya tab `Completed` dipilih saat belum ada tugas selesai): tampilkan `"Tidak ada tugas pada kategori filter ini."`.

---

## Panduan Pengujian Mandiri

1. Ketik `"   "` (hanya spasi) lalu tekan `Enter`: pastikan tugas kosong ditolak dan muncul pesan validasi.
2. Tambahkan 3 tugas baru, lalu centang 2 di antaranya: pastikan angka `"X tugas belum selesai"` langsung berkurang secara akurat.
3. Klik tab **Active** (hanya menampilkan 1 tugas belum selesai), lalu pindah ke tab **Completed** (hanya menampilkan 2 tugas selesai), lalu kembali ke **All**.
4. Klik tombol **Clear Completed**: pastikan seluruh tugas yang sudah tercentang terhapus sekaligus sementara tugas yang masih aktif tetap utuh.
5. Periksa kode di `src/`: pastikan tidak ada `.push()`, `.splice()`, atau `todo.done = !todo.done` secara langsung.

---

## Checklist Pengumpulan

- [ ] Fitur tambah tugas menolak string kosong maupun input yang hanya berisi spasi.
- [ ] Operasi tambah, toggle `done`, hapus tunggal, dan *Clear Completed* seluruhnya memakai metode immutable (spread, `.map()`, `.filter()`).
- [ ] Tab filter **All**, **Active**, dan **Completed** bekerja akurat menggunakan *derived state* (tanpa state array kedua).
- [ ] Hitungan sisa tugas aktif dan *empty state* untuk daftar kosong tampil rapi.
- [ ] Setiap `TodoItem` dirender memakai `key={todo.id}` yang stabil (bukan index array).

---

[← Kembali ke Daftar Assignment](../README.md)
