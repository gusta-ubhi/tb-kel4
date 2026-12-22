
# Postmortem (latihan): /health gagal, alert Normal setelah 3,60 menit
2026-12-23 · SEV-1 · status: draf · tanpa menyalahkan

## Ringkasan
Penghentian database menyebabkan /health mengembalikan HTTP 503
dan halaman utama mengembalikan HTTP 500. Layanan berhasil
dipulihkan setelah database dinyalakan kembali sesuai runbook.

## Dampak
2.867 dari 5.592 permintaan gagal (k6), dengan error rate 51,26%.
Durasi hingga alert Normal 3,60 menit, setara dengan estimasi
3,60 dari 43,2 menit error budget (8,33%).

## Linimasa (WIB)
- 01:56:04: database dihentikan oleh fasilitator.
- 01:56:30: alert Pending terlihat.
- 01:57:00: alert Firing terlihat.
- 01:57:00–01:58:24: rentang acuan triase SEV-1.
- 01:58:24: mitigasi sesuai runbook dengan menyalakan database.
- 01:59:40: alert kembali Normal dan /health telah terverifikasi 200.

## Akar masalah dan faktor pendukung
- Penghentian database menyebabkan kegagalan koneksi antara
  aplikasi dan database (SQLSTATE[08006]).
- Aplikasi bergantung pada ketersediaan database sehingga
  halaman utama menghasilkan HTTP 500 dan /health
  menghasilkan HTTP 503 ketika database tidak tersedia.

## Yang berjalan baik / kurang / beruntung
- Baik: alert berhasil mendeteksi gangguan dan mitigasi
  sesuai runbook berhasil memulihkan layanan.
- Kurang: alert belum langsung kembali Normal setelah
  database dinyalakan, sesuai dengan karakteristik
  jendela evaluasi error rate.
- Beruntung: database dapat dinyalakan kembali tanpa
  memerlukan rollback aplikasi.

## Tindak lanjut

| Tindakan | Pemilik | Tenggat |
|---|---|---|
| Mengevaluasi tingkat SEV dan prosedur penanganan insiden. | Gusta Andika Wahyu Pratama | 2026-12-24 |
| Memperjelas prosedur pemeriksaan database dan pemulihan layanan pada runbook. | Febi Eko Prastyo | 2026-12-24 |
| Menyiapkan format pemberitahuan perkembangan insiden. | Dewi Kholifah | 2026-12-24 |
| Melengkapi dokumentasi linimasa dan hasil latihan insiden. | Asri Dian P | 2026-12-24 |
