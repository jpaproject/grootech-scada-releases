# Grootech SCADA — Official Binary Downloads (`v1.0.0`)

Repo publik ini menyediakan file rilis siap pakai untuk **Grootech SCADA / HMI Platform** (Windows & Linux x64) tanpa perlu akses ke source code private.

## Download `v1.0.0`

| Platform / Paket | File | Direct Download |
| :--- | :--- | :--- |
| **Windows Lengkap (Binary + Shortcut Service)** | `grootech-scada-windows-amd64.zip` | [Download Windows Bundle (.zip)](https://github.com/jpaproject/grootech-scada-releases/releases/download/v1.0.0/grootech-scada-windows-amd64.zip) |
| **Windows Binary Saja** | `grootech-scada-windows-amd64.exe` | [Download Windows (.exe)](https://github.com/jpaproject/grootech-scada-releases/releases/download/v1.0.0/grootech-scada-windows-amd64.exe) |
| **Shortcut Install Windows Service (1-Klik)** | `Install-Grootech-SCADA-Service.bat` | [Download Install Service (.bat)](https://github.com/jpaproject/grootech-scada-releases/releases/download/v1.0.0/Install-Grootech-SCADA-Service.bat) |
| **Shortcut Restart Windows Service** | `Restart-Grootech-SCADA-Service.bat` | [Download Restart Service (.bat)](https://github.com/jpaproject/grootech-scada-releases/releases/download/v1.0.0/Restart-Grootech-SCADA-Service.bat) |
| **Shortcut Stop Windows Service** | `Stop-Grootech-SCADA-Service.bat` | [Download Stop Service (.bat)](https://github.com/jpaproject/grootech-scada-releases/releases/download/v1.0.0/Stop-Grootech-SCADA-Service.bat) |
| **Shortcut Uninstall Windows Service** | `Uninstall-Grootech-SCADA-Service.bat` | [Download Uninstall Service (.bat)](https://github.com/jpaproject/grootech-scada-releases/releases/download/v1.0.0/Uninstall-Grootech-SCADA-Service.bat) |
| **Linux / VPS (x64)** | `grootech-scada-linux-amd64` | [Download Linux (amd64)](https://github.com/jpaproject/grootech-scada-releases/releases/download/v1.0.0/grootech-scada-linux-amd64) |

## Cara Cepat Pasang sebagai Windows Service (Auto-Start)
1. Download **`grootech-scada-windows-amd64.zip`** lalu ekstrak ke folder permanen (mis. `C:\GrootechSCADA\`).
2. Double-click **`Install-Grootech-SCADA-Service.bat`** dan klik **Yes** pada jendela Administrator (UAC).
3. Service `GrootechSCADA` otomatis terpasang (*Startup Type: Automatic*) dan langsung aktif setiap PC menyala/restart.
4. Buka browser ke `http://localhost:8080`.

Halaman Release lengkap: [v1.0.0 Releases](https://github.com/jpaproject/grootech-scada-releases/releases/tag/v1.0.0)