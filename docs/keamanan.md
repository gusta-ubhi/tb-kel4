# Evaluasi keamanan · Kelompok 4 · 2026-12-28 (P12)

Alat: Trivy 0.76.0, Composer 2.10.3, PHPStan 2.3.1, Semgrep 1.182.1

## 1. Ringkasan

Evaluasi keamanan Kelompok 4 menghasilkan 11 temuan unik yang terdiri atas 7 tingkat Sedang dan 4 tingkat Rendah. Pemindaian Trivy menemukan 5 CRITICAL dan 168 HIGH yang belum memiliki versi perbaikan pada saat pemeriksaan. Composer audit dan PHPStan menghasilkan 0 temuan, sedangkan Semgrep menemukan 4 masalah konfigurasi pada manifest aplikasi. Skor kepatuhan konfigurasi mencapai 70% dari target minimal 90%. Prioritas perbaikan P13 meliputi pembatasan akses berkas, perlindungan branch main, aktivasi 2FA, dan penyembunyian informasi versi server.

## 2. Temuan (Tabel 7)

| ID | Gejala | Bukti | Penyebab · dampak | Tingkat |
|---|---|---|---|---|
| T-01 | Empat berkas di luar aplikasi dapat diakses publik, yaitu `vendor/composer/installed.json`, `composer.lock`, `Dockerfile`, dan `.github/workflows/ci.yml`. | A.2, pengujian localhost dan Railway menghasilkan 4 × HTTP 200. | Repo dan vendor disalin ke web root sehingga informasi paket dan konfigurasi dapat terbaca. | Sedang (K3 × D2 = 6) |
| T-02 | Header `Server` menampilkan Apache/2.4.72 (Debian) dan `X-Powered-By` menampilkan PHP/8.4.29. | A.3 butir 4, `curl -sI`. | Konfigurasi Apache dan PHP menampilkan versi sehingga memudahkan identifikasi celah. | Sedang (K3 × D1 = 3) |
| T-03 | Image memuat 5 CRITICAL dan 168 HIGH tanpa versi perbaikan. | B.2 Trivy 0.76.0, `--ignore-unfixed` menghasilkan 0 temuan. | Paket Debian pada base image membawa kerentanan ke aplikasi jika komponen digunakan. | Sedang (K2 × D3 = 6), dipantau. |
| T-04 | Password latihan tertulis di `docker-compose.yml`, `stack.yml`, dan `k8s/app.yaml`. | D.3 aturan tambahan, 6 temuan nyata. | Password latihan dapat dibaca di repo dengan dampak terbatas pada lingkungan lab. | Sedang (K3 × D1 = 3), terima risiko khusus lab. |
| T-05 | Proses induk Apache berjalan sebagai root dan manifest tanpa pembatasan `securityContext`. | A.3 butir 5, C.4 Semgrep 4 temuan pada `k8s/app.yaml`. | Tanpa pembatasan pengguna root, eksploitasi berisiko memberikan akses root di kontainer. | Rendah (K1 × D2 = 2) |
| T-06 | Bucket belum mencatat akses objek. | D.1 Trivy config, AWS-0089 (LOW). | Log akses belum aktif sehingga aktivitas objek sulit ditelusuri. | Rendah (K1 × D2 = 2) |
| T-07 | Versioning bucket belum aktif. | D.1 Trivy config, AWS-0090 (MEDIUM). | Data uji yang terhapus atau tertimpa sulit dipulihkan tanpa riwayat versi. | Rendah (K2 × D1 = 2) |
| T-08 | Bucket belum menggunakan customer managed key (CMK). | D.1 Trivy config, AWS-0132 (HIGH). | LocalStack belum menggunakan SSE-KMS dengan CMK sehingga kunci belum dikelola secara mandiri. | Rendah (K1 × D1 = 1), terima risiko khusus lab. |
| T-09 | Ketersediaan layanan selama 30 hari belum terverifikasi. | P11 Tabel 7, availability 100% selama 55 menit 32 detik. | Durasi pengamatan belum cukup untuk membuktikan ketersediaan bulanan. | Sedang (K2 × D2 = 4) |
| T-10 | Ruleset main aktif, tetapi `Require status checks to pass` belum diaktifkan. | A.3 butir 10, GitHub Rulesets `lindungi-main`. | Kelulusan CI belum diwajibkan sehingga PR yang gagal tes atau scan berisiko ikut di-merge. | Sedang (K2 × D3 = 6) |
| T-11 | Railway dan Neon masing-masing memiliki 1 admin dengan 2FA belum aktif. | A.3 butir 17, halaman People Railway dan Neon. | Tanpa 2FA, kebocoran password admin mengancam keamanan deployment dan database produksi. | Sedang (K2 × D3 = 6) |

## 3. Temuan per tingkat (Tabel 8)

<table>
<thead>
<tr>
<th>Sumber</th>
<th>CRITICAL</th>
<th>HIGH</th>
<th>MEDIUM</th>
<th>LOW</th>
<th>Tingkat gabungan (Tinggi / Sedang / Rendah)</th>
</tr>
</thead>
<tbody>
<tr>
<td>Trivy image (B.2)</td>
<td>5</td>
<td>168</td>
<td>—</td>
<td>—</td>
<td rowspan="5">Tinggi: 0<br>Sedang: 7<br>Rendah: 4<br><br>Total: 11 temuan unik (T-01 hingga T-11)</td>
</tr>
<tr>
<td>Trivy config (D.1)</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>Secret (D.2–D.3)</td>
<td>0</td>
<td>6</td>
<td>0</td>
<td>0</td>
</tr>
<tr>
<td>Composer audit, PHPStan, Semgrep (C)</td>
<td colspan="4">Composer audit 0, PHPStan 0, Semgrep 4 pada k8s/app.yaml.</td>
</tr>
<tr>
<td>Checklist (A, butir gagal)</td>
<td colspan="4">6 butir gagal (1, 4, 5, 10, 17, dan 20).</td>
</tr>
</tbody>
</table>

Tanda — menunjukkan tingkat yang tidak dipindai. Semgrep menghasilkan 12 temuan, terdiri atas 4 temuan pada manifest aplikasi dan 8 temuan pada manifest contoh latihan.

## 4. Skor kepatuhan: 14 dari 20 = 70%; butir gagal: 1, 4, 5, 10, 17, 20

- Lulus: butir 2, 3, 6, 7, 8, 9, 11, 12, 13, 14, 15, 16, 18, dan 19.
- Skor: 14 ÷ 20 = 0,70 = 70%.
- Target: 0,90 × 20 = minimal 18 butir lulus.
- Kurang: 18 − 14 = 4 butir.

## 5. Target vs hasil (Tabel 9)

| Metrik | Target | Hasil | Selisih | Status | Sumber |
|---|---|---|---|---|---|
| CVE CRITICAL di image | 0 | 5 CRITICAL tanpa versi perbaikan, dipantau. | +5 | Belum tercapai | Trivy 0.76.0 (B.2) |
| CVE HIGH di image | Ada rencana | 168 HIGH tanpa versi perbaikan. Pantau advisori, perbarui digest saat perbaikan tersedia, lalu scan ulang. | Rencana tersedia | Tercapai (rencana) | Trivy 0.76.0 (B.2–B.4) |
| Kepatuhan konfigurasi | ≥ 90% | 70% (14 dari 20 butir lulus). | −20 poin persentase | Belum tercapai | Tabel 2, G.3 |
| Port DB terbuka ke internet | 0 | 0 port DB terbuka pada pemeriksaan Compose. | 0 | Tercapai | A.3 butir 11 |
| Akun dengan MFA | 100% | 4 dari 6 akun (66,7%). GitHub 4/4, Railway 0/1, Neon 0/1. | −33,3 poin persentase | Belum tercapai | Butir 16–17 |
| Secret di repo | 0 | 0 temuan aturan bawaan dan 6 temuan password latihan yang diterima khusus lab. | 0 aturan bawaan, +6 aturan tambahan | Tercapai dengan catatan | Trivy fs (D.2–D.3) |
| Dependensi rentan | 0 | 0 advisori pada dependensi aktual. | 0 | Tercapai | Composer audit (C.1) |
| Waktu perbaikan | CRITICAL ≤ 3 hari, HIGH ≤ 14 hari | Belum tersedia versi perbaikan saat pemindaian dan belum ada PR perbaikan CVE terkait. | — | Belum terukur | Tanggal temuan → PR perbaikan |

## 6. Risiko yang diterima

| Temuan | Keputusan | Alternatif ditolak | Akibat yang diterima | Ditinjau ulang |
|---|---|---|---|---|
| T-04 — `docker-compose.yml` baris 9, password dalam URL database | Terima risiko khusus lab. | Memindahkan URL database ke konfigurasi environment di luar repo pada P12. | Password latihan dapat dibaca oleh pengguna repo. | P13 atau sebelum penggunaan di luar lab. |
| T-04 — `docker-compose.yml` baris 16, password PostgreSQL | Terima risiko khusus lab. | Memindahkan password ke `.env` yang diabaikan Git pada P12. | Password latihan terlihat dalam konfigurasi Compose. | P13 atau sebelum penggunaan di luar lab. |
| T-04 — `stack.yml` baris 7, password dalam URL database | Terima risiko khusus lab. | Menggunakan referensi secret untuk koneksi database pada P12. | Password latihan tetap terlihat dalam konfigurasi stack. | P13 atau sebelum penggunaan produksi. |
| T-04 — `stack.yml` baris 16, password PostgreSQL | Terima risiko khusus lab. | Menggunakan Docker Secret pada P12. | Password latihan dapat diketahui pembaca repo. | P13 atau sebelum penggunaan produksi. |
| T-04 — `k8s/app.yaml` baris 21, password PostgreSQL | Terima risiko khusus lab. | Menggunakan Kubernetes Secret yang dibuat di luar repo pada P12. | Password latihan terlihat dalam manifest Kubernetes. | P13 atau sebelum penggunaan produksi. |
| T-04 — `k8s/app.yaml` baris 52, password dalam URL database | Terima risiko khusus lab. | Menggunakan `secretKeyRef` untuk URL database pada P12. | Password latihan tetap terbaca dalam manifest. | P13 atau sebelum penggunaan produksi. |
| T-08 — AWS-0132, bucket belum menggunakan CMK | Terima risiko khusus lingkungan pengembangan LocalStack dengan data uji. | Menerapkan SSE-KMS dengan customer managed key pada lingkungan latihan. | Pengelolaan dan kontrol akses kunci secara mandiri belum tersedia. | P14 atau sebelum penyimpanan data produksi. |

Password latihan hanya digunakan pada lingkungan praktikum dan tidak digunakan untuk database produksi. Database produksi menggunakan password acak dari Neon yang disimpan melalui Railway Variables.

Komentar contoh koneksi pada `index.php` baris 7 dan dua temuan tambahan pada direktori `vendor` dalam pemeriksaan Febi dikategorikan sebagai alarm palsu.

Temuan T-03 dipantau hingga versi perbaikan tersedia. Temuan AWS-0089 dan AWS-0090 diputuskan untuk diperbaiki sesuai hasil Tabel 5.

## 7. Prioritas untuk P13 (Tabel 11)

| No | ID temuan | Kuadran | Jenis optimasi P13 | Rencana perbaikan | Ukuran sebelum (alat · angka) | Target | NIM |
|---|---|---|---|---|---|---|---|
| 1 | T-01 | Kerjakan dulu | hardening | Tambahkan `.htaccess` (A.2). | Loop A.2: 4 × 200 | 4 × 403 | 24161562009 |
| 2 | T-10 | Kerjakan dulu | hardening | Wajibkan check `build-test-deploy` pada ruleset main. | GitHub Rulesets A.3: 0 check wajib | 1 check wajib | 24161562010 |
| 3 | T-11 | Kerjakan dulu | hardening | Aktifkan 2FA admin Railway dan Neon. | People A.3: 0/2 akun admin dengan 2FA | 2/2 akun admin dengan 2FA | 24161562012 |
| 4 | T-02 | Kalau sempat | hardening | Hilangkan nomor versi dari header Apache dan PHP. | A.3 `curl -sI`: 2 header menampilkan versi | 0 header menampilkan versi | 24161562007 |
