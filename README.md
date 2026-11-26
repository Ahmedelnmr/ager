# Ager (أجر)

A property rental management system. Landlords manage buildings, units, tenants and lease contracts, generate rent schedules, record payments with PDF receipts, track maintenance requests and export reports.

## Features

- **Buildings and units** with full CRUD.
- **Tenants and contracts**: create, edit and terminate lease contracts.
- **Rent schedules**: automatic schedule per contract, update status per installment.
- **Payments**: record a payment against a schedule, view the receipt, download a PDF receipt.
- **Additional charges** on top of rent.
- **Maintenance requests** per unit.
- **Notifications** with mark-as-read and mark-all-read.
- **Reports** with Excel export for payments and contracts.
- **Roles and permissions** (Spatie Permission) and an **activity / audit log** (Spatie Activitylog).
- Authentication with Laravel Breeze (login, register, email verification, password reset).

## Tech stack

- PHP 8.2+, Laravel 12, Blade
- Laravel Breeze, Laravel Sanctum
- barryvdh/laravel-dompdf (PDF receipts), Maatwebsite Excel (exports)
- spatie/laravel-permission, spatie/laravel-activitylog
- PHPUnit, Larastan, Laravel Pint, GitHub Actions CI

## Getting started

Prerequisites: PHP 8.2+ with `gd` and `zip` extensions, Composer, Node.js, a database.

```bash
git clone https://github.com/Ahmedelnmr/ager.git
cd ager
composer install
cp .env.example .env
php artisan key:generate
# set your database values in .env
php artisan migrate --seed
npm install && npm run build
php artisan serve
```

## Tests

```bash
php artisan test
```

## Author

Ahmed Elnmr, https://github.com/Ahmedelnmr
