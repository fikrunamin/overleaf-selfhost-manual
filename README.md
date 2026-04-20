# Self-Host Overleaf Community Edition di Ubuntu

Panduan lengkap instalasi Overleaf Community Edition di server Ubuntu dengan domain kustom dan SSL.

---

## Daftar Isi

- [Persyaratan](#persyaratan)
- [Langkah 1 — Install Docker](#langkah-1--install-docker)
- [Langkah 2 — Install Overleaf Toolkit](#langkah-2--install-overleaf-toolkit)
- [Langkah 3 — Konfigurasi Overleaf](#langkah-3--konfigurasi-overleaf)
- [Langkah 4 — Jalankan Overleaf](#langkah-4--jalankan-overleaf)
- [Langkah 5 — Install Nginx & Certbot](#langkah-5--install-nginx--certbot)
- [Langkah 6 — Konfigurasi Nginx](#langkah-6--konfigurasi-nginx)
- [Langkah 7 — Setup SSL dengan Certbot](#langkah-7--setup-ssl-dengan-certbot)
- [Langkah 8 — Buat Akun Admin](#langkah-8--buat-akun-admin)
- [Langkah 9 — Auto-start dengan Systemd](#langkah-9--auto-start-dengan-systemd)
- [Langkah 10 — Install TeX Live Penuh](#langkah-10--install-tex-live-penuh)
- [Troubleshooting](#troubleshooting)

---

## Persyaratan

### Hardware Minimal
| Komponen | Minimal | Rekomendasi |
|----------|---------|-------------|
| CPU | 2 core (wajib support AVX) | 4 core |
| RAM | 4 GB | 8 GB |
| Storage | 30 GB | 100 GB (jika pakai TeX Live full) |

> **Penting:** CPU wajib mendukung instruksi AVX (dibutuhkan MongoDB 5.0+). Cek dengan:
> ```bash
> grep avx /proc/cpuinfo
> ```
> Jika tidak ada output, CPU tidak kompatibel dan Overleaf tidak bisa berjalan.

### Software
- Ubuntu 22.04 LTS atau lebih baru
- Akses root / sudo
- Domain yang sudah diarahkan (DNS A record) ke IP server

---

## Langkah 1 — Install Docker

```bash
# Update sistem
sudo apt update && sudo apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com | sudo sh

# Tambahkan user ke grup docker
sudo usermod -aG docker $USER
newgrp docker

# Verifikasi
docker --version
docker compose version
```

---

## Langkah 2 — Install Overleaf Toolkit

```bash
sudo git clone https://github.com/overleaf/toolkit.git /opt/overleaf-toolkit
cd /opt/overleaf-toolkit

# Inisialisasi konfigurasi
bin/init
```

---

## Langkah 3 — Konfigurasi Overleaf

Edit file konfigurasi utama:

```bash
nano config/variables.env
```

Sesuaikan nilai berikut:

```env
# Nama aplikasi
SHARELATEX_APP_NAME=Nama Instansi Anda

# URL publik (ganti dengan domain kamu)
SHARELATEX_SITE_URL=https://overleaf.namadomain.com
SHARELATEX_NAV_TITLE=Nama Instansi LaTeX Editor

# Agar Overleaf hanya listen di localhost (karena pakai Nginx eksternal)
OVERLEAF_LISTEN_IP=127.0.0.1
OVERLEAF_PORT=3000

# Aktifkan mode behind proxy
OVERLEAF_BEHIND_PROXY=true
OVERLEAF_TRUSTED_PROXY_IPS=loopback,172.16.0.0/12
```

Edit juga `config/overleaf.rc`:

```bash
nano config/overleaf.rc
```

Pastikan ada baris:

```env
OVERLEAF_LISTEN_IP=127.0.0.1
OVERLEAF_PORT=3000
```

---

## Langkah 4 — Jalankan Overleaf

```bash
cd /opt/overleaf-toolkit
bin/up -d
```

Tunggu semua container berjalan:

```bash
docker ps
```

Harus ada 3 container aktif: `sharelatex`, `mongo`, `redis`.

---

## Langkah 5 — Install Nginx & Certbot

```bash
sudo apt install nginx -y
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
```

---

## Langkah 6 — Konfigurasi Nginx

Buat file konfigurasi untuk domain kamu:

```bash
sudo nano /etc/nginx/sites-available/overleaf.namadomain.com
```

Isi dengan konfigurasi berikut (HTTP dulu, sebelum SSL):

```nginx
server {
    listen 80;
    listen [::]:80;
    server_name overleaf.namadomain.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $http_host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 900;
    }
}
```

Aktifkan konfigurasi:

```bash
sudo ln -s /etc/nginx/sites-available/overleaf.namadomain.com \
           /etc/nginx/sites-enabled/

# Cek konfigurasi
sudo nginx -t

# Reload Nginx
sudo systemctl reload nginx
```

---

## Langkah 7 — Setup SSL dengan Certbot

> **Pastikan DNS domain sudah diarahkan ke IP server sebelum menjalankan ini.**

```bash
sudo certbot --nginx -d overleaf.namadomain.com
```

Certbot akan otomatis:
- Mengambil sertifikat SSL dari Let's Encrypt
- Memodifikasi konfigurasi Nginx untuk HTTPS
- Mengatur redirect otomatis dari HTTP ke HTTPS

Verifikasi auto-renewal:

```bash
sudo certbot renew --dry-run
```

Setelah SSL aktif, restart Overleaf agar membaca konfigurasi proxy:

```bash
cd /opt/overleaf-toolkit
bin/stop && bin/up -d
```

---

## Langkah 8 — Buat Akun Admin

```bash
docker exec sharelatex /bin/bash -c \
  "cd /var/www/sharelatex; grunt user:create-admin --email=admin@namadomain.com"
```

Akses halaman setup admin di browser:

```
https://overleaf.namadomain.com/launchpad
```

---

## Langkah 9 — Auto-start dengan Systemd

Agar Overleaf otomatis berjalan saat server reboot:

```bash
sudo nano /etc/systemd/system/overleaf.service
```

Isi:

```ini
[Unit]
Description=Overleaf Community Edition
After=docker.service

[Service]
User=root
WorkingDirectory=/opt/overleaf-toolkit
ExecStart=/opt/overleaf-toolkit/bin/up
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Aktifkan:

```bash
sudo systemctl daemon-reload
sudo systemctl enable overleaf
```

---

## Langkah 10 — Install TeX Live Penuh

Instalasi default Overleaf hanya menyertakan TeX Live minimal. Banyak paket LaTeX populer (seperti `fancyhdr`, `tikz`, `tcolorbox`, `enumitem`, dll) tidak tersedia dan akan menyebabkan error kompilasi.

Solusi permanen: install `scheme-full` yang mencakup semua paket.

### Masuk ke container

```bash
docker exec -it sharelatex bash
```

### Set repository TeX Live 2025

```bash
tlmgr option repository https://ftp.tu-chemnitz.de/pub/tug/historic/systems/texlive/2025/tlnet-final/
```

### Jalankan instalasi penuh (background)

```bash
nohup tlmgr install scheme-full &
tail -f nohup.out
```

> ⏳ Proses ini memakan waktu **1–2 jam** tergantung kecepatan koneksi server. Biarkan berjalan hingga selesai.

### Pantau progress

```bash
# Cek apakah proses masih berjalan
ps aux | grep tlmgr

# Pantau log
tail -f nohup.out
```

### Setelah selesai

Keluar dari container dan restart Overleaf:

```bash
exit
cd /opt/overleaf-toolkit
bin/stop && bin/up -d
```

---

## Troubleshooting

### Error: `tlmgr: Local TeX Live (2025) is older than remote repository (2026)`

Repository CTAN sudah update ke versi 2026. Gunakan mirror frozen 2025:

```bash
tlmgr option repository https://ftp.tu-chemnitz.de/pub/tug/historic/systems/texlive/2025/tlnet-final/
```

### Error: `File 'namapaket.sty' not found`

Install paket secara manual jika tidak mau menunggu scheme-full:

```bash
docker exec -it sharelatex bash

# Ganti 'namapaket' dengan nama paket yang dibutuhkan
wget -P /usr/local/texlive/2025/texmf-dist/tex/latex/namapaket/ \
  https://mirrors.ctan.org/macros/latex/contrib/namapaket/namapaket.sty

mktexlsr
```

### Error: `^^M` di log kompilasi (carriage return Windows)

File `.tex` menggunakan line ending Windows (CRLF). Fix dengan:

```bash
# Di dalam container, arahkan ke direktori proyek
sed -i 's/\r//' namafile.tex
```

Atau di Overleaf: buka file → select all → copy → hapus file → buat baru → paste.

### Error: MongoDB tidak bisa start (AVX)

CPU tidak mendukung instruksi AVX yang dibutuhkan MongoDB 5.0+. Cek dengan:

```bash
grep avx /proc/cpuinfo
```

Solusi: gunakan VPS/server dengan CPU yang lebih baru, atau gunakan versi MongoDB lama dengan konfigurasi khusus.

### Container tidak berjalan setelah reboot

```bash
cd /opt/overleaf-toolkit
bin/up -d
```

Atau pastikan systemd service sudah diaktifkan (Langkah 9).

---

## Perintah Berguna

```bash
# Masuk ke container Overleaf
docker exec -it sharelatex bash

# Lihat status semua container
docker ps

# Lihat log Overleaf
docker logs sharelatex

# Stop semua container
cd /opt/overleaf-toolkit && bin/stop

# Start semua container
cd /opt/overleaf-toolkit && bin/up -d

# Restart semua container
cd /opt/overleaf-toolkit && bin/stop && bin/up -d

# Update Overleaf ke versi terbaru
cd /opt/overleaf-toolkit && bin/stop && bin/pull && bin/up -d
```

---

## Arsitektur

```
Internet
    │
    ▼ Port 80/443
┌─────────────┐
│    Nginx    │  ← SSL termination, reverse proxy
└──────┬──────┘
       │ Port 3000 (localhost)
       ▼
┌─────────────┐
│  Overleaf   │  ← sharelatex container
│ (Docker)    │
└──────┬──────┘
       │
   ┌───┴───┐
   ▼       ▼
MongoDB   Redis
```

---

*Panduan ini dibuat berdasarkan pengalaman instalasi di Ubuntu 22.04 dengan Overleaf Community Edition versi terbaru.*
