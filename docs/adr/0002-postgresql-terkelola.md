
# 0002 · Memilih PostgreSQL Terkelola untuk Sistem Informasi Desa

Status: Diusulkan · Tanggal: 2026-12-16

## Konteks

Sistem Informasi Desa digunakan untuk melayani sekitar 4.000 warga dan mengelola data kependudukan sederhana berupa NIK dan KK, informasi desa, permohonan surat, serta status pelayanan. Data tersebut memiliki struktur dan hubungan antar-entitas sehingga membutuhkan penyimpanan yang konsisten dan terorganisasi.

Berdasarkan perhitungan kebutuhan sistem B.3, asumsi data awal adalah 0 GB karena volume data aktual belum diukur. Pertumbuhan data diperkirakan sebesar 2 MB per pengguna per bulan. Dengan periode perencanaan satu tahun dan satu salinan backup tambahan, kebutuhan penyimpanan diperkirakan sebesar 48 GB untuk skenario 1.000 pengguna dan 480 GB untuk skenario 10.000 pengguna.

Hasil pengujian P8 menunjukkan penggunaan CPU database mencapai 80,14%, lebih tinggi dibandingkan CPU aplikasi sebesar 52,16%. Kondisi ini menunjukkan bahwa kinerja database perlu menjadi perhatian dalam perancangan kapasitas dan pemantauan sistem.

Sistem dikelola oleh satu operator desa dengan anggaran terbatas. Oleh karena itu, pengelolaan database perlu dibuat sederhana agar tidak menambah beban pemeliharaan infrastruktur.

Sebagai PSE Lingkup Publik yang mengelola data pribadi berupa NIK dan KK, sistem harus memperhatikan ketentuan PP No. 71 Tahun 2019 mengenai lokasi pengelolaan dan penyimpanan data elektronik di Indonesia serta UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi.

## Keputusan

Kami memilih PostgreSQL sebagai sistem manajemen basis data relasional (RDBMS) dengan model layanan terkelola menggunakan Amazon RDS for PostgreSQL, sesuai alternatif ALT 2 - PaaS pada keputusan arsitektur C.6.

PostgreSQL dipilih karena sesuai untuk menyimpan data kependudukan terstruktur, informasi administrasi, permohonan surat, dan status pelayanan yang memiliki hubungan antar-data serta membutuhkan konsistensi transaksi.

Kapasitas penyimpanan direncanakan berdasarkan hasil perhitungan B.3, yaitu 48 GB untuk skenario 1.000 pengguna dan 480 GB untuk skenario 10.000 pengguna, termasuk satu salinan backup tambahan. Nilai tersebut merupakan estimasi perencanaan dan perlu disesuaikan setelah inventarisasi data aktual.

Database harus ditempatkan pada lokasi penyimpanan di Indonesia sesuai ketentuan regulasi yang berlaku. Pengaturan hak akses, perlindungan data pribadi, backup, dan pemantauan kinerja database menjadi bagian dari pengelolaan sistem.

## Alternatif yang ditolak

- PostgreSQL yang dikelola sendiri pada VM/IaaS: Tidak dipilih karena membutuhkan pengelolaan sistem operasi, instalasi, konfigurasi, patching, backup, monitoring, dan pemeliharaan database secara mandiri. Hal ini menambah beban operasional bagi organisasi yang hanya memiliki satu operator.
- Database NoSQL: Tidak dipilih karena kebutuhan utama sistem berupa data kependudukan, permohonan surat, dan status pelayanan yang memiliki struktur serta hubungan antar-data dan membutuhkan konsistensi transaksi relasional.
- Database lokal atau berbasis file: Tidak dipilih karena kurang sesuai untuk pengelolaan data terpusat dan akses aplikasi berbasis web oleh banyak pengguna.

## Konsekuensi

- (+) Mendukung penyimpanan data relasional yang terstruktur dan konsisten.
- (+) Mendukung transaksi database untuk pengelolaan permohonan surat dan administrasi kependudukan.
- (+) Mengurangi beban pemeliharaan infrastruktur database melalui layanan terkelola.
- (+) Mendukung penyesuaian kapasitas penyimpanan sesuai pertumbuhan data.
- (+) Memungkinkan pengelolaan database pada lokasi Indonesia sesuai persyaratan PSE Lingkup Publik.
- (-) Menimbulkan biaya layanan database terkelola yang harus disesuaikan dengan anggaran desa.
- (-) Menimbulkan ketergantungan terhadap Amazon RDS dan ekosistem AWS.
- (-) Tetap memerlukan pengaturan hak akses, perlindungan data pribadi, backup, monitoring, dan pengujian pemulihan data.
- (-) Kapasitas penyimpanan aktual dapat berbeda dari estimasi B.3 karena data awal masih menggunakan asumsi 0 GB dan pertumbuhan data 2 MB per pengguna per bulan.

Evaluasi keputusan dilakukan apabila volume data meningkat secara signifikan, biaya layanan melampaui anggaran, kinerja database tidak memenuhi target layanan, atau terdapat perubahan regulasi mengenai pengelolaan dan penyimpanan data elektronik.
