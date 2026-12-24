# Grootech SCADA — Download (`v1.0.0`)

Paket resmi **Grootech SCADA / HMI Platform** (Windows & Linux x64) dalam satu file ZIP siap pakai.

## Download

**[Download Grootech SCADA v1.0.0 — Windows & Linux (.zip)](https://github.com/jpaproject/grootech-scada-releases/releases/download/v1.0.0/grootech-scada-v1.0.0.zip)**

### Isi Paket
- **`windows/`** — `grootech-scada.exe` + shortcut 1-klik **Install / Restart / Stop / Uninstall Windows Service** (`Install-Grootech-SCADA-Service.bat`)
- **`linux/`** — `grootech-scada` (Linux x64) + script 1-klik **systemd service** (`install-service.sh`)
- **`config.example.yaml`** — Contoh konfigurasi port & database

### Cara Cepat
- **Windows:** Ekstrak ZIP, pindahkan folder `windows/` ke mis. `C:\GrootechSCADA\`, lalu double-click **`Install-Grootech-SCADA-Service.bat`** (auto-start saat PC restart).
- **Linux / VPS:** Ekstrak ZIP, masuk ke folder `linux/`, lalu jalankan `sudo bash install-service.sh`.
- Buka browser ke `http://localhost:8080` (login awal `admin` / `admin`).