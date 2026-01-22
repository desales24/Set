# **Langkah Full Laravel + MySQL (Development, Ubuntu)**

## **1. Install MySQL**

1. Update package:

```bash
sudo apt update
```

2. Install MySQL Server:

```bash
sudo apt install mysql-server
```

## ubah use dan juga password

```
CREATE USER 'fans'@'localhost' IDENTIFIED BY 'frans1234';
GRANT ALL PRIVILEGES ON laravel_db.* TO 'frans'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```
3. Amankan instalasi:

```bash
sudo mysql_secure_installation
```

* Pilih “Y” untuk security setup
* Set root password
* Hapus user anonim
* Nonaktifkan login root dari remote
* Hapus database test
* Reload privilege tables

4. Cek MySQL berjalan:

```bash
sudo systemctl status mysql
```

Kalau belum aktif:

```bash
sudo systemctl start mysql
sudo systemctl enable mysql
```

---

## **2. Buat Database dan User untuk Laravel**

1. Masuk ke MySQL:

```bash
sudo mysql -u root -p
```

2. Buat database (misal `laravel_db`):

```sql
CREATE DATABASE laravel_db;
```

3. Buat user baru (misal `laravel_user`) dengan password:

```sql
CREATE USER 'laravel_user'@'localhost' IDENTIFIED BY 'passwordku';
GRANT ALL PRIVILEGES ON laravel_db.* TO 'laravel_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

> Ganti `passwordku` dengan password yang aman.

---

## **3. Install PHP dan Ekstensi untuk Laravel**

1. Install PHP + MySQL extension:

```bash
sudo apt install php php-cli php-mbstring php-bcmath php-xml php-curl php-mysql unzip
```

2. Cek versi PHP:

```bash
php -v
```

* Pastikan minimal PHP 8.x sesuai requirement Laravel.

---

## **4. Install Composer**

Composer diperlukan untuk install Laravel:

```bash
sudo apt install composer
```

Cek versi:

```bash
composer -V
```

---

## **5. Buat Project Laravel Baru**

1. Masuk folder development (misal `~/projects`):

```bash
cd ~/projects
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

## **6. Konfigurasi Database Laravel**

1. Buka file `.env` di folder project:

```bash
nano .env
```

2. Ubah bagian database sesuai MySQL yang sudah dibuat:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=laravel_user
DB_PASSWORD=passwordku
```

---

## **7. Jalankan Migration (Cek Koneksi)**

Laravel punya migrasi default untuk tabel `users`, `migrations` dll:

```bash
php artisan migrate
```

* Jika muncul pesan **“Migration table created successfully”**, berarti Laravel sudah berhasil terhubung ke MySQL.

---

## **8. Jalankan Laravel Development Server**

* Paling gampang pakai built-in server:

```bash
php artisan serve
```

* Akan muncul URL: `http://127.0.0.1:8000`
* Buka di browser → Laravel welcome page muncul ✅

> Opsional: Kalau mau pakai **Apache**:
>
> * Install Apache: `sudo apt install apache2 libapache2-mod-php`
> * Letakkan project Laravel di `/var/www/html/myapp/public`
> * Pastikan `AllowOverride All` untuk `.htaccess` Laravel
> * Restart Apache: `sudo systemctl restart apache2`

---

## **9. Opsional: Tes Koneksi Database dari Browser**

Buat route test di `routes/web.php`:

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

* Buka `http://127.0.0.1:8000/db-test`
* Kalau muncul “Koneksi MySQL berhasil!”, setup selesai.

---

✅ **Sekarang Laravel + MySQL sudah siap digunakan untuk development di Ubuntu.**

* Semua coding Laravel bisa langsung jalan.
* Nggak perlu konfigurasi FPM untuk development.

---
