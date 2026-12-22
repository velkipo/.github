# Contributing to `velkipo_` Projects

Thank you for helping improve our free and open-source software. For project-specific URLs (official website, `/report` form, and Hosted Weblate links), check the `README.md` of each repository.

## Core Principles

All contributions across `velkipo_` repositories must follow these rules:

- **100% Free & Open Source (`GNU GPLv3` / REUSE):** Code, assets, and dependencies must remain compatible with `GPL-3.0-or-later` and follow the **REUSE Specification** (`SPDX-FileCopyrightText` / `SPDX-License-Identifier` headers or `REUSE.toml` coverage, with full texts under `LICENSES/`). No proprietary SDKs, Google Play Services, Firebase, analytics, telemetry, or advertising. `velkipo_` is non-commercial and does not request or accept donations or sponsorships.
- **Minimal Permissions & Offline First:** Apps start with `0` permissions whenever technically viable (and never declare `android.permission.INTERNET` without explicit justification). Websites operate without tracking cookies or third-party analytics.
- **Accessibility First:** Aim for the highest practical level of accessibility aligned with European standard **`UNE-EN 301 549`**, **`WCAG 2.2 AA/AAA`**, and **`W3C COGA`** cognitive guidance—keep contrast clear, provide semantic accessibility labels (`contentDescription` / `aria-label`), preserve full keyboard / D-pad / Switch Access navigation, and avoid interactions that rely solely on complex touch gestures.
- **Inclusive, Plain Language:** Keep user-facing wording simple, jargon-free, gender-neutral, and free of overly regional idioms across all languages.

## Reporting Bugs & Sending Feedback

- **Best-Effort Maintenance:** All `velkipo_` projects are maintained independently on a voluntary, best-effort basis without commercial SLAs or guaranteed response times.
- **Preferred:** Use the official **`/report`** web form linked in the project's `README.md` (with built-in spam protection and optional client-side log anonymization).
- Alternatively, open a structured issue using the repository's issue templates.
- Never attach personal data (real phone numbers, private IPs, email addresses, account IDs, or unredacted logs).

## Translations (Hosted Weblate)

App and store metadata translations are managed on **Hosted Weblate** (check each repository's `README.md` for its direct Weblate link). Please submit translations through Weblate rather than editing app resource translation files directly by Pull Request. `README*.md` files are maintained directly in Git.

## Pull Requests

1. **For major changes or new features, please open an issue first** to discuss the idea and verify it aligns with our minimal-permission, clean-room principles before writing large amounts of code.
2. Fork the repository, create a descriptive branch from `main`, and keep changes focused and tested.
3. Automated or bulk spam Pull Requests will be closed without review.
4. By submitting a Pull Request, you agree to license your contribution under the **GNU General Public License v3.0 or later** (`GPL-3.0-or-later`).
