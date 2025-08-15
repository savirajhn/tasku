# FASE 1: Setup Project & Environment

**Estimasi: 1-2 hari**  
**Status: Pending**

## Tujuan
Membuat foundation project Laravel dengan konfigurasi dasar dan dependency yang dibutuhkan untuk sistem E-Task.

## Task List

### 1.1 Inisialisasi Laravel Project
- [ ] Setup Laravel 10 project baru di folder etask
- [ ] Konfigurasi database MySQL connection
- [ ] Setup environment variables (.env)
- [ ] Test koneksi database

### 1.2 Dependencies Installation

#### Core Dependencies (Wajib):
```bash
composer require laravel/ui
composer require spatie/laravel-permission
composer require barryvdh/laravel-dompdf
composer require maatwebsite/excel
composer require spatie/laravel-medialibrary
```

#### Chat & Communication:
```bash
composer require munafio/chatify
```

#### API & External Services:
```bash
composer require laravel/sanctum
composer require twilio/sdk
composer require google/apiclient
composer require guzzlehttp/guzzle
```

#### Additional Tools:
```bash
composer require laraveldaily/laravel-invoices
composer require league/flysystem-aws-s3-v3
composer require ryangjchandler/laravel-comments
```

### 1.3 Basic Configuration

#### App Configuration:
- [ ] Set app name: "E-Task System"
- [ ] Set timezone: "Asia/Jakarta"
- [ ] Set locale: "id" (Indonesia)

#### Database Configuration:
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=etask_db
DB_USERNAME=root
DB_PASSWORD=
```

#### Storage & Filesystem:
- [ ] Configure public disk untuk file uploads
- [ ] Setup media library untuk attachments
- [ ] Configure PDF storage path

#### Mail Configuration:
- [ ] Setup mail driver (SMTP recommended)
- [ ] Configure mail templates path

### 1.4 Development Tools Setup

#### Frontend Dependencies:
```bash
npm install
npm install bootstrap@5.3.0
npm install jquery
npm install @fortawesome/fontawesome-free
npm install chart.js
npm install fullcalendar
```

#### Dev Dependencies:
```bash
composer require --dev laravel/pint
composer require --dev phpunit/phpunit
composer require --dev knuckleswtf/scribe
```

### 1.5 Initial File Structure
```
etask/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   ├── Middleware/
│   │   └── Requests/
│   ├── Models/
│   ├── Services/
│   └── Helpers/
├── database/
│   ├── migrations/
│   ├── seeders/
│   └── factories/
├── resources/
│   ├── views/
│   │   ├── auth/
│   │   ├── dashboard/
│   │   ├── tasks/
│   │   ├── utilities/
│   │   └── layouts/
│   ├── js/
│   └── css/
└── public/
    ├── assets/
    ├── uploads/
    └── storage/
```

## Checklist Completion

### Pre-Development:
- [ ] Create database "etask_db"
- [ ] Verify PHP 8.0+ installed
- [ ] Verify Composer installed
- [ ] Verify Node.js & NPM installed

### Laravel Setup:
- [ ] Laravel project created successfully
- [ ] All core dependencies installed
- [ ] Environment configured
- [ ] Database connection working
- [ ] Frontend assets compiled

### Configuration Files:
- [ ] .env configured correctly
- [ ] config/app.php updated
- [ ] config/database.php verified
- [ ] config/filesystems.php configured
- [ ] config/mail.php configured

## Validasi Fase 1

### Test Commands:
```bash
# Test database connection
php artisan migrate:status

# Test environment
php artisan env

# Test dependencies
composer show

# Test frontend compilation
npm run dev
```

### Expected Results:
- Laravel welcome page accessible
- Database connection successful
- No composer dependency conflicts
- Frontend assets compiled without errors

## Next Phase
Setelah Fase 1 selesai, lanjut ke **Fase 2: Database Design & Migration**

## Notes
- Backup composer.json dari template-task sebagai referensi
- Jika ada error dependency conflict, prioritaskan core features
- Dokumentasikan setiap konfigurasi custom yang dibuat
