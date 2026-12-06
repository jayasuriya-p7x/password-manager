# Security Policy

## Scope

Reports may concern encryption/key handling, vault parsing, authentication and locking, browser storage, backup import/export, clipboard behavior, or network requests.

## Reporting

Please do not publish passwords, private vaults, personal data, or exploitable vulnerability details in a public issue.

If private vulnerability reporting is enabled, use **Security → Advisories → Report a vulnerability** on this repository. Otherwise, contact the maintainer privately through a verified contact method on their GitHub profile.

Include a concise impact description, affected feature/browser, reproduction steps, and a suggested mitigation if known. Please allow reasonable time for investigation and remediation before public disclosure.

## Security notes

- This project has not undergone an independent security audit.
- Client-side encryption does not protect against a compromised device/browser, malicious extension, or an attacker who obtains the master password.
- Local browser storage and client-side throttling are not tamper-proof.
- Users should keep independent encrypted backups and use a strong, unique master password.
