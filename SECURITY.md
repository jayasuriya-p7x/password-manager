# Security Policy

## Scope

Reports may concern encryption and key handling, vault parsing, authentication and failed-unlock throttling, locking behavior, browser storage, encrypted backup export/import, master-password changes, password generation, breach-check integration, clipboard handling, or unsafe URL handling.

## Reporting

Please do not publish passwords, private vault data, personal information, or exploitable vulnerability details in a public issue.

If private vulnerability reporting is enabled, use **Security → Advisories → Report a vulnerability** on this repository. Otherwise, contact the maintainer privately through a verified contact method on their GitHub profile.

Include a concise impact description, affected feature and browser, reproduction steps, and a suggested mitigation if known. Please allow reasonable time for investigation and remediation before public disclosure.

## Security notes

- This project has not undergone an independent security audit.
- Client-side encryption does not protect against a compromised device/browser, malicious extension, or an attacker who obtains the master password or encrypted vault file.
- Local browser storage is not tamper-proof and can be deleted or copied by someone with access to the browser profile.
- Encrypted backup export/import and master-password change are implemented. Keep backups secure; a stolen backup can be attacked offline if the master password is weak.
- Failed-unlock throttling is stored in browser local storage and can be reset or modified by someone with access to that storage. It does not prevent offline guessing.
- The breach check uses the Have I Been Pwned Pwned Passwords range API. The client sends the first five hexadecimal characters of a SHA-1 password hash, not the full password or full hash. The check requires a network request and is not a guarantee that a password has never been exposed.
- Password strength output is heuristic, not a formal entropy measurement or guarantee.
- Clipboard clearing is best effort and may be blocked by browser or operating-system behavior.
- Users should not treat this educational project as a replacement for an independently audited password manager, especially for critical credentials.
