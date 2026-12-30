# Algoritma, Flowchart, dan Pseudocode

## Tujuan Pembelajaran

- Memahami pengertian algoritma serta syarat algoritma yang baik (jelas, terurut, berhenti, menghasilkan output benar)
- Memahami perbedaan **flowchart** dan **pseudocode** dalam merancang solusi sebelum menulis kode
- Mampu menyusun pseudocode berpola *Input → Proses → Output* untuk perhitungan matematis
- Mampu merancang pseudocode untuk percabangan (`IF/ELSE`) dan perulangan (`FOR/WHILE`) serta melakukan *dry-run* (trace manual)

## Gambaran & Alur Konsep

Menulis kode tanpa merancang algoritma ibarat membangun rumah tanpa denah. Dengan membiasakan pola **Input → Proses → Output** lewat *pseudocode* atau *flowchart*, kamu fokus memecahkan logika masalah terlebih dahulu tanpa pusing memikirkan sintaks bahasa pemrograman.

```mermaid
flowchart LR
    PROB["Masalah Nyata"] --> IPO["Identifikasi Input, Proses, Output"]
    IPO --> PSEUDO["Tulis Pseudocode / Flowchart"]
    PSEUDO --> DRY["Dry-Run (Uji Hitung Manual)"]
    DRY -- "Logika Salah" --> PSEUDO
    DRY -- "Logika Benar" --> CODE["Implementasi ke JavaScript"]
```

## Pembahasan Materi Inti

### 1. Apa Itu Algoritma?

**Algoritma** adalah urutan langkah logis dan terstruktur untuk menyelesaikan suatu masalah dari kondisi awal (*input*) menuju hasil akhir (*output*). Dalam kehidupan sehari-hari, resep membuat mie instan atau rute berangkat ke kantor adalah contoh algoritma.

Algoritma yang baik memiliki 4 ciri utama: (1) **Input** jelas, (2) setiap langkah **tidak ambigu**, (3) **berhenti** setelah sejumlah langkah terbatas (*finiteness*), dan (4) menghasilkan **output** yang akurat untuk semua skenario uji.

### 2. Flowchart vs Pseudocode

Keduanya bertujuan merancang logika sebelum coding, namun bentuk penyajiannya berbeda:
- **Flowchart** menyajikan alur secara **visual** memakai simbol standar (oval = Start/End, jajaran genjang = Input/Output, persegi panjang = Proses, belah ketupat = Keputusan/Decision). Sangat mudah dipahami secara sekilas untuk alur bercabang.
- **Pseudocode** menyajikan alur secara **tekstual** menyerupai bahasa manusia yang terstruktur (`START`, `INPUT`, `IF...THEN...ELSE`, `FOR`, `OUTPUT`, `END`). Lebih cepat ditulis dan sangat dekat dengan struktur kode JavaScript.

### 3. Pola Input → Proses → Output untuk Rumus Geometri

Hampir semua soal komputasi dasar mengikuti pola **IPO (Input–Process–Output)**. Contohnya menghitung luas segitiga (`L = 1/2 × alas × tinggi`):

```text
START
  INPUT alas
  INPUT tinggi
  luas <- 0.5 * alas * tinggi
  OUTPUT "Luas Segitiga =", luas
END
```

Perhatikan bahwa pseudocode tidak terikat titik koma atau kurung kurawal kaku; yang penting nama variabel, urutan langkah, dan rumusnya 100% jelas.

### 4. Pseudocode Percabangan, Perulangan, dan Dry-Run (Trace Table)

Untuk logika bercabang atau berulang, tuliskan indentasi rapi agar batas blok terlihat jelas:

```text
START
  INPUT angka
  IF angka MOD 2 == 0 THEN
    OUTPUT "Genap"
  ELSE
    OUTPUT "Ganjil"
  ENDIF
END
```

Selalu lakukan **dry-run**: masukkan angka uji (misalnya `angka = 7`), ikuti setiap baris satu per satu di kertas (`7 MOD 2` bernilai `1`, bukan `0`, maka masuk `ELSE` dan mencetak `"Ganjil"`). Kebiasaan dry-run membuat proses debugging jauh lebih cepat saat kamu mulai menulis JavaScript.

## Contoh Implementasi Lengkap

Contoh lengkap pseudocode perhitungan volume tabung beserta terjemahan langsungnya ke JavaScript:

```text
=== PSEUDOCODE: VOLUME TABUNG ===
START
  CONST PI <- 3.14
  INPUT r
  INPUT t
  volume <- PI * r * r * t
  OUTPUT "Volume Tabung =", volume
END

=== DRY-RUN (r = 7, t = 10) ===
1. PI = 3.14
2. r = 7, t = 10
3. volume = 3.14 * 7 * 7 * 10 = 1538.6
4. OUTPUT -> "Volume Tabung = 1538.6"

=== TERJEMAHAN KE JAVASCRIPT ===
const PI = 3.14;
const r = 7;
const t = 10;
const volume = PI * r * r * t;
console.log(`Volume Tabung = ${volume}`);
```

## Kesalahan Umum (Common Pitfalls) & Solusinya

- **Langsung menulis kode rumit tanpa memahami Input & Output:**
  *Penyebab:* Sering berujung salah rumus atau lupa kondisi tepi (seperti angka `0` atau pembagian pecahan `4/3`).
  *Solusi:* Selalu tuliskan daftar Input, Output yang diharapkan, dan 1 contoh hitung manual sebelum mengetik kode.
- **Menulis langkah pseudocode yang terlalu samar (mis. `"Hitung jawabannya"`):**
  *Penyebab:* Tidak menjelaskan rumus atau keputusan apa yang sebenarnya dilakukan komputer.
  *Solusi:* Pecah menjadi operasi atomik yang jelas: `luas <- 6 * sisi * sisi`.
- **Salah urutan prioritas rumus atau pembulatan desimal:**
  *Penyebab:* Contoh pada volume bola `4/3 * 3.14 * 7 * 7 * 7 = 1436.0266...` perlu dibulatkan 2 desimal menjadi `1436.03`.
  *Solusi:* Periksa ketelitian pembulatan (`toFixed(2)`) dan kurung prioritas operasi `(4 / 3) * PI * r * r * r`.
- **Lupa menutup blok `ENDIF` / `ENDFOR` atau tidak memberi indentasi:**
  *Penyebab:* Membuat pembaca bingung baris mana yang berada di dalam cabang `IF` atau di luar loop.
  *Solusi:* Gunakan indentasi 2 spasi dan pasangan penutup yang konsisten (`IF ... ENDIF`, `FOR ... ENDFOR`).

## Checklist Pemahaman

- [ ] Dapat menjelaskan pengertian algoritma dan 4 ciri algoritma yang baik dengan bahasa sendiri
- [ ] Mampu membedakan flowchart (visual) dan pseudocode (tekstual) beserta kapan memilih masing-masing
- [ ] Mampu menyusun pseudocode pola `START -> INPUT -> PROSES -> OUTPUT -> END` untuk rumus matematika
- [ ] Terbiasa melakukan *dry-run* manual untuk memverifikasi hasil terhadap Test Case

---

[← Kembali ke Daftar Lessons](../README.md)
