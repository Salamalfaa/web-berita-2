# Web Berita 2

![Laravel Logo](laravel-logo.svg)

Proyek ini adalah aplikasi berita berbasis Laravel 13 dengan antarmuka admin, manajemen artikel, kategori, dan profil pengguna. Proyek ini dibangun di atas struktur Laravel standar dan dilengkapi dengan integrasi Vite untuk asset modern.

## Ringkasan

- Framework: Laravel 13
- Bahasa: PHP 8.3
- Frontend: Vite, Bootstrap 5, Tailwind CSS
- Database: MySQL / SQLite (konfigurasi `.env`)
- Fitur inti: artikel, kategori, profil pengguna, autentikasi, admin dashboard

## Persyaratan

- PHP ^8.3
- Composer
- Node.js dan npm
- Database (MySQL / SQLite)

## Instalasi

1. Salin file lingkungan:

```bash
cp .env.example .env
```

2. Install dependensi PHP:

```bash
composer install
```

3. Install dependensi JavaScript:

```bash
npm install
```

4. Buat key aplikasi:

```bash
php artisan key:generate
```

5. Jalankan migrasi dan seeder jika diperlukan:

```bash
php artisan migrate
php artisan db:seed
```

6. Jalankan development server:

```bash
php artisan serve
npm run dev
```

## Perintah NPM

- `npm run dev` - jalankan Vite dalam mode development
- `npm run build` - bangun asset untuk produksi

## Perintah Composer

- `composer install` - install dependensi PHP
- `php artisan migrate` - jalankan migrasi database
- `php artisan test` - jalankan test

## Struktur Proyek

- `app/` - sumber kode aplikasi Laravel
- `database/migrations/` - file migrasi database
- `database/seeders/` - seeder database
- `public/` - asset publik
- `resources/views/` - tampilan Blade
- `routes/web.php` - definisi rute aplikasi

## Catatan

Pastikan file `.env` terkonfigurasi dengan benar untuk koneksi database sebelum menjalankan migrasi.

Jika Anda menggunakan SQLite, buat file database di `database/database.sqlite` dan perbarui pengaturan `.env`.
