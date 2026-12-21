# Contributing to ARA 2979 — Home Guardian · Breakfast

Thank you for helping improve this local-first, trilingual (EN/PT/ES) breakfast Home Guardian agent. Small, focused changes are welcome: clearer safety rounds, allergen-separation checklists, storage-date helpers, and calm wording that builds habits without alarm.

## Ground rules
- Local-first always: no accounts, no tracking, no network calls for checklists or household details. Anything typed stays on the device unless the user explicitly exports it.
- i18n parity: every user-facing string must exist in English, Portuguese (pt-BR), and Spanish (es) with the same meaning. Update all three in the same pull request, and keep `README.md`, `README.pt-BR.md`, and `README.es.md` in step.
- Responsible safety guidance: point emergencies to local emergency numbers and qualified help; never present the page as a substitute for them.
- Accessibility and dependency-free: contrast, visible focus, keyboard-friendly controls, plain HTML/CSS/JavaScript in `index.html`, offline by opening the file.

## Before you open a pull request
- Run the tests: `node tests/run.mjs` (Node 20, same as CI). All checks must pass.
- Open `index.html` locally and try the morning round, allergen separation, and holiday closing checklist in all three languages.
- Describe what changed, why, and how you tested it. One topic per pull request.

## Ideas that fit this role
Smoke-alarm and extinguisher reminders, leftover timers, child- and pet-aware table layouts, house-sitter exports, and first-aid kit inventories. Surveillance features and server-dependent ideas do not fit the local-first promise.

## Reporting problems
Open an issue with browser, language, steps to reproduce, and expected versus actual behaviour, without private household details.
