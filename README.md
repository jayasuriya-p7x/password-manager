# Password Manager

A lightweight, browser-based password manager built with vanilla HTML, CSS, and JavaScript. Vault data is encrypted in the browser; the project does not require a custom backend.

> **Status:** Personal learning project. It has not undergone an independent security audit and should not be treated as a production-grade password manager.

## Features

- AES-256-GCM authenticated encryption using the Web Crypto API.
- PBKDF2-based key derivation with a per-vault salt.
- Encrypted JSON vault backup and restore.
- Master-password change with verification and vault re-encryption.
- Inactivity auto-lock and sensitive UI-state cleanup.
- Password generator and heuristic strength estimate.
- Have I Been Pwned range API breach checking using k-anonymity.
- Best-effort clipboard clearing.

## Getting started

1. Clone or download this repository.
2. Serve the project from **localhost or HTTPS**. Web Crypto may be unavailable from a `file://` URL.
3. Open `Vault.html` in a modern browser.
4. Create a strong, unique master password.
5. Add entries and periodically export an encrypted backup.

For local testing, run this from the project directory:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000/Vault.html](http://localhost:8000/Vault.html).

## Security design

- Vault data is encrypted with AES-GCM.
- PBKDF2 derives the encryption key from the master password and salt.
- Encryption uses an initialization vector (IV).
- Encrypted envelope metadata and decrypted vault structure are validated.
- Breach checking uses the HIBP range API's k-anonymity approach; the complete password hash is not sent.

## Important limitations

- **No password recovery:** losing the master password means the vault cannot be decrypted by this application.
- **Not independently audited:** do not rely on this project as the sole store for critical credentials.
- **Device/browser compromise:** malware, malicious extensions, browser compromise, or access to an unlocked session can expose credentials.
- **Local throttling is not tamper-proof:** browser storage can be cleared or modified and does not prevent offline guessing against a copied vault.
- **Strength estimates are heuristic:** they are not a guarantee of password resistance.
- **Clipboard clearing is best effort:** browser and operating-system restrictions may prevent clearing, and another application may copy the value first.
- **Breach checks use a third-party service:** they require an internet connection. Review the service's privacy information before use.

Use a strong, unique master password and keep encrypted backups in a safe location.

## Technologies

HTML5 · CSS · Vanilla JavaScript · Web Crypto API · AES-GCM · PBKDF2 · Have I Been Pwned Pwned Passwords API

## Project files

- `Vault.html` — password manager application.
- `README.md` — project overview and setup.
- `SECURITY.md` — vulnerability reporting guidance.
- `CONTRIBUTING.md` — contribution and testing guidelines.

## Contributing

Bug reports and improvements are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. Do not submit real passwords, vault data, or secrets.

## Security reports

Do not publish exploitable vulnerability details in a public issue. See [SECURITY.md](SECURITY.md) for reporting guidance.

## Disclaimer

Provided for educational and personal use, without warranties. You are responsible for evaluating its suitability and maintaining secure backups.
