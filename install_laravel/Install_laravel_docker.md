### **1. Persiapan Awal**

Sebelum kita mulai, pastikan kamu sudah menginstal hal-hal berikut di sistem Ubuntu kamu:

* **Docker Desktop** (untuk manajemen container)
* **Docker Compose** (untuk mengelola layanan-layanan yang berbeda dalam container)
* **Composer** (hanya dibutuhkan jika ingin menginstal Composer secara lokal, tapi kita akan menggunakan Composer di dalam container)

Jika Docker Desktop belum terpasang, kamu bisa mengunduhnya dari [Docker Desktop](https://www.docker.com/products/docker-desktop).

### **2. Menyiapkan Folder Proyek Laravel**

Pertama, buat folder baru untuk proyek Laravel kamu di mesin lokal.

```bash
mkdir ~/laravel-docker
cd ~/laravel-docker
```

Ini adalah direktori di mana semua file Docker dan Laravel akan disimpan.

### **3. Membuat `Dockerfile` untuk PHP 8.3 FPM dan Composer**

Buat file bernama **`Dockerfile`** di dalam folder proyek Laravel:

```bash
touch Dockerfile
```

Isi `Dockerfile` dengan konfigurasi berikut:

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

Penjelasan:

* **PHP 8.3 FPM** digunakan sebagai base image.
* Dependensi yang diperlukan untuk Laravel (seperti `gd`, `zip`, dan `pdo_mysql`) diinstal.
* Composer diinstal di dalam container untuk mengelola dependensi Laravel.
* Mengatur hak akses untuk folder `storage` dan `bootstrap/cache` agar bisa ditulis oleh user `www-data` (web server).

### **4. Membuat `docker-compose.yml`**

Sekarang buat file **`docker-compose.yml`** di dalam folder yang sama:

```bash
touch docker-compose.yml
```

Isi **`docker-compose.yml`** dengan konfigurasi berikut:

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

Penjelasan:

* **`app`**: Layanan untuk PHP-FPM yang menjalankan aplikasi Laravel.
* **`db`**: Layanan untuk MySQL yang digunakan oleh Laravel.
* **`nginx`**: Layanan untuk Nginx yang melayani aplikasi Laravel.

### **5. Membuat Konfigurasi Nginx**

Buat folder **`nginx`** dan file konfigurasi **`default.conf`** di dalam folder proyek.

```bash
mkdir nginx
touch nginx/default.conf
```

Isi **`nginx/default.conf`** dengan konfigurasi berikut:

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

Penjelasan:

* **Nginx** akan melayani aplikasi dari folder `public` milik Laravel.
* Semua permintaan `.php` diteruskan ke PHP-FPM yang berjalan di container `app`.

### **6. Menyiapkan `.env` untuk Laravel**

Buka file `.env` di proyek Laravel dan sesuaikan bagian **database** dengan pengaturan Docker yang baru:

```env
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
DB_DATABASE=laravel_db
DB_USERNAME=laravel_user
DB_PASSWORD=password
```

### **7. Membuat Proyek Laravel dengan Composer**

Sekarang saatnya untuk membuat proyek Laravel baru. Jalankan perintah berikut:

```bash
docker-compose run --rm app composer create-project --prefer-dist laravel/laravel projek
```

Penjelasan:

* **`docker-compose run --rm app`**: Menjalankan perintah `composer create-project` di dalam container `app` yang menggunakan PHP-FPM.
* **`projek`**: Nama folder di mana Laravel akan diinstal. Folder ini akan dibuat secara otomatis.

Setelah perintah selesai, **folder `projek`** akan ada di dalam direktori proyek lokal kamu.

### **8. Menjalankan Semua Layanan**

Setelah proyek Laravel selesai dibuat, jalankan semua layanan (PHP, MySQL, Nginx) dengan perintah:

```bash
docker-compose up -d
```

Perintah ini akan:

* Membuat dan menjalankan container untuk **PHP**, **MySQL**, dan **Nginx**.
* **Nginx** akan melayani aplikasi Laravel di port `8080`.

### **9. Akses Laravel di Browser**

Sekarang, kamu dapat mengakses aplikasi Laravel di browser melalui:

```
http://localhost:8080
```

Jika semuanya berjalan dengan benar, kamu akan melihat halaman **Welcome to Laravel**.

### **10. Menjalankan Migrasi Database**

Untuk menjalankan migrasi database (misalnya membuat tabel-tabel yang diperlukan oleh Laravel), kamu harus masuk ke dalam container PHP dan menjalankan perintah Artisan.

Masuk ke dalam container `app`:

```bash
docker-compose exec app bash
```

Kemudian, jalankan perintah migrasi:

```bash
php artisan migrate
```

Ini akan membuat tabel di database MySQL yang sudah kamu konfigurasikan.

### **11. Menghentikan dan Menghapus Container**

Jika kamu selesai dan ingin menghentikan semua container, jalankan:

```bash
docker-compose down
```

Jika kamu ingin menghapus volume (termasuk data MySQL), gunakan:

```bash
docker-compose down -v
```

### **Ringkasan Langkah-langkah**:

1. **Siapkan folder proyek** (`~/laravel-docker`).
2. **Buat Dockerfile** untuk PHP 8.3 FPM dan Composer.
3. **Buat `docker-compose.yml`** untuk PHP-FPM, MySQL, dan Nginx.
4. **Konfigurasi Nginx** di `nginx/default.conf`.
5. **Sesuaikan file `.env` Laravel** untuk koneksi ke MySQL.
6. **Buat proyek Laravel** dengan Composer di dalam container Docker.
7. **Jalankan Docker** untuk menjalankan PHP, MySQL, dan Nginx.
8. **Akses aplikasi Laravel** di `http://localhost:8080`.
9. **Menjalankan migrasi database** menggunakan Artisan.
10. **Hentikan dan hapus container** jika sudah selesai.

Dengan langkah-langkah di atas, kamu bisa mengembangkan aplikasi Laravel di dalam **Docker** dengan PHP 8.3 FPM, MySQL, dan Nginx.
