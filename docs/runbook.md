# Runbook · Alert: error rate 5xx > 5% (pending 30 s)
Pemilik: Kelompok 4 · Diperbarui: 2026-12-29
Grafana: Alerting > Alert rules > tb-kel4 > error rate 5xx > 5%

## 1. Gejala dan dasbor
- Alert Pending lalu Firing; /health menjawab 503; halaman / menjawab 500.
- Uji kelompok (D.2): db mati 06:37:55 -> Pending +25 s -> Firing +55 s.

## 2. Cek cepat (<= 5 menit)
```bash
export URL=http://localhost:8080
curl -s -o /dev/null -w "%{http_code}\n" $URL/health
docker compose ps                  # lab: db Up (healthy)?
docker compose logs app --tail 20  # lab: PHP Fatal error / SQLSTATE?
```
- Production: periksa log layanan Railway dan deployment dalam 1 jam terakhir (tab Actions GitHub).

## 3. Mitigasi (jika ... maka ...)
- db mati -> nyalakan db, periksa kondisi database, dan tunggu /health 200.

```bash
docker compose start db
docker compose ps
curl -s -o /dev/null -w "%{http_code}\n" $URL/health
```

- Jika database sudah healthy dan /health menjawab 200, pantau alert hingga kembali Normal.
- deploy < 1 jam lalu dan diduga menyebabkan gangguan -> rollback (langkah 5).

## 4. Eskalasi
- 15 menit belum pulih -> panggil IC (Gusta Andika Wahyu Pratama) lewat grup WA kelompok.
- Gangguan teknis -> Febi Eko Prastyo melakukan penanganan dan pemulihan sistem.
- Data pribadi terdampak? -> Asri Dian P memutuskan, Dewi Kholifah menulis pemberitahuan.

## 5. Rollback
- Railway: gunakan deployment sebelumnya yang stabil atau deploy ulang image GHCR dengan tag commit sebelumnya yang telah lulus pengujian.
- Pulih bila /health 200 dan alert kembali Normal.
