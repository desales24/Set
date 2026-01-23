# 🧱 KONDISI AKHIR 

* Login **selalu root**
* **PHP & sistem** → root
* **Composer & Laravel** → user `dev`
* **Shell user** → bash (default)
* Tidak ada zsh di user

# 🔰 TAHAP 2 — SETUP LENGKAP (PHP 8.3, TANPA ZSH UNTUK USER)

---

## 0️⃣ Masuk Root

```bash
sudo -i
whoami
```

✅ `root`

---

## 1️⃣ Update Sistem (Root)

```bash
apt update && apt upgrade -y
```

---

## 2️⃣ Install PHP 8.3 + Extension (Root)

```bash
apt install -y software-properties-common
add-apt-repository ppa:ondrej/php -y
apt update
```

```bash
apt install -y \
php8.3 php8.3-cli php8.3-common php8.3-mbstring \
php8.3-xml php8.3-bcmath php8.3-curl php8.3-zip unzip curl
```

Cek versi:

```bash
php -v
```

✅ Harus muncul **PHP 8.3.x**

---

## 3️⃣ Buat User Developer (Root)

```bash
adduser dev
```

(Optional, aman):

```bash
usermod -aG sudo dev
```

📌 Shell default otomatis **/bin/bash**.

---

## 4️⃣ Install Composer **SEBAGAI USER DEV**

Masuk ke user:

```bash
su - dev
whoami
```

✅ `dev`

---

### 🔹 Install Composer Lokal (User Dev, BASH)

```bash
cd ~
curl -sS https://getcomposer.org/installer | php
mkdir -p ~/.local/bin
mv composer.phar ~/.local/bin/composer
chmod +x ~/.local/bin/composer
```

---

### 🔹 Set PATH Composer di `.bashrc` (User Dev)

```bash
nano ~/.bashrc
```

Tambahkan di baris paling bawah:

```bash
export PATH="$HOME/.local/bin:$HOME/.config/composer/vendor/bin:$PATH"
```

Reload `.bashrc`:

```bash
source ~/.bashrc
```

Cek:

```bash
composer -V
```

✅ Jika muncul versi → OK

---

## 5️⃣ Install Laravel Installer (User Dev)

```bash
composer global require laravel/installer
```

Cek:

```bash
laravel -V
```

Lokasi:

```
/home/dev/.config/composer/vendor/bin/laravel
```

---

## 6️⃣ Buat & Jalankan Project Laravel (User Dev)

```bash
cd ~
laravel new belajar-laravel
cd belajar-laravel
php artisan serve
```

Akses di:

```
http://localhost:8000
```

---

## 7️⃣ Kembali ke Root

```bash
exit
whoami
```

✅ `root`

---

# 🔁 CARA PAKAI SEHARI-HARI (LOGIN ROOT)

Jalankan Composer / Laravel dari Root:

```bash
su - dev -c "composer install"
su - dev -c "laravel new app"
```

Artisan:

```bash
cd /home/dev/app
su - dev -c "php artisan serve"
```

---

## 🔥 OPSIONAL: Alias di Root

Edit:

```bash
nano /root/.bashrc  # karena root pakai bash
```

Tambah:

```bash
alias composer='su - dev -c composer'
alias laravel='su - dev -c laravel'
alias artisan='su - dev -c php artisan'
```

Reload:

```bash
source /root/.bashrc
```

Sekarang bisa:

```bash
composer install
laravel new test
artisan serve
```

---

# 🚫 JANGAN DILAKUKAN

❌ Install composer di root
❌ `COMPOSER_ALLOW_SUPERUSER=1`
❌ Project Laravel di `/root`
❌ chmod 777

---

# 🧠 RINGKASAN AKHIR

```text
Root  → PHP 8.3, apt, system
Dev   → Composer, Laravel
Shell → bash (dev)
PATH  → ~/.local/bin + ~/.config/composer/vendor/bin
```