# 📦 Instalasi SIPAKRT

Panduan lengkap untuk install SIPAKRT di berbagai environment.

## 🔧 Requirements

### Minimum Requirements
- **PHP**: 8.1 atau lebih tinggi
- **MySQL**: 8.0 atau MariaDB 10.3+
- **Composer**: 2.x
- **Node.js**: 16.x (untuk build assets)

### PHP Extensions Required
```
php-mbstring
php-xml
php-curl
php-pdo
php-mysql
php-zip
php-gd
php-bcmath
```

---

## 🚀 Method 1: Standard Installation

### 1. Clone Repository

```bash
git clone https://github.com/fajarnrs/SIPAKRT.git
cd SIPAKRT
```

### 2. Install Dependencies

```bash
# Install PHP dependencies
composer install

# Install Node dependencies (optional, untuk development)
npm install
```

### 3. Setup Environment

```bash
# Copy environment file
cp .env.example .env

# Generate application key
php artisan key:generate
```

### 4. Configure Database

Edit file `.env`:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=pendataan_warga
DB_USERNAME=root
DB_PASSWORD=your_password
```

### 5. Run Migrations

```bash
# Create database first
mysql -u root -p -e "CREATE DATABASE pendataan_warga CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;"

# Run migrations
php artisan migrate

# (Optional) Seed demo data
php artisan db:seed
```

### 6. Create Admin User

```bash
php artisan make:filament-user
```

Masukkan:
- Name: Admin
- Email: admin@warga.test
- Password: admin123

### 7. Run Development Server

```bash
php artisan serve
```

Akses aplikasi di: `http://localhost:8000/admin`

---

## 🐳 Method 2: Docker Installation

### 1. Clone Repository

```bash
git clone https://github.com/fajarnrs/SIPAKRT.git
cd SIPAKRT
```

### 2. Setup Environment

```bash
cp .env.example .env
```

Edit `.env`:
```env
DB_HOST=db
DB_DATABASE=pendataan_warga
DB_USERNAME=root
DB_PASSWORD=secret
```

### 3. Start Docker Containers

```bash
docker-compose up -d --build
```

### 4. Install Dependencies

```bash
docker-compose exec app composer install
docker-compose exec app php artisan key:generate
```

### 5. Run Migrations

```bash
docker-compose exec app php artisan migrate
docker-compose exec app php artisan make:filament-user
```

### 6. Access Application

- **App**: http://localhost:8000/admin
- **phpMyAdmin**: http://localhost:8080
  - Username: root
  - Password: secret

---

## 🎯 Quick Install Script

Untuk instalasi cepat, gunakan script otomatis:

```bash
chmod +x quick-start.sh
./quick-start.sh
```

---

## ✅ Verification

Setelah instalasi, verifikasi bahwa aplikasi berjalan dengan baik:

1. ✓ Buka browser: `http://localhost:8000/admin`
2. ✓ Login dengan kredensial admin yang dibuat
3. ✓ Dashboard muncul tanpa error
4. ✓ Menu Daftar Warga, Daftar KK, Daftar RT dapat diakses

---

## 🔧 Post-Installation

### Clear Cache

```bash
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
```

### Set Permissions

```bash
chmod -R 775 storage bootstrap/cache
chown -R www-data:www-data storage bootstrap/cache
```

### Setup Scheduled Tasks (Optional)

Tambahkan ke crontab:

```bash
* * * * * cd /path-to-your-project && php artisan schedule:run >> /dev/null 2>&1
```

---

## 🚨 Troubleshooting

### Error: Permission Denied

```bash
sudo chmod -R 775 storage bootstrap/cache
sudo chown -R $USER:www-data storage bootstrap/cache
```

### Error: Key Not Found

```bash
php artisan key:generate
```

### Error: Database Connection

- Pastikan MySQL/MariaDB sudah running
- Cek kredensial database di `.env`
- Cek firewall tidak block port 3306

---

## ➡️ Next Steps

Setelah instalasi berhasil:

1. [Quick Start Guide](Quick-Start) - Mulai menggunakan aplikasi
2. [Login & Authentication](Login-Authentication) - Setup login dengan No. KK
3. [Deployment Guide](Deployment) - Deploy ke production

---

**Butuh bantuan?** [Report Issue](https://github.com/fajarnrs/SIPAKRT/issues)
