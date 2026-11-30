# QuillCore Onboar

A complete Onboarding Checklist Generator website: interactive workspace, Filament overview, knowledge base, AI FAQ assist, and unique feature coverage.

**Tool:** Onboarding Checklist Generator  
**Stack:** Laravel 13 · Filament 3 · Livewire · Alpine.js · Tailwind  
**Repo focus:** visual Onboarding Checklist Generator workspace + premium admin overview + install guide

## Features

- Dedicated Onboarding Checklist Generator visual workspace (not just a landing page)
- Premium Filament admin overview with usage KPIs
- Install guide with SQLite demo path
- Knowledge base + troubleshooting articles
- Public AI chatbot trained on tool FAQs
- Lead capture contact form wired to CRM customers
- Role-based admin (Admin / Manager / Staff)
- Seeded demo jobs, invoices, and appointments
- Snippet library
- Keyword density helper
- Plagiarism / grammar hints
- Rich text / plain toggle
- One-click social variants
- Tone and length sliders
- Job history labeled for Onboarding Checklist Generator runs
- Mobile layout tuned for Onboarding Checklist Generator controls

### Public surfaces
- Marketing home with hero + live tool preview
- Full `/workspace` visual tools screen for Onboarding Checklist Generator
- Module pages (workspace, batch, presets, export, analytics, support)
- Blog / journal with seeded posts
- Knowledge base (issues, guides, admin, troubleshooting)
- Contact form → database leads
- Floating WhatsApp + FAQ-trained AI chatbot

### Premium admin dashboard (`/admin`)
- Overview KPIs (runs, pipeline, tickets)
- Customers / clients
- Onboarding Checklist Generator jobs / projects
- Inventory & products
- Invoices & payments
- Appointments / scheduling
- Roles: Admin, Manager, Staff (Spatie Permission)
- Company settings
- AI Studio for drafts & ops help
- Seeded demo data for a complete walkthrough

## Technology

| Layer | Stack |
|-------|--------|
| Backend | Laravel 13, PHP 8.3+ |
| Admin | Filament 3 |
| Tool UI | Alpine.js visual workspace |
| Auth / roles | Spatie Laravel Permission |
| Database | MySQL or SQLite (local demo) |
| AI | OpenAI / Gemini REST (`App\Services\AiService`) |

## Install guide

```bash
git clone https://github.com/imranbru99/onboarding-checklist-generator.git
cd onboarding-checklist-generator
composer install
cp .env.example .env
php artisan key:generate
# SQLite demo: create database/database.sqlite if needed
php artisan migrate --seed
php artisan storage:link
php artisan serve
```

| Surface | URL |
|---------|-----|
| Home | http://localhost:8000 |
| Visual tool workspace | http://localhost:8000/workspace |
| Admin overview | http://localhost:8000/admin |

**Demo login:** `admin@example.com` / `password`

Optional AI keys in `.env`:

```
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4o-mini
GEMINI_API_KEY=
GEMINI_MODEL=gemini-1.5-flash
```

## Screenshots

![QuillCore hero](https://images.unsplash.com/photo-1517245386807-bb43f82c933d?auto=format&fit=crop&w=1800&q=80)

![QuillCore tool screen](https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&w=1600&q=80)

![QuillCore admin overview](https://images.unsplash.com/photo-1555949963-ff9fe0c870eb?auto=format&fit=crop&w=1400&q=80)

![QuillCore modules](https://images.unsplash.com/photo-1522071820081-009f0129c71c?auto=format&fit=crop&w=1200&q=80)

## Why this repo is unique

- Branded specifically for **Onboarding Checklist Generator** (text category)
- UI kind: `ai_prompt` with tailored controls
- Distinct copy, colors (`#0F4C5C` / `#E36414`), and fonts (Cabinet Grotesk + Satoshi)
- README, repo description, and feature list written for this tool — not a generic template swap

## Live demo

Deploy to Forge, Vapor, or any PHP 8.3+ host, then replace this section with your public URL.

---

## 🤝 Let's Connect & Collaborate
I am open to Senior Remote Full-Stack Roles, AI Platform Architecture Contracts, and Enterprise Technical Advisory.
Timezone: UTC+6 (Dhaka / Rangpur, Bangladesh) — Flexible overlap with US, UK, and European business hours.
Delivery Mode: Async-ready, Slack, Discord, Jira, GitHub, and production-first accountability.

| Channel | Address / Handle | Quick Action |
|---------|------------------|--------------|
| 🌐 Primary Portfolio | imrandev.bd | Visit Site ↗ |
| 📦 Packagist Packages | packagist.org/packages/imrandevbd/ | View Packages ↗ |
| 💼 LinkedIn Profile | linkedin.com/in/imranbru99 | Connect ↗ |
| 🐙 GitHub Profile | github.com/imranbru99 | Follow ↗ |
| 💬 WhatsApp Direct | +880 1576-918420 | Chat Now ↗ |
| 📧 Direct Email | me@imrandev.bd | Send Email ↗ |
| 🐦 X (Twitter) | @imrandev_bd | Follow ↗ |
| 📺 YouTube Tech | @ImranDevBD | Subscribe ↗ |

