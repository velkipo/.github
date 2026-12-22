# Security Policy

## Supported Versions

Security updates are provided for the **latest stable release** and **active Release Candidates (RC)** across `velkipo_` repositories.

## Reporting a Vulnerability

Please **do not** report security vulnerabilities through public GitHub issues, pull requests, or discussions.

Instead, use one of these private channels:

1. **GitHub Private Vulnerability Reporting (Preferred):** open a confidential security advisory from the **Security → Advisories** tab of the affected repository.
2. **Official `/report` Web Form:** when a project provides an official web form (such as `https://bezeltv.app/report` or the `/report` page linked in the repository's `README`), submit your findings there securely.
3. **Email Fallback:** if neither channel above is available for a repository, contact **hello@velkipo.dev** with a clear description, affected version, and reproduction steps.

We will acknowledge receipt and keep you updated as we investigate and prepare a fix.

## EU Cyber Resilience Act (CRA) & Supply Chain Standards (Voluntary)

Although `velkipo_` repositories are non-commercial free and open-source software outside the mandatory commercial scope of the **EU Cyber Resilience Act (Regulation (EU) 2024/2847)**, we voluntarily adhere to its technical and transparency practices:

- Private vulnerability handling via GitHub Private Vulnerability Reporting, official `/report` web forms, and `/.well-known/security.txt` (RFC 9116).
- Automated dependency monitoring (`Dependabot`), pinned CI actions, and verifiable release checksums (`.sha256`).
- Progressive adoption of machine-readable **CycloneDX** Software Bills of Materials (SBOM) in automated releases.
