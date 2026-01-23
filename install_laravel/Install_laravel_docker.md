### **Langkah-langkah Membuat Proyek Laravel di Docker**

---

### **1. Persiapkan Docker dan Docker Compose**

Pertama, pastikan kamu memiliki **Docker** dan **Docker Compose** yang terinstal di sistem Ubuntu kamu.

Jika Docker belum terinstal, kamu bisa mengikuti [panduan instalasi Docker](https://docs.docker.com/engine/install/ubuntu/) di situs resmi Docker.

Jika Docker Compose belum terinstal, kamu bisa mengikuti [panduan instalasi Docker Compose](https://docs.docker.com/compose/install/).

---

### **2. Membuat Folder untuk Proyek Laravel**

Buat folder untuk proyek Laravel yang akan kita buat di dalam Docker. Misalnya, kita buat folder **`laravel-docker`**.

```bash
mkdir ~/laravel-docker
cd ~/laravel-docker
```

---

### **3. Buat `Dockerfile` untuk PHP-FPM dan Composer**

Buat file `Dockerfile` di dalam folder proyek untuk mengonfigurasi PHP 8.3 FPM dan Composer.

```bash
touch Dockerfile
```

Isi file `Dockerfile` dengan konfigurasi berikut:

```dockerfile
# Menggunakan PHP 8.3 FPM sebagai base image
FROM php:8.3-fpm

# Install dependensi yang diperlukan untuk Laravel
RUN apt-get update && apt-get install -y \
    libpng-dev \
    libjpeg-dev \
    libfreetype6-dev \
    libzip-dev \
    unzip \
    git \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install gd zip pdo pdo_mysql

# Install Composer di container
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

# Set working directory di dalam container
WORKDIR /var/www

# Copy aplikasi Laravel ke dalam container
COPY . .

# Install dependensi Laravel dengan Composer
RUN composer install

# Set permission agar folder storage dan cache dapat ditulis oleh web server
RUN chown -R www-data:www-data /var/www/storage /var/www/bootstrap/cache
```

---

### **4. Buat `docker-compose.yml`**

Selanjutnya, buat file `docker-compose.yml` untuk mengonfigurasi layanan **PHP-FPM**, **MySQL**, dan **Nginx** di dalam Docker.

```bash
touch docker-compose.yml
```

Isi file `docker-compose.yml` dengan konfigurasi berikut:

```yaml
version: '3.8'

services:
  # Service untuk Laravel app (PHP-FPM)
  app:
    build:
      context: .
    container_name: laravel_app
    volumes:
      - .:/var/www
    networks:
      - laravel_network
    depends_on:
      - db
    environment:
      - DB_HOST=db
      - DB_PORT=3306
      - DB_DATABASE=laravel_db
      - DB_USERNAME=laravel_user
      - DB_PASSWORD=password

  # Service untuk MySQL
  db:
    image: mysql:5.7
    container_name: laravel_db
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: laravel_db
      MYSQL_USER: laravel_user
      MYSQL_PASSWORD: password
    ports:
      - "3306:3306"
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - laravel_network

  # Service untuk Nginx
  nginx:
    image: nginx:latest
    container_name: laravel_nginx
    ports:
      - "8080:80"
    volumes:
      - .:/var/www
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
    networks:
      - laravel_network
    depends_on:
      - app

volumes:
  db_data:

networks:
  laravel_network:
    driver: bridge
```

---

### **5. Buat Konfigurasi Nginx**

Buat folder `nginx` dan file **`default.conf`** untuk konfigurasi Nginx.

```bash
mkdir nginx
touch nginx/default.conf
```

Isi file **`nginx/default.conf`** dengan konfigurasi Nginx berikut:

```nginx
server {
    listen 80;
    server_name localhost;
    
    root /var/www/public;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        fastcgi_pass app:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME /var/www$fastcgi_script_name;
        include fastcgi_params;
    }

    location ~ /\.ht {
        deny all;
    }
}
```

---

### **6. Membuat Proyek Laravel dengan Composer**

Sekarang, kita akan menggunakan **Composer** di dalam Docker untuk membuat proyek Laravel baru. Jalankan perintah berikut:

```bash
docker-compose run --rm app composer create-project --prefer-dist laravel/laravel projek
```

Penjelasan:

* Perintah ini akan menginstal **Laravel** di dalam folder `projek` di dalam proyek kamu.

Setelah perintah ini selesai, folder `projek` akan terisi dengan aplikasi Laravel yang baru.

---

### **7. Menyiapkan `.env` untuk Laravel**

Sekarang kita perlu menyiapkan file `.env` untuk Laravel. Setelah proyek Laravel selesai dibuat, masuk ke dalam folder proyek:

```bash
cd projek
```

Buka file `.env` dan ubah konfigurasi database agar sesuai dengan Docker:

```env
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=laravel_user
DB_PASSWORD=password
```

* **`DB_HOST`** harus diset ke nama service `db` yang ada di dalam Docker Compose (`db`).
* **`DB_USERNAME`** dan **`DB_PASSWORD`** sesuai dengan yang telah kita atur di konfigurasi MySQL pada Docker Compose.

---

### **8. Menjalankan Layanan Docker**

Sekarang, jalankan semua layanan Docker dengan perintah berikut:

```bash
docker-compose up -d
```

Perintah ini akan menjalankan:

* **PHP-FPM** untuk menjalankan Laravel.
* **MySQL** sebagai database.
* **Nginx** untuk melayani aplikasi Laravel.

---

### **9. Akses Aplikasi Laravel di Browser**

Setelah Docker berjalan, kamu bisa mengakses aplikasi Laravel di browser dengan mengunjungi:

```
http://localhost:8080
```

Jika semuanya berhasil, kamu akan melihat halaman **Welcome to Laravel**.

---

### **10. Menjalankan Migrasi Database**

Setelah berhasil menjalankan Laravel, kamu bisa menjalankan migrasi untuk membuat tabel di database. Masuk ke dalam container `app` dengan perintah berikut:

```bash
docker-compose exec app bash
```

Kemudian, jalankan migrasi database:

```bash
php artisan migrate
```

---

### **11. Menginstal Filament (Admin Panel)**

Setelah Laravel berjalan, kita akan menginstal **Filament** untuk membuat admin panel.

1. Masuk ke dalam container `app` (jika belum masuk):

   ```bash
   docker-compose exec app bash
   ```

2. Instal Filament dengan Composer:

   ```bash
   composer require filament/filament
   ```

3. Publikasikan konfigurasi dan file assets Filament:

   ```bash
   php artisan filament:install
   ```

4. Buat super admin (jika perlu):

   ```bash
   php artisan make:filament-user
   ```

Masukkan **email** dan **password** untuk akun admin.

---

### **12. Akses Admin Panel Filament**

Sekarang kamu bisa mengakses **panel admin Filament** di:

```
http://localhost:8080/admin
```

Login menggunakan email dan password yang kamu buat saat menjalankan perintah `php artisan make:filament-user`.

---

### **Ringkasan Langkah-langkah**

1. **Buat folder proyek Laravel** (`~/laravel-docker`).
2. **Buat Dockerfile** untuk PHP 8.3 FPM dan Composer.
3. **Buat file `docker-compose.yml`** untuk PHP-FPM, MySQL, dan Nginx.
4. **Buat file konfigurasi Nginx** untuk Laravel.
5. **Buat proyek Laravel** dengan Composer di dalam Docker.
6. **Sesuaikan file `.env` Laravel** untuk database Docker.
7. **Jalankan Docker** menggunakan `docker-compose up -d`.
8. **Akses Laravel** di `http://localhost:8080`.
9. **Menjalankan migrasi** menggunakan `php artisan migrate`.
10. **Instal Filament** untuk membuat admin panel.
11. **Akses panel admin Filament** di `http://localhost:8080/admin`.

---

Dengan langkah-langkah ini, kamu sekarang memiliki **Laravel** yang berjalan di **Docker** dengan **Filament Admin Panel**. 
