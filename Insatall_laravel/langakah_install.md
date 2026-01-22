---

# 📌 KONDISI AWAL

* OS: **Windows + WSL (Ubuntu)**
* Shell: **ZSH**
* Target: **Laravel terinstall via `laravel installer`**
* Cara kerja: **PAKAI USER (BUKAN ROOT)**

---

## 0️⃣ Pastikan Pakai USER (Bukan root)

```bash
whoami
```

✅ Harus **bukan `root`**

Kalau masih root:

```bash
exit
```

---

## 1️⃣ Update Ubuntu

```bash
sudo apt update && sudo apt upgrade -y
```

---

## 2️⃣ Install PHP 8.2 + Extension

Laravel butuh **PHP ≥ 8.2**

```bash
sudo apt install -y software-properties-common
sudo add-apt-repository ppa:ondrej/php -y
sudo apt update
```

```bash
sudo apt install -y \
php8.2 php8.2-cli php8.2-common php8.2-mbstring \
php8.2-xml php8.2-bcmath php8.2-curl php8.2-zip unzip curl
```

Cek:

```bash
php -v
```

---

## 3️⃣ Install Composer (BENAR & AMAN)

```bash
cd ~
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
```

Cek:

```bash
composer -V
```

⚠️ **Composer dijalankan TANPA sudo**

---

## 4️⃣ Install Laravel Installer (GLOBAL)

```bash
composer global require laravel/installer
```

Installer akan terpasang di:

```
~/.config/composer/vendor/bin/laravel
```

---

## 5️⃣ Konfigurasi PATH untuk ZSH (WAJIB)

Buka config ZSH:

```bash
nano ~/.zshrc
```

Tambahkan **di BARIS PALING BAWAH**:

```bash
export PATH="$HOME/.config/composer/vendor/bin:$PATH"
```

Simpan → keluar

Reload ZSH:

```bash
source ~/.zshrc
```

---

## 6️⃣ Test Laravel Installer

```bash
laravel -V
```

✅ Jika muncul versi → **SUKSES**

---

## 7️⃣ Buat Project Laravel

```bash
cd ~
laravel new belajar-laravel
```

Pilih:

* Starter kit → `none` / `breeze`
* Testing → `phpunit`
* Git → optional

---

## 8️⃣ Jalankan Laravel

```bash
cd belajar-laravel
php artisan serve
```

Buka di browser Windows:

```
http://localhost:8000
```

🎉 **Laravel sudah jalan**

---

## 9️⃣ Struktur Folder Penting

| Folder                 | Fungsi     |
| ---------------------- | ---------- |
| `routes/web.php`       | routing    |
| `app/Http/Controllers` | controller |
| `resources/views`      | blade      |
| `database/migrations`  | database   |

---

## 🔟 Aturan Penting (WAJIB TAU)

✅ Jangan pakai `sudo` untuk:

* composer
* laravel
* php artisan

❌ Jangan simpan project di:

```
/mnt/c/
```

✅ Simpan di:

```
/home/username/
```

---

## 🧠 RINGKASAN SUPER SINGKAT

```text
User biasa ✔
PHP 8.2 ✔
Composer ✔
Laravel Installer ✔
PATH di .zshrc ✔
laravel new ✔
php artisan serve ✔
```

---
