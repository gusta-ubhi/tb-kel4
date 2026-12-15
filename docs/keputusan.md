# Keputusan Solusi · Sistem Informasi Desa

## 1. Cek regulasi (syarat wajib dulu)

| Pertanyaan | Kasus kami | Regulasi → perlakuan |
|---|---|---|
| Ada data pribadi? | Ya. Sistem mengelola NIK, KK, dan data penduduk. | UU No. 27 Tahun 2022 tentang PDP dan PP No. 33 Tahun 2026 → pelindungan data menjadi dasar kriteria keamanan. PP 33/2026 mulai berlaku 16 Januari 2027. |
| Instansi pemerintah? | Ya. Sistem digunakan Pemerintah Desa untuk administrasi dan pelayanan publik. | PP No. 71 Tahun 2019 Pasal 20 → PSE Lingkup Publik wajib melakukan pengelolaan, pemrosesan, dan/atau penyimpanan sistem serta data elektronik di Indonesia. Syarat wajib. |
| Kesehatan atau bank? | Tidak. Sistem tidak mengelola rekam medis maupun layanan perbankan. | Permenkes / POJK → tidak berlaku sebagai ketentuan sektoral utama pada kasus ini. |
| Dibuka online? | Ya. Masyarakat mengakses informasi dan mengajukan permohonan surat melalui web. | PP No. 71 Tahun 2019 Pasal 6 → pendaftaran PSE wajib dilakukan sebelum sistem mulai digunakan. |

## 2. Alternatif

| Alternatif | Layanan + padanan (2 provider) | Biaya/bulan | Lolos? |
|---|---|---|---|
| ALT 1 - VM/IaaS | AWS: EC2, RDS PostgreSQL, EBS, S3, ALB. Google Cloud: Compute Engine, Cloud SQL PostgreSQL, Persistent Disk, Cloud Storage, Cloud Load Balancing. | AWS: USD 163,24 / 353,70. Google Cloud: USD 206,18 / 481,79. | Ya, bersyarat. Seluruh resource yang memproses dan menyimpan data harus berada di Indonesia. |
| ALT 2 - PaaS | AWS: Elastic Beanstalk, RDS PostgreSQL, S3, ALB. Google Cloud: App Engine Standard, Cloud SQL PostgreSQL, Cloud Storage. | AWS: USD 163,24 / 353,70. Google Cloud: USD 345,47 / 1.258,50. | Ya, bersyarat. Aplikasi, database, dan storage harus menggunakan lokasi Indonesia. |
| ALT 3 - Container/Kubernetes | AWS: EKS, EC2 Worker Nodes, ECR, RDS PostgreSQL, EBS, S3, ALB. Google Cloud: GKE Regional, Compute Engine Worker Nodes, Artifact Registry, Cloud SQL, Persistent Disk, Cloud Storage, Cloud Load Balancing. | AWS: USD 236,34 / 426,80. Google Cloud: USD 279,28 / 554,89. | Ya, bersyarat. Cluster, database, registry, backup, dan storage harus berada di Indonesia. |
| ALT 4 - Serverless | AWS: Lambda, API Gateway HTTP API, RDS PostgreSQL, S3. Google Cloud: Cloud Run Functions generasi kedua, Cloud SQL PostgreSQL, Cloud Storage. | AWS: USD 245,00 / 1.752,34. Google Cloud: USD 348,24 / 2.599,17. | Ya, bersyarat. Fungsi, database, storage, dan komponen pemrosesan data harus berada di Indonesia. |

Keterangan biaya: Angka pertama merupakan estimasi untuk 1.000 pengguna dan angka kedua untuk 10.000 pengguna. Estimasi menggunakan kebutuhan B.3 sebagai dasar konfigurasi:

- 1.000 pengguna: 2 vCPU, 2 GB RAM, 48 GB disk termasuk backup, dan bandwidth puncak 32 Mbps.
- 10.000 pengguna: 16 vCPU (4 × 4 vCPU), 8 GB RAM (4 × 2 GB), 480 GB disk termasuk backup, dan bandwidth puncak 320 Mbps.

Estimasi biaya mencakup komponen komputasi, database, penyimpanan, load balancer/API, serta asumsi transfer data keluar.

Dasar kalkulator awal ALT 1:

- AWS: EC2 USD 17,40 + RDS PostgreSQL USD 77,77 + Elastic Load Balancing USD 51,51 + S3 USD 0,60 = *USD 147,28/bulan*.
- Google Cloud: Compute Engine USD 51,68 + Cloud SQL PostgreSQL USD 110,28 + Cloud Load Balancing USD 22,28 + Cloud Storage USD 0,55 = *USD 184,79/bulan*.

Nilai pada tabel merupakan estimasi skenario setelah penyesuaian kapasitas dan asumsi transfer data keluar.

## 3. Kriteria dan bobot (total 100)

| Kriteria | Bobot | Dasar penetapan |
|---|---:|---|
| Biaya total kepemilikan (TCO) | 30 | Anggaran desa terbatas sehingga biaya total menjadi pertimbangan utama. |
| Operasional dan pemeliharaan | 25 | Hanya terdapat satu operator sehingga pengelolaan infrastruktur harus sederhana. |
| Keamanan dan perlindungan data | 20 | Sistem mengelola data pribadi penduduk, termasuk NIK dan KK. |
| Ketersediaan layanan | 10 | Pelayanan publik harus tersedia secara konsisten. |
| Kinerja sistem | 10 | Sistem ditargetkan memiliki latency p95 di bawah 2 detik. |
| Skalabilitas | 5 | Sistem menghadapi lonjakan penggunaan pada periode pendaftaran sekolah dan penyaluran bantuan sosial. |
| *Total* | *100* | |

Bobot tertinggi: *TCO sebesar 30*, karena anggaran desa terbatas sehingga biaya total infrastruktur dan layanan harus dikendalikan. Operasional dan pemeliharaan memperoleh bobot 25 karena hanya terdapat satu operator, sedangkan keamanan memperoleh bobot 20 karena sistem mengelola data pribadi masyarakat.

## 4. Matriks keputusan (skor 1-5)

| Kriteria | Bobot | ALT 1 | ALT 2 | ALT 3 | ALT 4 |
|---|---:|---:|---:|---:|---:|
| Biaya total kepemilikan (TCO) | 30 | 5 | 4 | 3 | 4 |
| Operasional dan pemeliharaan | 25 | 2 | 5 | 1 | 3 |
| Keamanan dan perlindungan data | 20 | 3 | 4 | 4 | 4 |
| Ketersediaan layanan | 10 | 2 | 4 | 4 | 4 |
| Kinerja sistem | 10 | 4 | 4 | 4 | 3 |
| Skalabilitas | 5 | 3 | 4 | 5 | 5 |
| *Nilai total* | *100* | *3,35* | *4,25* | *3,00* | *3,70* |

Rumus perhitungan:

Nilai akhir = Σ (Bobot × Skor) / 100.

Alasan skor:

- *ALT 1 - VM/IaaS:*
  - TCO (5): Biaya dasar dapat dikendalikan melalui pemilihan ukuran mesin dan pengaturan resource sesuai kebutuhan desa.
  - Operasional (2): Operator tetap harus menangani sistem operasi, patching, runtime, backup, dan pemantauan mesin.
  - Keamanan (3): Kontrol keamanan tersedia, tetapi patching, hardening, IAM, dan backup harus dikonfigurasi serta dipelihara sendiri.
  - Ketersediaan (2): Ketersediaan tinggi membutuhkan konfigurasi redundansi, failover, dan pemulihan yang dikelola sendiri.
  - Kinerja (4): Kapasitas CPU dan RAM dapat dipilih sesuai kebutuhan serta aplikasi dapat dioptimalkan secara langsung.
  - Skalabilitas (3): Kapasitas dapat ditingkatkan secara vertikal maupun horizontal, tetapi membutuhkan konfigurasi dan pengelolaan tambahan.

- *ALT 2 - PaaS:*
  - TCO (4): Layanan terkelola mengurangi pekerjaan infrastruktur, tetapi dapat menambah biaya dibandingkan VM sederhana.
  - Operasional (5): Provider mengelola sebagian besar platform sehingga beban operasional tim desa menjadi lebih ringan.
  - Keamanan (4): Layanan terkelola membantu pemeliharaan platform, sementara pengaturan akses aplikasi dan perlindungan data tetap menjadi tanggung jawab organisasi.
  - Ketersediaan (4): Platform terkelola membantu ketersediaan, tetapi database dan arsitektur aplikasi tetap harus dirancang dengan tepat.
  - Kinerja (4): Resource aplikasi dapat disesuaikan untuk memenuhi kebutuhan performa.
  - Skalabilitas (4): Kapasitas aplikasi dapat disesuaikan dengan pengelolaan infrastruktur yang lebih sederhana.

- *ALT 3 - Container/Kubernetes:*
  - TCO (3): Membutuhkan biaya cluster, worker node, load balancer, dan komponen pendukung lainnya.
  - Operasional (1): Pengelolaan cluster, node, deployment, jaringan, scaling, dan troubleshooting membutuhkan keahlian tinggi.
  - Keamanan (4): Mendukung isolasi workload dan kebijakan keamanan, tetapi konfigurasi cluster harus dilakukan dengan benar.
  - Ketersediaan (4): Mendukung replikasi dan pemulihan pod, tetapi node, control plane, dan database tetap perlu dikelola.
  - Kinerja (4): Resource pod dan jumlah replika dapat diatur sesuai kebutuhan performa.
  - Skalabilitas (5): Mendukung penambahan replika pod dan node untuk menyesuaikan perubahan beban kerja.

- *ALT 4 - Serverless:*
  - TCO (4): Tidak memerlukan server aplikasi yang selalu aktif, tetapi biaya mengikuti volume request, durasi eksekusi, dan layanan database.
  - Operasional (3): Pengelolaan server berkurang, tetapi fungsi, integrasi, monitoring, dan troubleshooting tetap harus dikelola.
  - Keamanan (4): Mendukung pengelolaan identitas dan hak akses, tetapi izin fungsi serta akses database tetap harus diamankan.
  - Ketersediaan (4): Infrastruktur eksekusi dikelola provider, tetapi database dan layanan eksternal tetap memengaruhi ketersediaan.
  - Kinerja (3): Cold start dan pengelolaan koneksi database dapat memengaruhi latency.
  - Skalabilitas (5): Kapasitas eksekusi dapat mengikuti jumlah permintaan secara otomatis.

*Pemenang matriks keputusan adalah ALT 2 - PaaS dengan nilai 4,25*, lebih tinggi daripada ALT 1 sebesar 3,35, ALT 3 sebesar 3,00, dan ALT 4 sebesar 3,70.

## 5. Uji kepekaan

Bobot TCO digeser sebesar ±10 poin, dengan mengimbangi perubahan tersebut melalui penyesuaian bobot operasional dan keamanan masing-masing sebesar 5 poin agar total bobot tetap 100. Pada kenaikan TCO dari 30 menjadi 40, PaaS tetap menang dengan nilai 4,20. Pada penurunan TCO dari 30 menjadi 20, PaaS juga tetap menang dengan nilai 4,30.

Pemenang mulai berubah pada pergeseran TCO sebesar 31 poin. Pada pergeseran 30 poin (TCO 60, operasional 10, keamanan 5), VM/IaaS dan PaaS memperoleh nilai seri sebesar 4,10. Pada pergeseran 31 poin (TCO 61, operasional 9,5, keamanan 4,5), VM/IaaS menjadi pemenang dengan nilai 4,125, sedangkan PaaS memperoleh 4,095.

Artinya, keputusan memilih PaaS tetap stabil terhadap perubahan bobot ±10 poin, tetapi dapat berubah apabila prioritas biaya meningkat secara ekstrem.

## 6. Keputusan

- *Alternatif:* ALT 2 - PaaS (nilai 4,25).

  Tiga alasan utama:
  1. Memperoleh nilai tertinggi dalam matriks keputusan, yaitu 4,25, dibandingkan VM/IaaS 3,35, Container/Kubernetes 3,00, dan Serverless 3,70.
  2. Memiliki skor operasional dan pemeliharaan 5 sehingga paling sesuai untuk organisasi yang hanya memiliki satu operator dan anggaran terbatas.
  3. Memberikan keseimbangan pada keamanan, ketersediaan, kinerja, dan skalabilitas dengan skor masing-masing 4, sesuai kebutuhan pelayanan sekitar 4.000 warga.

- *Model deployment:* Public Cloud, yaitu menggunakan infrastruktur cloud publik yang dikelola oleh penyedia layanan cloud.

- *Provider & region:* Amazon Web Services (AWS), menggunakan AWS Elastic Beanstalk sebagai layanan utama PaaS, dengan region Asia Pacific (Jakarta), kode region: ap-southeast-3. Layanan pendukung meliputi Amazon RDS PostgreSQL, Amazon S3, dan Application Load Balancer. Seluruh komponen yang memproses atau menyimpan data harus ditempatkan di Indonesia. Region Jakarta AWS merupakan region opt-in sehingga harus diaktifkan pada akun sebelum deployment.

- *Risiko lock-in & exit plan:*

  Risiko utama adalah ketergantungan terhadap AWS Elastic Beanstalk dan integrasi layanan AWS seperti IAM, RDS, S3, Application Load Balancer, dan CloudWatch. Ketergantungan tersebut dapat meningkatkan biaya dan kesulitan migrasi apabila sistem harus berpindah provider.

  Exit plan:
  1. Menyimpan source code, konfigurasi deployment, dan pipeline pada repository yang dikuasai organisasi.
  2. Menggunakan artefak aplikasi portabel, seperti container image standar, agar aplikasi tidak bergantung sepenuhnya pada layanan proprietary.
  3. Mempertahankan penggunaan PostgreSQL standar serta menyediakan backup database yang dapat diekspor dan dipulihkan.
  4. Menyediakan ekspor file dan objek penyimpanan dalam format standar.
  5. Mendokumentasikan konfigurasi infrastruktur dan prosedur migrasi.
  6. Melakukan pengujian pemulihan backup dan simulasi migrasi ke provider lain yang memenuhi ketentuan lokasi data Indonesia.

- *Ditinjau ulang bila:*
  1. Jumlah pengguna meningkat sekitar 10 kali lipat, misalnya dari 4.000 menjadi 40.000 warga.
  2. Jumlah permohonan meningkat secara berkelanjutan dari sekitar 30 menjadi 300 permohonan per hari.
  3. Anggaran berubah atau biaya operasional aktual melampaui anggaran yang disetujui.
  4. Target uptime 99,9% atau latency p95 di bawah 2 detik tidak tercapai secara berkelanjutan.
  5. Terdapat perubahan regulasi, kebutuhan keamanan, atau persyaratan lokasi penyimpanan data.
  6. Prioritas TCO meningkat mendekati titik impas C.5, yaitu pergeseran bobot sebesar 30 poin, karena pada kondisi tersebut PaaS dan VM/IaaS memperoleh nilai yang sama.