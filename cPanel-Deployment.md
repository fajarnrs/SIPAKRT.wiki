# 🚀 cPanel Deployment Guide

Panduan lengkap deploy SIPAKRT ke cPanel hosting.

## 📋 Prerequisites

### Hosting Requirements
- **cPanel** dengan SSH access
- **PHP**: 8.1+
- **MySQL**: 8.0+ atau MariaDB 10.3+
- **Composer**: Terinstall di server
- **Git**: Terinstall (optional, untuk method 1)

### PHP Extensions
Pastikan extension berikut aktif di cPanel → Select PHP Version:
```
mbstring
xml
curl
pdo
mysql
zip
gd
bcmath
```

---

## 🎯 Method 1: Deploy via GitHub (Recommended)

### Step 1: Download Deployment Script

Login SSH ke cPanel:

```bash
ssh username@yourdomain.com
cd public_html
```

Download script:

```bash
wget https://raw.githubusercontent.com/fajarnrs/SIPAKRT/main/deploy/deploy-from-github-cpanel-lowmem.sh
chmod +x deploy-from-github-cpanel-lowmem.sh
```

### Step 2: Run Deployment

```bash
./deploy-from-github-cpanel-lowmem.sh
```

Script akan otomatis:
- ✅ Download code dari GitHub (ZIP method untuk low memory)
- ✅ Install dependencies (composer install)
- ✅ Preserve `.env` dan database existing
- ✅ Run migrations
- ✅ Set permissions

### Step 3: Configure Environment

Edit `.env`:

```bash
nano .env
```

Update:

```env
APP_URL=https://yourdomain.com
APP_ENV=production
APP_DEBUG=false

DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=your_database_name
DB_USERNAME=your_database_user
DB_PASSWORD=your_database_password
```

Save: `Ctrl + O`, Exit: `Ctrl + X`

### Step 4: Clear Cache

```bash
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

---

## 🔄 Method 2: Update File Specific

Untuk update file tertentu saja (tanpa full deployment):

```bash
cd public_html/sipakrt.ranahtech.com

# Update single file
wget https://raw.githubusercontent.com/fajarnrs/SIPAKRT/main/app/Filament/Resources/ResidentResource.php -O app/Filament/Resources/ResidentResource.php

# Clear cache
php artisan optimize:clear
```

### File yang Sering Diupdate

```bash
# Update README
wget https://raw.githubusercontent.com/fajarnrs/SIPAKRT/main/README.md -O README.md

# Update Login
wget https://raw.githubusercontent.com/fajarnrs/SIPAKRT/main/app/Filament/Auth/Login.php -O app/Filament/Auth/Login.php

# Update User Model
wget https://raw.githubusercontent.com/fajarnrs/SIPAKRT/main/app/Models/User.php -O app/Models/User.php

# Update Observer
wget https://raw.githubusercontent.com/fajarnrs/SIPAKRT/main/app/Observers/HouseholdObserver.php -O app/Observers/HouseholdObserver.php
```

---

## 🗄️ Database Setup

### Create Database via cPanel

1. Login ke cPanel
2. **MySQL® Databases**
3. **Create New Database**
   - Database Name: `pendataan_warga`
4. **Create New User**
   - Username: `db_user`
   - Password: (generate strong password)
5. **Add User To Database**
   - User: `db_user`
   - Database: `pendataan_warga`
   - Privileges: **ALL PRIVILEGES**

### Import Database (Jika Ada Backup)

Via cPanel phpMyAdmin:

1. **phpMyAdmin**
2. Select database `pendataan_warga`
3. **Import**
4. Choose file `.sql`
5. **Go**

Via SSH:

```bash
mysql -u db_user -p pendataan_warga < backup.sql
```

---

## ⚙️ Web Server Configuration

### .htaccess Setup

File `.htaccess` sudah ada di `public/`. Pastikan settings:

```apache
<IfModule mod_rewrite.c>
    RewriteEngine On
    RewriteRule ^(.*)$ public/$1 [L]
</IfModule>
```

### Document Root

Ubah document root ke folder `/public`:

1. cPanel → **Domains**
2. Klik domain
3. **Document Root**: `/home/username/public_html/sipakrt/public`
4. **Save**

---

## 🔒 Security Settings

### File Permissions

```bash
# Set permissions
chmod -R 755 storage bootstrap/cache
chmod -R 775 storage/logs

# Owner (jika perlu)
chown -R username:username storage bootstrap/cache
```

### Hide Sensitive Files

Edit `.htaccess` di root:

```apache
# Hide .env
<Files .env>
    Order allow,deny
    Deny from all
</Files>

# Hide composer files
<Files composer.json>
    Order allow,deny
    Deny from all
</Files>
```

---

## 🔧 Post-Deployment

### 1. Clear All Cache

```bash
php artisan optimize:clear
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

### 2. Create Admin User

```bash
php artisan make:filament-user
```

Masukkan:
- Name: Admin
- Email: admin@yourdomain.com
- Password: (strong password)

### 3. Test Application

Buka browser: `https://yourdomain.com/admin`

Pastikan:
- ✓ Login page muncul
- ✓ Bisa login dengan admin
- ✓ Dashboard tampil tanpa error
- ✓ Menu lengkap bisa diakses

---

## 🚨 Troubleshooting

### Error: 500 Internal Server Error

**Solution:**

```bash
# Set permissions
chmod -R 755 storage bootstrap/cache

# Clear cache
php artisan optimize:clear

# Check .env
cat .env | grep APP_KEY
# Jika kosong:
php artisan key:generate
```

### Error: Database Connection

**Check:**

```bash
# Test connection
php artisan tinker
DB::connection()->getPdo();
```

**Fix `.env`:**

```env
DB_HOST=localhost  # NOT 127.0.0.1 di beberapa cPanel
DB_PORT=3306
```

### Error: Composer Not Found

**Install Composer di cPanel:**

```bash
cd ~
curl -sS https://getcomposer.org/installer | php
alias composer='php ~/composer.phar'
```

### Error: Permission Denied

```bash
chmod -R 755 storage bootstrap/cache
chown -R $USER:$USER storage bootstrap/cache
```

---

## 🔄 Update Production

### Quick Update

```bash
cd /path/to/sipakrt
git pull origin main
composer install --no-dev --optimize-autoloader
php artisan migrate --force
php artisan optimize:clear
```

### Safe Update (Zero Downtime)

```bash
# Gunakan deployment script
./deploy-from-github-cpanel-lowmem.sh
```

Script akan:
- Backup existing code
- Download update dari GitHub
- Preserve database dan .env
- Auto rollback jika error

---

## 📊 Monitoring

### Check Application Status

```bash
# Check queue
php artisan queue:work --once

# Check logs
tail -f storage/logs/laravel.log

# Check disk space
df -h
```

### Performance Optimization

```bash
# Cache optimization
php artisan config:cache
php artisan route:cache
php artisan view:cache

# Composer optimization
composer dump-autoload --optimize
```

---

## 📞 Support

Jika ada masalah deployment:

1. Cek [Common Issues](Common-Issues)
2. Cek [Troubleshooting](TROUBLESHOOTING-CLONE-ERROR.txt)
3. [Open Issue](https://github.com/fajarnrs/SIPAKRT/issues)

---

**Production Site:** [sipakrt.ranahtech.com](https://sipakrt.ranahtech.com)
