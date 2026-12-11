# Museum Photo Booth — Rilis

Repositori ini hanya berisi file rilis aplikasi kiosk Museum Photo Booth. *source code* tidak disertakan.

## Unduh

Dari halaman [Releases](../../releases), unduh:

| File | Isi |
| --- | --- |
| `Museum-Photo-Booth_<versi>_x64-setup.exe` | Installer aplikasi kiosk (Windows x64, WebView2 sudah dibundel) |
| `kiosk-scripts.zip` | Skrip PowerShell: kredensial CMS, lockdown, watchdog, uninstall |
| `museum-cms-<versi>-win-x64.zip` | Server CMS & portal unduh (`museum-cms.exe`, tidak perlu memasang Node.js) |
| `museum-photobooth-codesign.cer` | Sertifikat publik penandatangan installer kiosk dan `museum-cms.exe` |
| `SHA256SUMS.txt` | Checksum untuk memverifikasi file |

Verifikasi installer sebelum dipasang (hasilnya harus sama dengan `SHA256SUMS.txt`):

```powershell
Get-FileHash .\Museum-Photo-Booth_0.1.0_x64-setup.exe -Algorithm SHA256
```

## Persyaratan

- Windows 10/11 x64. Penguncian penuh butuh edisi **Enterprise, Education, atau IoT Enterprise** (Shell Launcher + Keyboard Filter). Edisi **Pro** bisa dipakai dengan penguncian lebih lemah (lihat langkah 7).
- Akun Administrator untuk instalasi. Akun yang menjalankan kiosk sebaiknya akun standar (lihat langkah 2).
- Server CMS yang sudah berjalan, dan token kiosk dari Super Admin (`/vendor` → **Inisiasi Klien**). Token hanya tampil sekali.
- Perangkat: webcam USB, printer kartu, printer A4; opsional pemindai QR (mode USB-COM) dan pemindai jari U.are.U 4500.
- Disarankan: UPS online sinewave min. 2.000 VA untuk PC, monitor, dan semua printer.

## Server CMS

Kiosk mengambil konten, PIN admin, dan lisensi dari server CMS. Pasang CMS **sebelum** kiosk, karena token kiosk (langkah 6 di bawah) dibuat di CMS.

### 1. Percayai sertifikat penandatangan (sekali per PC)

Installer kiosk, aplikasi kiosk, dan `museum-cms.exe` ditandatangani dengan sertifikat **self-signed** `museum-photobooth-codesign.cer`, bukan sertifikat dari CA publik. Windows baru mempercayainya setelah sertifikat diimpor. Lakukan ini sebelum memasang CMS maupun kiosk. Jalankan sebagai Administrator:

```powershell
Import-Certificate -FilePath .\museum-photobooth-codesign.cer -CertStoreLocation Cert:\LocalMachine\Root
Import-Certificate -FilePath .\museum-photobooth-codesign.cer -CertStoreLocation Cert:\LocalMachine\TrustedPublisher
```

Pastikan thumbprint yang tampil adalah `960978812277941AB6A7ED4D898399DF5E401176`. Cek tanda tangan exe (setelah langkah 2):

```powershell
Get-AuthenticodeSignature "C:\Program Files\museum-cms\museum-cms.exe" | Format-List Status, SignerCertificate
```

`Status` harus `Valid`.

### 2. Ekstrak CMS

Klik kanan zip → **Properties** → centang **Unblock** (atau `Unblock-File .\museum-cms-0.1.0-win-x64.zip`). Ekstrak ke `C:\Program Files\`, sehingga terbentuk `C:\Program Files\museum-cms\`. Folder `resources\` dan `seed\` harus tetap di samping `museum-cms.exe`.

### 3. Jalankan otomatis saat PC menyala (mode lokal)

Dari folder hasil ekstrak `kiosk-scripts.zip`, sebagai Administrator:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\install-cms-task.ps1 -WhatIf     # pratinjau
.\install-cms-task.ps1             # meminta password staf dan Super Admin (tidak tampil di layar)
```

Skrip ini:
- **Meng-hash password.** Password staf dan Super Admin diubah menjadi hash; password aslinya tidak disimpan.
- **Mendaftarkan task `MuseumCMS`.** CMS jalan saat PC menyala, sebelum ada yang login, memakai akun terbatas `LOCAL SERVICE`, dan otomatis dijalankan ulang bila mati.
- **Mengunci folder data.** Konfigurasi dan database disimpan di `C:\ProgramData\MuseumCMS`, yang tidak bisa dibuka user `kiosk`.

Skrip selesai dengan `CMS running on http://127.0.0.1:8080`.

| Opsi | Fungsi |
| --- | --- |
| `-Port 8090` | Port lain (bawaan `8080`) |
| `-VendorUsername nama` | Username Super Admin (bawaan `superadmin`) |
| `-ResetPasswords` | Ganti password (tanpa ini, password lama dipertahankan saat skrip dijalankan ulang) |
| `-CmsExe <path>` | Lokasi `museum-cms.exe` lain |
| `-Uninstall` | Hentikan dan cabut task; data tetap |

Masuk ke dashboard:
- **Dashboard staf:** `http://127.0.0.1:8080/admin`. Login dengan username bebas + password staf, atau dengan akun User yang dibuat Super Admin.
- **Super Admin:** `http://127.0.0.1:8080/vendor` (username Super Admin + password-nya). Token kiosk baru hanya bisa dibuat di sini: **Inisiasi Klien** → **Daftarkan & buat token**.

Bila tidak bisa dibuka, lihat `C:\ProgramData\MuseumCMS\cms.log` (dan `cms.prev.log`) sebagai Administrator.

Catatan mode lokal:
- **Softcopy dan QR tiket mati secara bawaan**, karena alamat `127.0.0.1` tidak bisa dibuka dari ponsel pengunjung.
- **Lisensi tidak diterbitkan di CMS lokal.** Lisensi dibuat Super Admin di CMS miliknya sendiri, lalu file `license.json` disalin ke kiosk.
- **Backup `C:\ProgramData\MuseumCMS` secara berkala.**

### Server CMS terpisah (opsional)

CMS juga bisa dijalankan di server sendiri di belakang reverse proxy HTTPS, dengan env yang diatur sendiri (`museum-cms.exe` membaca `HOST`, `PORT`, `CMS_PUBLIC_ORIGIN`, `PORTAL_BASE_URL`, `CMS_ADMIN_PASSWORD_HASH`, `CMS_VENDOR_USERNAME`, `CMS_VENDOR_PASSWORD_HASH`, `CMS_DATA_DIR`; hash dibuat dengan `"<password>" | .\museum-cms.exe hash-password`). Untuk itu:
- `CMS_PUBLIC_ORIGIN=https://cms.…` dan `PORTAL_BASE_URL=https://portal.…/d/`. Selain `127.0.0.1` / `localhost`, CMS dan kiosk hanya menerima HTTPS.
- Isi `HOST` sesuai antarmuka yang dipakai proxy.
- Isi `CMS_TRUST_PROXY=1` hanya bila proxy menambahkan header `X-Forwarded-For` sendiri.
- CMS milik Super Admin juga memegang `CMS_LICENSE_SIGNING_KEY` untuk menerbitkan lisensi.

## Langkah instalasi kiosk

Semua perintah PowerShell dijalankan **sebagai Administrator** dari folder hasil ekstrak `kiosk-scripts.zip`:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
cd C:\path\ke\kiosk-scripts
```

1. **Pasang installer** `Museum-Photo-Booth_<versi>_x64-setup.exe`. Aplikasi terpasang di `C:\Program Files\Museum Photo Booth\`. Pastikan sertifikat sudah diimpor (bagian Server CMS, langkah 1): `Get-AuthenticodeSignature .\Museum-Photo-Booth_0.1.0_x64-setup.exe` harus berstatus `Valid`. SmartScreen masih bisa memberi peringatan untuk file hasil unduhan; pilih **More info → Run anyway** hanya bila tanda tangan `Valid` dan checksum cocok.

2. **Siapkan akun Windows untuk kiosk**, misalnya `kiosk`, lalu login sekali dengan akun itu agar profilnya terbentuk. Nama akun ini yang diisi di `-KioskUser` pada langkah 6 dan 7. Ada dua pilihan:
   - **Akun standar (disarankan):** penguncian penuh.
   - **Akun Administrator:** boleh, tapi penguncian lebih lemah. Lihat [Memakai akun Administrator untuk kiosk](#memakai-akun-administrator-untuk-kiosk).

3. **Pasang driver perangkat:**
   - **Webcam:** aktifkan *Settings → Privacy → Camera → Let desktop apps access your camera*.
   - **Pemindai QR:** set ke mode USB-COM / Virtual COM dengan suffix CR atau CR+LF (bukan HID keyboard). Catat nomor port COM.
   - **U.are.U 4500:** pasang **U.are.U RTE x64** dari paket *U.are.U SDK for Windows 3.2.0.89* (`RTE\x64\setup.exe`, dari HID/vendor pemindai). Sebelumnya:
     - copot driver **WBF** bila terpasang (Device Manager → **Biometric devices** → U.are.U → **Uninstall device**, centang hapus driver);
     - hapus `dpfpdd.dll` yang pernah disalin manual ke `System32`.

     Setelah RTE terpasang, pemindai tidak boleh muncul di **Biometric devices**. Paket *One Touch for Windows SDK* (1.6.x) dan paket driver saja tidak berisi `dpfpdd.dll`, jadi tidak bisa dipakai.
   - **Printer kartu:** driver resmi, ukuran CR80 landscape, satu sisi, penyesuaian warna driver **dimatikan**.
   - **Printer A4:** driver resmi. Cetak test page Windows dari akun `kiosk`.

4. **Model AI penghapus latar (opsional, disarankan).** Salin `modnet.onnx` dan `onnxruntime.dll` (ONNX Runtime ≥ 1.17, x64) ke `C:\Program Files\Museum Photo Booth\models\`. Tanpa model, aplikasi memakai chroma key sehingga butuh latar polos.

5. **Isi `devices.json`** di `C:\Users\kiosk\AppData\Roaming\id.museum.photobooth\devices.json`:

   ```json
   {
     "qr": { "port": "COM3", "baud": 9600 },
     "printers": {
       "dtc_300": "Evolis Primacy 2",
       "retransfer_600": "Evolis Avansia",
       "laser_a4": "HP LaserJet Pro M404"
     }
   }
   ```

   Nama printer harus sama persis dengan hasil `Get-Printer | Select Name`. Hapus entri `qr` bila tidak memakai pemindai QR.

6. **Pasang endpoint dan token CMS** (token diminta tanpa tampil di layar):

   ```powershell
   .\set-cms-credentials.ps1 -KioskUser kiosk -Endpoint https://cms.contoh-museum.id -WhatIf   # pratinjau
   .\set-cms-credentials.ps1 -KioskUser kiosk -Endpoint https://cms.contoh-museum.id
   # CMS di PC yang sama: -Endpoint http://127.0.0.1:8080
   ```

   Selain `http://127.0.0.1` / `localhost`, endpoint wajib HTTPS.

   - **Isi token:** token dibuat di CMS (`/vendor` → **Inisiasi Klien** → **Daftarkan & buat token**) dan tampil sekali. Tempel ke prompt; teksnya memang tidak terlihat saat ditempel.
   - **Error `Some or all identity references could not be translated`:** nama di `-KioskUser` bukan akun Windows yang ada di PC ini. Cek nama yang benar dengan `Get-LocalUser`.

7. **Pasang lockdown dan watchdog:**

   ```powershell
   $app = "C:\Program Files\Museum Photo Booth\museum-photobooth.exe"
   .\install-kiosk.ps1 -KioskUser kiosk -AppPath $app -WhatIf                 # pratinjau, tidak mengubah apa pun
   .\install-kiosk.ps1 -KioskUser kiosk -AppPath $app -EnableKeyboardFilter
   ```

   - Kode keluar `3010`: fitur Windows baru diaktifkan. **Reboot, lalu jalankan perintah yang sama sekali lagi.** Kode `0` = selesai.
   - **Windows Pro** (tanpa Shell Launcher), pakai ini sebagai gantinya:
     `.\register-watchdog.ps1 -KioskUser kiosk -AppPath $app -AutoStart`

8. **Aktifkan auto-logon** untuk `kiosk` dengan [Sysinternals Autologon](https://learn.microsoft.com/sysinternals/downloads/autologon) (password disimpan sebagai LSA secret).

9. **Reboot.** PC login otomatis dan aplikasi tampil fullscreen.

## Memakai akun Administrator untuk kiosk

Aplikasi dan semua skrip tetap berjalan bila akun kiosk anggota grup **Administrators**. `install-kiosk.ps1` akan menampilkan:

```
WARNING: kiosk is an Administrator: Keyboard Filter and policies do not apply to admins. Use a standard user.
```

Peringatan ini tidak menghentikan skrip; instalasi tetap selesai. Yang berbeda dibanding akun standar:

| Fitur | Akun standar | Akun Administrator |
| --- | --- | --- |
| Aplikasi sebagai shell (Shell Launcher), jalan ulang saat ditutup | Aktif | Aktif |
| Watchdog aplikasi hang, power plan tanpa sleep | Aktif | Aktif |
| Keyboard Filter (blok Ctrl+Alt+Del, Alt+Tab, Win+L, Alt+F4) | Aktif | **Tidak aktif** (Windows mengecualikan admin) |
| Pembatasan Task Manager, tombol Windows, dll. | Tidak bisa diubah pengunjung | **Bisa dimatikan** siapa pun yang memegang keyboard |
| Bila pengunjung keluar dari aplikasi | Akses terbatas | **Kendali penuh atas PC**: data CMS, token, lisensi |

Bila tetap memakai akun Administrator, kurangi risikonya:
- **Jauhkan keyboard fisik** dari pengunjung. Layar sentuh tanpa keyboard tidak bisa menekan shortcut di atas.
- **Beri akun itu password kuat**, hanya untuk PC ini, dan simpan satu akun admin lain untuk teknisi.
- **Aktifkan BitLocker** dan backup `C:\ProgramData\MuseumCMS` secara berkala.

**Pindah ke akun standar nanti:** buat akun standar (atau keluarkan akun kiosk dari grup Administrators), login sekali, lalu jalankan ulang `set-cms-credentials.ps1` dan `install-kiosk.ps1` dengan `-KioskUser` akun itu. Bila akun kiosk berganti, token CMS harus dipasang ulang, karena token disimpan per akun. Aplikasi tidak perlu dipasang ulang.

## Aktivasi pertama

1. Pastikan di CMS (`/admin`) sudah ada konten yang di-**Publish**. Tanpa itu, sinkronisasi gagal dengan `HTTP 404`.
2. Di kiosk, buka mode admin (ketuk pojok kanan atas 5× dalam 3 detik, lalu PIN) → **Sinkronkan sekarang**.
3. Layar menampilkan "Kiosk belum berlisensi" beserta kode perangkat. Minta Super Admin menerbitkan lisensi untuk kode tersebut, lalu **Sinkronkan sekarang** lagi. Layar pengunjung aktif.

PIN bawaan `1234` tidak berlaku di versi produksi: PIN admin diatur dari CMS.

| Pesan saat sinkronisasi | Arti |
| --- | --- |
| token kiosk ditolak CMS (HTTP 401) | Token salah: jalankan ulang langkah 6 |
| HTTP 403 | Token dicabut di dashboard |
| endpoint CMS tidak ditemukan (HTTP 404) | URL salah, atau belum ada konten yang di-Publish |
| CMS tidak terjangkau | Jaringan, proxy, atau sertifikat TLS bermasalah |

## Perawatan

- **Diagnosis tanpa fullscreen:** login sebagai admin, jalankan
  `set KIOSK_WINDOWED=1 && "C:\Program Files\Museum Photo Booth\museum-photobooth.exe"`.
- **Masuk ke Windows untuk maintenance:** mode admin → **Keluar aplikasi**, lalu Ctrl+Alt+Del → *Sign out* dan login sebagai admin.
- **Ganti token CMS:** jalankan ulang langkah 6. Cabut: `.\set-cms-credentials.ps1 -KioskUser kiosk -Unregister`.
- **Lepas penguncian:** `.\uninstall-kiosk.ps1 -KioskUser kiosk`, lalu reboot.
- **Update aplikasi:** jalankan installer versi baru dari akun admin. Konfigurasi, token, dan lisensi tetap tersimpan.
