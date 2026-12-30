# Assignment 3 - Grid Katalog Responsif dan Pricing Cards

## Gambaran Tugas

Pada halaman produk SaaS maupun e-commerce, dua tantangan layout yang paling sering dijumpai adalah membuat kartu harga (*Pricing Plans*) dengan penonjolan paket unggulan (*Most Popular*) yang tombol CTA-nya tetap rata di bawah walaupun jumlah fiturnya berbeda, serta membuat *Feature Grid* responsif.

Pada tugas ini, kamu akan membangun halaman **Pricing & Feature Showcase** lengkap dengan tombol *toggle* siklus penagihan interaktif (**Monthly** vs **Yearly — Hemat 20%**) yang mengubah nominal harga ketiga paket secara real-time.

---

## Prasyarat & Struktur Folder

Inisialisasi proyek Vite React + Tailwind CSS (disarankan memasang `lucide-react` untuk ikon tanda centang fitur):

```bash
npm create vite@latest fe03-pricing-grid -- --template react
cd fe03-pricing-grid
npm install tailwindcss @tailwindcss/vite lucide-react
npm run dev
```

Susun struktur folder proyek seperti berikut:

```txt
src/
├── components/
│   ├── BillingToggle.jsx
│   ├── FeatureGrid.jsx
│   └── PricingCard.jsx
├── data/
│   └── pricingData.js
├── App.jsx
├── index.css
└── main.jsx
```

---

## Langkah Pengerjaan

1. **Langkah 1 — Buat Data Paket Harga & Daftar Fitur**
   - Di `src/data/pricingData.js`, siapkan array `PRICING_PLANS` berisi 3 paket: **Starter**, **Pro** (`isPopular: true`), dan **Team**.
   - Setiap paket menyimpan `monthlyPrice`, `yearlyPrice`, `description`, `ctaLabel`, serta array `features` dengan **jumlah item yang sengaja berbeda** (mis. Starter 3 fitur, Pro 5 fitur, Team 7 fitur) untuk menguji perataan tinggi kartu.
   - Siapkan juga array `PLATFORM_FEATURES` berisi minimal **6 keunggulan produk** untuk bagian *Feature Grid*.
2. **Langkah 2 — Bangun Komponen `BillingToggle`**
   - Buat switch/segmented control untuk memilih `billingCycle` (`"monthly"` atau `"yearly"`).
   - Tambahkan badge kecil `"Hemat 20%"` berwarna kontras di samping opsi **Yearly**.
3. **Langkah 3 — Bangun Komponen `PricingCard` Sejajar Tinggi**
   - Gunakan struktur `flex h-full flex-col justify-between rounded-2xl p-6 sm:p-8` agar blok tombol CTA di bagian bawah selalu rata horizontal di ketiga kolom.
   - Jika `plan.isPopular === true`, berikan penekanan visual: border tebal `border-2 border-indigo-600 shadow-lg`, badge melayang `"Most Popular"`, dan tombol CTA solid `bg-indigo-600 text-white`; sedangkan paket lainnya memakai border netral `border border-slate-200` dan tombol sekunder.
4. **Langkah 4 — Bangun `FeatureGrid` & Gabungkan di `App.jsx`**
   - Susun ke-3 `PricingCard` di dalam `grid grid-cols-1 gap-6 lg:grid-cols-3 items-stretch`.
   - Di bawah section pricing, tampilkan `FeatureGrid` dalam `grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-3`.

---

## Spesifikasi Komponen & Contoh Kode / UI

### Skema Data `PRICING_PLANS`

| Field | Tipe Data | Contoh Nilai | Deskripsi |
| --- | --- | --- | --- |
| `id` | `string` | `"pro"` | Identifier unik paket |
| `name` | `string` | `"Pro"` | Nama paket langganan |
| `monthlyPrice` | `number` | `149000` | Harga bulanan dalam Rupiah |
| `yearlyPrice` | `number` | `119000` | Harga ekuivalen per bulan jika ditagih tahunan |
| `isPopular` | `boolean` | `true` | Menentukan highlight border & badge *"Most Popular"* |
| `features` | `string[]` | `["Unlimited Projects", ...]` | Daftar fitur yang termasuk di dalam paket |

### Contoh Snippet `PricingCard.jsx`

```jsx
import { Check } from "lucide-react";

export default function PricingCard({ plan, billingCycle = "monthly", onSelectPlan }) {
  const activePrice = billingCycle === "yearly" ? plan.yearlyPrice : plan.monthlyPrice;

  return (
    <article
      className={`relative flex h-full flex-col justify-between rounded-2xl bg-white p-6 transition sm:p-8 ${
        plan.isPopular
          ? "border-2 border-indigo-600 shadow-lg ring-1 ring-indigo-600/10"
          : "border border-slate-200 shadow-sm hover:shadow-md"
      }`}
    >
      {plan.isPopular ? (
        <span className="absolute -top-3.5 left-6 rounded-full bg-indigo-600 px-3 py-1 text-xs font-semibold text-white">
          Most Popular
        </span>
      ) : null}

      <div>
        <h3 className="text-lg font-bold text-slate-900">{plan.name}</h3>
        <p className="mt-1 text-sm text-slate-500">{plan.description}</p>

        <div className="mt-5 flex items-baseline gap-1">
          <span className="text-3xl font-extrabold tracking-tight text-slate-900">
            Rp {activePrice.toLocaleString("id-ID")}
          </span>
          <span className="text-sm text-slate-500">/bulan</span>
        </div>
        {billingCycle === "yearly" ? (
          <p className="mt-1 text-xs font-medium text-emerald-600">
            Ditagih tahunan (Rp {(activePrice * 12).toLocaleString("id-ID")}/tahun)
          </p>
        ) : null}

        <ul className="mt-6 space-y-3 border-t border-slate-100 pt-6">
          {plan.features.map((feat) => (
            <li key={feat} className="flex items-start gap-2.5 text-sm text-slate-700">
              <Check className="mt-0.5 h-4 w-4 shrink-0 text-indigo-600" />
              <span>{feat}</span>
            </li>
          ))}
        </ul>
      </div>

      <button
        type="button"
        onClick={() => onSelectPlan?.(plan, billingCycle)}
        className={`mt-8 w-full rounded-xl px-4 py-3 text-sm font-semibold transition active:scale-95 ${
          plan.isPopular
            ? "bg-indigo-600 text-white hover:bg-indigo-700"
            : "bg-slate-100 text-slate-900 hover:bg-slate-200"
        }`}
      >
        {plan.ctaLabel}
      </button>
    </article>
  );
}
```

### Aturan Perilaku UI

- **Perataan Tombol Bawah:** Meskipun kartu *Starter* hanya memiliki 3 poin fitur dan kartu *Team* memiliki 7 poin fitur, ketiga tombol CTA di layar desktop (`lg:grid-cols-3`) wajib berada tepat pada garis horizontal bawah yang sejajar.
- **Interaksi Toggle Harga:** Mengklik **Yearly** langsung mengubah angka harga di ketiga kartu sekaligus menampilkan keterangan tagihan tahunan.
- **Feedback Pemilihan Paket:** Mengklik tombol CTA menampilkan banner/alert konfirmasi paket dan siklus tagihan yang sedang dipilih pengguna.

---

## Panduan Pengujian Mandiri

1. Buka halaman pada lebar desktop (`1280px`) dan periksa garis bawah ketiga tombol CTA menggunakan penggaris visual / inspect box model DevTools — pastikan ketiganya sejajar sempurna.
2. Klik toggle **Monthly** dan **Yearly** secara bergantian; verifikasi angka harga per bulan serta keterangan tagihan tahunan berubah seketika tanpa glitch layout.
3. Ubah lebar layar ke `375px` (Mobile) dan `768px` (Tablet): pastikan kartu Pricing tersusun 1 kolom rapi (badge *"Most Popular"* tidak terpotong) dan *Feature Grid* berubah `1 → 2 → 3` kolom.

---

## Checklist Pengumpulan

- [ ] Tersedia 3 kartu *Pricing Plans* (*Starter*, *Pro — Most Popular*, *Team*) dengan jumlah daftar fitur berbeda namun tombol CTA tetap sejajar di bawah.
- [ ] Paket *Pro* memiliki penekanan visual jelas (border khusus, badge *"Most Popular"*, dan tombol CTA kontras tinggi).
- [ ] Toggle *Monthly / Yearly* berfungsi interaktif mengubah harga yang ditampilkan.
- [ ] Section *Feature Grid* responsif (`grid-cols-1 sm:grid-cols-2 lg:grid-cols-3`) tampil rapi di bawah section Pricing.

---

[← Kembali ke Daftar Assignment](../README.md)
