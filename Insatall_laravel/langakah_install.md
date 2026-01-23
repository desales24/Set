# 🧱 KONDISI AKHIR YANG DITUJU

* Login **selalu root**
* **PHP & sistem** → root
* **Composer & Laravel** → user `dev`
* **Shell user** → bash (default)
* Tidak ada zsh di user

# 🔰 TAHAP 2 — SETUP LENGKAP (TANPA ZSH UNTUK USER)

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

## 2️⃣ Install PHP 8.2 + Extension (Root)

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

## 3️⃣ Buat User Developer (Root)

```bash
adduser dev
```

(Optional, tapi aman):

```bash
usermod -aG sudo dev
```

📌 Shell default otomatis **/bin/bash** → sesuai kebutuhan.

---

## 4️⃣ Install Composer **SEBAGAI USER DEV** (BASH)

Masuk ke user:

```bash
su - dev
whoami
```

✅ `dev`

---

### 🔹 Install Composer Local User

```bash
cd ~
curl -sS https://getcomposer.org/installer | php
```

```bash
mkdir -p ~/.local/bin
mv composer.phar ~/.local/bin/composer
chmod +x ~/.local/bin/composer
```

---

### 🔹 Set PATH Composer (BASH USER)

Edit `.bashrc`:

```bash
nano ~/.bashrc
```

Tambahkan di **baris paling bawah**:

```bash
export PATH="$HOME/.local/bin:$HOME/.config/composer/vendor/bin:$PATH"
```

Reload:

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

Akses:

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

## Jalankan Composer / Laravel dari Root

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

## 🔥 OPSIONAL (BIAR ENAK): Alias di Root

Edit:

```bash
nano /root/.zshrc   # atau ~/.bashrc kalau root pakai bash
```

Tambah:

```bash
alias composer='su - dev -c composer'
alias laravel='su - dev -c laravel'
alias artisan='su - dev -c php artisan'
```

Reload:

```bash
source /root/.zshrc
```

Sekarang:

```bash
composer install
laravel new test
artisan serve
```

😎 Root rasa user, tapi **aman & rapi**.

---

# 🚫 JANGAN DILAKUKAN

❌ Install composer di root
❌ `COMPOSER_ALLOW_SUPERUSER=1`
❌ Project Laravel di `/root`
❌ chmod 777

---

# 🧠 RINGKASAN AKHIR

```text
Root  → PHP, apt, system
Dev   → Composer, Laravel
Shell → bash (dev)
PATH  → ~/.local/bin + ~/.config/composer/vendor/bin
```