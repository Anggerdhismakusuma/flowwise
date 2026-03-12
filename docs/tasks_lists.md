# 📋 Task List: Phased Implementation - FlowWise

Dokumen ini adalah panduan langkah demi langkah (checklist) untuk membangun FlowWise dari nol hingga siap digunakan.

---

## 🟢 Fase 1: Fondasi & Basis Data (Data Layer)

_Tujuan: Aplikasi memiliki struktur data yang permanen dan stabil._

- [ ] **1.1 Setup Project & Dependency**
  - [ ] Inisialisasi `flutter create flowwise`.
  - [ ] Konfigurasi `pubspec.yaml` (Isar, Provider, ML Kit).
  - [ ] Setup struktur folder sesuai PDD.
- [ ] **1.2 Pembuatan Data Models**
  - [ ] Buat file `wallet.dart` (Entity Isar).
  - [ ] Buat file `transaction.dart` (Entity Isar).
  - [ ] Jalankan `build_runner` untuk generate kode Isar.
- [ ] **1.3 Database Service**
  - [ ] Buat `IsarService` untuk fungsi Open/Close DB.
  - [ ] Buat fungsi CRUD dasar (Create, Read, Update, Delete) untuk Wallet.

---

## 🟡 Fase 2: Logika Bisnis & State Management (Logic Layer)

_Tujuan: Aplikasi bisa menghitung saldo dan membagi gaji._

- [ ] **2.1 Provider Setup**
  - [ ] Buat `WalletProvider` untuk mengelola state saldo di UI.
  - [ ] Buat `TransactionProvider` untuk mengelola riwayat belanja.
- [ ] **2.2 Fitur Salary Splitter (Logic)**
  - [ ] Buat fungsi `calculateAllocation(double amount)`.
  - [ ] Buat fungsi `distributeFunds()` untuk update saldo banyak wallet sekaligus.
- [ ] **2.3 Unit Testing Sederhana**
  - [ ] Pastikan input gaji Rp 10.000.000 terbagi dengan benar ke kantong 50/30/20.

---

## 🟠 Fase 3: Antarmuka Utama (UI Layer - Part 1)

_Tujuan: Aplikasi bisa digunakan secara manual (tanpa OCR dulu)._

- [ ] **3.1 Global Theme & Styling**
  - [ ] Setup Material 3 Theme (Deep Purple).
  - [ ] Buat Custom Widgets (Tombol, Card Dompet, Input Field).
- [ ] **3.2 Dashboard Screen**
  - [ ] Implementasi List View untuk Wallet.
  - [ ] Implementasi Widget Total Saldo.
- [ ] **3.3 Wallet Management UI**
  - [ ] Halaman Tambah/Edit Wallet.
  - [ ] Halaman Detail Wallet (History Transaksi).
- [ ] **3.4 Manual Transaction Form**
  - [ ] Form input pengeluaran manual (Nominal, Kategori, Pilih Dompet).

---

## 🔵 Fase 4: Fitur Pintar & Analitik (Smart Feature Layer)

_Tujuan: Implementasi "Killer Feature" (OCR) dan Grafik._

- [ ] **4.1 Kamera & Image Picker**
  - [ ] Integrasi `image_picker` untuk akses kamera HP.
- [ ] **4.2 OCR Engine (ML Kit)**
  - [ ] Implementasi `TextRecognizer`.
  - [ ] Buat fungsi `RegexParser` untuk mendeteksi nominal angka dari teks struk.
- [ ] **4.3 Scanner Integration**
  - [ ] Hubungkan hasil scan OCR ke Transaction Form secara otomatis.
- [ ] **4.4 Data Visualization**
  - [ ] Implementasi `fl_chart` pada halaman Monthly Report.
  - [ ] Buat Pie Chart distribusi pengeluaran per kategori.

---

## 🟣 Fase 5: Refinement & Ekspor (Final Layer)

_Tujuan: Mempercantik dan menambah fitur pelengkap._

- [ ] **5.1 Animasi UI**
  - [ ] Tambahkan transisi antar halaman.
  - [ ] Tambahkan animasi saat saldo berubah.
- [ ] **5.2 Export PDF (Post-MVP)**
  - [ ] Gunakan package `pdf` untuk generate laporan bulanan.
- [ ] **5.3 Final Testing**
  - [ ] Cek performa di HP Android asli secara intensif.
  - [ ] Perbaikan bug (jika ada).

---

_Status Saat Ini: 🟩 Fase 1 - Menunggu Eksekusi_
