# Laravel Rust Hotel Booking

A hotel booking platform built with **Laravel** for the web application and API, with a separate **Rust** service for availability and pricing computation.

## Project layout

- `app/`, `routes/`, `database/`, `resources/`: Laravel application and booking domain.
- `rust/availability-engine/`: Rust availability service scaffold.
- `tests/`: Laravel feature tests.

## Local setup

Requires PHP 8.3+, Composer, Node.js, and Rust/Cargo.

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run build
php artisan serve
```

In another terminal:

```bash
cd rust/availability-engine
cargo run
```

Default Laravel database configuration uses SQLite. Configure `DATABASE_URL`/`DB_*` and `RUST_AVAILABILITY_URL` for your environment. The Rust service is a scaffold, and booking operations still require application services, payment integration, and production hardening.

## Key entities

Hotels, room types, rooms, guests, and reservations. A reservation references a physical room and reserves a date interval using check-in (inclusive) and check-out (exclusive).

## Safety

Never commit `.env`, API keys, card details, or live guest data. This repository is an application starter and is not production-ready.
