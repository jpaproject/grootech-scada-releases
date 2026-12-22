# Grootech SCADA / HMI Platform — Public Releases

Repository ini menyediakan **installer / binary siap pakai** (single-file executable, tanpa perlu Go atau Node.js) untuk **Grootech SCADA**.

## Download Versi Terbaru (1.0.0)

| Platform | Arsitektur | File Binary | Link Download |
| :--- | :--- | :--- | :--- |
| **Windows** | `x86_64 (amd64)` | `grootech-scada-windows-amd64.exe` | [Download for Windows (.exe)](https://github.com/jpaproject/grootech-scada-releases/releases/download/v1.0.0/grootech-scada-windows-amd64.exe) |
| **Linux / VPS** | `x86_64 (amd64)` | `grootech-scada-linux-amd64` | [Download for Linux (amd64)](https://github.com/jpaproject/grootech-scada-releases/releases/download/v1.0.0/grootech-scada-linux-amd64) |
| **Release Page** | — | Detail & Checksums | [Releases v1.0.0](https://github.com/jpaproject/grootech-scada-releases/releases/tag/v1.0.0) |

---

## Cara Cepat Menjalankan

### Windows
```powershell
mkdir C:\GrootechSCADA
cd C:\GrootechSCADA
# Pindahkan grootech-scada-windows-amd64.exe ke folder ini, lalu jalankan:
.\grootech-scada-windows-amd64.exe
# Buka browser: http://localhost:8080
```

### Linux / VPS (Ubuntu / Debian)
```bash
mkdir -p /opt/grootech-scada && cd /opt/grootech-scada
curl -L -o grootech-scada https://github.com/jpaproject/grootech-scada-releases/releases/download/v1.0.0/grootech-scada-linux-amd64
chmod +x grootech-scada
./grootech-scada
# Buka browser: http://<IP-SERVER>:8080
```

> **Port Khusus (opsional):** Buat file `config.yaml` di folder yang sama:
> ```yaml
> server:
>   host: "0.0.0.0"
>   port: 8081
> ```