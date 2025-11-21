# 🔐 Login & Authentication

Sistem autentikasi SIPAKRT menggunakan **No. KK (Nomor Kartu Keluarga)** atau Email untuk login.

## 🎯 Fitur Autentikasi

- ✅ Login dengan No. KK (16 digit) atau Email
- ✅ Auto-create user untuk kepala KK
- ✅ Password default: `password123`
- ✅ Role-based access (Admin, RT, Warga)
- ✅ Auto-update role saat diangkat jadi Ketua RT

---

## 👥 User Roles

### 1. Admin
- **Access**: Full access ke semua data
- **Login**: Email (admin@warga.test)
- **Permissions**: Kelola semua RT, KK, Warga, User

### 2. Ketua RT
- **Access**: Data RT sendiri saja
- **Login**: No. KK (16 digit) kepala keluarga
- **Permissions**: Kelola KK dan Warga di RT sendiri
- **Auto-role**: Otomatis dapat role saat diangkat sebagai Ketua RT

### 3. Warga
- **Access**: View data KK sendiri
- **Login**: No. KK (16 digit) kepala keluarga
- **Permissions**: Lihat data keluarga sendiri

---

## 🔑 Cara Login

### Login sebagai Admin

1. Buka: `http://localhost:8000/admin`
2. Masukkan:
   - **Email**: `admin@warga.test`
   - **Password**: `admin123`
3. Klik **Sign in**

### Login sebagai Ketua RT / Warga

1. Buka: `http://localhost:8000/admin`
2. Masukkan:
   - **No. KK**: `1234567890123456` (16 digit)
   - **Password**: `password123` (default)
3. Klik **Sign in**

---

## ⚙️ Cara Kerja Sistem Login

### Dual Authentication

File: `app/Filament/Auth/Login.php`

```php
protected function getCredentialsFromFormData(array $data): array
{
    $login = $data['email'] ?? $data['login'] ?? null;
    
    // Cek apakah numeric (No. KK) atau email
    if ($login && is_numeric($login)) {
        return [
            'family_card_number' => $login,
            'password' => $data['password'],
        ];
    }
    
    return [
        'email' => $login,
        'password' => $data['password'],
    ];
}
```

### Auto-Create User

Saat KK dibuat, otomatis create user untuk kepala keluarga:

File: `app/Observers/HouseholdObserver.php`

```php
public function created(Household $household)
{
    // Create user untuk kepala keluarga
    User::firstOrCreate(
        ['family_card_number' => $household->family_card_number],
        [
            'name' => $household->head_name,
            'family_card_number' => $household->family_card_number,
            'password' => Hash::make('password123'),
            'is_admin' => false,
            'is_active' => true,
        ]
    );
}
```

### Auto-Update Role

Saat warga diangkat jadi Ketua RT:

File: `app/Observers/RtOfficialObserver.php`

```php
public function created(RtOfficial $rtOfficial)
{
    if ($rtOfficial->position === 'Ketua RT') {
        $resident = $rtOfficial->resident;
        if ($resident && $resident->user) {
            $resident->user->update([
                'is_rt_leader' => true,
                'rt_id' => $rtOfficial->rt_id,
            ]);
        }
    }
}
```

---

## 🔒 Password Management

### Ganti Password Default

Setelah login pertama kali, **WAJIB** ganti password:

1. Klik avatar di pojok kanan atas
2. Pilih **Edit Profile**
3. Masukkan password baru
4. **Save**

### Reset Password

Admin dapat reset password user:

1. Menu **Pengguna**
2. Klik user yang ingin direset
3. **Edit**
4. Masukkan password baru
5. **Save**

---

## 🛡️ Security Best Practices

### Untuk Admin

1. ✅ Ganti password default segera
2. ✅ Gunakan password kuat (min 8 karakter, kombinasi huruf+angka+simbol)
3. ✅ Jangan share kredensial admin
4. ✅ Monitor log akses user

### Untuk Ketua RT / Warga

1. ✅ Ganti password `password123` setelah login pertama
2. ✅ Jangan share No. KK ke orang lain
3. ✅ Logout setelah selesai menggunakan aplikasi

---

## 🔧 Configuration

### Default Password

Edit di `config/app.php` atau `.env`:

```env
DEFAULT_USER_PASSWORD=password123
```

### Session Timeout

Edit di `config/session.php`:

```php
'lifetime' => 120, // minutes
```

### Password Rules

Edit di `app/Providers/AppServiceProvider.php`:

```php
Password::defaults(function () {
    return Password::min(8)
        ->mixedCase()
        ->numbers()
        ->symbols();
});
```

---

## ❓ FAQ

### Q: Lupa password?

**A:** Hubungi Admin untuk reset password. Admin bisa reset via menu Pengguna.

### Q: No. KK tidak bisa login?

**A:** Pastikan:
- No. KK tepat 16 digit
- User sudah dibuat (otomatis saat KK dibuat)
- Status user aktif
- Password benar (default: `password123`)

### Q: Bagaimana cara create user manual?

**A:** Via menu **Pengguna** → **New Pengguna**, masukkan:
- Nama
- No. KK (16 digit)
- Password
- Role (Admin/RT/Warga)

### Q: Bisa login pakai NIK?

**A:** Tidak. Hanya No. KK (16 digit) atau Email yang bisa digunakan untuk login.

---

## 🔍 Troubleshooting

### Error: Invalid credentials

- Cek No. KK / Email sudah benar
- Cek password benar (case sensitive)
- Cek user status aktif

### Error: User not found

- User belum dibuat (otomatis saat KK dibuat)
- Atau create manual via menu Pengguna

### Session expired

- Login ulang
- Cek `config/session.php` untuk lifetime setting

---

## ➡️ Next Steps

- [User Management](User-Management) - Kelola user dan permissions
- [Kartu Keluarga](Kartu-Keluarga) - Manage data KK
- [Warga](Warga) - Manage data warga

---

**Need help?** [Report Issue](https://github.com/fajarnrs/SIPAKRT/issues)
