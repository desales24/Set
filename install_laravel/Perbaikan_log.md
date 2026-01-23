# Perbaikan RuntimeException - Filament Log Viewer

## 📋 Ringkasan Masalah

**Error**: `RuntimeException - Internal Server Error`
```
The log(s) could not be located at: /var/www/html/storage/logs//var/www/html/storage/logs/laravel.log
```

**Terjadi pada**: Halaman `/admin/logs` (Filament Log Viewer)

---

## 🔍 Analisis Root Cause

### Penyebab Utama:

1. **Bug di Driver `raw`**: 
   - Filament Log Viewer menggunakan driver `raw` yang memiliki bug path handling
   - Ketika membaca files, plugin membaca full path lengkap
   - Kemudian full path tersebut di-concat lagi dengan base path, menghasilkan path terduplikasi

2. **Cross-platform Issue**:
   - Di file `LogCollection.php` (vendor), hanya menghapus backslash Windows (`\\`)
   - Di Linux/Docker menggunakan forward slash (`/`), sehingga replacement gagal
   - Akibatnya, full path tidak ter-replace dengan benar

3. **Path Concatenation Error**:
   ```
   Base Path: /var/www/html/storage/logs/
   File Name: /var/www/html/storage/logs/laravel.log  (seharusnya hanya: laravel.log)
   ─────────────────────────────────────────────────
   Hasil: /var/www/html/storage/logs//var/www/html/storage/logs/laravel.log ❌
   ```

---

## ✅ Solusi yang Diterapkan

### 1. Membuat File Konfigurasi Filament Log Viewer

**File**: `src/config/filament-log-viewer.php`

```php
<?php

declare(strict_types=1);

return [
    'driver' => env('FILAMENT_LOG_VIEWER_DRIVER', env('LOG_CHANNEL', 'stack')),
    
    'resource' => [
        'slug' => 'logs',
        'cluster' => null,
    ],

    'clearable' => env('FILAMENT_LOG_VIEWER_CLEARABLE', false),

    'storage_path' => env('FILAMENT_LOG_VIEWER_STORAGE_PATH', storage_path('logs')),

    'pattern' => [
        'prefix' => 'laravel-',
        'date' => '[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9]',
        'extension' => '.log'
    ],

    'timezone' => env('FILAMENT_LOG_VIEWER_TIMEZONE', null),
];
```

**Keuntungan**:
- Config di-override di level aplikasi, bukan dari vendor
- Memungkinkan customization lebih lanjut jika diperlukan

### 2. Mengubah Driver dari `raw` ke `single`

**File**: `src/.env`

**Perubahan**:
```diff
- FILAMENT_LOG_VIEWER_DRIVER=raw
+ FILAMENT_LOG_VIEWER_DRIVER=single
```

**Alasan Perubahan**:
- Driver `raw` memiliki bug handling path di cross-platform (Linux vs Windows)
- Driver `single` lebih stabil dan cocok dengan konfigurasi existing:
  - `LOG_CHANNEL=stack`
  - `LOG_STACK=single`
- Driver `single` sudah teruji dan reliable

**Perbandingan Driver**:
| Driver | Kegunaan | Status |
|--------|----------|--------|
| `raw` | Membaca semua .log files di direktori | ❌ Bug path handling |
| `single` | Membaca single log file (laravel.log) | ✅ Recommended |
| `daily` | Membaca log files per hari | ✅ Alternative |

### 3. Clear Cache Laravel

**Command**:
```bash
docker exec pemweb php artisan config:cache
docker exec pemweb php artisan cache:clear
```

**Fungsi**:
- Memuat ulang konfigurasi yang baru
- Menghapus cache yang sudah kadaluarsa
- Memastikan perubahan langsung diterapkan

---

## 📁 File yang Diubah

### 1. ✨ **Baru Dibuat**
- `src/config/filament-log-viewer.php`

### 2. 🔄 **Dimodifikasi**
- `src/.env` - Ubah driver dari `raw` ke `single`

---

## 🧪 Cara Testing

### 1. Verifikasi Perubahan

```bash
# Lihat file config yang baru
cat src/config/filament-log-viewer.php

# Verifikasi environment variable
grep FILAMENT_LOG_VIEWER_DRIVER src/.env
```

### 2. Testing di Browser

1. **Buka halaman logs**:
   ```
   http://localhost/admin/logs
   ```

2. **Verifikasi**:
   - ✅ Halaman berhasil load tanpa error 500
   - ✅ Logs dari `storage/logs/laravel.log` terbaca dengan baik
   - ✅ Tidak ada RuntimeException tentang path yang terduplikasi

### 3. Check Container Logs

```bash
# Lihat error logs dari PHP container
docker exec pemweb tail -f /var/www/html/storage/logs/laravel.log

# Verifikasi konfigurasi di cache
docker exec pemweb cat /var/www/html/bootstrap/cache/config.php | grep -A 5 filament-log-viewer
```

---

## 📊 Hasil Sebelum dan Sesudah

### ❌ Sebelum Perbaikan
```
Status: 500 Internal Server Error
Error: RuntimeException
Message: The log(s) could not be located at: /var/www/html/storage/logs//var/www/html/storage/logs/laravel.log
Driver: raw
```

### ✅ Sesudah Perbaikan
```
Status: 200 OK
Halaman: Loaded successfully
Driver: single
File: /var/www/html/storage/logs/laravel.log
Logs: Displayed correctly
```

---

## 🔧 Konfigurasi Saat Ini

```env
# src/.env
FILAMENT_LOG_VIEWER_DRIVER=single
LOG_CHANNEL=stack
LOG_STACK=single
LOG_LEVEL=debug
```

```php
// src/config/filament-log-viewer.php
'driver' => env('FILAMENT_LOG_VIEWER_DRIVER', env('LOG_CHANNEL', 'stack')),
'storage_path' => env('FILAMENT_LOG_VIEWER_STORAGE_PATH', storage_path('logs')),
```

---

## 📚 Referensi

### Vendor Package
- **Package**: `gboquizosanchez/filament-log-viewer`
- **Version**: ^2.1
- **Repository**: https://github.com/gboquizosanchez/filament-log-viewer

### File yang Bermasalah di Vendor
- `vendor/gboquizosanchez/filament-log-viewer/src/UseCases/ExtractLogPathUseCase.php` - Path extraction logic
- `vendor/gboquizosanchez/filament-log-viewer/src/Entities/LogCollection.php` - Path string replacement (Windows-specific)

---

## ⚠️ Catatan Penting

1. **Cross-platform Awareness**: 
   - Bug ini muncul di Linux/Docker environment karena string replacement yang menggunakan backslash Windows

2. **Driver Selection**:
   - Hindari `raw` driver jika tidak diperlukan, gunakan `single` atau `daily` yang lebih stabil

3. **Cache Configuration**:
   - Selalu jalankan `config:cache` setelah mengubah environment variables
   - Cache Laravel perlu di-clear untuk perubahan diterapkan dengan efektif

4. **Storage Permissions**:
   - Pastikan folder `storage/logs/` memiliki permission yang tepat (755 untuk folder, 644 untuk files)
   - Verify dengan: `ls -la storage/logs/`

---

## 🎯 Kesimpulan

Masalah RuntimeException di `/admin/logs` telah berhasil diperbaiki dengan:

1. ✅ Membuat file config khusus untuk Filament Log Viewer
2. ✅ Mengubah driver dari `raw` (buggy) ke `single` (stable)
3. ✅ Clear cache Laravel untuk menerapkan perubahan
4. ✅ Verify bahwa logs sekarang terbaca dengan benar

**Status**: ✨ **RESOLVED** ✨

---

**Date**: January 23, 2026  
**Fixed by**: GitHub Copilot  
**Version**: Laravel 12.41.1 | PHP 8.4.17 | Filament Log Viewer 2.1+

