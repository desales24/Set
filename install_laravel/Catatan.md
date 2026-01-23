Berikut adalah **ringkasan solusi** untuk masalah `RuntimeException` pada Filament Log Viewer:

---

### **Masalah**:

Error `RuntimeException - Internal Server Error` muncul pada halaman `/admin/logs` karena path log yang terduplikasi:

```
The log(s) could not be located at: /var/www/html/storage/logs//var/www/html/storage/logs/laravel.log
```

---

### **Penyebab Utama**:

1. **Bug pada Driver `raw`**: Path log yang duplikat karena path lengkap digabungkan lagi.
2. **Masalah Cross-Platform**: Path handling yang hanya mengganti backslash (`\`) untuk Windows, gagal di Linux/Docker.
3. **Kesalahan Concatenation Path**: Path ganda yang menyebabkan log tidak ditemukan.

---

### **Solusi**:

1. **Buat Konfigurasi Custom untuk Filament Log Viewer**:

   * Buat file `src/config/filament-log-viewer.php` untuk override konfigurasi.

2. **Ubah Driver dari `raw` ke `single`**:

   * Ubah variabel di `.env` menjadi `FILAMENT_LOG_VIEWER_DRIVER=single`.
   * Driver `single` lebih stabil dan menghindari bug pada path.

3. **Clear Cache Laravel**:

   * Jalankan perintah:

     ```bash
     docker exec pemweb php artisan config:cache
     docker exec pemweb php artisan cache:clear
     ```

---

### **Hasil Setelah Perbaikan**:

* **Status**: 200 OK
* **Log**: Berhasil menampilkan log dari `storage/logs/laravel.log` tanpa error.
* **Driver**: Digunakan driver `single`, yang stabil dan sesuai.

---

### **Konfigurasi yang Diterapkan**:

* `.env`:

  ```env
  FILAMENT_LOG_VIEWER_DRIVER=single
  LOG_CHANNEL=stack
  LOG_STACK=single
  ```

* `filament-log-viewer.php`:

  ```php
  'driver' => env('FILAMENT_LOG_VIEWER_DRIVER', env('LOG_CHANNEL', 'stack')),
  'storage_path' => env('FILAMENT_LOG_VIEWER_STORAGE_PATH', storage_path('logs')),
  ```

---

### **Catatan**:

* Pastikan hak akses folder `storage/logs/` sudah benar (755 untuk folder, 644 untuk file).
* Hindari penggunaan driver `raw` karena rentan terhadap bug cross-platform.

---

**Status**: **Selesai dan diperbaiki**
