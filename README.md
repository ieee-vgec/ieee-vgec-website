# IEEE VGEC Student Branch — Official Website

![Status](https://img.shields.io/badge/Status-In%20Development-orange)
![Laravel](https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![Inertia.js](https://img.shields.io/badge/Inertia.js-9553E9?logo=inertia&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

The official website of the **IEEE Student Branch at Vishwakarma Government Engineering College (VGEC), Ahmedabad**. It is a central platform where the branch presents itself to the public, and where students register for events and the organizing team manages everything in one place.

---

## Why this project exists

- Replace scattered registration and feedback forms with one integrated system.
- Keep student and event records in one place.
- Make event management easier for the organizing team.
- Improve communication with registered students.
- Preserve the history and achievements of IEEE VGEC SB.

---

## Features

### Public website (no login needed)

Home · Events (Upcoming / Previous) · About Us · Join Us · Board Members · Gallery · Newsletter · Contact · Social links

### Student features

- Sign up, login, logout, password reset, profile update
- Event registration with confirmation and status tracking
- Post-event feedback
- Event notifications

### Admin panel (Super Admin)

- Dashboard with registration and attendance statistics
- Event, student, board member, gallery and content management
- Participant lists, attendance marking, registration export
- Feedback viewing
- Newsletter review and approval

### Newsletter

Articles from approved IEEE contributors, published only after approval.

> Features outside this list (QR attendance, certificates, alumni portal, etc.) are future enhancements and will not delay the MVP.

---

## User roles

| Role                      | Access                                            |
| ------------------------- | ------------------------------------------------- |
| Public Visitor            | Browse public pages, events, gallery, newsletter  |
| Registered Student        | Above, plus profile, event registration, feedback |
| Approved IEEE Contributor | Student access, plus submit newsletter articles   |
| Super Admin               | Full administrative access                        |

All permissions are enforced **on the backend**, not just hidden in the UI.

---

## Tech stack

| Layer           | Technology                  |
| --------------- | --------------------------- |
| Backend         | Laravel (PHP 8.3)           |
| Frontend        | React                       |
| Integration     | Inertia.js                  |
| Database        | MySQL 8.0                   |
| Hosting         | Hoststack (Laravel hosting) |
| Version control | Git + GitHub                |
| Styling         | To be finalized             |

---

## Getting started

### Prerequisites

- Git
- Laravel (PHP 8.3), React, Inertia.js
- Composer 2
- Node.js (LTS) and npm
- MySQL 8.0 (XAMPP or Laragon bundles PHP and MySQL if you want an easy setup)
- VS Code (recommended)

### Installation

```bash
# 1. Clone the repository
git clone <repository-url>
cd <repository-folder>

# 2. Install dependencies
composer install
npm install

# 3. Environment setup
cp .env.example .env
php artisan key:generate
```

Open `.env` and set your local database details:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=ieee_vgec
DB_USERNAME=root
DB_PASSWORD=
```

Create an empty MySQL database with the same name, then:

```bash
# 4. Create tables
php artisan migrate

# 5. Link public file storage (poster and photo uploads)
php artisan storage:link

# 6. Run the app (use two terminals)
php artisan serve
npm run dev
```

Visit: `http://localhost:8000`

> Never commit your `.env` file. Share new variables by updating `.env.example`.

---

## Project structure

This follows the standard Laravel + Inertia (React) layout. Exact folders may change once the starter kit is set up.

```
/
├── app/
│   ├── Http/Controllers/     # Request handling
│   ├── Http/Middleware/      # Role and access checks
│   └── Models/               # Database models
├── database/
│   ├── migrations/           # Table definitions
│   └── seeders/              # Sample / initial data
├── resources/js/
│   ├── Pages/                # One React page per route
│   ├── Components/           # Reusable UI components
│   └── Layouts/              # Shared page layouts
├── routes/
│   └── web.php               # Application routes
├── docs/                     # Requirements, ER diagram, wireframes
└── README.md
```

---

## Team

| Team     | Members                                                 | Focus                                             |
| -------- | ------------------------------------------------------- | ------------------------------------------------- |
| Frontend | Nilesh Suba, Parthvi Patel, Pushkar Kikani              | React UI, wireframes, responsive design           |
| Backend  | Digvijay Jadav, Priyanshi Jadeja, Meet Jayeshbhai Joshi | Laravel logic, auth, authorization, notifications |
| Database | Tanish Badane, Venus Sayani                             | ER design, schema, migrations (with backend)      |

---

## Development workflow

### Branches

| Branch           | Purpose                                                       |
| ---------------- | ------------------------------------------------------------- |
| `main`           | Stable, deployable code. No direct pushes.                    |
| `develop`        | Integration branch. All features merge here via pull request. |
| `feature/<name>` | One branch per feature, e.g. `feature/event-registration`     |
| `fix/<name>`     | Bug fixes                                                     |

### Contributing

1. Pull the latest `develop`.
2. Create a branch: `git checkout -b feature/your-feature-name`
3. Make your changes and test them locally.
4. Add a line under `[Unreleased]` in [`CHANGELOG.md`](./CHANGELOG.md) describing your change. This applies to AI-assisted or "vibe coded" changes too.
5. Commit with a clear message (see below).
6. Push and open a pull request into `develop`.
7. Get at least one teammate's review before merging.

### Commit messages

```
feat: add event registration form
fix: prevent duplicate registrations
docs: update setup instructions
refactor: simplify attendance query
```

### Code standards

- Validate all input on the backend.
- Keep React components small and reusable.
- Follow Laravel conventions for naming controllers, models and routes.
- Never hard-code secrets or credentials.

---

## Testing

```bash
php artisan test
```

Critical workflows (authentication, registration, role access) must pass before anything is merged into `main`.

---

## Deployment

The site will be hosted on **Hoststack** (Laravel hosting). The plan provides PHP 8.3, Composer 2, MySQL 8.0, Redis, SSH access and `.env` configuration. Deployment steps will be documented here once finalized.

---

## Roadmap

- [x] Requirements and scope defined
- [x] Tech stack and team structure decided
- [ ] UI/UX wireframes and sitemap
- [ ] ER diagram and database schema
- [ ] Backend architecture and route plan
- [ ] Development environment setup
- [ ] Authentication and roles
- [ ] Public website
- [ ] Event management (registration, attendance, feedback)
- [ ] Admin panel
- [ ] Newsletter and notifications
- [ ] Integration and testing
- [ ] Deployment

---

## Documentation

Detailed requirements, ER diagrams and wireframes are in the [`/docs`](./docs) folder.

---

## Contact

**IEEE VGEC Student Branch**
Vishwakarma Government Engineering College, Chandkheda, Ahmedabad, Gujarat

- Email: `<official-email>`
- Instagram / LinkedIn: `<official-links>`

---

## License

`<to be decided>`

---

_Built by the IEEE VGEC SB tech team._
