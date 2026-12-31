# BlueBite — Rencana Pengujian Aplikasi Mobile

**Disusun oleh:** Mickael Ravelino  
**Jenis proyek:** Portofolio QA individu menggunakan aplikasi proyek kelompok perkuliahan  
**Status:** Pelaksanaan pengujian manual telah dicatat untuk periode 30–31 Desember 2026; tindak lanjut masih diperlukan untuk satu test case gagal dan satu test case terblokir.

## 1. Gambaran Umum Proyek

BlueBite adalah aplikasi pemesanan makanan berbasis Android yang dikembangkan menggunakan Flutter dan Dart. Aplikasi memiliki alur penggunaan bagi pelanggan dan admin, serta menggunakan Hive untuk penyimpanan data lokal. Portofolio ini mendokumentasikan kegiatan QA individu terhadap proyek kelompok yang sudah ada, bukan klaim bahwa aplikasi dikembangkan secara individu.

Repositori kode sumber: https://github.com/KHAHEL/UAS_MobPorg_Kelompok4

## 2. Tujuan Pengujian

- Memastikan fungsi pelanggan dan admin berjalan sesuai kebutuhan yang terdokumentasi.
- Melakukan pengujian positif, negatif, nilai batas (boundary testing), serta pengujian alur menyeluruh (end-to-end testing).
- Mendokumentasikan bug yang dapat direproduksi beserta bukti pengujian dan tingkat dampaknya.
- Mencatat hasil pengujian otomatis Flutter apabila dijalankan ulang; hasil otomatis historis tidak dihitung sebagai hasil pengujian manual saat ini.

## 3. Ruang Lingkup Pengujian

**Dalam cakupan:** registrasi, login dan logout, katalog, pencarian dan filter menu, detail menu, keranjang, validasi stok, simulasi checkout, jadwal pengambilan, riwayat dan status pesanan, pengelolaan menu oleh admin (CRUD), penyimpanan data lokal, mode gelap, serta penanganan kegagalan layanan lokasi. Pembayaran hanya berupa simulasi, bukan transaksi keuangan sungguhan. Akses Nominatim dan OSRM bergantung pada ketersediaan jaringan.

**Di luar cakupan:** pemrosesan pembayaran sungguhan, backend atau sinkronisasi antarperangkat, pengujian penetrasi pada lingkungan produksi, pengujian beban, serta platform yang tidak didukung. Pengujian API secara langsung dapat dilakukan pada tahap lanjutan.

## 4. Metode Pengujian

Pengujian diawali dengan smoke testing untuk memastikan fitur registrasi, login, katalog, dan checkout dapat digunakan. Selanjutnya, jalankan 50 test case manual yang telah direncanakan dalam workbook menggunakan data uji fiktif. Lakukan regression testing terhadap fitur yang terdampak perubahan.

Catat hasil yang diharapkan (Expected Result), hasil aktual (Actual Result), tanggal, perangkat, commit yang diuji, dan bukti pengujian. Penentuan bug didasarkan pada kebutuhan yang terdokumentasi. Jika kebutuhan belum jelas, konfirmasikan perilaku yang diharapkan sebelum menyimpulkan suatu temuan sebagai bug.

## 5. Lingkungan Pengujian

| Komponen | Keterangan |
|---|---|
| Platform | Android |
| Perangkat / emulator | Samsung Galaxy A54 (SM-A546E), sesuai ringkasan workbook dan catatan persiapan lingkungan |
| Versi Android | Android 16 (API 36) |
| Versi Flutter / Dart | Flutter 3.47.0 / Dart 3.13.0 |
| Commit repositori / build | b3e8248 (sebagaimana dicatat dalam workbook); Debug build |
| Penguji | Mickael Ravelino |
| Tanggal pengujian | 30–31 Desember 2026 |
| Data uji | Data pelanggan fiktif serta data menu dan pesanan lokal khusus pengujian |

Catatan keterlacakan: konfigurasi Android di atas berasal dari catatan persiapan lingkungan dan ringkasan workbook. Lingkungan aktual setiap test case, termasuk apabila sebagian pengujian dilakukan pada Windows atau browser, perlu dipastikan oleh penguji. Commit merupakan rujukan yang tercatat, bukan verifikasi independen atas seluruh perubahan konfigurasi lokal.

## 6. Kriteria Awal dan Akhir Pengujian

**Kriteria awal (Entry Criteria):** aplikasi berhasil dibangun dan dijalankan, data uji dan kredensial tersedia, versi kode sumber dan lingkungan pengujian tercatat, serta hasil yang diharapkan telah ditinjau.

**Kriteria akhir (Exit Criteria):** seluruh test case yang direncanakan telah dicoba atau dicatat sebagai Blocked beserta alasannya; kegagalan kritis dan berprioritas tinggi telah ditinjau; bukti dan laporan bug telah dihubungkan dengan test case terkait; serta ringkasan pengujian memuat hasil aktual dan risiko yang masih tersisa. Kesiapan rilis aplikasi tidak dapat disimpulkan hanya dari cakupan pengujian.

## 7. Penanganan Bug

**Severity (tingkat dampak):**
- Critical: fungsi inti aplikasi tidak dapat digunakan atau terjadi kehilangan data yang signifikan.
- High: alur fungsi utama terhambat.
- Medium: terjadi kesalahan pada fungsi non-inti atau terdapat solusi sementara.
- Low: masalah kecil pada antarmuka pengguna.

**Priority (tingkat urgensi perbaikan):** High, Medium, atau Low.

Reproduksi bug menggunakan build yang sama, catat langkah kejadiannya, lampirkan screenshot, dan lakukan pengujian ulang setelah perbaikan. Jangan mengarang bug atau menandai test case yang belum dijalankan sebagai Pass.

## 8. Dokumen dan Bukti Pengujian

- Workbook pengujian: skenario, hasil pelaksanaan, laporan bug, dan ringkasan pengujian.
- Testing Evidence: screenshot untuk test case yang telah dijalankan, dengan nama seperti `TC-001_01.png`. Lampirkan screenshot yang memperlihatkan hasil aktual, bukan hanya tampilan awal.
- Dokumen `Kelompok 4 BlueBite.pdf`: dokumentasi antarmuka dan referensi sampai screenshot dikaitkan dengan pelaksanaan pengujian yang telah diverifikasi.
- Pengujian otomatis: hasil pelaksanaan ulang `flutter analyze` (pemeriksaan penuh) dan `flutter test` belum terdokumentasi untuk periode ini. Pemeriksaan kompatibilitas `flutter analyze --suggestions` dicatat terpisah dalam dokumen Environment Issues. Sepuluh pengujian yang sebelumnya dilaporkan lulus merupakan hasil historis dan tidak dihitung dalam statistik manual.
- Panduan pengguna (`User_Manual.md`) dan ikhtisar repositori (`README.md`) mendampingi workbook; `BlueBite_Test_Summary.md` menjelaskan hasil, risiko, dan tindak lanjut.

## 9. Hasil Pelaksanaan dan Tindak Lanjut

Berdasarkan workbook yang diisi penguji, 50 test case telah dicatat: 48 Pass, 1 Fail (TC-049), 1 Blocked (TC-025), dan 0 Not Run. Tingkat kelulusan untuk test case dengan keputusan Pass/Fail adalah 48/49 = 97,96%; tingkat percobaan adalah 50/50 = 100%.

- TC-025: keranjang dikosongkan ketika berpindah akun sehingga validasi harga lama belum dapat diuji.
- TC-049 / BUG-001: setelah aplikasi dijalankan kembali, kredensial yang sebelumnya berfungsi ditolak dan riwayat tidak dapat diakses. Penyebab belum ditetapkan; perlu verifikasi pada perangkat/build yang sama serta pengujian ulang setelah perbaikan.
- Lima kendala konfigurasi lingkungan dicatat sebagai Resolved dalam dokumen terpisah. Kendala build tidak dihitung sebagai bug fungsional.

Hasil pengujian manual telah terdokumentasi, tetapi kesiapan rilis tidak dinyatakan karena masih terdapat kegagalan, skenario terblokir, dan cakupan yang belum diuji. Rincian terdapat pada workbook dan Test Summary.

**Referensi:** Laporan Proyek BlueBite, BAB II dan BAB III; README dan PANDUAN.md pada repositori; serta PDF dokumentasi antarmuka BlueBite.
