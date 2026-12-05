# Panduan Lengkap Menyiapkan Windows 7 Lite di VMware (Untuk Pemula)

Panduan ini dibuat khusus untuk mengatasi berbagai kendala saat menjalankan aplikasi modern atau game (seperti **Z-Launcher / Zepetto** dan **MacroRecorder**) di dalam **Windows 7 Lite (64-bit)** pada VMware.

> **Kenapa banyak error muncul di Windows 7 Lite?**  
> Windows 7 Lite adalah versi Windows yang sudah dipangkas ukurannya agar ringan. Karena banyak fitur bawaan yang dihapus (seperti sertifikat keamanan, Windows Update, dan pemutar media), beberapa komponen wajib harus kita pasang secara manual terlebih dahulu.

---

## Daftar Bahan yang Harus Disiapkan di Awal

Sebelum mulai, pastikan Anda sudah menyiapkan file-file berikut di komputer utama (atau langsung salin ke **Desktop** di dalam VMware):

1. **`roots.sst`** — Kumpulan sertifikat keamanan Microsoft terbaru (dibuat dari Windows asli).
2. **`NDP48-x86-x64-AllOS-ENU.exe`** — Installer resmi **.NET Framework 4.8**.
3. **Paket Visual C++ 2015–2022 (`x86` dan `x64`)** — Runtime wajib untuk membuka aplikasi berbasis browser/CefSharp.
4. **`Windows6.1-KB2999226-x64.msu`** — Update prasyarat agar Visual C++ 2015–2022 bisa diinstal.
5. **`Windows6.1-KB968211-x64-RefreshPkg.msu`** — Paket media yang berisi file **`MFPlat.dll`**.

> **Cara Membuka CMD (Command Prompt) sebagai Administrator:**  
> Klik tombol **Start** di pojok kiri bawah > ketik **`cmd`** > klik kanan pada **cmd.exe** > pilih **Run as administrator**. *(Semua perintah kode di bawah ini dijalankan di jendela hitam CMD tersebut).*

---

## Langkah 1: Memasang Sertifikat Keamanan & .NET Framework 4.8

Jika saat menginstal **.NET Framework 4.8** muncul error sertifikat (*Certificate chain processed, but terminated in a root certificate*), ikuti langkah ini:

1. **Buat file `roots.sst` dari Windows Asli Anda (Luar VMware):**  
   Buka CMD di Windows asli Anda, lalu ketik:
   ```cmd
   certutil -generateSSTFromWU "%USERPROFILE%\Desktop\roots.sst"
   ```
   Salin file **`roots.sst`** yang muncul di Desktop tersebut ke dalam **Desktop VMware**.

2. **Ambil 2 Sertifikat Microsoft (`2010` dan `2011`):**
   - Di dalam VMware, klik dua kali file **`roots.sst`** di Desktop, lalu buka folder **Certificates**.
   - Cari **`Microsoft Root Certificate Authority 2010`** > klik kanan > **All Tasks** > **Export...**.
   - Klik **Next** > pilih **DER encoded binary X.509 (.CER)** > klik **Next** > simpan di Desktop dengan nama **`ms2010`** > klik **Finish**.
   - Ulangi cara yang sama untuk **`Microsoft Root Certificate Authority 2011`** dan simpan di Desktop dengan nama **`ms2011`**.

3. **Pasang Kedua Sertifikat Lewat CMD VMware:**
   ```cmd
   certutil -addstore -f root "%USERPROFILE%\Desktop\ms2010.cer"
   certutil -addstore -f root "%USERPROFILE%\Desktop\ms2011.cer"
   ```
   *(Pastikan muncul tulisan **`CertUtil: -addstore command completed successfully`**).*

4. **Instal .NET Framework 4.8:**  
   Jalankan file **`NDP48-x86-x64-AllOS-ENU.exe`** hingga selesai (**Installation Is Complete**), lalu klik **Finish**.

---

## Langkah 2: Memasang Visual C++ 2015–2022 (Mengatasi Error `0x80070424`)

Saat memasang **Visual C++ 2015–2022**, biasanya instalasi gagal dengan kode error **`0x80070424`** karena layanan Windows Update di Windows 7 Lite sudah dimatikan.

1. Letakkan file **`Windows6.1-KB2999226-x64.msu`** di **Desktop** VMware.
2. Buka **CMD** dan jalankan 3 perintah berikut secara berurutan:
   ```cmd
   mkdir C:\kb2999226
   expand -F:* "%USERPROFILE%\Desktop\Windows6.1-KB2999226-x64.msu" C:\kb2999226
   dism /online /add-package /packagepath:"C:\kb2999226\Windows6.1-KB2999226-x64.cab"
   ```
   *(Tunggu sampai muncul tulisan **`The operation completed successfully`**).*
3. Setelah berhasil, jalankan installer **`vcredist2015_2017_2019_2022_x86.exe`** dan **`vcredist2015_2017_2019_2022_x64.exe`** sampai selesai.

---

## Langkah 3: Mengatasi Error `MFPlat.DLL is missing` (Cara Ringkas)

Jika saat membuka **Z-Launcher** muncul pesan **`The program can't start because MFPlat.DLL is missing`**, Anda tidak perlu menginstal paketnya lewat `DISM` karena di Windows 7 Lite file fisiknya tetap tidak terpasang otomatis. Cukup ekstrak dan salin langsung file DLL-nya dengan 4 perintah ringkas berikut:

1. Letakkan file **`Windows6.1-KB968211-x64-RefreshPkg.msu`** di **Desktop** VMware.
2. Buka **CMD** dan jalankan 4 perintah berikut secara berurutan:
   ```cmd
   mkdir C:\kb968211 C:\mf_files
   expand -F:* "%USERPROFILE%\Desktop\Windows6.1-KB968211-x64-RefreshPkg.msu" C:\kb968211
   expand -F:* "C:\kb968211\Windows6.1-KB968211-x64-RefreshPkg.cab" C:\mf_files
   ```
   *(Tunggu beberapa detik sampai proses ekstrak 10.532 file selesai).*

3. Salin file **`mf*.dll`** (termasuk `MFPlat.DLL`) ke folder sistem 64-bit dan 32-bit:
   ```cmd
   for /d %d in ("C:\mf_files\amd64_*") do copy /y "%d\mf*.dll" "C:\Windows\System32\" 2>nul
   for /d %d in ("C:\mf_files\x86_*") do copy /y "%d\mf*.dll" "C:\Windows\SysWOW64\" 2>nul
   ```

4. **Restart VMware** Anda, lalu buka kembali **Z-Launcher(ID)** — aplikasi akan langsung terbuka normal tanpa error lagi.

---

## Langkah 4: Perbaikan Tambahan & Merapikan Tampilan

### A. Mengatasi Error `A referral was returned from the server` pada MacroRecorder
Jika aplikasi **MacroRecorder.exe** ditolak saat dibuka, jalankan perintah ini di CMD lalu **Restart** VMware:
```cmd
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v "ValidateAdminCodeSignatures" /t REG_DWORD /d 0 /f
```

### B. Mengganti Foto Profil Akun Menggunakan `OEMLogo.bmp`
Untuk mengganti gambar profil pengguna di Start Menu menggunakan file `C:\Windows\System32\OEMLogo.bmp`:
```cmd
copy /y "C:\Windows\System32\OEMLogo.bmp" "C:\ProgramData\Microsoft\User Account Pictures\user.bmp"
copy /y "C:\Windows\System32\OEMLogo.bmp" "%TEMP%\%COMPUTERNAME%+%USERNAME%.bmp"
taskkill /f /im explorer.exe && start explorer.exe
```

### C. Menyembunyikan Akun `Guest` dari Layar Control Panel
```cmd
reg add "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\SpecialAccounts\UserList" /v "Guest" /t REG_DWORD /d 0 /f
```

### D. Menyembunyikan Kembali Folder Sistem (Seperti `ProgramData`)
Jika folder transparan seperti `ProgramData` terlihat di Drive `C:`, sembunyikan kembali lewat CMD:
```cmd
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" /v "Hidden" /t REG_DWORD /d 2 /f
reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" /v "ShowSuperHidden" /t REG_DWORD /d 0 /f
taskkill /f /im explorer.exe && start explorer.exe
```

---

## Langkah 5: Membersihkan File Sementara (Wajib Diperhatikan!)

Setelah semua aplikasi berjalan lancar, Anda boleh menghapus folder bekas ekstrak di **Local Disk (C:)** agar penyimpanan tetap lega:

- **BOLEH DIHAPUS:**
  - `C:\kb2999226`
  - `C:\kb968211`
  - `C:\mf_files`
  - File sementara di Desktop (`roots.sst`, `ms2010.cer`, `ms2011.cer`, dan file `.msu`).

- **JANGAN PERNAH DIHAPUS (Folder Penting Sistem & Game):**
  - `PerfLogs`, `Program Files`, `Program Files (x86)`, `ProgramData`, `Users`, `Windows`, dan **`Zepetto`**.
