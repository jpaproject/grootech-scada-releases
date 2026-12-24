# Grootech SCADA — Download (`v1.0.0`)

Paket resmi **Grootech SCADA / HMI Platform** (Windows & Linux x64) dalam satu file ZIP siap pakai.
*(Build terbaru: `fe7d4a0` · 2026-12-24 04:54 UTC)*

## Download

**[Download Grootech SCADA v1.0.0 — Windows & Linux (.zip)](https://github.com/jpaproject/grootech-scada-releases/releases/download/v1.0.0/grootech-scada-v1.0.0.zip)**

### Isi Paket
- **`windows/`** — `grootech-scada.exe` + shortcut 1-klik **Install / Restart / Stop / Uninstall Windows Service** (`Install-Grootech-SCADA-Service.bat`)
- **`linux/`** — `grootech-scada` (Linux x64) + script 1-klik **systemd service** (`install-service.sh`)
- **`config.example.yaml`** — Contoh konfigurasi port & database

### Pembaruan Terbaru (`fe7d4a0`)
- **OPC UA:** Auto-discovery `GetEndpoints` + `PolicyID` (fix *invalid token* pada UA Sim / Prosys / Kepware).
- **Modbus:** Per-tag fallback untuk Holding Float (`FLOAT32`) + dukungan `FLOAT64` & `STRING`.
- **MQTT & Siemens S7:** Dukungan MQTT `STRING`/`BOOL` + 7 tipe native Siemens S7 (`BOOL`, `BYTE`, `INT`, `WORD`, `DINT`, `DWORD`, `REAL`).
- **UI/UX:** Project Explorer Clean Tree Navigator + Menu Reports Level 2 (Modular Builder & Live A4 Preview responsif).

### Cara Cepat
- **Windows:** Ekstrak ZIP, pindahkan folder `windows/` ke mis. `C:\GrootechSCADA\`, lalu double-click **`Install-Grootech-SCADA-Service.bat`** (auto-start saat PC restart).
- **Linux / VPS:** Ekstrak ZIP, masuk ke folder `linux/`, lalu jalankan `sudo bash install-service.sh`.
- Buka browser ke `http://localhost:8080` (login awal `admin` / `admin`).