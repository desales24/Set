## **1️⃣ Install MySQL Server (Root)**

Update sistem dan install MySQL Server:

```bash
sudo apt update
sudo apt install -y mysql-server
sudo systemctl enable --now mysql
sudo systemctl status mysql
```

✅ **Pastikan status MySQL muncul sebagai `active (running)`**.

---

## **2️⃣ Amankan MySQL**

Jalankan perintah berikut untuk mengamankan instalasi MySQL:

```bash
sudo mysql_secure_installation
```

Jawab **"Y"** untuk semua pertanyaan yang muncul:

* Set root password
* Hapus user anonim
* Nonaktifkan login root dari remote
* Hapus database `test`
* Reload privilege tables

> **Catatan:** Simpan password root MySQL dengan aman.

---

## **3️⃣ Buat Database & User untuk Laravel**

Masuk ke MySQL menggunakan user `root`:

```bash
sudo mysql -u root -p
```

Kemudian buat database dan user untuk Laravel:

```sql
CREATE DATABASE laravel_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'laravel_user'@'localhost' IDENTIFIED BY 'passwordku';
GRANT ALL PRIVILEGES ON laravel_db.* TO 'laravel_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

> **Catatan:** Ganti `passwordku` dengan password yang aman untuk user `laravel_user`.

---

## **4️⃣ Konfigurasi Laravel untuk MySQL (User Dev)**

Masuk ke direktori proyek Laravel milik user `dev` dan ubah file `.env` untuk mengkonfigurasi Laravel menggunakan database yang baru saja dibuat:

```bash
su - dev
cd ~/belajar-laravel
nano .env
```

Ubah bagian konfigurasi database di `.env`:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=laravel_user
DB_PASSWORD=passwordku
```

Simpan perubahan tersebut.

---

## **5️⃣ Install PHP MySQL Extension (PHP-FPM)**

Jika belum terinstall, pastikan untuk menginstall ekstensi PHP untuk MySQL:

```bash
sudo apt install php8.3-mysql -y
```

Kemudian clear cache Laravel:

```bash
php artisan config:clear
php artisan cache:clear
```

---

## **6️⃣ Cek Koneksi & Jalankan Migration**

Sekarang cek apakah koneksi berhasil dengan menjalankan migration:

```bash
php artisan migrate
```

✅ Jika muncul pesan: **`Migration table created successfully`**, maka koneksi ke MySQL berhasil.

---

## **7️⃣ Test Koneksi via Browser (Opsional)**

Tambahkan route untuk menguji koneksi ke database di `routes/web.php`:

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

Akses URL berikut di browser:

```
http://127.0.0.1:8000/db-test
```

✅ Jika berhasil, halaman akan menampilkan: **Koneksi MySQL berhasil!**