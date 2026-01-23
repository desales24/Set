# 🧱 KONDISI AKHIR

* Login **selalu user**
* **PHP & sistem** → root
* **Composer & Laravel** → user `dev`
* **Shell user** → Zsh (root & dev)
* **Zsh Plugins** → autosuggestions + syntax highlighting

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
php8.3-xml php8.3-bcmath php8.3-curl php8.3-zip \
unzip curl git
```

Cek versi:

```bash
php -v
```

✅ PHP 8.3.x

---

## 3️⃣ Buat User Developer (Root)

```bash
adduser dev
usermod -aG sudo dev   # opsional
```

📌 Shell masih **bash** (akan diganti di tahap Install Zsh)

---

# 🐚 4️⃣ INSTALL ZSH (SEMUA LANGKAH ZSH DI SINI)

> **Tidak ada langkah Zsh di luar point ini**

Lakukan **langkah yang sama untuk root dan dev**.

---

### 4.1 Install Zsh

#### Root

```bash
sudo apt install zsh
```

#### User Dev

```bash
su - dev
sudo apt install zsh
```

---

### 4.2 Install Oh My Zsh

#### Root

```bash
sudo -i
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

📌 Saat diminta → pilih **Yes** (jadikan Zsh default shell)

---

#### User Dev

```bash
su - dev
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

📌 Pilih **Yes**

---

### 4.3 Download Plugin Zsh

#### User Dev

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions.git \
$ZSH_CUSTOM/plugins/zsh-autosuggestions

git clone https://github.com/zsh-users/zsh-syntax-highlighting.git \
$ZSH_CUSTOM/plugins/zsh-syntax-highlighting
```

---

#### Root

```bash
sudo -i
git clone https://github.com/zsh-users/zsh-autosuggestions.git \
$ZSH_CUSTOM/plugins/zsh-autosuggestions

git clone https://github.com/zsh-users/zsh-syntax-highlighting.git \
$ZSH_CUSTOM/plugins/zsh-syntax-highlighting
```

---

### 4.4 Konfigurasi Zsh

Lakukan di **root & dev**.

```bash
nano ~/.zshrc
```

Cari:

```text
plugins=(git)
```

Ganti menjadi:

```text
plugins=(git zsh-autosuggestions zsh-syntax-highlighting)
```

---

### 4.5 Memuat Ulang Zsh

```bash
source ~/.zshrc
```

Cek:

```bash
echo $SHELL
```

✅ `/usr/bin/zsh`

---

## 5️⃣ Install Composer (User Dev)

```bash
su - dev
cd ~
curl -sS https://getcomposer.org/installer | php
mkdir -p ~/.local/bin
mv composer.phar ~/.local/bin/composer
chmod +x ~/.local/bin/composer
```

Tambahkan PATH ke `.zshrc` dev:

```bash
nano ~/.zshrc
```

```bash
export PATH="$HOME/.local/bin:$HOME/.config/composer/vendor/bin:$PATH"
```

```bash
source ~/.zshrc
composer -V
```

---

## 6️⃣ Install Laravel Installer (User Dev)

```bash
composer global require laravel/installer
laravel -V
```

---

## 7️⃣ Buat & Jalankan Project Laravel (User Dev)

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

## 🔁 Cara Pakai Sehari-hari (Login Root)

```bash
su - dev -c "composer install"
su - dev -c "laravel new app"
cd /home/dev/app
su - dev -c "php artisan serve"
```

---

## 🔥 Opsional: Alias di Root (Zsh)

```bash
nano /root/.zshrc
```

```bash
alias composer='su - dev -c composer'
alias laravel='su - dev -c laravel'
alias artisan='su - dev -c "php artisan"'
```

```bash
source ~/.zshrc
```

---

## 🧠 RINGKASAN AKHIR

```text
Zsh → SEMUA di Point 4
Root → PHP, system, Zsh
Dev  → Composer, Laravel, Zsh
Plugin → autosuggestions + syntax-highlighting
```