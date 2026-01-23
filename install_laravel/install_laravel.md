### **Langkah-langkah untuk install laravel menggunakan PHP-FPM**:

---

## **0️⃣ Masuk Root**

Tidak ada perubahan di bagian ini.

```bash
sudo -i
whoami
```

✅ `root`

---

## **1️⃣ Update Sistem (Root)**

Ini sudah benar, tidak ada yang perlu diubah.

```bash
apt update && apt upgrade -y
```

---

## **2️⃣ Install PHP 8.3 + Extension (Root)**

Sekarang, karena kita akan menggunakan **PHP-FPM** dan bukan `mod_php` untuk Apache, kamu harus memasang **PHP-FPM**.

```bash
apt install -y software-properties-common
add-apt-repository ppa:ondrej/php -y
apt update
```

Install PHP dan ekstensi PHP-FPM:

```bash
apt install -y \
php8.3 php8.3-cli php8.3-common php8.3-mbstring \
php8.3-xml php8.3-bcmath php8.3-curl php8.3-zip \
php8.3-fpm php8.3-intl unzip curl git
```

Cek versi PHP:

```bash
php -v
```

✅ PHP 8.3.x

---

## **3️⃣ Buat User Developer (Root)**

Tidak ada perubahan di sini.

```bash
adduser dev
usermod -aG sudo dev   # opsional
```

---

## **4️⃣ Install Zsh (Root & Dev)**

Langkah ini sudah benar, dan **Zsh** bisa digunakan di kedua user `root` dan `dev`.

---

### **4.1 Install Zsh**

Tidak ada perubahan:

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

### **4.2 Install Oh My Zsh**

Install **Oh My Zsh** untuk `root` dan `dev` seperti di tutorial.

#### Root

```bash
sudo -i
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

#### User Dev

```bash
su - dev
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

---

### **4.3 Download Plugin Zsh**

Tidak ada perubahan, unduh plugin seperti biasa untuk kedua user.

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

### **4.4 Konfigurasi Zsh**

Lakukan konfigurasi untuk **root dan dev** dengan menambahkan plugin Zsh.

```bash
nano ~/.zshrc
```

Cari dan ubah menjadi:

```text
plugins=(git zsh-autosuggestions zsh-syntax-highlighting)
```

---

### **4.5 Memuat Ulang Zsh**

```bash
source ~/.zshrc
```

Cek:

```bash
echo $SHELL
```

✅ `/usr/bin/zsh`

---

## **5️⃣ Install Composer (User Dev)**

Install Composer untuk **user dev**, tidak ada perubahan.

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

## **6️⃣ Install Laravel Installer (User Dev)**

Install Laravel menggunakan Composer:

```bash
composer global require laravel/installer
laravel -V
```

---

## **7️⃣ Buat & Jalankan Project Laravel (User Dev)**

Sekarang buat project Laravel dan jalankan:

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

## **🔁 Cara Pakai Sehari-hari (Login Root)**

Jika ingin menjalankan perintah dari **root** untuk menjalankan Composer atau Laravel, lakukan seperti berikut:

```bash
su - dev -c "composer install"
su - dev -c "laravel new app"
cd /home/dev/app
su - dev -c "php artisan serve"
```

---

## **🔥 Opsional: Alias di Root (Zsh)**

Untuk mempermudah penggunaan Laravel dan Composer dengan `su - dev`, buat alias di `.zshrc` root:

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

## **🧠 RINGKASAN AKHIR**

```text
Zsh → SEMUA di Point 4
Root → PHP, system, Zsh
Dev  → Composer, Laravel, Zsh
Plugin → autosuggestions + syntax-highlighting
Web Server → PHP-FPM untuk optimasi performa
```

---

### **Langkah tambahan untuk menggunakan PHP-FPM dengan Apache:**

Karena kamu ingin menggunakan PHP-FPM dengan **Apache**, pastikan **mod_proxy_fcgi** dan **mod_rewrite** terinstall dan aktif.

Install mod_php untuk PHP-FPM di Apache:

```bash
sudo apt install -y libapache2-mod-fcgid
sudo a2enmod proxy_fcgi setenvif rewrite
sudo systemctl restart apache2
```

Selanjutnya, konfigurasi Apache agar menggunakan PHP-FPM:

1. **Buka file konfigurasi Apache**:

   ```bash
   sudo nano /etc/apache2/sites-available/000-default.conf
   ```

2. **Tambahkan konfigurasi untuk PHP-FPM:**

   Pastikan bagian `VirtualHost` berisi baris berikut:

   ```apache
   <FilesMatch \.php$>
       SetHandler "proxy:unix:/var/run/php/php8.3-fpm.sock|fcgi://localhost"
   </FilesMatch>
   ```

3. **Restart Apache** untuk menerapkan perubahan:

   ```bash
   sudo systemctl restart apache2
   ```

Dengan setup ini, kamu sudah siap menggunakan **PHP-FPM** dengan Apache untuk Laravel!
