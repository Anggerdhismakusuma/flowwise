# 📱 Screen List & Data Requirements - FlowWise

Dokumen ini merinci daftar halaman aplikasi, hak akses, serta kebutuhan data/logika (API lokal) untuk setiap layar.

---

## 1. Daftar Halaman & Otorisasi

Karena aplikasi ini bersifat **Personal & Offline**, semua halaman di bawah ini memiliki tingkat akses yang sama: **Owner Access**.

| Nama Layar           | Deskripsi Fungsi                                            | Akses |
| :------------------- | :---------------------------------------------------------- | :---- |
| **Splash Screen**    | Inisialisasi database Isar dan cek status login (jika ada). | Owner |
| **Main Dashboard**   | Titik pantau utama saldo total dan list dompet virtual.     | Owner |
| **Salary Splitter**  | Form khusus untuk mengalokasikan gaji ke tiap dompet.       | Owner |
| **Wallet Detail**    | Melihat riwayat transaksi mendalam untuk satu dompet saja.  | Owner |
| **OCR Scanner**      | Antarmuka kamera untuk menangkap gambar struk belanja.      | Owner |
| **Transaction Form** | Form verifikasi data hasil scan OCR atau input manual.      | Owner |
| **Monthly Report**   | Visualisasi statistik pengeluaran bulanan (Chart).          | Owner |

---

## 2. Kebutuhan Data & Mock API (Local Service)

Berikut adalah logika data yang harus disediakan oleh `Service Layer` di Flutter agar UI dapat menampilkan informasi yang benar.

### **A. Dashboard Screen**

- **Data Required:**
  - `List<Wallet>`: Seluruh data kantong uang.
  - `TotalBalance`: Penjumlahan dari semua saldo dompet.
- **Service Methods (Mock API):**
  - `getWallets()`: Mengambil semua data dompet dari Isar.
  - `watchTotalBalance()`: Stream untuk memantau perubahan total saldo secara real-time.

### **B. Salary Splitter Screen**

- **Data Required:**
  - `InputAmount`: Nominal gaji yang baru diterima.
  - `AllocationSettings`: Persentase jatah tiap dompet (e.g., 50/30/20).
- **Service Methods (Mock API):**
  - `allocateFunds(double amount)`: Menghitung dan mendistribusikan nominal ke dompet terkait di database.

### **C. OCR Scanner & Transaction Form**

- **Data Required:**
  - `XFile`: Objek gambar hasil jepretan kamera.
  - `ExtractedAmount`: Hasil parsing angka dari OCR.
  - `CategoryList`: Daftar kategori transaksi (Makan, Transport, dll).
- **Service Methods (Mock API):**
  - `scanReceipt(XFile image)`: Proses ekstraksi teks menggunakan ML Kit.
  - `parseTotal(String rawText)`: Logika Regex untuk mencari nominal "Total" di antara teks struk.
  - `createTransaction(Transaction data)`: Menyimpan transaksi baru ke Isar.

### **D. Monthly Report Screen**

- **Data Required:**
  - `MonthlyStats`: Data pengeluaran yang sudah dikelompokkan per kategori.
  - `TimelineData`: Data pengeluaran harian dalam satu bulan.
- **Service Methods (Mock API):**
  - `getMonthlyData(DateTime month)`: Filter transaksi berdasarkan rentang waktu bulan tertentu.
  - `getCategoryDistribution()`: Mengolah data transaksi menjadi format yang didukung oleh Pie Chart.

---

## 3. Alur Navigasi (User Flow)

1.  **Gaji Masuk:** Dashboard -> Salary Splitter -> (Input & Alokasi) -> Dashboard (Saldo Terupdate).
2.  **Belanja:** Dashboard -> Tombol Scan -> Kamera -> Transaction Form (Validasi OCR) -> Dashboard.
3.  **Evaluasi:** Dashboard -> Monthly Report -> (Lihat Grafik) -> Selesai.

---

_Last Updated: Maret 2026_
