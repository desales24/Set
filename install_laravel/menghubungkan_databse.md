## **1️⃣ Install MySQL Server (root)**

```bash
sudo apt update
sudo apt install -y mysql-server
sudo systemctl enable --now mysql
sudo systemctl status mysql
```

✅ Pastikan muncul `active (running)`

---

## **2️⃣ Amankan MySQL**

```bash
sudo mysql_secure_installation
```

Jawab **“Y”** semua:

* Set root password
* Hapus user anonim
* Nonaktifkan login root dari remote
* Hapus database test
* Reload privilege tables

> Catatan: simpan password root MySQL.

---

## **3️⃣ Buat Database & User Laravel**

Masuk MySQL root:

```bash
sudo mysql -u root -p
```

Lalu jalankan SQL:

```sql
CREATE DATABASE laravel_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'laravel_user'@'localhost' IDENTIFIED BY 'passwordku';
GRANT ALL PRIVILEGES ON laravel_db.* TO 'laravel_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

> Ganti `passwordku` dengan password yang aman.

---

## **4️⃣ Konfigurasi Laravel untuk MySQL (user dev)**

Masuk dev:

```bash
su - dev
cd ~/belajar-laravel
nano .env
```

Ubah bagian database:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=laravel_user
DB_PASSWORD=passwordku
```

Simpan dan keluar.

---

## **5️⃣ Cek Koneksi & Jalankan Migration**

```bash
php artisan migrate
```

✅ Jika muncul `Migration table created successfully` → koneksi berhasil.

---

## **6️⃣ Test Koneksi via Browser (Opsional)**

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

Akses:

```
http://127.0.0.1:8000/db-test
```

✅ Muncul: **Koneksi MySQL berhasil!**

---

## **7️⃣ Troubleshooting**

1. **Access denied** → pastikan `DB_USERNAME` & `DB_PASSWORD` di `.env` sama dengan MySQL.
2. **Driver MySQL tidak ada** → install PHP extension:

```bash
sudo apt install php8.3-mysql -y
php artisan config:clear
php artisan cache:clear
```