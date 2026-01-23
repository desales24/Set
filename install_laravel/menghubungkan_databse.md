# **Langkah Full Laravel + MySQL (Development, Ubuntu) – Versi Lengkap**

## **1. Update & Upgrade Sistem**

Sebelum mulai, pastikan sistem up-to-date:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install software-properties-common -y
```

---

## **2. Install MySQL**

1. Install MySQL Server:

```bash
sudo apt install mysql-server -y
```

2. Amankan instalasi:

```bash
sudo mysql_secure_installation
```

* Pilih “Y” untuk semua opsi
* Buat root password
* Hapus user anonim
* Nonaktifkan login root dari remote
* Hapus database test
* Reload privilege tables

3. Cek status MySQL:

```bash
sudo systemctl status mysql
sudo systemctl enable --now mysql
```

---

## **3. Buat Database & User untuk Laravel**

```bash
sudo mysql -u root -p
```

```sql
CREATE DATABASE laravel_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'laravel_user'@'localhost' IDENTIFIED BY 'passwordku';
GRANT ALL PRIVILEGES ON laravel_db.* TO 'laravel_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

> Gunakan charset `utf8mb4` supaya mendukung emoji & karakter internasional.

---

## **4. Install PHP + Ekstensi Laravel**

Laravel membutuhkan PHP minimal 8.x. Install PHP & ekstensi:

```bash
sudo apt install php php-cli php-mbstring php-bcmath php-xml php-curl php-mysql php-zip php-gd unzip curl git -y
```

Cek versi PHP:

```bash
php -v
```

> Opsional untuk development: install `php-xdebug` untuk debugging.

---

## **5. Install Composer**

```bash
sudo apt install composer -y
```

Cek versi:

```bash
composer -V
```

> Composer adalah dependency manager untuk Laravel.

---

## **6. Install Node.js & NPM (Opsional untuk Frontend)**

Laravel Mix dan asset compiling butuh Node.js:

```bash
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
node -v
npm -v
```

> Laravel 10+ biasanya kompatibel dengan Node 16+.

---

## **7. Buat Project Laravel Baru**

1. Masuk folder development:

```bash
mkdir -p ~/projects && cd ~/projects
```

2. Buat project Laravel:

```bash
composer create-project laravel/laravel myapp
```

3. Masuk ke folder project:

```bash
cd myapp
```

---

## **8. Konfigurasi Database Laravel**

Edit file `.env`:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=laravel_user
DB_PASSWORD=passwordku
```

> Pastikan environment development menggunakan `APP_ENV=local` dan `APP_DEBUG=true`.

---

## **9. Jalankan Migration (Cek Koneksi)**

```bash
php artisan migrate
```

Jika sukses, akan muncul tabel default `users`, `password_resets`, dll.

---

## **10. Jalankan Laravel Development Server**

```bash
php artisan serve
```

Buka di browser: `http://127.0.0.1:8000` → halaman welcome Laravel muncul.

> Opsional Apache/Nginx:
>
> * Apache: `sudo apt install apache2 libapache2-mod-php -y`
> * Nginx: `sudo apt install nginx php-fpm -y`
>
> Jangan lupa setting `DocumentRoot` ke `myapp/public`.

---

## **11. Install Laravel Breeze / Jetstream (Opsional)**

Jika ingin fitur auth siap pakai:

```bash
composer require laravel/breeze --dev
php artisan breeze:install
npm install && npm run dev
php artisan migrate
```

---

## **12. Konfigurasi Debugging & Logging**

1. Pastikan di `.env`:

```dotenv
APP_ENV=local
APP_DEBUG=true
LOG_CHANNEL=stack
```

2. Opsional: install Xdebug:

```bash
sudo apt install php-xdebug -y
```

3. Cek:

```bash
php -v
php -m | grep xdebug
```

---

## **13. Test Koneksi Database dari Browser**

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

Buka `http://127.0.0.1:8000/db-test` → pastikan berhasil.

---

## **14. (Opsional) Install Git & Buat Repository**

```bash
sudo apt install git -y
git init
git add .
git commit -m "Initial commit"
```

> Berguna untuk version control dan kolaborasi.

✅ **Sekarang Laravel + MySQL + Node.js + Composer siap untuk development di Ubuntu.**