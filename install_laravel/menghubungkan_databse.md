# 🟢 Langkah Instalasi MySQL + Laravel Connection

## **1️⃣ Install MySQL Server (Root)**

```bash
sudo apt update
sudo apt install -y mysql-server
sudo systemctl enable --now mysql
```

Cek status MySQL:

```bash
sudo systemctl status mysql
```

✅ Harus muncul `active (running)`

---

## **2️⃣ Amankan Instalasi MySQL**

```bash
sudo mysql_secure_installation
```

Jawab **“Y” semua** (Yes) untuk opsi berikut:

1. Set root password
2. Hapus user anonim
3. Nonaktifkan login root dari remote
4. Hapus database test
5. Reload privilege tables

> Catatan: ingat password root yang kamu buat.

---

## **3️⃣ Buat Database & User Laravel**

Masuk MySQL sebagai root:

```bash
sudo mysql -u root -p
```

Lalu jalankan perintah SQL berikut:

```sql
CREATE DATABASE laravel_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'laravel_user'@'localhost' IDENTIFIED BY 'passwordku';
GRANT ALL PRIVILEGES ON laravel_db.* TO 'laravel_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

> Ganti `passwordku` dengan password yang aman.

---

## **4️⃣ Buat Project Laravel (User Dev)**

### Masuk user dev:

```bash
su - dev
whoami
```

✅ Output: `dev`

### Install Laravel (jika belum):

```bash
composer global require laravel/installer
export PATH="$HOME/.config/composer/vendor/bin:$PATH"
laravel -V
```

### Buat project baru:

```bash
cd ~
laravel new belajar-laravel
cd belajar-laravel
```

---

## **5️⃣ Konfigurasi Database Laravel**

Buka file `.env` di project:

```bash
nano .env
```

Ubah bagian database sesuai MySQL yang dibuat:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=laravel_user
DB_PASSWORD=passwordku
```

Simpan dan keluar (`CTRL+O`, `ENTER`, `CTRL+X` di nano).

---

## **6️⃣ Cek Koneksi & Jalankan Migration**

```bash
php artisan migrate
```

* Jika muncul:

```
Migration table created successfully.
```

→ Laravel sudah berhasil terhubung ke MySQL.

---

## **7️⃣ Test Koneksi via Browser (Opsional)**

Tambahkan route di `routes/web.php`:

```php
Route::get('/db-test', function() {
    try {
        DB::connection()->getPdo();
        return 'Koneksi MySQL berhasil!';
    } catch (\Exception $e) {
        return 'Koneksi MySQL gagal: ' . $e->getMessage();
    }
});
```

Buka browser:

```
http://127.0.0.1:8000/db-test
```

✅ Muncul: **Koneksi MySQL berhasil!**

---

## **8️⃣ Troubleshooting**

1. **Access denied**

   * Pastikan `DB_USERNAME` & `DB_PASSWORD` di `.env` sama dengan MySQL.
2. **Driver MySQL tidak ada**

   * Install PHP MySQL extension:

   ```bash
   sudo apt install php8.3-mysql -y
   ```

   * Restart server atau reload artisan config:

   ```bash
   php artisan config:clear
   php artisan cache:clear
   ```