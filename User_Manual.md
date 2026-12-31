# BlueBite — Panduan Pengguna

**Disusun oleh:** Mickael Ravelino  
**Aplikasi:** BlueBite | **Bahasa antarmuka:** Indonesia  
**Cakupan:** Pelanggan dan admin, berdasarkan fungsi yang diperlihatkan dalam pengujian manual.

BlueBite adalah aplikasi pemesanan makanan untuk diambil di kedai. Jam operasional yang ditampilkan aplikasi adalah **10.00–21.00 WIB setiap hari**. Metode pembayaran merupakan simulasi; jangan mengirim uang atau memindai QR yang ditampilkan sebagai pembayaran sungguhan.

## 1. Panduan pelanggan

### 1.1 Membuat akun dan masuk

1. Pada halaman BlueBite, pilih **Belum punya akun? Daftar**.
2. Isi nama, alamat, nomor telepon, dan kata sandi.
3. Lengkapi data yang diwajibkan dan kirim formulir pendaftaran.
4. Masuk menggunakan nomor telepon dan kata sandi yang telah didaftarkan.
5. Jika berhasil, halaman Home akan terbuka.

Jika terdapat pesan **Nomor atau kata sandi salah**, periksa kembali kredensial. Gunakan data fiktif pada lingkungan pengujian.

### 1.2 Melihat dan memilih menu

1. Pada Home, pilih **Lihat menu** atau tab **Menu**.
2. Gunakan kolom pencarian untuk mencari nama makanan atau minuman.
3. Bila diperlukan, pilih kategori untuk menyaring menu.
4. Buka detail menu untuk melihat nama, deskripsi, harga, dan stok.
5. Pilih level pedas apabila menu mendukung pilihan tersebut: Tidak Pedas, Sedang, atau Pedas.
6. Atur jumlah dengan tombol + dan −, lalu pilih **Masukkan ke keranjang**.

Jumlah dibatasi oleh stok, termasuk apabila makanan yang sama dipesan dengan level pedas berbeda. Menu dengan stok 0 ditandai Habis.

### 1.3 Mengelola keranjang

1. Buka ikon keranjang atau pilih **Lihat keranjang** dari Home.
2. Periksa menu, level pedas, jumlah, dan total harga.
3. Ubah jumlah menggunakan tombol + atau −, atau hapus item menggunakan ikon tempat sampah.
4. Pilih **Checkout** apabila pesanan sudah benar.

Jika keranjang kosong, tombol Checkout tidak dapat digunakan. Item dengan level pedas yang berbeda dapat muncul sebagai baris terpisah.

### 1.4 Memilih pembayaran dan pengambilan

Pada Checkout, periksa ringkasan pelanggan, item, dan total bayar. Pilih metode pembayaran:

| Metode | Cara penggunaan |
|---|---|
| Tunai | Pilih Tunai; status pembayaran menunggu penerimaan saat pengambilan. |
| QRIS | Pilih QRIS untuk melihat contoh QR simulasi. Tidak ada pembayaran sungguhan yang diperlukan. |
| Transfer Bank | Pilih Transfer Bank, lalu pilih bank dari daftar. Ini adalah simulasi, bukan instruksi transfer uang. |

Pilih satu opsi pengambilan:

- **Ambil secepatnya:** pengambilan saat makanan siap dalam jam operasional.
- **Jadwalkan pengambilan:** pilih tanggal dan jam yang valid, maksimal tiga hari ke depan, pukul 10.00–21.00 WIB.

Jika jam yang dipilih berada di luar batas, aplikasi meminta pengguna memilih jam antara 10.00 dan 21.00 WIB.

### 1.5 Memeriksa estimasi perjalanan (opsional)

1. Pada bagian **Estimasi ke kedai**, masukkan nama patokan umum keberangkatan.
2. Pilih **Cek estimasi**.
3. Jika tersedia beberapa hasil, pilih lokasi yang sesuai.
4. Baca estimasi jarak dan durasi berkendara.

Estimasi tidak menggunakan lalu lintas langsung dan bukan jaminan waktu tiba. Jika lokasi tidak ditemukan, coba kata kunci lain. Jika layanan estimasi gagal, periksa koneksi atau lanjutkan pesanan tanpa estimasi.

### 1.6 Mengonfirmasi pesanan dan memeriksa riwayat

1. Periksa kembali ringkasan dan total bayar.
2. Pilih **Konfirmasi pesanan** satu kali.
3. Buka tab **Riwayat**.
4. Buka kartu pesanan untuk melihat nomor pesanan, item dan jumlah, total harga, metode pembayaran dan pengambilan, serta status.

| Status | Arti |
|---|---|
| Perlu Dikerjakan | Pesanan menunggu diproses admin. |
| Sedang Diproses | Pesanan sedang disiapkan. |
| Siap Diambil | Pesanan telah ditandai siap oleh admin. |
| Selesai | Pesanan telah ditandai diambil; pembayaran tunai dicatat diterima bila relevan. |
| Dibatalkan | Pesanan dibatalkan oleh admin. |

### 1.7 Mengganti tema dan keluar akun

Gunakan sakelar tema di pojok kanan atas untuk mengganti Light Mode dan Dark Mode. Buka halaman Info untuk mengakses opsi keluar atau ganti akun. Selesaikan atau periksa keranjang sebelum mengganti akun, karena keranjang dapat dikosongkan ketika berpindah akun.

## 2. Panduan admin

### 2.1 Masuk dan membuka Dashboard

1. Pada halaman login pelanggan, pilih **Masuk sebagai admin**.
2. Gunakan username dan kata sandi admin yang telah diberikan oleh pengelola lingkungan uji.
3. Pilih **Masuk**.
4. Buka tab **Dashboard** untuk melihat jumlah menu, jumlah pesanan, transaksi tercatat, dan menu habis.

Transaksi tercatat tidak selalu berarti pembayaran sudah diterima, karena aplikasi menggunakan simulasi dan pesanan dapat berstatus dibatalkan.

### 2.2 Menambah, mengubah, dan menghapus menu

**Menambah menu**

1. Buka tab **Menu**, lalu pilih **Tambah menu**.
2. Isi nama, kategori, harga (positif), dan stok (bilangan bulat minimal 0).
3. Isi deskripsi dan link foto jika diperlukan. Link foto bersifat opsional.
4. Centang **Bisa pilih level pedas** jika sesuai.
5. Pilih **Simpan** dan periksa menu yang baru dibuat.

**Mengubah menu atau stok**

1. Pilih **Edit / stok** pada menu yang ingin diubah.
2. Perbarui informasi atau jumlah stok sesuai kebutuhan.
3. Pilih **Simpan** dan pastikan data tampil dengan benar di daftar menu.

**Menghapus menu**

1. Pilih **Hapus** pada menu yang dimaksud.
2. Periksa nama menu pada dialog konfirmasi.
3. Pilih **Ya, lanjutkan** untuk menghapus atau **Kembali** untuk membatalkan tindakan.
4. Pastikan menu tidak lagi tersedia di katalog pelanggan.

### 2.3 Mengelola pesanan

1. Buka tab **Pesanan** dan pilih filter status.
2. Buka kartu pesanan untuk membaca detail.
3. Untuk pesanan Perlu Dikerjakan, pilih **Mulai Masak**.
4. Ketika makanan selesai disiapkan, pilih **Tandai Siap**.
5. Setelah pelanggan mengambil makanan, pilih **Tandai Sudah Diambil**.
6. Untuk pembayaran tunai, konfirmasi bahwa uang dan makanan sudah diserahkan sebelum memilih **Ya, lanjutkan** pada dialog. Status pesanan menjadi Selesai.

Jika pesanan aktif harus dibatalkan, pilih **Batalkan pesanan** dan konfirmasi setelah memeriksa detail. Pesanan akan tampil pada kategori Dibatalkan; stok item seharusnya dikembalikan sesuai jumlah pesanan.

## 3. Pemecahan masalah

| Gejala | Tindakan |
|---|---|
| Login ditolak | Pastikan nomor/username dan kata sandi tepat. |
| Menu tidak ditemukan | Coba kata kunci lain dan periksa kategori yang dipilih. |
| Tidak dapat menambah jumlah | Periksa stok yang tersedia dan jumlah semua varian dalam keranjang. |
| Checkout tidak aktif | Tambahkan setidaknya satu menu yang tersedia. |
| Jadwal pengambilan ditolak | Periksa tanggal maksimal tiga hari ke depan dan jam operasional. |
| Estimasi lokasi gagal | Periksa koneksi, gunakan patokan lain, atau lanjutkan pesanan tanpa estimasi. |
| Akun tidak bisa diakses setelah restart | Pastikan perangkat dan kredensial sama; jangan menghapus data atau memasang ulang aplikasi untuk mencoba memulihkan riwayat. Laporkan ke pengelola. Ini merupakan temuan terbuka BUG-001 pada pengujian. |

## 4. Catatan penggunaan

Panduan ini menjelaskan alur yang diamati pada pengujian BlueBite versi uji. Penyimpanan bersifat lokal; sinkronisasi antarperangkat tidak termasuk cakupan pengujian. Data pelanggan, password admin, link gambar pribadi, serta QR pembayaran asli tidak dicantumkan. Untuk rincian hasil verifikasi, lihat [Test Summary](BlueBite_Test_Summary.md) dan [QA Workbook](BlueBite_QA_Test_Workbook.xlsx).
