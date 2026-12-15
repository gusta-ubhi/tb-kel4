
# 0003 · Memilih AWS Region Jakarta untuk Sistem Informasi Desa

Status: Diusulkan · Tanggal: 2026-12-16

## Konteks

Sistem Informasi Desa merupakan aplikasi layanan publik yang digunakan oleh Pemerintah Desa untuk melayani sekitar 4.000 warga. Sistem mengelola data kependudukan sederhana berupa NIK dan KK, permohonan surat, informasi desa, serta status pelayanan.

Sistem termasuk PSE Lingkup Publik karena digunakan oleh instansi pemerintah untuk menyelenggarakan pelayanan publik. Berdasarkan PP No. 71 Tahun 2019 Pasal 20, PSE Lingkup Publik wajib melakukan pengelolaan, pemrosesan, dan/atau penyimpanan sistem serta data elektronik di Indonesia.

Selain itu, sistem mengelola data pribadi penduduk sehingga harus memperhatikan UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi. Lokasi pengelolaan dan penyimpanan data menjadi pertimbangan wajib dalam pemilihan provider dan region cloud.

Berdasarkan keputusan arsitektur C.6, ALT 2 - PaaS dipilih dengan AWS sebagai provider utama. AWS menyediakan region Asia Pacific (Jakarta) dengan kode region ap-southeast-3. Region tersebut merupakan region opt-in sehingga perlu diaktifkan pada akun AWS sebelum deployment.

Estimasi biaya ALT 2 pada dokumen keputusan menunjukkan AWS sebesar USD 163,24 per bulan untuk skenario 1.000 pengguna dan USD 353,70 untuk 10.000 pengguna. Estimasi Google Cloud sebagai alternatif provider masing-masing sebesar USD 345,47 dan USD 1.258,50 per bulan.

## Keputusan

Kami memilih Amazon Web Services (AWS) sebagai provider cloud dengan model deployment Public Cloud dan menggunakan region Asia Pacific (Jakarta), dengan kode region ap-southeast-3.

Seluruh komponen layanan yang memproses atau menyimpan data Sistem Informasi Desa harus ditempatkan pada region Indonesia. Komponen tersebut meliputi AWS Elastic Beanstalk, Amazon RDS for PostgreSQL, Amazon S3, Application Load Balancer, serta penyimpanan backup dan data pendukung lainnya.

Region Jakarta harus diaktifkan terlebih dahulu pada akun AWS sebelum deployment. Ketersediaan setiap layanan dan konfigurasi regional harus diperiksa sebelum implementasi.

Keputusan ini mengikuti hasil pemilihan provider dan region pada dokumen keputusan arsitektur C.6 serta ketentuan lokasi data PSE Lingkup Publik.

## Alternatif yang ditolak

- Google Cloud dengan layanan App Engine Standard, Cloud SQL for PostgreSQL, dan Cloud Storage: Tidak dipilih karena estimasi biaya ALT 2 lebih tinggi dibandingkan AWS, yaitu USD 345,47 dibandingkan USD 163,24 untuk 1.000 pengguna dan USD 1.258,50 dibandingkan USD 353,70 untuk 10.000 pengguna. Keduanya tetap harus memenuhi persyaratan lokasi data Indonesia.

- AWS region di luar Indonesia: Tidak dipilih karena tidak sesuai dengan ketentuan lokasi pengelolaan dan penyimpanan data elektronik PSE Lingkup Publik berdasarkan PP No. 71 Tahun 2019 Pasal 20.

- Infrastruktur cloud di luar provider terpilih: Tidak digunakan karena keputusan C.6 telah menetapkan AWS sebagai provider utama berdasarkan hasil evaluasi alternatif dan estimasi biaya.

## Konsekuensi

- (+) Memenuhi persyaratan lokasi pengelolaan dan penyimpanan data elektronik di Indonesia sesuai ketentuan PSE Lingkup Publik.
- (+) Mendukung perlindungan data pribadi penduduk melalui penempatan data pada region Indonesia.
- (+) Memanfaatkan layanan AWS yang telah ditetapkan pada keputusan arsitektur C.6.
- (+) Memberikan kepastian lokasi region untuk aplikasi, database, dan penyimpanan berkas.
- (+) Memiliki estimasi biaya ALT 2 yang lebih rendah dibandingkan alternatif Google Cloud pada dokumen keputusan.
- (-) Region Jakarta merupakan region opt-in sehingga perlu diaktifkan sebelum deployment.
- (-) Ketersediaan layanan AWS dapat berbeda pada setiap region sehingga perlu diverifikasi sebelum implementasi.
- (-) Penggunaan layanan AWS menimbulkan risiko ketergantungan terhadap provider dan layanan yang digunakan.
- (-) Penggunaan backup atau layanan tambahan pada region lain berpotensi menimbulkan persoalan kepatuhan lokasi data apabila tidak dikendalikan.
- (-) Biaya aktual dapat berubah berdasarkan penggunaan resource, penyimpanan, transfer data, dan kebutuhan kapasitas.

Seluruh konfigurasi region, lokasi backup, hak akses, enkripsi, serta pemantauan data harus didokumentasikan dan dievaluasi secara berkala agar tetap sesuai dengan kebutuhan sistem dan ketentuan yang berlaku.
