# Pengujian Sistem Informasi Desa – Kelompok 4

## D.1 Tabel 1. Kebutuhan → Kriteria Lulus

Acuan: `docs/kebutuhan.md` (P09) dan Modul P10. Pengujian fungsional menggunakan aplikasi buku tamu yang sudah berjalan.

| Kebutuhan (P9) | Skenario uji | Kriteria lulus |
|---|---|---|
| Pengguna dapat membuka halaman buku tamu, menyimpan nama, dan melihat nama yang tersimpan. | Uji F-01 sampai F-07: buka halaman utama, simpan dan tampilkan nama, periksa penolakan input tidak valid, akses halaman yang tidak tersedia, serta periksa `/health` saat database sehat dan saat database lokal dihentikan. | 7 dari 7 kasus uji memberikan hasil yang diharapkan. Nama yang valid muncul di daftar dan input tidak valid ditolak. |
| Halaman utama merespons dalam target waktu saat melayani 100 pengguna bersamaan. | Jalankan k6 terhadap halaman utama di Docker Compose lokal pada 25, 50, dan 100 VU. Setiap tingkat berlangsung 1 menit dengan jeda 1 detik antarpermintaan per VU. | Latency p95 halaman utama < 2 detik pada 100 VU. |
| Tingkat kegagalan permintaan tetap rendah saat beban meningkat. | Catat persentase `http_req_failed` pada setiap tingkat beban k6. | Error rate < 1% pada masing-masing tingkat beban. |
| Layanan tersedia dengan target uptime 99,9% per bulan. | Pantau `/health` di Railway setiap 5 menit selama 24–48 jam. Hitung uptime dari jumlah cek berhasil dibagi total cek, dikalikan 100%. | Uptime ≥ 99,9% selama periode pengamatan. Evaluasi target bulanan memerlukan data satu bulan. |
| Layanan pulih setelah gangguan database. | Lakukan 3 uji gangguan database pada Docker Compose lokal. Untuk setiap uji, ukur waktu sejak gangguan dimulai sampai `/health` pertama kali kembali memberikan HTTP 200. | Rata-rata waktu pemulihan dari 3 uji (MTTR) < 5 menit. |

Dasar target: Pada skenario 1.000 pengguna di P09, asumsi 10% pengguna bersamaan menghasilkan 100 VU untuk pengujian. Target latency p95 dan uptime diambil dari P09. Batas error rate dan MTTR merupakan usulan target tambahan berdasarkan contoh P10.