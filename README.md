# Placement Job Portal

Job & Application Tracker built with Laravel, Vue 3, Inertia and Tailwind.

## Requirements
- PHP 8.3+
- Composer
- Node.js 22+
- MySQL 8

## Setup
Create a MySQL database named `placement_job_portal`, then run:

```bash
git clone https://github.com/ismachaudhary/placement-job-portal.git
cd placement-job-portal
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run build
php artisan serve
```

Open http://127.0.0.1:8000