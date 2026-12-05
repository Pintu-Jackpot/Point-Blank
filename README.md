# Setup & Fix Windows 7 Lite di VMware (Untuk Z-Launcher & MacroRecorder)

Catatan pribadi buat setup ulang Windows 7 Lite di VMware kalau suatu saat bikin VM baru. Karena ISO Windows 7 Lite banyak fitur bawaan yang dipangkas, beberapa file sistem dan runtime wajib dipasang manual dulu sebelum buka **Z-Launcher (Zepetto)** atau **MacroRecorder**.

---

## Bahan yang Wajib Disiapkan Dulu
Simpan semua file ini di **Desktop** VMware sebelum mulai:
1. `NDP48-x86-x64-AllOS-ENU.exe` (Installer .NET Framework 4.8)
2. `roots.sst` (File sertifikat root yang di-export dari Windows asli pakai perintah `certutil -generateSSTFromWU roots.sst`)
3. `vcredist2015_2017_2019_2022_x86.exe` & `vcredist2015_2017_2019_2022_x64.exe`
4. `Windows6.1-KB2999226-x64.msu` (Syarat wajib Visual C++ 2015–2022)
5. `Windows6.1-KB968211-x64-RefreshPkg.msu` (Bahan untuk ambil file `MFPlat.DLL`)

> **Catatan:** Semua perintah di bawah dijalankan lewat **CMD (Run as administrator)**.

---

## 1. Pasang Sertifikat & .NET Framework 4.8
Biar installer .NET 4.8 nggak gagal karena sertifikat kedaluwarsa:
1. Klik 2x file **`roots.sst`** di Desktop > buka folder **Certificates**.
2. Cari **`Microsoft Root Certificate Authority 2010`** dan **`Microsoft Root Certificate Authority 2011`**.
3. Klik kanan masing-masing > **All Tasks** > **Export...** > pilih **DER encoded binary X.509 (.CER)** > simpan ke Desktop dengan nama **`ms2010.cer`** dan **`ms2011.cer`**.
4. Masukkan lewat CMD:
   ```cmd
   certutil -addstore -f root "%USERPROFILE%\Desktop\ms2010.cer"
   certutil -addstore -f root "%USERPROFILE%\Desktop\ms2011.cer"
   ```
5. Jalankan **`NDP48-x86-x64-AllOS-ENU.exe`** sampai selesai.

---

## 2. Pasang KB2999226 & Visual C++ 2015–2022
Karena Windows Update di Win7 Lite mati, suntikkan `KB2999226` lewat CMD:
```cmd
mkdir C:\kb2999226
expand -F:* "%USERPROFILE%\Desktop\Windows6.1-KB2999226-x64.msu" C:\kb2999226
dism /online /add-package /packagepath:"C:\kb2999226\Windows6.1-KB2999226-x64.cab"
```
Setelah selesai, instal **`vcredist2015_2017_2019_2022_x86.exe`** dan **`vcredist2015_2017_2019_2022_x64.exe`**.

---

## 3. Fix Error `MFPlat.DLL is missing`
Langsung ekstrak dan salin file `mf*.dll` ke folder sistem tanpa perlu install paket lengkap:
```cmd
mkdir C:\kb968211 C:\mf_files
expand -F:* "%USERPROFILE%\Desktop\Windows6.1-KB968211-x64-RefreshPkg.msu" C:\kb968211
expand -F:* "C:\kb968211\Windows6.1-KB968211-x64-RefreshPkg.cab" C:\mf_files
for /d %d in ("C:\mf_files\amd64_*") do copy /y "%d\mf*.dll" "C:\Windows\System32\" 2>nul
for /d %d in ("C:\mf_files\x86_*") do copy /y "%d\mf*.dll" "C:\Windows\SysWOW64\" 2>nul
```
**Restart VMware** setelah tahap ini selesai.

---

## 4. Fix Error MacroRecorder (`A referral was returned from the server`)
Matikan pembatasan *uiAccess* lewat CMD, lalu restart VM:
```cmd
reg add "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v "ValidateAdminCodeSignatures" /t REG_DWORD /d 0 /f
```

---

## 5. Rapikan Tampilan & Bersihkan File Sisa
* **Ganti foto profil akun pakai `OEMLogo.bmp`:**
  ```cmd
  copy /y "C:\Windows\System32\OEMLogo.bmp" "C:\ProgramData\Microsoft\User Account Pictures\user.bmp"
  copy /y "C:\Windows\System32\OEMLogo.bmp" "%TEMP%\%COMPUTERNAME%+%USERNAME%.bmp"
  ```
* **Sembunyikan akun Guest dari Control Panel:**
  ```cmd
  reg add "HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Winlogon\SpecialAccounts\UserList" /v "Guest" /t REG_DWORD /d 0 /f
  ```
* **Sembunyikan lagi folder sistem (seperti `ProgramData`) & refresh Explorer:**
  ```cmd
  reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" /v "Hidden" /t REG_DWORD /d 2 /f
  reg add "HKCU\Software\Microsoft\Windows\CurrentVersion\Explorer\Advanced" /v "ShowSuperHidden" /t REG_DWORD /d 0 /f
  taskkill /f /im explorer.exe && start explorer.exe
  ```
* **Bersihkan sisa ekstrak di `C:\`:** Hapus folder **`kb2999226`**, **`kb968211`**, dan **`mf_files`** saja (jangan hapus folder lain).
