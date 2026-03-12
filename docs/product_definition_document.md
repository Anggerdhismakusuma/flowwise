# Product Design Document (PDD) -- FlowWise

## 1. Arsitektur Teknologi

- **Framework:** Flutter (Channel Stable)\
- **Language:** Dart\
- **IDE:** VS Code\
- **State Management:** Provider _(Simple, reactive, and easy to
  maintain)_\
- **Database:** Isar _(Local-first NoSQL database, high performance)_

---

## 2. Struktur Proyek (Folder Architecture)

```text
lib/
├── core/        # Konstanta warna, tema, dan format mata uang
├── models/      # Entity data (Wallet, Transaction)
├── providers/   # Logika bisnis & state management
├── services/    # Integrasi OCR & Database Service
└── ui/          # Widget dan Screen (Halaman Aplikasi)
```

---

## 3. Desain Data (Data Models)

### Entity: Wallet (Dompet Virtual)

Digunakan untuk menyimpan informasi saldo yang sudah dipisahkan.

Field Type Deskripsi

---

id int ID unik otomatis
name String Nama kategori (contoh: Tabungan, Makan, Cicilan)
balance double Saldo tersisa di kantong tersebut
color int Representasi warna untuk UI

---

### Entity: Transaction (Catatan Transaksi)

Digunakan untuk mencatat setiap arus keluar dan masuk.

---

Field Type Deskripsi

---

id int ID unik otomatis

amount double Nominal transaksi

dateTime DateTime Waktu kejadian
transaksi

walletId int Referensi ke ID Wallet
sumber dana

category String Label kategori belanja

attachmentPath String? Path foto struk (jika
menggunakan fitur scan)

---

---

## 4. Library / Package yang Digunakan

---

Komponen Library / Package Fungsi

---

OCR Engine google_ml_kit_text_recognition Ekstraksi teks angka
dari gambar struk

Image Picker image_picker Mengambil gambar dari
kamera atau galeri

Storage isar Menyimpan data
transaksi secara
permanen di perangkat

Visualisasi fl_chart Membuat grafik
pengeluaran yang
interaktif

---

---

## 5. Alur Kerja Pengembangan (Roadmap)

### Phase 1 --- Setup & Data Foundation

- Konfigurasi **Isar Database**
- Pembuatan file model di `lib/models/`

### Phase 2 --- Logic & State

- Pembuatan **Provider**
- Logika kalkulasi saldo
- Sistem pemisahan gaji otomatis

### Phase 3 --- UI Implementation

- Menyusun **Dashboard**
- Implementasi **Material 3**
- Form input transaksi

### Phase 4 --- Smart Feature Integration

- Integrasi kamera
- Implementasi OCR
- Pembersihan teks menggunakan **Regex** untuk mengambil nominal dari
  hasil OCR

### Phase 5 --- Finishing

- Animasi transisi UI
- Fitur ekspor data _(Post-MVP)_

---

## 6. Strategi Debugging

- **Hot Reload di VS Code**\
  Digunakan untuk melihat perubahan UI secara instan.

- **Physical Device Debugging**\
  Untuk memastikan kamera dan fitur scan berjalan optimal pada
  perangkat nyata.
