0115_LabGear — Aplikasi Mobile Peminjaman & Inventaris Lab Informatika UMY

Repository Aplikasi Mobile Proyek Akhir Pengembangan Aplikasi Mobile (PAM) 2026.
Repository REST API: WapaTzy/0115_API_LabGear

1. Identitas Mahasiswa & Proyek
Nama Mahasiswa: Muhammad Wafa Rozanu
NIM: 20240140115
Program Studi: Teknologi Informasi — Universitas Muhammadiyah Yogyakarta (UMY)
Dokumen SRS: SRS_LabGear_v1.1.docx
2. Deskripsi & Fitur Aplikasi

LabGear adalah aplikasi Android berbasis 100% Jetpack Compose Material 3 untuk mengelola peminjaman dan pengembalian peralatan praktikum pada Laboratorium Teknik Informatika / Teknologi Informasi UMY (Gedung Siti Walidah Lt. 2–3).

Fitur Mahasiswa (Peminjam)
Registrasi & Profil Akademik UMY: Mengisi NIM, Email UMY, Fakultas, serta Program Studi UMY secara berantai (cascading dropdown).
Eksplorasi Katalog Lab TI UMY: Pencarian alat secara real-time, filter kategori lab (Jaringan Komputer, IoT & Embedded, Kabel & Tester, Computer Vision & VR, Keamanan Siber, Mobile & Debugging), serta filter stok tersedia.
Pengajuan & Pembatalan Tiket: Form pengajuan durasi peminjaman, simpan draft catatan lokal, dan pembatalan/ubah tiket sebelum divalidasi Laboran.
QR Pass & Wajib Bukti Foto Pengembalian: Tiket boarding-pass dengan QR Code ZXing standar (DigitalQrPass) dan pengambilan foto kamera/galeri (FileProvider) saat mengembalikan barang.
File Storage Lokal (Context.filesDir): Penyimpanan sesi JWT, catatan draft, dan pratinjau foto bukti pengembalian tanpa Room Database.
Fitur Laboran (Pegawai Kampus / Admin Lab)
Akun Pegawai Kampus: Registrasi dan manajemen akun khusus Laboran menggunakan NIP/ID Pegawai tanpa NIM, Fakultas, dan Prodi.
Dasbor KPI & Antrean Prioritas: Ringkasan jumlah pengajuan menunggu, verifikasi foto, alat sedang dipinjam, dan stok menipis.
Scan Kamera QR & Validasi Tiket: Pemindaian QR Pass mahasiswa menggunakan kamera (GmsBarcodeScanning) maupun lookup kode manual, persetujuan serah terima (DIPINJAM), dan penyelesaian tiket (SELESAI) yang hanya dapat dilakukan setelah mahasiswa mengunggah foto bukti pengembalian.
Manajemen Katalog, Kategori & Pengguna (CRUDS): Pengelolaan alat lab beserta editor spesifikasi dinamis JSON (key-value), lokasi gedung lab TI UMY, serta aktivasi/hapus akun pengguna.
3. Arsitektur & Teknologi
Bahasa & UI: Kotlin, 100% Jetpack Compose Material 3 (tanpa XML Layout)
Navigasi: Navigation Compose (LabGearNavGraph, Role-based UI MAHASISWA vs LABORAN)
State Management: MVVM (ViewModel + StateFlow)
Networking: Retrofit 2, OkHttp 4, Gson, JWT Access Token + Refresh Token Authenticator
QR Code & Kamera: com.google.zxing:core + play-services-code-scanner + Coil
Penyimpanan Lokal: Android Internal File Storage (Context.filesDir)
4. Progress Mingguan (Weekly Progress)

Berikut adalah linimasa pengembangan proyek 0115_LabGear dari Pertemuan 9 hingga Pertemuan 16 berdasarkan riwayat git commit:

📅 Pertemuan (25 Desember 2026) — Inisialisasi Proyek & Dokumen SRS
Inisialisasi & Setup Lingkungan: Membuat repositori 0115_LabGear, konfigurasi .gitignore untuk mengabaikan folder build/IDE (.gradle/, .idea/, .kotlin/, local.properties), inisialisasi Gradle Kotlin DSL, serta melampirkan dokumen spesifikasi kebutuhan perangkat lunak (SRS_LabGear_v1.1.docx).
