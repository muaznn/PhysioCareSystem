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

```

## Local Setup & Installation
1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/PhysioCareSystem.git
   cd PhysioCareSystem
   ```
2. **Install dependencies:**
   ```bash
   composer install
   npm install
   ```
3. **Configure environment:**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
   Update the database (`DB_*`) and mail (`MAIL_*`) credentials inside `.env`.
4. **Run migrations and seed sample data:**
   ```bash
   php artisan migrate --seed
   php artisan storage:link
   ```
5. **Start the application:**
   ```bash
   npm run dev
   php artisan serve
   ```
   Visit `[http://127.0.0.1:8000](http://127.0.0.1:8000)` in your browser. *(Check `database/seeders/UserSeeder.php` for default Admin and Therapist login credentials.)*


## Screenshots

1. Dashboard (Admin)
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/45c84dad-0060-4491-9af2-c7f4dea172bf" />


2. Inventory List (Admin)
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/dbe42fba-abd7-41fb-b7a1-40787a92ea71" />


3. Generate Report (Admin)
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/d7c4a9b6-b537-415c-9178-96709ab6ed1a" />


4. Dashboard (Therapist)
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/f3a8f712-abbb-4ae0-9da5-e6f79d03b7c0" />


5. Record Usage (Therapist)
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/db59fe85-a652-42db-aa4c-a4e973ca79e1" />


6. Request Item Maintenance (Therapist)
<img width="2560" height="1440" alt="image" src="https://github.com/user-attachments/assets/0a0cde9c-da01-4449-a21c-5a3a4ffdfded" />




