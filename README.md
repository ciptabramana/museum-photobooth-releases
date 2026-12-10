# Museum Photo Booth — Rilis

Repositori ini hanya berisi file rilis (installer) aplikasi kiosk Museum Photo Booth. Kode sumber tidak disertakan.

## Unduh

Buka halaman [Releases](../../releases) dan unduh `Museum-Photo-Booth_<versi>_x64-setup.exe`.

## Persyaratan

- Windows 10/11 64-bit
- Hak administrator untuk instalasi (installer per-mesin, ke `C:\Program Files\Museum Photo Booth\`)
- WebView2 sudah ikut di dalam installer (tidak perlu internet saat instalasi)

## Verifikasi file

Cocokkan checksum dengan `SHA256SUMS.txt` di halaman rilis:

```powershell
Get-FileHash .\Museum-Photo-Booth_0.1.0_x64-setup.exe -Algorithm SHA256
```
