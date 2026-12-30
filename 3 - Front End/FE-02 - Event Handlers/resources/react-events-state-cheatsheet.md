# Cheatsheet — Event Handlers, useState & Immutable Updates

## 1. Quick Start & Import Dasar

```bash
npm create vite@latest my-interactive-app -- --template react
cd my-interactive-app
npm install
npm run dev
```

```jsx
import { useState } from "react";
```

---

## 2. Tabel Event Populer di React (SyntheticEvent)

| Nama Prop Event | Elemen Umum | Properti `e` yang Sering Diakses | Kegunaan Utama |
| --- | --- | --- | --- |
| `onClick` | `<button>`, kartu aksi | `e.stopPropagation()` | Menangani klik tombol, toggle, hapus item |
| `onChange` | `<input>`, `<select>`, `<textarea>` | `e.target.name`, `e.target.value`, `e.target.checked` | Sinkronisasi nilai controlled input ke state |
| `onSubmit` | `<form>` | `e.preventDefault()` | Memproses pengiriman form tanpa reload halaman |
| `onKeyDown` | `<input>`, area shortcut | `e.key` (`"Enter"`, `"Escape"`) | Shortcut keyboard pada kolom input/modal |
| `onBlur` | `<input>`, `<select>` | `e.target.name` | Menandai field sudah disentuh (*touched*) untuk validasi |

---

## 3. Tabel Operasi Immutable `useState` (Wajib Hafal!)

| Operasi Data | Dilarang (Mutasi Langsung) | Cara Benar (Immutable) |
| --- | --- | --- |
| Tambah angka / toggle boolean | `count++` | `setCount((prev) => prev + 1)` / `setOpen((p) => !p)` |
| Ubah 1 field pada Object | `user.name = "Alya"; setUser(user)` | `setUser((prev) => ({ ...prev, name: "Alya" }))` |
| Tambah item ke akhir Array | `items.push(newItem)` | `setItems((prev) => [...prev, newItem])` |
| Tambah item ke awal Array | `items.unshift(newItem)` | `setItems((prev) => [newItem, ...prev])` |
| Hapus item berdasarkan `id` | `items.splice(idx, 1)` | `setItems((prev) => prev.filter((x) => x.id !== id))` |
| Update 1 objek di dalam Array | `items[i].qty += 1` | `setItems((prev) => prev.map((x) => (x.id === id ? { ...x, qty: x.qty + 1 } : x)))` |
| Urutkan Array saat render | `items.sort(...)` | `const sorted = [...items].sort((a, b) => a.price - b.price)` |

---

## 4. Pola Kode Reusable

### A. Unified `handleChange` untuk Multi-Input Form (Text, Select, Number, Checkbox)

```jsx
const INITIAL_FORM = {
  fullName: "",
  age: "",
  role: "member",
  subscribe: false,
};

export function ProfileForm({ onSave }) {
  const [form, setForm] = useState(INITIAL_FORM);
  const [errors, setErrors] = useState({});

  function handleChange(e) {
    const { name, value, type, checked } = e.target;
    setForm((prev) => ({
      ...prev,
      [name]: type === "checkbox" ? checked : value,
    }));
    if (errors[name]) {
      setErrors((prev) => ({ ...prev, [name]: "" }));
    }
  }

  function handleSubmit(e) {
    e.preventDefault();
    const nextErrors = {};
    if (form.fullName.trim().length < 3) nextErrors.fullName = "Minimal 3 karakter.";
    if (Number(form.age) <= 0) nextErrors.age = "Umur harus lebih dari 0.";

    if (Object.keys(nextErrors).length > 0) {
      setErrors(nextErrors);
      return;
    }

    onSave({ ...form, age: Number(form.age) });
    setForm(INITIAL_FORM);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="fullName" value={form.fullName} onChange={handleChange} />
      {errors.fullName ? <span>{errors.fullName}</span> : null}

      <input name="age" type="number" value={form.age} onChange={handleChange} />
      {errors.age ? <span>{errors.age}</span> : null}

      <select name="role" value={form.role} onChange={handleChange}>
        <option value="member">Member</option>
        <option value="mentor">Mentor</option>
      </select>

      <label>
        <input
          name="subscribe"
          type="checkbox"
          checked={form.subscribe}
          onChange={handleChange}
        />
        Terima newsletter mingguan
      </label>

      <button type="submit">Simpan</button>
    </form>
  );
}
```

### B. Event Bubbling & `e.stopPropagation()` pada Kartu yang Bisa Diklik

```jsx
function SelectableCard({ item, onSelectCard, onDeleteItem }) {
  return (
    <div onClick={() => onSelectCard(item.id)} className="clickable-card">
      <h4>{item.title}</h4>
      <button
        type="button"
        onClick={(e) => {
          e.stopPropagation(); // Mencegah klik tombol ikut memicu onSelectCard di parent!
          onDeleteItem(item.id);
        }}
      >
        Hapus
      </button>
    </div>
  );
}
```

### C. Toggle Item ID di dalam Array (Pola Wishlist / Multi-Select)

```jsx
function toggleSelectedId(id) {
  setSelectedIds((prev) =>
    prev.includes(id) ? prev.filter((item) => item !== id) : [...prev, id],
  );
}
```

---

## 5. Tabel Kesalahan Umum (Common Pitfalls)

| Gejala Bug | Penyebab Utama | Perbaikan |
| --- | --- | --- |
| Error `Too many re-renders` begitu halaman dibuka | Menulis `onClick={setCount(count + 1)}` tanpa arrow function | Ubah ke `onClick={() => setCount((c) => c + 1)}` |
| Halaman ter-refresh & URL bertambah `?name=...` saat submit | Lupa memanggil `e.preventDefault()` di `onSubmit` | Panggil `e.preventDefault()` di baris pertama `handleSubmit` |
| Warning `A component is changing an uncontrolled input to be controlled` | Nilai awal state diset `undefined` atau `null`, bukan `""` | Selalu inisialisasi state input teks dengan string kosong `""` |
| Klik tombol *Show Password* di dalam form malah men-submit form | `<button>` tanpa atribut `type` otomatis dianggap `type="submit"` | Tambahkan `type="button"` pada setiap tombol non-submit |
| `console.log(count)` tepat di bawah `setCount(count + 1)` masih mencetak angka lama | Update state bersifat terjadwal (asinkron terhadap snapshot render saat ini) | Hitung nilai berikutnya di variabel lokal `const next = count + 1` jika butuh dipakai segera di fungsi yang sama |

---

## 6. Checklist Debugging Cepat

- [ ] Apakah semua `<input>`, `<select>`, dan `<textarea>` memiliki atribut `name` yang persis sama dengan nama key di state `form`?
- [ ] Apakah nilai awal setiap field teks adalah `""` (bukan `undefined`) dan checkbox memakai prop `checked` (bukan `value`)?
- [ ] Apakah seluruh tombol pembantu di dalam `<form>` sudah memiliki `type="button"`?
- [ ] Apakah tidak ada `.push()`, `.splice()`, atau `.sort()` yang memutasi array state secara langsung?
- [ ] Apakah daftar hasil filter/search dihitung sebagai *derived state* dari satu sumber data utama?

---

[← Kembali ke Resources](./README.md)
