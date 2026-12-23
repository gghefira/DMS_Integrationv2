# Menjalankan di Raspberry Pi

Panduan ini memakai Raspberry Pi 5 atau yang lebih baru, Raspberry Pi OS
64-bit, dan kamera CSI yang diakses lewat Picamera2. Pi 4/OS 32-bit mungkin
tidak mendapat wheel MediaPipe yang cocok untuk mode ML aktif.

## 1. Siapkan Raspberry Pi

Pastikan arsitektur dan Python sesuai kontrak model:

```sh
uname -m                 # harus aarch64
python3 --version        # harus Python 3.12.x untuk model aktif
```

Jika Python bukan 3.12, mode `ml` akan ditolak oleh preflight model. Gunakan
image/instalasi Python 3.12 pada Pi atau uji mode threshold setelah semua
dependensi aplikasi terpasang.

```sh
sudo apt update
sudo apt install -y git python3-venv python3-dev python3-pip \
  libatlas-base-dev libopenblas-dev libjpeg-dev v4l-utils \
  python3-picamera2 python3-gpiozero rpicam-apps
```

## 2. Ambil source dari GitHub

Di komputer pengembangan, buat repository GitHub kosong lalu jalankan dari
folder project ini:

```sh
git init
git add .
git commit -m "Prepare Raspberry Pi deployment"
git branch -M main
git remote add origin https://github.com/<username>/<repository>.git
git push -u origin main
```

Database lokal, log, dan `DMS_MLDetection.zip` sudah diabaikan oleh
`.gitignore`. Jangan commit password, token, atau file `.env`.

Pengiriman event ke API bersifat opt-in. Isi `DS_REMOTE_URL` di `.env` hanya
jika Pi memang harus mengirim event ke server; tanpa variabel itu event tetap
disimpan di SQLite lokal.

Di Raspberry Pi:

```sh
git clone https://github.com/<username>/<repository>.git
cd <repository>
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements-ml.txt
python -m pip install torch torchvision facenet-pytorch Pillow requests httpx
```

`picamera2`, `gpiozero`, dan OpenCV dari APT dapat terlihat karena venv dibuat
dengan `--system-site-packages`. Jika instalasi `torch` atau `facenet-pytorch`
tidak menyediakan wheel untuk model Pi yang dipakai, selesaikan kompatibilitas
paket itu dulu; aplikasi ini memakainya untuk identifikasi pengguna.

Perhatikan `requirements-ml.txt` mengunci `mediapipe==0.10.21` karena export
model memeriksa versi tersebut. Jika pip menampilkan `No matching distribution`
di ARM64, jangan mengganti versi secara diam-diam: buat wheel MediaPipe 0.10.21
dari source atau gunakan export model baru yang memang diuji dengan versi
MediaPipe yang tersedia di Pi. Upgrade paket saja dapat membuat preflight atau
hasil fitur model tidak cocok.

## 3. Uji hardware dan model

Pasang kamera CSI, lalu pastikan kamera terdeteksi:

```sh
rpicam-hello --timeout 5000
python -m src.ml.check --metadata-only
python -m src.ml.check --config config/detector_config.yaml
python -m unittest discover -s tests -v
```

Tes kamera tanpa membuka seluruh aplikasi:

```sh
DS_CAMERA_SOURCE=picamera2 python src/infrastructure/hardware/camera.py
```

Tes buzzer aktif pada GPIO BCM 17:

```sh
DS_BUZZER_PIN=17 python src/infrastructure/hardware/buzzer.py
```

Jalankan aplikasi pertama kali dari desktop/SSH dengan X forwarding jika ingin
melihat HUD dan proses kalibrasi:

```sh
cp .env.example .env
sed -i 's/DS_HEADLESS=1/DS_HEADLESS=0/' .env
set -a; . ./.env; set +a
python main.py
```

Saat belum ada pengguna, aplikasi meminta melihat kamera selama sekitar 10
detik lalu menyimpan profil dan threshold EAR ke SQLite lokal. Setelah itu
profil tetap berada di `data/cc.db` pada Pi.

## 4. Jalankan otomatis saat boot

Setelah tes manual berhasil, ubah `DS_HEADLESS=1` di `.env`. Salin template
service dan sesuaikan `User`, `WorkingDirectory`, serta `ExecStart` dengan
username dan folder clone:

```sh
sudo cp deploy/dd.service.example /etc/systemd/system/dd.service
sudo nano /etc/systemd/system/dd.service
sudo systemctl daemon-reload
sudo systemctl enable --now dd.service
sudo systemctl status dd.service
```

Log aplikasi:

```sh
journalctl -u dd.service -f
```

Untuk menghentikan sementara:

```sh
sudo systemctl disable --now dd.service
```

## Catatan performa

Mulai dari `DS_CAMERA_RES=640x480` dan pantau FPS. Mode ML menjalankan Face
Mesh, hand tracking, deteksi ponsel, dan face recognition sehingga Pi 5 lebih
sesuai daripada Pi 4. Validasi FPS, kehilangan kamera, alarm buzzer, dan
pengiriman API pada perangkat fisik sebelum dipasang di kendaraan.
