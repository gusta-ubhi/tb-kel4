
# Sistem Informasi Desa - Kelompok 4 (Kasus No. 4)

Sistem Informasi Desa dirancang sebagai media terpusat untuk membantu pemerintah desa menyampaikan informasi kepada masyarakat. Sistem ini diharapkan memudahkan masyarakat memperoleh informasi desa secara lebih terstruktur.

## Anggota

| NIM | Nama | Peran (Tabel 0) |
|---|---|---|
| 24161562007 | ASRI DIAN P | Analis kebutuhan |
| 24161562009 | FEBI EKO PRASTYO | Analis solusi & biaya |
| 24161562012 | DEWI KHOLIFAH | Perancang diagram |
| 24161562010 | GUSTA ANDIKA WAHYU PRATAMA | Penulis ADR / koordinator |

## Aplikasi dasar

Buku tamu dari repo `cc-24161562010-app` milik GUSTA ANDIKA WAHYU PRATAMA, dipilih karena sudah menjadi dasar pengerjaan P7 dan P8. Struktur aplikasi dan konfigurasi deployment dapat digunakan sebagai fondasi proyek kelompok.

## Cara menjalankan

- Docker Compose (P7): `docker compose up -d --build`, buka `localhost:8080`
- Kubernetes (P8): manifest di `k8s/app.yaml`
- Railway (P10): [Buka aplikasi](https://tb-kel4-production.up.railway.app)

## Dokumen desain

- [Kebutuhan](docs/kebutuhan.md)
- [Keputusan](docs/keputusan.md)
- [Arsitektur](docs/arsitektur.md)
- [ADR](docs/adr/)
