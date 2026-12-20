# BESt Estimator · AHSP Dinding Bata Merah

Aplikasi web satu file untuk menghitung Analisis Harga Satuan Pekerjaan (AHSP) pemasangan 1 m² dinding bata merah, mencakup dinding tebal 1 batu dan ½ batu, serta estimasi kebutuhan bahan, tenaga kerja, dan regu.

Dikembangkan oleh Tri Pancayana.

## Fitur
- 10 analisis dinding bata merah dengan kode 3.6.1.1 sampai 3.6.1.10.
- Variasi mortar tipe M, S, N, O, dan campuran 1 SP : 6 PP untuk dinding tebal 1 batu dan ½ batu.
- Satu database harga satuan yang digunakan bersama oleh seluruh analisis.
- Rekap A–F: tenaga kerja, bahan, peralatan, biaya umum dan keuntungan.
- Harga satuan dapat diisi dan diperbarui sesuai lokasi serta waktu pekerjaan.
- Menu Advance: estimasi kebutuhan bahan dan tenaga kerja berdasarkan volume, perhitungan regu, serta perkiraan kebutuhan pembelian bahan.
- Cetak atau simpan laporan sebagai PDF melalui browser.
- Backup dan impor data untuk memindahkan atau memulihkan pengaturan.

## Cara memakai
Buka alamat GitHub Pages aplikasi ini melalui browser. Pilih analisis dinding bata merah yang dibutuhkan, lalu isi harga satuan pada menu Database atau langsung pada tabel AHSP. Masukkan volume pekerjaan pada menu Advance untuk melihat estimasi kebutuhan bahan dan tenaga kerja.

## Data dan privasi
- Harga dan pengaturan disimpan di browser perangkat masing-masing, bukan di repositori ini dan tidak dikirim ke server.
- Data terikat pada alamat web dan browser yang digunakan. Berpindah alamat atau perangkat berarti data tidak otomatis ikut berpindah.
- Buat cadangan secara berkala melalui menu Tools → Backup. Pulihkan data melalui Tools → Impor.

## Catatan teknis
- Volume dasar analisis adalah 1 m² dinding bata merah.
- Koefisien setiap analisis mengikuti tabel acuan yang digunakan dalam aplikasi dan tidak dapat diubah melalui input harga.
- Peralatan mengikuti tabel acuan; apabila tidak tercantum, pengguna dapat menambahkan peralatan tambahan bila diperlukan.
- Harga dasar perlu disesuaikan dengan lokasi dan waktu pekerjaan. Periksa kembali koefisien, harga, satuan, dan hasil perhitungan sebelum digunakan sebagai dasar anggaran, penawaran, atau kontrak.
- Estimasi kebutuhan pembelian dapat berbeda dari kebutuhan teoritis AHSP karena pengaturan cadangan dan pembulatan pembelian.

## Hak cipta
Hak Cipta (c) 2026 Tri Pancayana. Seluruh hak dilindungi; lihat berkas `LICENSE`.
