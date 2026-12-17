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

## D.2 Tabel 2. Hasil Uji Fungsional

Pengujian F-01 sampai F-06 dilakukan terhadap aplikasi produksi di Railway. Pengujian F-07 dilakukan pada Docker Compose lokal di GitHub Codespaces.

| ID | Langkah | Diharapkan | Aktual | Status |
|---|---|---|---|---|
| F-01 | Buka halaman utama | 200, judul tampil | 200, judul tampil | Lulus |
| F-02 | Simpan nama "Ani" | 302, Ani muncul di daftar | 302, Ani muncul di daftar | Lulus |
| F-03 | Simpan nama kosong (curl) | ditolak, 400 | ditolak, 400 | Lulus |
| F-04 | Kirim `nama[]=x` (curl) | ditolak, 400 | 500 → 400 setelah perbaikan | Gagal; lulus setelah PR #17 |
| F-05 | Buka `/tidak-ada` | 404 | 404 | Lulus |
| F-06 | `/health` saat DB normal | 200, db ok | 200, db ok | Lulus |
| F-07 | `/health` saat DB mati (lokal) | 503, tanpa detail rahasia | 503, db gagal, tanpa detail rahasia | Lulus |

Hasil pengujian awal menunjukkan 6 dari 7 kasus uji lulus. Kasus F-04 gagal karena menghasilkan HTTP 500, sedangkan hasil yang diharapkan adalah HTTP 400. Temuan tersebut diperbaiki pada bagian D.3.

## D.3 Temuan F-04 dan Perbaikannya

Pengujian input `nama[]=x` menghasilkan HTTP 500, sedangkan hasil yang diharapkan adalah HTTP 400.

Penyebab kegagalan adalah fungsi `trim()` menerima input bertipe array sehingga terjadi PHP Fatal Error (TypeError) pada `index.php` baris 40.

Perbaikan dilakukan melalui branch `fix/f04-tipe-nama` dengan menambahkan validasi tipe data menggunakan `is_string()` sebelum menjalankan `trim()`.

```php
$nama = $_POST["nama"] ?? "";
$nama = is_string($nama) ? trim($nama) : "";  // F-04: array ditolak
```

PR perbaikan: [PR #17](https://github.com/gusta-ubhi/tb-kel4/pull/17).

Commit perbaikan: `d868979`.

Commit merge: `95d1fee`.

Setelah PR di-merge dan aplikasi ter-deploy ke Railway, pengujian ulang menghasilkan:

- `nama[]=x` → HTTP 400.
- `nama=` → HTTP 400.
- `nama=Budi` → HTTP 302.

F-04 dinyatakan lulus setelah perbaikan. Berdasarkan gabungan hasil pengujian awal dan pengujian ulang tersebut, 7 dari 7 kasus uji memenuhi hasil yang diharapkan.

## E.3 Tabel 3. Hasil Load Test

Pengujian menggunakan k6 pada jaringan Docker Compose lokal di GitHub Codespaces dengan target `http://app:8080`.

Smoke test menggunakan 1 VU selama 30 detik, sedangkan load test menggunakan 25, 50, dan 100 VU masing-masing selama 1 menit dengan jeda 1 detik antarpermintaan per VU.

| VU | Rata-rata (ms) | p95 (ms) | Throughput (req/s) | Error rate (%) | THRESHOLDS |
|---|---:|---:|---:|---:|---|
| 1 (smoke) | 14,89 | 19,24 | 0,98 | 0,00 | ✓ |
| 25 | 62,50 | 48,09 | 23,34 | 0,00 | ✓ |
| 50 | 90,60 | 105,31 | 45,37 | 0,00 | ✓ |
| 100 | 286,25 | 444,70 | 76,95 | 0,00 | ✓ |

Seluruh pengujian memenuhi thresholds p95 < 2.000 ms dan error rate < 1%.

Skrip pengujian `tests/k6/uji.js` telah di-merge melalui [PR #18](https://github.com/gusta-ubhi/tb-kel4/pull/18).

Commit merge: `49133b8`.

## E.4 Membaca Hasil dan Titik Lutut

### Pemeriksaan THRESHOLDS

Seluruh tingkat pengujian, yaitu 1, 25, 50, dan 100 VU, memenuhi kedua thresholds yang ditetapkan. Error rate pada seluruh tingkat pengujian adalah 0,00%.

### Pemeriksaan Kewajaran Throughput

Rumus perkiraan throughput:

req/s ≈ VU / (1 + rata-rata waktu respons dalam detik).

| VU | Throughput perkiraan (req/s) | Throughput aktual (req/s) |
|---|---:|---:|
| 1 | 0,99 | 0,98 |
| 25 | 23,53 | 23,34 |
| 50 | 45,85 | 45,37 |
| 100 | 77,75 | 76,95 |

Hasil throughput aktual mendekati hasil perhitungan, sehingga hasil pengujian dapat dinilai wajar.

### Analisis Titik Lutut

Nilai p95 meningkat dari 19,24 ms pada 1 VU menjadi 48,09 ms pada 25 VU, 105,31 ms pada 50 VU, dan 444,70 ms pada 100 VU.

Indikasi awal titik lutut terlihat pada rentang 50–100 VU karena peningkatan p95 sekitar 4,22 kali dan pertumbuhan throughput mulai melambat.

Namun, titik lutut belum terlihat sepenuhnya karena throughput masih meningkat dari 45,37 req/s menjadi 76,95 req/s dan error rate tetap 0,00%.

### Perbandingan Waktu Respons Maksimum dan p95

| VU | Waktu respons maksimum | p95 |
|---|---:|---:|
| 1 | 40,25 ms | 19,24 ms |
| 25 | 4,82 detik | 48,09 ms |
| 50 | 6,09 detik | 105,31 ms |
| 100 | 8,25 detik | 444,70 ms |

Pada 100 VU, waktu respons maksimum mencapai 8,25 detik, sedangkan p95 sebesar 444,70 ms. Hal ini menunjukkan bahwa sebagian kecil permintaan memiliki waktu respons jauh lebih lama daripada mayoritas permintaan.

Penyebab permintaan yang menunggu lebih lama perlu dianalisis lebih lanjut pada P11.

## F. Tabel 4. Availability dan Reliability

| Pengukuran | Hasil | Bukti |
|---|---|---|
| Lama monitor (jam) dan total cek | 0,926 jam; 11 cek (estimasi) | screenshot monitor |
| Cek berhasil / gagal → uptime (%) | 11 / 0 (estimasi) → 100% sementara | hitungan F.2 |
| Waktu pulih uji 1 / 2 / 3 (detik) | 43 / 26 / 32 | jam gangguan + jam 200 pertama |
| MTTR (detik) | 33,67 | hitungan |
| Deploy Railway: kode selain 200 (jumlah, jam) | 0; tidak ada jam gangguan terdeteksi | screenshot `pantau.sh` |

## F.1 Pasang Uptime Monitor

Monitoring menggunakan UptimeRobot dengan tipe HTTP/S terhadap endpoint:

`https://tb-kel4-production.up.railway.app/health`

Interval pemeriksaan ditetapkan setiap 5 menit dengan notifikasi melalui email.

## F.2 Hitung Uptime

Hasil pengamatan tanggal 17 Desember 2026:

- Lama monitoring: 55 menit 32 detik.
- Lama monitoring dalam jam: 0,926 jam.
- Interval pemeriksaan: 5 menit.
- Total cek: 11 cek (estimasi).
- Cek berhasil: 11 cek (estimasi).
- Cek gagal terdeteksi: 0.
- Uptime sementara: 100%.
- Downtime tercatat: 0 menit.
- Jumlah insiden: 0.

Perhitungan lama monitoring:

Lama monitoring = (55 × 60 + 32) / 3.600

Lama monitoring = 0,92556 jam ≈ 0,926 jam.

Perkiraan total cek:

Total cek ≈ 55,5333 / 5

Total cek ≈ 11,11 ≈ 11 cek.

Perhitungan uptime berdasarkan estimasi:

Uptime = (cek berhasil / total cek) × 100%

Uptime ≈ (11 / 11) × 100%

Uptime = 100%, sesuai persentase yang ditampilkan UptimeRobot.

Perkiraan downtime berdasarkan rumus modul:

Downtime ≤ jumlah cek gagal × 5 menit

Downtime teramati = 0 menit.

Jumlah cek merupakan estimasi berdasarkan durasi dan interval pemeriksaan karena dashboard tidak menampilkan jumlah cek secara langsung.

Pengamatan baru berlangsung selama 55 menit 32 detik, belum mencapai 24–48 jam sesuai ketentuan modul. Oleh karena itu, hasil uptime masih bersifat sementara dan belum membuktikan target uptime bulanan.

## F.3 Uji Pulih 3 Kali dan MTTR

Pengujian pemulihan database dilakukan pada Docker Compose lokal di GitHub Codespaces menggunakan skrip `pantau.sh`.

Terminal pertama menjalankan monitoring `/health`, sedangkan terminal kedua digunakan untuk menghentikan dan menjalankan kembali database.

| Uji | Mulai gangguan teramati | HTTP 200 pertama setelah pulih | Waktu pulih (detik) |
|---|---|---|---:|
| 1 | 04:58:52 | 04:59:35 | 43 |
| 2 | 05:00:11 | 05:00:37 | 26 |
| 3 | 05:01:36 | 05:02:08 | 32 |

Waktu dicatat berdasarkan jam terminal Codespaces.

Perhitungan waktu pulih:

- Uji 1: 04:59:35 − 04:58:52 = 43 detik.
- Uji 2: 05:00:37 − 05:00:11 = 26 detik.
- Uji 3: 05:02:08 − 05:01:36 = 32 detik.

Perhitungan MTTR:

MTTR = (43 + 26 + 32) / 3

MTTR = 101 / 3

MTTR = 33,67 detik.

Hasil MTTR memenuhi target < 5 menit atau 300 detik.

Waktu mulai gangguan diperkirakan berdasarkan HTTP 503 pertama. Durasi simulasi gangguan belum konsisten ±20 detik sebagaimana prosedur modul, sehingga keterbatasan tersebut dicatat dalam hasil pengujian.

### Uji Deployment Railway

Pengujian dilakukan menggunakan fitur Redeploy pada Railway terhadap image `ghcr.io/gusta-ubhi/tb-kel4:49133b8` sambil menjalankan:

```bash
URL=https://tb-kel4-production.up.railway.app bash pantau.sh
```

Hasil pengujian:

- Deployment berhasil dan berstatus ACTIVE.
- Durasi tahap Deploy: 12 detik.
- HTTP sebelum deployment: 200.
- HTTP selama deployment: 200.
- HTTP setelah deployment: 200.
- Jumlah kode selain HTTP 200 yang terdeteksi: 0.
- Jam gangguan: tidak ada yang terdeteksi.
- Downtime teramati: 0 detik.

Tidak ditemukan gangguan akses selama pemeriksaan sebelum, saat, dan setelah deployment. Gangguan yang lebih singkat daripada interval pemeriksaan mungkin tidak terdeteksi.

## G.1 Tabel 5. Target vs Hasil

| Kriteria | Target | Hasil | Status | Catatan |
|---|---|---|---|---|
| Fungsional | 7 dari 7 test case lulus | 6/7 awal; 7/7 setelah perbaikan | Lulus | F-04: 500 → 400 setelah PR #17. Hasil gabungan uji awal dan uji ulang F-04. |
| Response time p95 | < 2.000 ms pada 100 VU | 444,70 ms | Lulus | Pengujian k6 pada Docker Compose lokal. |
| Error rate | < 1% pada setiap tingkat VU | 0,00% | Lulus | Seluruh THRESHOLDS terpenuhi. |
| Uptime | ≥ 99,9% | 100% sementara | Belum | Pengamatan 55 menit 32 detik; belum mencapai 24–48 jam. |
| MTTR | < 5 menit (300 detik) | 33,67 detik | Lulus | Uji pulih: 43, 26, dan 32 detik. Durasi gangguan belum konsisten ±20 detik. |

Berdasarkan hasil pengujian, empat dari lima kriteria dinyatakan Lulus dan satu kriteria berstatus Belum. Nilai uptime sementara sebesar 100% telah memenuhi target persentase 99,9%, tetapi periode pengamatan belum memenuhi durasi yang ditetapkan.

## Tabel 6. Usulan SLO Awal

| Yang diukur (SLI) | Hasil P10 | Usulan SLO awal |
|---|---|---|
| Uptime `/health` per bulan | 100% sementara (55 menit 32 detik); belum terukur bulanan | ≥ 99,9% per bulan |
| p95 halaman utama pada 100 VU | 444,70 ms | < 2.000 ms pada 100 VU |
| Error rate saat load test | 0,00% | < 1% |

Usulan SLO awal mengacu pada target kebutuhan P09 dan kriteria kelulusan Tabel 1 sebagai bahan pembahasan pada P11.
