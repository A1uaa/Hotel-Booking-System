# AI Usage Disclosure — Team 12 (Hotel Booking System)

This file records which AI tools our team used during the project, what they were used for, and what we manually checked, tested, or changed.

| AI Tool | Used For | What We Checked or Changed |
| --- | --- | --- |
| **ChatGPT** | Drafting initial SQL 3NF DDL examples, ERD normalization checklists, and starter TypeScript templates for the Angular Staff Portal (`admin-api.ts`, `admin-overview.ts`, `admin-session.ts`). | Verified all entity fields, primary keys, and foreign keys against `backend/hotel/models.py` and Task 9. Updated API endpoint paths (`admin/me/`, `admin/login/`) to match our Django backend and tested live dashboard rendering in the browser. |
| **ChatGPT** | Explaining Django migration conflicts (`0002`–`0008`), SQL `JOIN` syntax, local CORS/CSRF settings between Angular (`localhost:4200`) and Django (`localhost:8000`), and `seed_hotel` errors. | Executed all migrations (`manage.py migrate`), seeding (`manage.py seed_hotel`), and automated test suites (`manage.py test` and `npm test`) manually. Confirmed that database constraints and triggers reject overlapping bookings and overpayments. |
| **VS Code / GitHub Copilot** | Autocompleting repetitive TypeScript interfaces, reactive form bindings, i18n dictionary keys (`i18n-en.ts`, `i18n-ru.ts`, `i18n-kk.ts`), and Markdown documentation formatting. | Reviewed all suggested code line by line, removed unused boilerplate, manually checked Kazakh/Russian/English translations in the UI, and verified RBAC navigation and `staffGuard` redirection in the browser. |

## Verification Rules
- Every AI-assisted change was verified with local builds (`npm run build`), automated tests (`manage.py test`, `npm test -- --watch=false`), and manual browser testing before committing.
- All business rules, database constraints, and security checks were reviewed by team members.
- No passwords, tokens, or API keys were placed in the repository.