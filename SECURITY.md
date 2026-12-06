# Security Policy

## Scope

Reports may concern encryption and key handling, vault parsing, authentication and locking behavior, browser storage, password generation, clipboard handling, or unsafe URL handling.

## Reporting

Please do not publish passwords, private vault data, personal information, or exploitable vulnerability details in a public issue.

If private vulnerability reporting is enabled, use **Security → Advisories → Report a vulnerability** on this repository. Otherwise, contact the maintainer privately through a verified contact method on their GitHub profile.

Include a concise impact description, affected feature and browser, reproduction steps, and a suggested mitigation if known. Please allow reasonable time for investigation and remediation before public disclosure.

## Security notes

- This project has not undergone an independent security audit.
- Client-side encryption does not protect against a compromised device/browser, malicious extension, or an attacker who obtains the master password.
- Local browser storage is not tamper-proof and can be deleted or copied by someone with access to the browser profile.
- The current application does not provide encrypted backup/export, master-password rotation, or online breach checking.
- Users should not store critical credentials in this project until it has received a thorough security review and the missing recovery/backup capabilities are addressed.
