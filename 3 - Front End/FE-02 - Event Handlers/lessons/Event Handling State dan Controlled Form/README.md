# Event Handlers, useState & Controlled Forms

## Tujuan Pembelajaran

Setelah mempelajari materi ini, kamu diharapkan mampu:

- Menangani interaksi pengguna di React (`onClick`, `onChange`, `onSubmit`, `onKeyDown`) menggunakan *SyntheticEvent* secara benar.
- Memahami mengapa perubahan variabel biasa tidak memicu pembaruan layar serta mengelola state komponen menggunakan Hook `useState`.
- Melakukan pembaruan state object dan array secara **immutable** menggunakan spread operator, `.map()`, dan `.filter()`.
- Membangun *Controlled Form* dengan validasi terstruktur serta menerapkan pola *Lifting State Up* untuk berbagi state antar komponen sibling.

---

## Gambaran & Alur Konsep

Di React, antarmuka pengguna tidak diubah dengan memanipulasi DOM secara manual (seperti `document.getElementById(...).innerText = ...`). Sebaliknya, setiap interaksi pengguna memicu **Event Handler** yang memanggil fungsi **State Setter** (`setState`). Pemanggilan `setState` menjadwalkan **Re-render**, lalu React memperbarui bagian DOM yang berubah secara otomatis.

```mermaid
flowchart LR
    EV["Interaksi Pengguna (Click / Input / Submit)"] --> HD["Event Handler (handleSubmit / handleClick)"]
    HD --> UP["Update State Immutable - setState(prev => nextState)"]
    UP --> RN["React Re-render Component & Hitung Virtual DOM"]
    RN --> DOM["Tampilan Browser Terbarui Otomatis"]
```

---

## Pembahasan Materi Inti

### 1. SyntheticEvent & Cara Meneruskan Event Handler

React membungkus event asli browser ke dalam **SyntheticEvent** agar perilakunya konsisten di seluruh browser. Nama event ditulis dengan camelCase (`onClick`, `onChange`, `onSubmit`).

Aturan terpenting saat memasang event handler adalah **meneruskan referensi fungsi, bukan hasil eksekusinya**:
- Tanpa argumen: tulis `onClick={handleReset}` (bukan `onClick={handleReset()}`).
- Dengan argumen tambahan: bungkus menggunakan arrow function `onClick={() => handleDelete(item.id)}`.

```jsx
function ActionRow({ item, onDelete }) {
  return (
    <div>
      <span>{item.name}</span>
      {/* Benar: fungsi baru dijalankan ketika tombol diklik */}
      <button type="button" onClick={() => onDelete(item.id)}>
        Hapus
      </button>
    </div>
  );
}
```

### 2. `useState`, Functional Updater, & Immutability

Variabel lokal biasa (`let count = 0`) akan selalu di-reset setiap kali fungsi komponen dijalankan ulang, dan perubahannya tidak memberi tahu React untuk me-render ulang layar. Hook `useState` menyimpan data di memori internal React antar render.

- **Functional Updater:** Ketika nilai state berikutnya dihitung dari nilai sebelumnya, gunakan `setCount((prev) => prev + 1)` agar aman dari *stale state* saat beberapa update terjadi berdekatan.
- **Immutability pada Object & Array:** React mendeteksi perubahan state melalui perbandingan referensi (`Object.is`). Memutasi array/object secara langsung (`items.push(x)` lalu `setItems(items)`) memberikan referensi memori yang sama sehingga React **membatalkan re-render**. Selalu buat salinan baru!

```jsx
// Tambah item ke array
setItems((prev) => [...prev, newItem]);

// Ubah properti 1 item di dalam array
setItems((prev) =>
  prev.map((item) => (item.id === targetId ? { ...item, done: !item.done } : item)),
);

// Hapus item dari array
setItems((prev) => prev.filter((item) => item.id !== targetId));
```

### 3. Controlled Forms & Satu `handleChange` Terpadu

Pada *Controlled Component*, React menjadi satu-satunya sumber kebenaran (*single source of truth*) bagi nilai input form melalui pasangan prop `value` (atau `checked` untuk checkbox) dan `onChange`. Jangan lupa memanggil `e.preventDefault()` di dalam `onSubmit` agar halaman tidak mengalami *full reload*.

```jsx
function handleChange(e) {
  const { name, value, type, checked } = e.target;
  setForm((prev) => ({
    ...prev,
    [name]: type === "checkbox" ? checked : value,
  }));
}
```

### 4. Lifting State Up & Derived State

Jika dua komponen sejajar (misalnya `SearchBar` dan `ProductList`) membutuhkan state yang sama, angkat state tersebut ke komponen induk terdekat (*Lifting State Up*). Turunkan nilai state sebagai `props` ke `ProductList`, dan turunkan fungsi pengubahnya (`onSearchChange`) ke `SearchBar`. Hindari menyimpan hasil filter di state terpisah; hitung langsung sebagai *derived state* saat render.

---

## Contoh Implementasi Lengkap

Contoh di bawah ini menggabungkan *Controlled Form*, update list immutable, dan filter pencarian berbasis *derived state*:

```jsx
import { useState } from "react";

export default function GuestbookApp() {
  const [entries, setEntries] = useState([
    { id: "1", author: "Nadia", message: "Materi useState sangat jelas!", pinned: true },
  ]);
  const [form, setForm] = useState({ author: "", message: "" });
  const [query, setQuery] = useState("");
  const [error, setError] = useState("");

  function handleChange(e) {
    const { name, value } = e.target;
    setForm((prev) => ({ ...prev, [name]: value }));
    setError("");
  }

  function handleSubmit(e) {
    e.preventDefault();
    if (form.author.trim().length < 2 || !form.message.trim()) {
      setError("Nama (min. 2 huruf) dan pesan wajib diisi.");
      return;
    }
    const newEntry = {
      id: crypto.randomUUID(),
      author: form.author.trim(),
      message: form.message.trim(),
      pinned: false,
    };
    setEntries((prev) => [newEntry, ...prev]);
    setForm({ author: "", message: "" });
  }

  function handleTogglePin(id) {
    setEntries((prev) =>
      prev.map((item) => (item.id === id ? { ...item, pinned: !item.pinned } : item)),
    );
  }

  const visibleEntries = entries.filter((item) =>
    item.author.toLowerCase().includes(query.toLowerCase()),
  );

  return (
    <section>
      <form onSubmit={handleSubmit}>
        <input name="author" value={form.author} onChange={handleChange} placeholder="Nama" />
        <input name="message" value={form.message} onChange={handleChange} placeholder="Pesan" />
        <button type="submit">Kirim</button>
        {error ? <p role="alert">{error}</p> : null}
      </form>

      <input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Cari nama pengirim..."
      />

      <ul>
        {visibleEntries.map((item) => (
          <li key={item.id}>
            <strong>{item.author}:</strong> {item.message}{" "}
            <button type="button" onClick={() => handleTogglePin(item.id)}>
              {item.pinned ? "Unpin" : "Pin"}
            </button>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

---

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Menulis `onClick={handleDelete(id)}` langsung:** Fungsi langsung terpanggil ketika komponen render, bahkan bisa memicu error *Too many re-renders*. **Solusi:** Bungkus dengan callback `onClick={() => handleDelete(id)}`.
- **Lupa `e.preventDefault()` pada `<form onSubmit={...}>`:** Browser me-refresh halaman dan seluruh state React hilang kembali ke nilai awal. **Solusi:** Selalu panggil `e.preventDefault()` di awal handler submit.
- **Memutasi array langsung (`todos.push(...)` atau `todos.sort(...)`):** Komponen gagal re-render atau merusak urutan data sumber. **Solusi:** Gunakan `[...todos, item]` untuk menambah dan `[...todos].sort(...)` untuk mengurutkan.
- **Tombol non-submit di dalam `<form>` tidak diberi `type="button"`:** Secara default HTML menganggap `<button>` di dalam `<form>` bertipe `"submit"`. **Solusi:** Selalu tulis `<button type="button">` untuk tombol aksi biasa seperti toggle password atau reset.

---

## Checklist Pemahaman

- [ ] Saya memahami perbedaan `onClick={fn}`, `onClick={() => fn(id)}`, dan kesalahan `onClick={fn(id)}`.
- [ ] Saya mampu memperbarui state bertipe angka, boolean, object, dan array of objects secara immutable.
- [ ] Saya mampu membuat *Controlled Form* multi-input dengan satu `handleChange` dan validasi per field.
- [ ] Saya mampu menerapkan *Lifting State Up* dan menghitung *derived state* untuk fitur pencarian/filter.

---

[← Kembali ke Daftar Lessons](../README.md)
