# GoodDoctor - Clinic Management System

> [!NOTE]
> This is an older project, shared publicly as-is and free for anyone to use or learn from. It is no longer updated or maintained, and it does not reflect my current skills or the standard of my professional work, so please do not use it to evaluate me.

A clinic management web app for a doctor's practice, built with Laravel and Livewire. It handles patients, appointments and the clinic's medical records, and prints prescriptions and orders for tests and X-rays. It was built to run on a local Windows machine inside the clinic.

## Tech stack
- Laravel 8, PHP 7.3 / 8.0, MySQL
- Livewire 2 for the interactive screens, AdminLTE for the admin layout
- Laravel WebSockets (Pusher protocol) for live updates
- mcamara/laravel-localization (Arabic and English)
- spatie/laravel-backup for database backups

## Features
- Patients: records, medical history, diseases, tests, X-rays and patient cards
- Appointments: appointment types, today / yesterday / upcoming / finished / by-date views, and a "current appointment" screen that refreshes live over WebSockets
- Medical catalogs: drugs, diseases, tests, X-rays and patient instructions, with seeders that fill the drug and disease lists
- Prescriptions (recipes) linked to drugs, with a settings page to design the printed prescription
- Printable prescriptions, instructions and test / X-ray orders for each appointment
- Users with roles, login, profile and a demo login
- First-run installer that creates the database, runs migrations and seeds data
- Database backup list, download and restore
- Machine-bound license check (Windows registry, disk serial and system UUID), currently turned off in the routes
