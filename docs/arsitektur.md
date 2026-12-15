
# Arsitektur Sistem Informasi Desa

Sistem Informasi Desa merupakan aplikasi layanan publik berbasis web yang digunakan oleh Pemerintah Desa untuk melayani sekitar 4.000 warga. Pengguna sistem terdiri atas warga sebagai penerima layanan dan satu operator desa sebagai pengelola administrasi. Sistem menyediakan profil desa, informasi dan pengumuman, permohonan surat secara daring seperti surat domisili, surat keterangan usaha, dan SKTM, pelacakan status permohonan, serta pengelolaan data kependudukan sederhana berupa NIK dan KK. Beban normal diperkirakan sekitar 30 permohonan surat per hari dan dapat meningkat hingga sekitar 90 permohonan per hari pada periode pendaftaran sekolah dan penyaluran bantuan sosial berdasarkan asumsi rasio puncak 3:1. Rancangan memperhatikan keterbatasan anggaran, jumlah operator yang hanya satu orang, serta kondisi internet kantor desa yang terkadang lambat.

**Dokumen terkait:**
- [Kebutuhan Sistem](kebutuhan.md)
- [Keputusan Arsitektur](keputusan.md)
- [Architecture Decision Records](adr/)

## D.1 Diagram Konteks, Level 1

Diagram berikut menggambarkan batas Sistem Informasi Desa serta hubungan interaksi antara dua aktor utama, yaitu warga dan operator desa. Diagram memperlihatkan pertukaran informasi antara pengguna dan sistem berdasarkan fungsi pelayanan desa, tanpa menampilkan teknologi implementasi.

```mermaid
%%{init: {"flowchart": {"htmlLabels": true, "padding": 35, "wrappingWidth": 260, "nodeSpacing": 90, "rankSpacing": 120, "useMaxWidth": true}}}%%
flowchart LR
    warga["WARGA<br/>Melihat profil, informasi,<br/>dan pengumuman desa<br/>Mengajukan permohonan surat<br/>Melacak status permohonan sendiri"]

    operator["OPERATOR DESA<br/>Mengelola informasi desa<br/>Memperbarui data NIK dan KK<br/>Memeriksa permohonan<br/>Memproses surat"]

    sistem["SISTEM INFORMASI DESA<br/>Menyediakan informasi dan pengumuman<br/>Menerima permohonan surat<br/>Menampilkan status permohonan<br/>Mendukung administrasi<br/>kependudukan sederhana"]

    warga -- "Permintaan informasi<br/>dan pengajuan surat" --> sistem

    sistem -- "Informasi, pengumuman,<br/>dan status permohonan sendiri" --> warga

    operator -- "Pembaruan informasi,<br/>data kependudukan,<br/>dan pemrosesan surat" --> sistem

    sistem -- "Daftar permohonan,<br/>data administrasi,<br/>dan status pelayanan" --> operator

    classDef aktor fill:#EEF0F8,stroke:#8A8FA0,color:#111
    classDef kita fill:#0B1250,stroke:#0B1250,color:#fff

    class warga,operator aktor
    class sistem kita
```

**Penjelasan diagram:**

1. **Warga:** Mengakses profil, informasi, dan pengumuman desa, mengajukan permohonan surat secara daring, seperti surat domisili, surat keterangan usaha, dan SKTM, serta memeriksa perkembangan dan status permohonan miliknya.

2. **Operator Desa:** Mengelola informasi dan pengumuman desa, memasukkan serta memperbarui data kependudukan sederhana berupa NIK dan KK, memeriksa permohonan warga, serta memproses surat yang diajukan.

3. **Sistem Informasi Desa:** Menyediakan informasi dan pengumuman desa, menerima permohonan surat secara daring, menampilkan status permohonan kepada warga yang bersangkutan, serta mendukung pengelolaan administrasi kependudukan sederhana oleh operator desa.

Pada ruang lingkup rancangan ini belum ditetapkan integrasi otomatis dengan sistem eksternal pihak ketiga. Oleh karena itu, diagram hanya menampilkan warga dan operator desa sebagai aktor eksternal serta Sistem Informasi Desa sebagai sistem utama. Layanan seperti payment gateway dan WhatsApp Gateway tidak ditambahkan karena bukan bagian dari kebutuhan kasus yang telah ditetapkan. Data NIK dan KK merupakan data pribadi yang aksesnya dibatasi kepada operator atau pihak yang berwenang sesuai tugasnya. Masyarakat hanya dapat mengakses informasi umum, pengumuman, dan status permohonan miliknya. Seluruh dokumen dan lingkungan praktikum menggunakan data contoh, bukan data pribadi warga yang sebenarnya.


## D.2 Diagram Container, Level 2

Diagram berikut menggambarkan struktur container Sistem Informasi Desa berdasarkan alternatif ALT 2 - PaaS yang telah dipilih pada dokumen keputusan arsitektur. Rancangan menggunakan AWS Elastic Beanstalk untuk menjalankan aplikasi web berbasis PHP dalam Docker container, Amazon RDS for PostgreSQL sebagai layanan database terkelola, serta Amazon S3 sebagai rencana penyimpanan berkas digital. Seluruh komponen layanan produksi direncanakan berada pada AWS Public Cloud region Asia Pacific (Jakarta), dengan kode region `ap-southeast-3`.

Diagram memperlihatkan hubungan antara pengguna, layanan aplikasi, database, dan object storage beserta protokol komunikasi yang digunakan. Pada rancangan ini, koneksi HTTPS dari pengguna diakhiri pada Application Load Balancer (TLS termination), kemudian permintaan diteruskan ke aplikasi melalui HTTP pada jaringan internal AWS.

```mermaid
%%{init: {"flowchart": {"htmlLabels": true, "padding": 30, "wrappingWidth": 240, "nodeSpacing": 75, "rankSpacing": 110, "useMaxWidth": true}}}%%
flowchart LR
    pengguna["WARGA DAN OPERATOR DESA<br/>Browser web"]

    subgraph aws["AWS PUBLIC CLOUD<br/>Region: Asia Pacific (Jakarta)<br/>ap-southeast-3"]
        direction LR

        alb["Application Load Balancer<br/>AWS Elastic Load Balancing"]

        web["Aplikasi Web Sistem Informasi Desa<br/>PHP · Docker container<br/>AWS Elastic Beanstalk"]

        db[("Database<br/>Amazon RDS for PostgreSQL<br/>Layanan terkelola")]

        file[("Object Storage<br/>Amazon S3<br/>Rencana implementasi")]

        alb -- "HTTP · TCP 80<br/>Target Group (jaringan internal VPC)" --> web

        web -- "PostgreSQL over TLS<br/>TCP 5432" --> db

        web -- "HTTPS · Amazon S3 API<br/>TCP 443" --> file
    end

    pengguna -- "HTTPS<br/>TCP 443" --> alb

    classDef aktor fill:#EEF0F8,stroke:#8A8FA0,color:#111

    class pengguna aktor
```

**Penjelasan diagram:**

1. **Warga dan Operator Desa:** Mengakses Sistem Informasi Desa melalui browser menggunakan protokol HTTPS pada TCP port 443. Warga menggunakan layanan profil desa, informasi, pengumuman, dan permohonan surat secara daring. Operator menggunakan sistem untuk mengelola informasi desa, data kependudukan, serta memeriksa dan memproses permohonan administrasi.

2. **AWS Application Load Balancer (ALB):** Menerima permintaan HTTPS dari pengguna melalui port 443. Pada rancangan ini, ALB melakukan TLS termination, yaitu mengakhiri koneksi HTTPS dari pengguna, kemudian meneruskan permintaan ke aplikasi melalui target group menggunakan protokol HTTP pada TCP port 80 di jaringan internal VPC.

3. **Aplikasi Web - AWS Elastic Beanstalk:** Menjalankan aplikasi Sistem Informasi Desa berbasis PHP dalam Docker container. AWS Elastic Beanstalk digunakan sebagai platform pengelolaan dan deployment aplikasi. Komponen ini menangani permintaan pengguna, penyajian informasi desa, pengajuan surat, pelacakan status permohonan, serta komunikasi dengan database dan object storage.

4. **Database - Amazon RDS for PostgreSQL:** Merupakan layanan database relasional terkelola yang digunakan untuk menyimpan data aplikasi, informasi kependudukan sederhana, data permohonan surat, dan status pelayanan. Database dikelola oleh AWS dan diakses oleh aplikasi menggunakan protokol PostgreSQL melalui koneksi terenkripsi SSL/TLS pada TCP port 5432. Akses database dibatasi untuk lingkungan aplikasi yang berwenang.

5. **Object Storage - Amazon S3:** Direncanakan sebagai layanan penyimpanan berkas digital dan dokumen unggahan. Aplikasi berkomunikasi dengan layanan ini melalui Amazon S3 API menggunakan HTTPS pada TCP port 443. Komponen ini merupakan rencana pengembangan arsitektur dan belum dinyatakan sebagai fitur yang sudah diterapkan pada aplikasi praktikum.

**Keterangan rancangan:**

- Istilah container pada diagram ini mengikuti model C4, yaitu unit aplikasi atau layanan yang memiliki tanggung jawab tertentu. Istilah tersebut tidak berarti seluruh komponen harus berjalan dalam Docker container. Aplikasi PHP menggunakan Docker container, sedangkan Amazon RDS dan Amazon S3 merupakan layanan cloud terkelola.
- TLS termination ditetapkan pada ALB. Oleh karena itu, komunikasi dari ALB menuju aplikasi menggunakan HTTP pada jaringan internal VPC.
- Seluruh layanan produksi yang memproses atau menyimpan data direncanakan menggunakan region Jakarta (`ap-southeast-3`), termasuk aplikasi, database, dan bucket Amazon S3.
- Integrasi dengan layanan eksternal seperti WhatsApp Gateway dan payment gateway tidak ditambahkan karena belum termasuk dalam kebutuhan Sistem Informasi Desa yang telah ditetapkan.
- Komponen Amazon S3 tetap ditampilkan sebagai rencana implementasi agar rancangan arsitektur mencakup kebutuhan penyimpanan dokumen pada pengembangan berikutnya.
