# Product Requirements Document (PRD)
**Sistem Pendukung Keputusan (SPK) Deteksi Dini Stunting Balita**

---

## 1. Pendahuluan
### 1.1 Latar Belakang
Stunting adalah kondisi gagal tumbuh pada anak balita akibat dari kekurangan gizi kronis sehingga anak terlalu pendek untuk usianya. Deteksi dini yang akurat sangat penting untuk memberikan penanganan yang tepat waktu. Posyandu merupakan garda terdepan dalam pemantauan ini, namun seringkali kader Posyandu kesulitan menentukan tingkat keparahan stunting secara presisi karena banyaknya parameter yang saling berkaitan (usia, tinggi badan, berat badan).

Oleh karena itu, dibutuhkan sebuah Sistem Pendukung Keputusan (SPK) berbasis website yang memanfaatkan algoritma **Logika Fuzzy Mamdani** untuk membantu menganalisis risiko stunting secara akurat berdasarkan standar kesehatan (WHO).

### 1.2 Tujuan Produk
- Membantu kader Posyandu dan tenaga kesehatan (Admin) dalam mendeteksi dan mengklasifikasikan tingkat risiko stunting secara otomatis.
- Menyediakan rekomendasi tindakan medis/gizi yang sesuai dengan tingkat keparahan stunting anak.
- Menyimpan dan memonitor data riwayat pemeriksaan pasien secara digital agar perkembangan anak dapat dipantau dari waktu ke waktu.
- Menyediakan dashboard pemantauan statistik keseluruhan bagi pengambil keputusan.

---

## 2. Target Pengguna (User Personas)
Sistem ini memiliki 2 jenis target pengguna (Role):
1. **Kader / Tenaga Kesehatan (Role: `pengguna`)**
   - Berhadapan langsung dengan pasien (balita).
   - Melakukan pendaftaran data balita baru.
   - Melakukan pemeriksaan rutin (menginput tinggi & berat badan).
   - Melihat rekomendasi tindakan untuk pasien.
2. **Admin / Koordinator Puskesmas (Role: `admin`)**
   - Memantau statistik keseluruhan wilayah (semua pasien dan pemeriksaan).
   - Mengelola akun kader (tambah/edit/hapus akun pengguna).
   - Melihat rekapitulasi data pasien dan riwayat seluruh kader.

---

## 3. Fungsionalitas Utama (Key Features)

### 3.1 Autentikasi dan Otorisasi
- **Login:** Pengguna (Admin/Kader) dapat masuk menggunakan *username* dan *password*.
- **Register:** Registrasi mandiri untuk akun kader baru (Role pengguna diatur secara default).
- **Role-Based Access Control (RBAC):** Pemisahan hak akses antara halaman Admin dan Kader.

### 3.2 Dashboard
- **Dashboard Admin:** Menampilkan *High-level metrics* (Total Pasien keseluruhan, Total Pemeriksaan, Total anak berisiko Tinggi, Total normal/rendah).
- **Dashboard Kader:** Menampilkan statistik spesifik pasien yang dipegang oleh kader tersebut. Dilengkapi dengan **Grafik Visualisasi (Doughnut Chart)** untuk melihat proporsi risiko pasien yang dipegang (Tinggi, Sedang, Normal/Rendah).

### 3.3 Manajemen Data Pasien (CRUD)
- Pendaftaran Pasien: Nama Balita, Jenis Kelamin, Tanggal Lahir, Nama Orang Tua.
- Sistem merekam ID kader yang mendaftarkan pasien (Tracking).
- Pengeditan dan penghapusan data pasien beserta riwayatnya.

### 3.4 Fitur Inti: Deteksi Stunting (Fuzzy Mamdani)
Merupakan algoritma utama aplikasi yang memproses input kesehatan balita:
1. **Input:** Pemilihan nama pasien, Usia (Bulan), Tinggi (cm), Berat Badan (kg).
2. **Preprocessing (Standar WHO):** Mengubah metrik tinggi dan berat asli menjadi persentase terhadap Median Standar Pertumbuhan WHO sesuai *Gender* dan *Usia*.
3. **Fuzzifikasi:** Memetakan persentase Tinggi Badan dan Berat Badan ke dalam himpunan fuzzy (misal: Sangat Kurang, Kurang, Normal).
4. **Inferensi (Mamdani):** Menerapkan basis aturan (Rules) if-then untuk menilai keparahan stunting berdasarkan kombinasi derajat keanggotaan Tinggi & Berat.
5. **Defuzzifikasi:** Menghasilkan **Skor Keparahan (0 - 100)** yang *crisp*.
6. **Output Analisis:**
   - Visualisasi area fuzzy dan *centroid* (menggunakan Altair charts).
   - Klasifikasi Label Risiko (✅ Risiko RENDAH, ⚠️ Risiko SEDANG, 🔴 Risiko TINGGI, 🚨 Risiko SANGAT TINGGI).
   - Daftar rekomendasi medis/perawatan secara dinamis.

### 3.5 Riwayat Pemeriksaan (History Log)
- Setiap deteksi stunting secara otomatis tersimpan ke dalam tabel riwayat.
- **Tabel Riwayat:** Menyajikan nama anak, umur saat periksa, data antropometri, skor fuzzy, label risiko, dan tanggal pemeriksaan.
- Kader hanya melihat riwayat pasien miliknya, sedangkan Admin melihat riwayat dari seluruh kader.

### 3.6 Manajemen Pengguna (Admin Only)
- Pembuatan, perubahan *role*, reset *password*, dan penghapusan akun (beserta penghapusan *cascade* data yang berhubungan).

---

## 4. Arsitektur Teknis
- **Backend:** Python dengan *Micro-framework* **Flask**.
- **Database:** MySQL / MariaDB (Relational Database) via `mysql-connector-python`.
- **Frontend:** HTML5, Jinja2 Templating Engine, **Tailwind CSS** (via CDN) untuk styling yang modern dan responsif.
- **Visualisasi Data:**
  - `Altair` (Python) di-render via Vega-Lite untuk grafik kurva himpunan Fuzzy.
  - `Chart.js` (JavaScript) untuk statistik persentase distribusi risiko pada Dashboard.

### Skema Database Singkat (ERD Concept)
1. `users` (id, username, password, role)
2. `pasien` (id, nama_anak, jenis_kelamin, tanggal_lahir, nama_orang_tua, id_pengguna/FK)
3. `riwayat_deteksi` (id, id_pasien/FK, tanggal_periksa, usia, tinggi, berat, skor_fuzzy, label, id_pengguna/FK)

---

## 5. UI / UX Guidelines (Panduan Antarmuka)
- **Tema:** *Modern Medical System* (Warna bernuansa biru medis `medical-blue`, dipadukan dengan emerald untuk elemen kesuksesan/aman, dan rose/red untuk peringatan bahaya).
- **Desain Pattern:** *Glassmorphism* ringan pada komponen kartu (`glass-card`) untuk memberi kesan premium dan bersih.
- **Tipografi:** Google Fonts 'Outfit' untuk kesan antarmuka sistem masa depan yang tegas namun ramah.

---

> [!NOTE] 
> PRD ini dapat dijadikan landasan untuk menyusun laporan, buku panduan, atau acuan jika aplikasi akan dikembangkan lebih lanjut di kemudian hari (misalnya: penambahan modul KMS/Grafik Tumbuh Kembang, atau ekspor laporan ke PDF).
