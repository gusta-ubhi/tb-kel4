# Kebutuhan Sistem - Sistem Informasi Desa (Kasus No. 4)

## 1. Workload

**Konteks sistem:** Sistem Informasi Desa merupakan aplikasi layanan publik berbasis web yang digunakan untuk melayani sekitar ±4.000 warga. Sistem mendukung penyampaian informasi desa, pengumuman, permohonan surat secara daring, serta pengelolaan data kependudukan sederhana. Sistem direncanakan menggunakan region Indonesia sesuai ketentuan kasus PSE Publik.

- **Jenis:** Web dan Data. Sistem digunakan masyarakat untuk mengakses informasi desa, pengumuman, mengajukan permohonan surat secara online, serta mengelola data kependudukan sederhana, termasuk data NIK dan KK.
- **Pola beban:** Musiman dengan lonjakan. Pada kondisi normal terdapat sekitar 30 permohonan surat per hari. Beban meningkat ketika pendaftaran sekolah dan penyaluran bantuan sosial.
- **Paling ramai:** Diperkirakan terjadi saat pendaftaran sekolah dan penyaluran bantuan sosial. Rasio beban puncak diasumsikan 3:1 terhadap kondisi normal. Dengan 30 permohonan per hari, perkiraan beban puncak mencapai 90 permohonan per hari. Angka tersebut merupakan asumsi perencanaan, bukan hasil pengukuran aktual. Jumlah permohonan harian juga berbeda dengan jumlah HTTP request per detik yang digunakan dalam simulasi kapasitas B.3.
- **Paling dulu habis:** CPU database menjadi sumber daya yang perlu diperhatikan terlebih dahulu. Berdasarkan pengukuran P8 saat dibebani, CPU database mencapai 80,14%, sedangkan CPU aplikasi mencapai 52,16%. RAM aplikasi sebesar 77,08 MiB dan RAM database sebesar 81,64 MiB. Jaringan internet kantor desa juga berpotensi menjadi kendala karena koneksinya terkadang lambat.
- **Strategi kapasitas:** Menggunakan kapasitas tetap untuk kebutuhan normal, penyesuaian kapasitas secara terjadwal sebelum periode ramai, dan mekanisme antrean permohonan surat agar satu operator dapat memproses permohonan secara teratur. Optimalisasi database menjadi prioritas karena penggunaan CPU database lebih tinggi daripada aplikasi. Monitoring CPU, RAM, RPS, latency, dan failed requests dilakukan sebagai dasar evaluasi kapasitas. Auto scaling belum menjadi prioritas karena keterbatasan anggaran desa dan jumlah operator yang hanya satu orang.

## 2. Asumsi

| Asumsi | Nilai | Sumber / alasan |
|---|---:|---|
| Jumlah penduduk | ±4.000 warga | Data kasus nomor 4 |
| Permohonan normal | ±30 per hari | Data kasus nomor 4 |
| Rasio beban puncak | 3:1 | Asumsi perencanaan |
| Pengguna bersamaan saat puncak | 10% | Asumsi perencanaan berdasarkan contoh Modul P09 |
| Jeda antar-request | 5 detik | Asumsi perencanaan berdasarkan contoh Modul P09 |
| RPS hasil pengukuran P8 | 90,89 | Hasil ApacheBench P8 |
| CPU aplikasi saat dibebani | 52,16% | Hasil docker stats P8 |
| CPU database saat dibebani | 80,14% | Hasil docker stats P8 |
| Waktu CPU per request | 14,56 ms | Hasil perhitungan CPU aplikasi dan database dibagi RPS |
| RAM aplikasi saat dibebani | 77,08 MiB | Hasil docker stats P8 |
| RAM database saat dibebani | 81,64 MiB | Hasil docker stats P8 |
| Total RAM aplikasi + database | 158,72 MiB | Penjumlahan hasil docker stats P8 |
| RAM OS | 500 MB | Asumsi sesuai ketentuan Modul P09 |
| Data awal | 0 GB | Asumsi sementara karena data awal belum diukur |
| Data per pengguna per bulan | 2 MB | Asumsi perencanaan berdasarkan contoh Modul P09 |
| Headroom | 30% | Ketentuan Modul P09 |
| Ukuran halaman (Transferred) | 2,3 KB | Hasil pengukuran Network DevTools P8 |

### Perhitungan Waktu CPU per Request

Waktu CPU per request merupakan estimasi penggunaan waktu pemrosesan CPU untuk setiap request berdasarkan hasil pengukuran P8. Nilai ini bukan waktu respons keseluruhan (latency).

**CPU aplikasi:**

(52,16 / 100) / 90,89 = 0,00574 detik = 5,74 ms.

**CPU database:**

(80,14 / 100) / 90,89 = 0,00882 detik = 8,82 ms.

**Total waktu CPU per request:**

5,74 + 8,82 = **14,56 ms**.

**Total RAM aplikasi dan database:**

77,08 + 81,64 = **158,72 MiB**.

Konversi RAM ke MB menggunakan 1 MiB = 1,048576 MB.

## 3. Tabel Kebutuhan

| Kebutuhan | 1.000 pengguna | 10.000 pengguna |
|---|---:|---:|
| Bersamaan saat puncak | 100 | 1.000 |
| Request per detik | 20 RPS | 200 RPS |
| vCPU (+ headroom) | 1 vCPU | 4 vCPU |
| RAM per mesin (aplikasi + database satu host) | 1 GB | 1 GB |
| Disk 1 tahun (+ backup) | 48 GB | 480 GB |
| Bandwidth puncak | 0,368 Mbps | 3,68 Mbps |

### Langkah Hitungan

**A. Untuk 1.000 pengguna**

1. Bersamaan saat puncak = 1.000 × 10% = 100 pengguna.
2. RPS = 100 / 5 = 20 request per detik.
3. vCPU = 20 × 0,01456 = 0,2912 vCPU.
4. Dengan headroom = 0,2912 × 1,3 = 0,37856 vCPU. Dibulatkan ke ukuran mesin berikutnya menjadi 1 vCPU.
5. RAM = (158,72 MiB × 1,048576 + 500 MB) × 1,3 = 866,36 MB. Dibulatkan menjadi 1 GB.
6. Disk 1 tahun = 0 + (1.000 × 2 MB × 12) = 24 GB. Dengan backup sebesar satu salinan tambahan = 24 × 2 = **48 GB**.
7. Bandwidth = 20 × 2,3 KB × 8 = 368 Kbps = **0,368 Mbps**.

**B. Untuk 10.000 pengguna**

1. Bersamaan saat puncak = 10.000 × 10% = 1.000 pengguna.
2. RPS = 1.000 / 5 = 200 request per detik.
3. vCPU = 200 × 0,01456 = 2,912 vCPU.
4. Dengan headroom = 2,912 × 1,3 = 3,7856 vCPU. Dibulatkan ke ukuran mesin berikutnya menjadi 4 vCPU.
5. RAM = (158,72 MiB × 1,048576 + 500 MB) × 1,3 = 866,36 MB. Dibulatkan menjadi 1 GB.
6. Disk 1 tahun = 0 + (10.000 × 2 MB × 12) = 240 GB. Dengan backup sebesar satu salinan tambahan = 240 × 2 = **480 GB**.
7. Bandwidth = 200 × 2,3 KB × 8 = 3.680 Kbps = **3,68 Mbps**.

**Catatan perhitungan:**

- Simulasi 1.000 dan 10.000 pengguna merupakan skenario perencanaan kapasitas berdasarkan asumsi 10% pengguna bersamaan, bukan jumlah penduduk aktual desa. Jumlah penduduk dalam kasus adalah sekitar 4.000 warga.
- Perhitungan RAM menggunakan total penggunaan RAM aplikasi dan database hasil P8, ditambah asumsi RAM OS sebesar 500 MB dan headroom 30%. Hasil 1 GB pada kedua skenario merupakan estimasi dasar berdasarkan rumus Modul P09. Kebutuhan RAM aktual dapat meningkat seiring bertambahnya koneksi dan proses yang berjalan. Nilainya perlu divalidasi melalui pengujian P10 dan P11.
- Perhitungan RAM mengasumsikan aplikasi dan database berada pada satu host. Apabila keduanya ditempatkan pada server terpisah, kebutuhan RAM harus dihitung kembali untuk masing-masing server.
- Data awal sebesar 0 GB digunakan sebagai nilai dasar sementara karena belum tersedia hasil inventarisasi data aktual. Data awal yang sebenarnya harus ditambahkan apabila sudah diukur.
- Perhitungan disk menggunakan asumsi data 2 MB per pengguna per bulan selama 12 bulan, kemudian ditambahkan satu salinan backup sehingga total kebutuhan penyimpanan menjadi dua kali kebutuhan data.
- Perhitungan bandwidth menggunakan hasil pengukuran satu request dokumen utama melalui Network DevTools sebesar 2,3 KB. Angka ini belum mencakup seluruh aset halaman, seperti gambar, CSS, JavaScript, dan request tambahan lainnya. Kebutuhan bandwidth aktual dapat lebih tinggi.

## 4. Target Layanan

- **Uptime:** 99,9% per bulan. Artinya, aplikasi ditargetkan tersedia selama 99,9% dari total waktu dalam satu bulan. Pada periode 30 hari, toleransi downtime maksimal sekitar 43,2 menit atau 43 menit 12 detik.
- **Latency:** p95 di bawah 2 detik. Artinya, minimal 95% permintaan halaman utama harus mendapatkan respons dalam waktu kurang dari 2 detik.

Berdasarkan pengujian P8 menggunakan ApacheBench dengan concurrency 20 selama 30 detik, diperoleh 2.727 complete requests, 0 failed requests, 90,89 requests per second, dan latency p95 sebesar 318 ms. Hasil tersebut memenuhi target latency awal karena 318 ms masih berada di bawah 2 detik.

Namun, hasil pengujian tersebut merupakan hasil benchmark dalam lingkungan pengujian, bukan jaminan performa pada kondisi produksi. Uptime 99,9% juga masih merupakan target layanan yang perlu dipantau dan dievaluasi melalui pengujian P10 dan SLO P11.

Kondisi jaringan internet kantor desa yang terkadang lambat juga perlu diperhatikan karena dapat memengaruhi pengalaman akses pengguna meskipun server memberikan respons dengan baik.

## 5. Kebutuhan Fungsional

1. **Informasi profil desa:** Sistem menyediakan informasi profil, sejarah, struktur organisasi, dan informasi umum desa yang dapat diakses masyarakat.
2. **Informasi dan pengumuman:** Sistem memungkinkan masyarakat melihat berita, pengumuman, kegiatan, dan jadwal pelayanan desa.
3. **Permohonan surat online:** Sistem memungkinkan masyarakat mengajukan permohonan surat secara daring, seperti surat domisili, surat keterangan usaha, dan SKTM.
4. **Pelacakan permohonan:** Sistem memungkinkan masyarakat memeriksa status permohonan surat, mulai dari menunggu, diproses, hingga selesai.
5. **Pengelolaan administrasi dan data kependudukan:** Sistem menyediakan akses bagi operator untuk mengelola data kependudukan sederhana, termasuk NIK dan KK, memeriksa dan memproses permohonan surat, memperbarui status, serta menyiapkan surat. Akses terhadap data pribadi penduduk dibatasi hanya kepada operator atau pihak yang berwenang. Data NIK dan KK tidak boleh ditampilkan secara terbuka kepada masyarakat.

Pengelolaan data kependudukan harus memperhatikan keamanan, kerahasiaan, dan pembatasan hak akses agar informasi pribadi warga tetap terlindungi.