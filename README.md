# AetherHR

**Modern, self-hosted People Operations & HR SaaS platform** featuring a macOS-inspired **Glass Indigo** frosted interface, hierarchical Tree-View navigation, and full employee-lifecycle management powered by Django, PostgreSQL, Redis, and HTMX.

> **Branch:** `feature/midnight-indigo-theme`  
> **UI System:** Glass Indigo v9 (translucent dark frosted surfaces, `#080B18` midnight-indigo canvas, `#818CF8` accents)  
> **License:** LGPL v2.1 (see [LICENSE](LICENSE) — built on top of open-source Horilla HR)

---

## Highlights

- **macOS-Style Glass Indigo UI** — Floating translucent sidebar & top header (`backdrop-filter: blur(22px) saturate(145%)`), unified glass cards, glass buttons, frosted modals/dropdowns, and accessible dark-mode typography.
- **Hierarchical Tree-View Navigation** — Expandable/collapsible module groups with vertical tree guide lines, persistent expanded state, live quick-find filter, compact icon-only mode with hover flyout, keyboard accessibility, and mobile slide-over drawer.
- **Performance Tuned** — Eliminated duplicate runtime scripts (`tailwindcdn.js` 468 KB, `moment.js` 58 KB), fixed 9× N+1 FK queries in `employee_workinfo_complete`, and replaced full-table loads with a single SQL aggregate query on the employee dashboard.
- **Zero-Config Docker Stack** — Runs locally with Gunicorn, PostgreSQL 16, Redis 7, and a dedicated background scheduler container.

---

## Architecture

```mermaid
flowchart LR
    Browser["Browser (HTMX + Tailwind + Chart.js + ApexCharts)"] --> Web["Django / Gunicorn (web:8000)"]
    Web --> DB[("PostgreSQL 16 (db)")]
    Web --> Cache[("Redis 7 (redis)")]
    Scheduler["Background Scheduler (scheduler)"] --> DB
    Scheduler --> Cache
```

| Layer | Technology |
| --- | --- |
| Backend | Python 3.12, Django 5.2, Gunicorn |
| Interactivity | HTMX, Alpine.js, Hyperscript, Select2 |
| Styling | Custom Glass Indigo CSS ([saas_redesign.css](horilla_theme/static/horilla_theme/assets/css/saas_redesign.css), [dark.css](horilla_theme/static/horilla_theme/assets/css/dark.css)), Tailwind CSS |
| Charts | Chart.js & ApexCharts |
| Data & Caching | PostgreSQL 16, Redis 7 |
| Deployment | Docker Compose (`web`, `scheduler`, `db`, `redis`) |

---

## Modules Included

| Area | Capabilities |
| --- | --- |
| **Core HR** | Employee directory, profiles, documents, org chart, work schedules, policies & discipline |
| **Time & Leave** | Attendance records, check-in/check-out, attendance requests, shifts, holidays, leave requests & allocations |
| **Payroll** | Payslips, batches, contracts, allowances, deductions, loans, reimbursements, tax brackets |
| **Talent** | Recruitment pipelines, job positions, candidates, interviews, onboarding, offboarding |
| **Growth & Ops** | Performance (OKRs & 360° feedback), projects & tasks, asset tracking, helpdesk tickets, surveys |
| **Insights & Admin** | Analytics dashboards, standard & custom reports, user/role permissions, automations, SSO/LDAP |

---

## Quick Start (Docker Compose)

### 1. Start the Stack

```bash
docker compose up -d
```

First boot runs all database migrations, seeds default themes/payroll components, collects static files, and starts Gunicorn on port `8000`.

### 2. Verify Health

```bash
docker compose ps
curl http://localhost:8000/health/
```

Expected response: `{"status": "ok", "product": "horilla", "api": 1}`.

### 3. Open the App

Visit **`http://localhost:8000`**

- **Fresh database setup:** On the login screen, click **Load Demo Data** (or **Initialize DB**) and enter the development init password from `docker-compose.yml`:
  ```text
  dev-init-password-change-in-production
  ```
- **Demo admin login** (after loading demo data):
  - **Username:** `admin` *(or `adam.luis@horilla.com`)*
  - **Password:** `admin`

> **Security note:** Change `SECRET_KEY`, `DB_INIT_PASSWORD`, database credentials, and admin passwords before deploying outside local development.

---

## Design System — Glass Indigo Tokens

Core CSS custom properties live in [saas_redesign.css](horilla_theme/static/horilla_theme/assets/css/saas_redesign.css):

| Token | Value | Role |
| --- | --- | --- |
| `--glass-bg-canvas` | `#080B18` | Deep midnight-indigo backdrop with subtle ambient lighting |
| `--glass-background` | `rgba(255, 255, 255, 0.055)` | Translucent glass cards, surfaces & secondary controls |
| `--glass-background-hover` | `rgba(255, 255, 255, 0.09)` | Hover state for glass surfaces |
| `--glass-background-active` | `rgba(99, 102, 241, 0.18)` | Active nav items, tabs & primary glass buttons |
| `--glass-border` | `rgba(255, 255, 255, 0.13)` | Fine translucent edge border |
| `--glass-blur` | `22px` | Frosted backdrop blur (`saturate(145%)`) |
| `--glass-accent` | `#818CF8` | Primary indigo highlight |
| `--glass-accent-light` | `#A5B4FC` | Soft lavender icon/label accent |

---

## Common Commands

```bash
# View live web logs
docker compose logs -f web

# Restart after template/CSS edits
docker compose restart web

# Run Django system checks
docker compose exec -T web python manage.py check

# Run theme unit tests
docker compose exec -T web python manage.py test horilla_theme.tests.test_tailwind_lost_classes

# Stop containers (preserves database & media volumes)
docker compose down

# Stop and permanently wipe database, Redis & media volumes
docker compose down -v
```

---

## Attribution & License

AetherHR is licensed under the **GNU Lesser General Public License v2.1 (LGPL-2.1)** — see [LICENSE](LICENSE) for full terms. It builds upon the open-source [Horilla HR](https://github.com/horilla/horilla-hr) codebase and redistributes the upstream license, copyright notices, and core application modules.
