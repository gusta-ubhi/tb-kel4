# 0001 · Memilih Model PaaS untuk Sistem Informasi Desa

Status: Diusulkan · Tanggal: 2026-12-16

## Konteks

Sistem Informasi Desa merupakan aplikasi layanan publik berbasis web yang digunakan untuk melayani sekitar 4.000 warga. Beban normal sistem diperkirakan mencapai 30 permohonan surat per hari dan meningkat hingga sekitar 90 permohonan per hari pada periode pendaftaran sekolah dan penyaluran bantuan sosial.

Sistem mengelola data kependudukan sederhana berupa NIK dan KK, dengan keterbatasan anggaran serta hanya satu operator desa. Hasil pengujian P8 menunjukkan 90,89 RPS, latency p95 sebesar 318 ms, CPU aplikasi sebesar 52,16%, dan CPU database sebesar 80,14%. Kondisi tersebut menunjukkan bahwa optimalisasi database dan kemudahan pengelolaan infrastruktur perlu diperhatikan.

Sebagai PSE Lingkup Publik, sistem juga harus memperhatikan ketentuan lokasi pengelolaan dan penyimpanan data elektronik di Indonesia berdasarkan PP No. 71 Tahun 2019.

## Keputusan

Kami memilih ALT 2 - PaaS dengan model deployment Public Cloud menggunakan AWS Elastic Beanstalk sebagai platform aplikasi, Amazon RDS for PostgreSQL sebagai database terkelola, Application Load Balancer sebagai pengatur lalu lintas, dan Amazon S3 sebagai rencana penyimpanan berkas.

ALT 2 memperoleh nilai tertinggi sebesar 4,25 berdasarkan matriks keputusan C.4. Provider yang dipilih adalah AWS dengan region Asia Pacific (Jakarta), yaitu ap-southeast-3.

## Alternatif yang ditolak

- ALT 1 - VM/IaaS (skor matriks: 3,35): Ditolak karena membutuhkan pengelolaan sistem operasi, patching, runtime, backup, dan pemeliharaan infrastruktur secara mandiri.

- ALT 3 - Container/Kubernetes (skor matriks: 3,00): Ditolak karena pengelolaan cluster, worker node, deployment, jaringan, dan scaling terlalu kompleks untuk organisasi yang hanya memiliki satu operator.

- ALT 4 - Serverless (skor matriks: 3,70): Ditolak karena pengelolaan fungsi, integrasi, koneksi database, dan potensi cold start dapat menambah kompleksitas operasional serta risiko latency.

## Konsekuensi

- (+) Mengurangi beban pemeliharaan infrastruktur dan mempermudah deployment aplikasi bagi satu operator desa.
- (+) Menyediakan database terkelola dan dukungan penyesuaian kapasitas aplikasi.
- (+) Memberikan keseimbangan antara biaya, operasional, keamanan, ketersediaan, kinerja, dan skalabilitas.
- (-) Menimbulkan risiko ketergantungan terhadap layanan AWS, termasuk Elastic Beanstalk, RDS, S3, ALB, dan IAM.
- (-) Biaya layanan terkelola dapat lebih tinggi dibandingkan VM sederhana.
- (-) Memerlukan strategi portabilitas aplikasi, backup PostgreSQL, ekspor berkas, dokumentasi infrastruktur, serta pengujian pemulihan dan migrasi.

Hasil uji kepekaan C.5 menunjukkan bahwa PaaS tetap menjadi pilihan terbaik pada perubahan bobot TCO sebesar ±10 poin. Pada kenaikan bobot TCO sebesar 30 poin, PaaS dan VM/IaaS memperoleh nilai seri sebesar 4,10. Pada kenaikan 31 poin, VM/IaaS menjadi pemenang dengan nilai 4,125, sedangkan PaaS memperoleh 4,095.