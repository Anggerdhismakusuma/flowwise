# 🛠 Tech Stack Configuration - FlowWise

Dokumen ini merinci seluruh teknologi, library, dan alat pengembangan yang digunakan untuk membangun FlowWise.

---

## 1. Core Development
* **Language:** [Dart](https://dart.dev/) (Version 3.x) - Bahasa yang dioptimalkan untuk UI yang cepat.
* **Framework:** [Flutter](https://flutter.dev/) (Stable Channel) - UI Toolkit untuk aplikasi native berperforma tinggi.
* **IDE:** [Visual Studio Code](https://code.visualstudio.com/) - Ringan dan efisien untuk pengembangan Flutter.

---

## 2. State Management & Architecture
* **Pattern:** **MVVM (Model-View-ViewModel)** - Memisahkan logika bisnis dari tampilan agar kode mudah diuji.
* **Library:** `provider` - Solusi state management yang direkomendasikan secara resmi untuk efisiensi dan kesederhanaan.

---

## 3. Storage & Data (Persistence)
* **Database:** `isar` - Database NoSQL lokal yang sangat cepat, ACID compliant, dan mendukung skema objek Dart secara langsung.
* **Helper:** `path_provider` - Untuk menemukan lokasi penyimpanan yang aman di memori internal HP.

---

## 4. Smart Features (OCR & AI)
* **OCR Engine:** `google_ml_kit_text_recognition` - SDK dari Google untuk mendeteksi dan mengekstrak teks (angka nominal) dari struk secara offline.
* **Camera:** `image_picker` - Library standar untuk mengambil foto dari kamera atau memilih gambar dari galeri.

---

## 5. UI & Visualization
* **Design System:** **Material 3** - Standar desain Android modern (rounded corners, dynamic colors).
* **Charts:** `fl_chart` - Library grafik yang sangat fleksibel untuk membuat Pie Chart (distribusi pengeluaran) dan Bar Chart (arus kas bulanan).
* **Icons:** `font_awesome_flutter` - Koleksi ikon tambahan yang lebih variatif untuk kategori keuangan.

---

## 6. Development Tools & Extensions (VS Code)
Untuk produktivitas maksimal di VS Code, instal ekstensi berikut:
1.  **Flutter & Dart Extension**: Dukungan bahasa dan debugging.
2.  **Awesome Flutter Snippets**: Pintasan kode widget.
3.  **Error Lens**: Menampilkan pesan error langsung di baris kode.
4.  **Pubspec Assist**: Membantu menambahkan dependency dengan cepat.

---

## 7. Summary Dependency (pubspec.yaml)
Berikut adalah daftar package yang perlu ada di `pubspec.yaml`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  provider: ^6.1.1
  isar: ^3.1.0
  isar_flutter_libs: ^3.1.0
  path_provider: ^2.1.2
  google_ml_kit_text_recognition: ^0.12.0
  image_picker: ^1.0.7
  fl_chart: ^0.66.0
  font_awesome_flutter: ^10.7.0

dev_dependencies:
  isar_generator: ^3.1.0
  build_runner: ^2.4.8