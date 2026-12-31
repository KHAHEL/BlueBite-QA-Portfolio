# BlueBite — Environment & Build Issues

**Disusun oleh:** Mickael Ravelino  
**Tanggal pencatatan kendala:** 30 Desember 2026

**Periode pengujian manual terkait:** 30–31 Desember 2026  
**Proyek:** BlueBite — Portofolio QA Aplikasi Mobile

## 1. Tujuan

Dokumen ini mencatat kendala yang ditemukan saat menyiapkan lingkungan pengujian BlueBite pada perangkat Android fisik, beserta penyebab, tindakan perbaikan, dan hasilnya. Kendala tersebut berkaitan dengan lingkungan pengembangan dan proses build, sehingga dicatat terpisah dari bug fungsional aplikasi.

## 2. Lingkungan pengujian setelah perbaikan

| Komponen | Versi / Keterangan |
|---|---|
| Sistem operasi | Windows 11 |
| IDE | Android Studio |
| Perangkat pengujian | Samsung Galaxy A54 (SM-A546E) |
| Sistem operasi perangkat | Android 16 (API 36) |
| Flutter | 3.47.0 |
| Dart | 3.13.0 |
| JDK | Microsoft OpenJDK 21 |
| Gradle | 8.14.4 |
| Android Gradle Plugin (AGP) | 8.11.1 |
| Kotlin Gradle Plugin | 2.2.21 |
| Android NDK | 28.2.13676358 |
| Build mode | Debug |

## 3. Ringkasan kendala

| Issue ID | Kategori | Kendala | Status |
|---|---|---|---|
| ENV-001 | Environment | Perintah Flutter tidak dikenali di PowerShell | Resolved |
| ENV-002 | Compatibility | Java 25.0.2 tidak kompatibel dengan Gradle 8.12 | Resolved |
| ENV-003 | Build | Gradle 8.12 di bawah persyaratan minimum Flutter 3.47 | Resolved |
| ENV-004 | Build | AGP 8.9.1 di bawah persyaratan minimum Flutter 3.47 | Resolved |
| ENV-005 | Dependency | Android NDK 28.2.13676358 belum tersedia | Resolved |

## 4. Detail kendala dan perbaikan

### ENV-001 — Flutter Command Not Recognized

- **Actual Result:** Perintah `flutter --version` menghasilkan `CommandNotFoundException` dengan pesan bahwa perintah Flutter tidak dikenali.
- **Expected Result:** Terminal dapat menjalankan Flutter CLI dan menampilkan versi SDK.
- **Penyebab:** Direktori Flutter SDK belum dapat diakses melalui PATH PowerShell.
- **Perbaikan:** Menambahkan direktori `flutter/bin` ke PATH Windows dan membuka ulang terminal.
- **Verifikasi:** Perintah `flutter --version` berhasil menampilkan Flutter 3.47.0 dan Dart 3.13.0.
- **Status:** Resolved.

### ENV-002 — Java and Gradle Incompatibility

- **Actual Result:** Build gagal karena Java 25.0.2 tidak kompatibel dengan Gradle 8.12.
- **Expected Result:** Java dan Gradle dapat menjalankan proses build Android.
- **Penyebab:** Flutter menggunakan JDK 25 bawaan Android Studio, sedangkan proyek memakai Gradle 8.12. Java 24 yang terpasang pada Windows juga tidak kompatibel dengan Gradle tersebut.
- **Perbaikan:** Menginstal Microsoft OpenJDK 21 dan mengatur Flutter agar menggunakan direktori JDK 21 melalui `flutter config --jdk-dir="<lokasi JDK 21>"`.
- **Verifikasi:** Build berikutnya melewati kendala inkompatibilitas Java dan dilanjutkan ke pemeriksaan versi Gradle.
- **Status:** Resolved.

### ENV-003 — Unsupported Gradle Version

- **Actual Result:** Proses build berhenti karena Gradle 8.12.0 berada di bawah versi minimum 8.14.0 yang diminta Flutter 3.47.0.
- **Expected Result:** Gradle memenuhi persyaratan minimum Flutter.
- **Penyebab:** Versi Gradle pada proyek lebih lama daripada persyaratan Flutter SDK yang digunakan untuk pengujian.
- **Perbaikan:** Mengubah `distributionUrl` pada `android/gradle/wrapper/gradle-wrapper.properties` menjadi:

  ```properties
  distributionUrl=https\://services.gradle.org/distributions/gradle-8.14.4-all.zip
  ```

- **Verifikasi:** Build mendeteksi Gradle 8.14.4 dan melanjutkan pemeriksaan kompatibilitas AGP. Peringatan dukungan versi mendatang tidak menghentikan build.
- **Status:** Resolved.

### ENV-004 — Unsupported Android Gradle Plugin

- **Actual Result:** Flutter Gradle Plugin gagal diterapkan karena AGP 8.9.1 berada di bawah versi minimum 8.11.1.
- **Expected Result:** AGP dan Kotlin memenuhi persyaratan build Flutter.
- **Penyebab:** Versi konfigurasi Android pada proyek tidak sesuai dengan persyaratan Flutter 3.47.0.
- **Perbaikan:** Menyesuaikan versi pada blok `plugins` di konfigurasi Gradle Android:

  ```kotlin
  id("com.android.application") version "8.11.1" apply false
  id("org.jetbrains.kotlin.android") version "2.2.21" apply false
  ```

- **Verifikasi:** Perintah `flutter analyze --suggestions` menampilkan hasil `compatible java/gradle/agp/kgp`. Log build selanjutnya juga menunjukkan versi AGP dan Kotlin yang baru.
- **Status:** Resolved.

### ENV-005 — Android NDK Missing

- **Actual Result:** Build gagal dengan pesan `Android sdkmanager did not install NDK 28.2.13676358`. Instalasi otomatis tidak menemukan paket NDK yang dibutuhkan.
- **Expected Result:** NDK versi yang diperlukan tersedia sehingga build dapat dilanjutkan.
- **Penyebab:** NDK 28.2.13676358 belum terpasang pada Android SDK dan proses instalasi otomatis gagal.
- **Perbaikan:** Memasang NDK 28.2.13676358 melalui Android Studio pada SDK Manager → SDK Tools → Show Package Details → NDK (Side by side), kemudian menjalankan ulang aplikasi.
- **Verifikasi:** Setelah perbaikan, penguji melaporkan bahwa BlueBite berhasil dijalankan pada perangkat Android.
- **Status:** Resolved.

## 5. Kesimpulan

Lima kendala persiapan lingkungan pengujian berhasil ditangani. Konfigurasi Java, Gradle, AGP, dan Kotlin telah melewati pemeriksaan kompatibilitas, dan BlueBite dilaporkan berhasil dijalankan setelah kendala NDK diatasi.

Hasil ini menunjukkan bahwa lingkungan pengujian siap digunakan untuk memulai manual testing, bukan bahwa seluruh fungsi aplikasi telah lulus pengujian. Kelima kendala di atas tidak dihitung sebagai bug fungsional dalam Test Summary Report.

Workbook mencatat commit b3e8248 dan mode Debug sebagai rujukan pengujian. Perubahan konfigurasi build lokal perlu dipertahankan atau didokumentasikan bersama commit yang tepat. Catatan ini menjelaskan persiapan lingkungan Android; perangkat/runtime aktual untuk setiap test case tetap perlu dipastikan oleh penguji apabila pengujian berpindah lingkungan. Bukti yang mendasari dokumentasi ini berasal dari log terminal dan konfirmasi penguji. Screenshot/log asli dapat dilampirkan apabila masih tersedia. Pemeriksaan kompatibilitas tidak menggantikan hasil `flutter analyze` penuh atau `flutter test`; hasil pelaksanaan ulang keduanya belum terdokumentasi.

## Referensi

- Log Flutter CLI serta hasil troubleshooting proyek BlueBite, 30 Desember 2026.
- [Flutter — Android build tool minimum versions](https://docs.flutter.dev/release/breaking-changes/android-build-tool-minimum-versions)
- [Gradle — Compatibility Matrix](https://docs.gradle.org/current/userguide/compatibility.html)
- [Android Developers — Install and configure the NDK](https://developer.android.com/studio/projects/install-ndk)
