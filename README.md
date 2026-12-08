# PhysioCare — Physiotherapy Inventory & Maintenance Management System

A role-based web application built with **Laravel** and **Livewire** to help physiotherapy clinics manage equipment inventory, track therapist usage, handle photo-verified maintenance requests, and generate operational reports.

## Key Features

### Authentication & Role-Based Access Control (`RoleMiddleware`)
- Separate **Admin** and **Therapist** portals with secure login, registration, password reset, and profile management.
- **Therapist Account Approval:** Admins review pending therapist registrations and send automated approval emails (`TherapistApprovedMail`).

### Admin Portal
- **Inventory & Item Management:** Full CRUD for physiotherapy equipment and consumables (e.g., TENS machines, ultrasound units, treadmills, resistance bands) with item image uploads.
- **Maintenance Request Management:** Review, update, and track equipment damage tickets with attached damage and completion proof photos.
- **Usage Monitoring:** Monitor equipment and consumable usage trends across therapists and inventory items.
- **Report Generation:** Generate, log (`ReportLog`), view, and print formatted operational reports.
- **User Management:** Manage registered system accounts and permissions.

### Therapist Portal
- **Equipment Catalogue:** Browse available physiotherapy items and inspect item details.
- **Cart-Based Usage Recording:** Log equipment/consumable usage through a structured cart workflow (`UsageRecordCart`).
- **Usage History Management:** View, add, and update personal item usage records.
- **Maintenance Ticketing:** Submit equipment damage reports with photo evidence and track ticket status.

## My Contributions
<!-- Highlight the exact modules/features you personally built so recruiters can immediately distinguish your work in this team project -->
- **[Module Name, e.g., Submit & Manage Maintenance Requests]:** Built the database migrations, Eloquent models, controllers, and Blade views for [brief 1-line summary].
- **[Second Contribution, e.g., Role Middleware / Report Printing / Seeders]:** Implemented [brief 1-line summary].

## Tech Stack
- **Back-End:** PHP, Laravel, Livewire, Eloquent ORM
- **Front-End:** Blade Templates, HTML5, CSS3, JavaScript, Vite
- **Database:** Relational SQL (Laravel Migrations & Seeders) — *[confirm: MySQL / SQLite]*
- **Mail:** Laravel Mailable (`TherapistApprovedMail`)

## Architecture Overview
```text
app/
├── Http/
│   ├── Controllers/
│   │   ├── admin/       # Dashboard, AccountApproval, Inventory, ManageUser,
│   │   │                # MonitorUsage, ManageMaintenanceRequest, GenerateReport
│   │   └── therapist/   # Dashboard, ItemDetails, RecordItemUsage,
│   │                    # ManageUsageHistory, SubmitMaintenanceRequest
│   └── Middleware/      # RoleMiddleware, RedirectIfAuthenticated
├── Livewire/            # Login, Register, Dashboard components
├── Mail/                # TherapistApprovedMail
└── Models/              # User, ManageItemInformation, itemImages, usageRecord,
                         # itemUsage, maintenanceRequest, itemMaintenance, ReportLog
database/
├── migrations/          # 15 schema migrations (users, inventory, usage, maintenance, reports)
└── seeders/             # Sample users, physiotherapy items, usage, and maintenance seeders
resources/views/         # Admin, Therapist, Auth, Profile, Email, and reusable Modal Blade views
Local Setup & Installation
Clone the repository:

Bash
git clone [https://github.com/](https://github.com/)<your-username>/PhysioCareSystem.git
cd PhysioCareSystem
Install dependencies:

Bash
composer install
npm install
Configure environment:

Bash
cp .env.example .env
php artisan key:generate
Update the database (DB_*) and mail (MAIL_*) credentials inside .env.

Run migrations and seed sample data:

Bash
php artisan migrate --seed
php artisan storage:link
Start the application:

Bash
npm run dev
php artisan serve
Visit http://127.0.0.1:8000 in your browser. (Check database/seeders/UserSeeder.php for default Admin and Therapist login credentials.)
