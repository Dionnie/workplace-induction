# Workplace Induction Platform

A generic, white-label web application that helps organizations onboard employees, contractors, and visitors through online inductions (interactive slides + optional exams), track compliance records, and issue verifiable completion certificates.

---

## Overview (For Non-Technical Reviewers)

Organizations in construction, logistics, healthcare, and corporate offices need proof that staff and contractors have completed safety or policy training before starting work.

This platform replaces manual spreadsheets and paper sign-offs with a self-hosted web portal:
- **For Inductees:** Register or log in, view induction slides, take an optional assessment, and immediately receive a verifiable digital certificate.
- **For Administrators:** Manage users, induction modules, media assets, branding/themes, automated email notifications, and compliance records from a single dashboard.
- **White-Label & Low-Cost Hosting:** Built intentionally without heavy runtime dependencies so it deploys cleanly on standard shared hosting or cPanel/VPS servers.

---

## Technical Architecture

Built with **Plain PHP 8 + MySQL (`utf8mb4`) + Bootstrap 5.3** — intentionally zero-framework, zero-Composer, and zero-build-step for maximum portability, predictable maintenance, and low operational overhead.

### Key Engineering Decisions
- **Layered Separation:** Clear boundaries between entry points (`admin/`, `inductee/`, root auth/certificate routes), application core (`app/`), view templates (`views/`), scheduled jobs (`cron/`), and schema definitions (`database/`).
- **Environment-Safe Config:** `config.example.php` documents all server-level settings (`DB_*`, `APP_URL`, timezone synchronization between PHP and MySQL) while keeping live credentials (`config.php`) strictly out of version control.
- **Verification & Compliance:** Dedicated public certificate verification route (`certificate.php`), email verification, password reset flows, and cron-driven reminder emails.
- **Documented Engineering Standards:** Includes structured engineering docs under `docs/rules/` covering architecture, design system (`design-system.html`), security, data protection, testing, and deployment.

### Repository Structure
```text
├── admin/               # Administrator portal routes
├── inductee/            # Inductee portal routes
├── app/                 # Core application services, repositories, and helpers
├── views/               # Server-rendered PHP templates and partials
├── assets/              # Static CSS, JS, and UI assets
├── cron/                # Scheduled background jobs (email reminders, expiry checks)
├── database/            # SQL schema and seed/migration files
├── docs/                # Architecture, design system, security, and deployment rules
├── bootstrap.php        # Application bootstrap and autoloading
├── certificate.php      # Public certificate lookup & verification
└── config.example.php   # Environment/server configuration template
```

---

## Local Setup

1. Clone the repository into your local PHP/MySQL environment (e.g., Laragon, XAMPP, or PHP built-in server).
2. Copy `config.example.php` to `config.php` and configure your MySQL credentials, `APP_URL`, and organization timezone.
3. Import `database/schema.sql` into your MySQL database.
4. Point your local virtual host (e.g. `http://workplace-induction.test`) to the project root.
5. See `docs/rules/deployment.md` and `docs/rules/testing.md` for production deployment and verification checklists.
