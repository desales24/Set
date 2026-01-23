# 📌 Instalasi Laravel via Root

## 0️⃣ Masuk ke Root
```bash
sudo -i
whoami
```
✅ Harus muncul `root`


## 1️⃣ Update Ubuntu
```bash
apt update && apt upgrade -y
```

---

## 2️⃣ Install PHP 8.2 + Extension
```bash
apt install -y software-properties-common
add-apt-repository ppa:ondrej/php -y
apt update
```

```bash
apt install -y \
php8.2 php8.2-cli php8.2-common php8.2-mbstring \
php8.2-xml php8.2-bcmath php8.2-curl php8.2-zip unzip curl
```

Cek:
```bash
php -v
```

---

## 3️⃣ Install Composer (Global untuk Root)
```bash
cd /root
curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer
```

Cek:
```bash
composer -V
```

⚠️ Karena root, composer bisa dijalankan langsung tanpa `sudo`.

---

## 4️⃣ Install Laravel Installer (Global untuk Root)
```bash
composer global require laravel/installer
```

Installer akan terpasang di:
```
/root/.config/composer/vendor/bin/laravel
```

---

## 5️⃣ Konfigurasi PATH untuk ZSH (Root)
Edit config ZSH root:
```bash
nano /root/.zshrc
```

Tambahkan di baris paling bawah:
```bash
export PATH="/root/.config/composer/vendor/bin:$PATH"
```

Reload:
```bash
source /root/.zshrc
```

---

## 6️⃣ Test Laravel Installer
```bash
laravel -V
```
✅ Jika muncul versi → sukses

---

## 7️⃣ Buat Project Laravel
```bash
cd /root
laravel new belajar-laravel
```

---

## 8️⃣ Jalankan Laravel
```bash
cd belajar-laravel
php artisan serve
```

Akses di browser Windows:
```
http://localhost:8000
```

---

## 9️⃣ Struktur Folder Penting
| Folder                 | Fungsi     |
| ---------------------- | ---------- |
| `routes/web.php`       | routing    |
| `app/Http/Controllers` | controller |
| `resources/views`      | blade      |
| `database/migrations`  | database   |

---

## 🔟 Catatan Penting
- ✅ Semua dijalankan sebagai root
- ❌ Tidak perlu `sudo` lagi
- ⚠️ **Risiko keamanan lebih tinggi** jika project disimpan dan dijalankan dengan root
- ✅ Simpan project di `/root/` atau folder lain yang dimiliki root, **jangan di `/mnt/c/`**

---

## 🧠 Ringkasan Super Singkat (Root Version)
```text
Root ✔
PHP 8.2 ✔
Composer ✔
Laravel Installer ✔
PATH di .zshrc ✔
laravel new ✔
php artisan serve ✔
```

---

👉 Jadi, instalasi root lebih sederhana karena tidak ada isu permission. Tapi secara praktik, Laravel **lebih aman dijalankan dengan user biasa**.  

Mau saya buatkan **perbandingan tabel kelebihan/kekurangan instalasi root vs user biasa** biar lebih jelas?
