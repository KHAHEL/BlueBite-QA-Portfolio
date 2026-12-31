# BlueBite — Ringkasan Hasil Pengujian

| Informasi | Keterangan |
|---|---|
| Penguji | Mickael Ravelino |
| Periode | 30–31 Desember 2026 |
| Metode | Pengujian manual fungsional dan antarmuka |
| Referensi build | b3e8248, Debug (sesuai catatan workbook) |
| Status | Pelaksanaan manual tercatat; tindak lanjut terbuka |

## 1. Hasil eksekusi

| Metrik | Jumlah |
|---|---:|
| Test case direncanakan | 50 |
| Pass | 48 |
| Fail | 1 |
| Blocked | 1 |
| Not Run | 0 |
| Attempted | 50 |
| Bug fungsional terbuka | 1 |
| Kendala lingkungan terselesaikan | 5 |

- **Execution coverage:** 50/50 × 100% = **100%** (termasuk Blocked).
- **Pass rate:** 48/(48+1) × 100% = **97,96%**.
- **Pass terhadap seluruh skenario:** 48/50 × 100% = **96%**.

Angka tersebut berasal dari sheet Summary dan Test Cases pada workbook yang diisi penguji. Status Pass pada masing-masing skenario mengikuti catatan penguji; folder screenshot lengkap tidak diaudit secara independen dalam penyusunan laporan ini.

## 2. Ringkasan per modul

| Modul | Total | Pass | Fail | Blocked |
|---|---:|---:|---:|---:|
| Authentication | 8 | 8 | 0 | 0 |
| Catalog | 5 | 5 | 0 | 0 |
| Cart | 6 | 6 | 0 | 0 |
| Checkout | 6 | 5 | 0 | 1 |
| Pickup | 5 | 5 | 0 | 0 |
| Orders | 4 | 4 | 0 | 0 |
| Admin | 7 | 7 | 0 | 0 |
| Stock | 4 | 4 | 0 | 0 |
| Location | 3 | 3 | 0 | 0 |
| Persistence | 1 | 0 | 1 | 0 |
| UI & Persistence | 1 | 1 | 0 | 0 |
| **Total** | **50** | **48** | **1** | **1** |

## 3. Temuan dan tindak lanjut

| Referensi | Hasil | Tindak lanjut |
|---|---|---|
| TC-049 / BUG-001 | Fail; High severity, High priority, Open. Setelah restart, login dengan kredensial sebelumnya ditolak sehingga riwayat tidak dapat diakses. | Pastikan akun dan kata sandi valid, perangkat/build yang sama, tidak ada reset/instalasi ulang; periksa proses pemuatan data lokal. Retest setelah perbaikan. Jangan menyimpulkan data terhapus sebelum penyebab dipastikan. |
| TC-025 | Blocked. Keranjang kosong saat berpindah akun, sehingga checkout dengan harga lama tidak dapat dicoba. | Siapkan cara mengubah harga sambil mempertahankan keranjang yang sama pada lingkungan uji. |
| ENV-001–ENV-005 | Resolved. Kendala PATH, kompatibilitas Java/Gradle, versi Gradle/AGP, dan NDK ditangani. | Simpan konfigurasi dan log yang dapat digunakan untuk reproduksi lingkungan. Dicatat terpisah dari bug fungsional. |

## 4. Batasan dan kesimpulan

Pengujian membuktikan sejumlah alur pelanggan dan admin berjalan pada skenario yang dicatat, termasuk pemesanan simulasi, jadwal pengambilan, pembatalan dan pengembalian stok, serta penanganan kegagalan estimasi rute. Akurasi durasi rute di dunia nyata, pembayaran sungguhan, sinkronisasi antarperangkat, keamanan produksi, dan performa beban tidak dievaluasi. Hasil pelaksanaan ulang pengujian otomatis belum terdokumentasi.

Ringkasan workbook mencatat Samsung Galaxy A54 / Android 16, tetapi lingkungan aktual pada setiap test case perlu dipastikan apabila terjadi perpindahan runtime. Kesiapan rilis belum dapat disimpulkan karena masih ada satu defect terbuka dan satu skenario terblokir. Prioritas selanjutnya adalah verifikasi/retest BUG-001 dan penyelesaian TC-025.

Rujukan: [QA Workbook](BlueBite_QA_Test_Workbook.xlsx), [Test Plan](BlueBite_Test_Plan.md), dan [Environment Issues](BlueBite_Environment_Issues.md).
