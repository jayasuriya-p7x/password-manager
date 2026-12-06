# Password Manager

A lightweight, browser-based password manager built with vanilla HTML, CSS, and JavaScript. It encrypts the vault in the browser and stores the encrypted data in the browser's local storage. No custom backend is required.

> **Status:** Personal learning project. It has not undergone an independent security audit and should not be treated as a production-grade password manager.

## Implemented features

- **Vault creation and unlock:** Create a vault with a master password and unlock it later.
- **AES-256-GCM encryption:** Encrypts the serialized vault before it is saved.
- **PBKDF2 key derivation:** Derives an AES-256 key from the master password using PBKDF2 with SHA-256 and 600,000 iterations.
- **Per-vault salt and random IV:** Uses a random 16-byte salt for key derivation and a fresh 12-byte IV when encrypting the vault.
- **Password generator:** Generates passwords using the browser's cryptographically secure random source.
- **Strength estimate:** Displays an approximate strength score based on length and character categories.
- **Entry management:** Add, edit, delete, search, reveal, and copy saved credentials.
- **Password hygiene hints:** Flags short/low-estimated-strength passwords and passwords reused in another vault entry.
- **Auto-lock:** Locks after five minutes without detected activity; also locks after the page remains hidden for one minute.
- **Best-effort clipboard clearing:** Attempts to clear a copied value after 15 seconds if clipboard access is available and the clipboard still contains that same value.

## Getting started

1. Download or clone this repository.
2. Serve the project from **localhost or HTTPS**. Browser cryptography and clipboard APIs may be restricted outside secure contexts.
3. Open `Vault.html` in a modern browser.
4. Create a strong, unique master password of at least 12 characters.
5. Add your credential entries.

For local testing, run this from the project directory:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000/Vault.html](http://localhost:8000/Vault.html).

## How encryption works

1. When the vault is created, the app generates a random 16-byte salt.
2. PBKDF2 derives a 256-bit AES key from the master password, salt, and 600,000 iterations using SHA-256.
3. The vault entries are serialized as JSON.
4. AES-GCM encrypts the JSON using a fresh random 12-byte IV.
5. The app stores an envelope containing the version, KDF name, iteration count, salt, IV, and ciphertext in browser local storage.
6. When unlocking, the app derives the key again and attempts authenticated decryption. A wrong password or modified ciphertext causes decryption to fail.

## Important limitations

- **No recovery or password rotation feature:** the current application does not provide a master-password reset/change workflow. Losing the master password means the vault cannot be decrypted.
- **No encrypted backup feature yet:** the current application does not implement vault export/import. Browser profile loss, clearing site data, or device failure can destroy the stored vault.
- **No breach-check integration yet:** the current application does not contact Have I Been Pwned or another breach service.
- **Not independently audited:** do not rely on this project as the sole store for critical credentials.
- **Device/browser compromise:** malware, malicious extensions, browser compromise, or access to an unlocked session can expose credentials.
- **Local storage is not tamper-proof:** the app's data is stored in the browser profile. Anyone with sufficient access to that profile can copy, delete, or modify the stored encrypted envelope.
- **No persistent failed-login protection:** the current failed-attempt delay is held in JavaScript memory and resets when the page is reloaded. It is not a defense against offline guessing.
- **Strength estimates are heuristic:** the displayed bit estimate is not a guarantee of password resistance.
- **Clipboard clearing is best effort:** browser and operating-system restrictions may prevent clearing, and another application may copy the value first.
- **No server-side synchronization:** vault data stays in the browser profile and is not synced between devices.

Use a strong, unique master password. Until encrypted backup support is implemented, understand that losing the browser's local data may mean losing the vault permanently.

## Technologies

HTML5 · CSS · Vanilla JavaScript · Web Crypto API · AES-GCM · PBKDF2 · Browser local storage

## Repository files

- `Vault.html` — password manager application.
- `README.md` — project overview, setup, and limitations.
- `SECURITY.md` — vulnerability reporting guidance.
- `CONTRIBUTING.md` — contribution and testing guidelines.
- `.gitignore` — ignores common local/editor artifacts and secret files.

## Contributing

Bug reports and improvements are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) first. Do not submit real passwords, vault exports, or secrets.

## Security reports

Do not publish exploitable vulnerability details in a public issue. See [SECURITY.md](SECURITY.md) for reporting guidance.

## Disclaimer

Provided for educational and personal use, without warranties. It is not a substitute for a professionally reviewed password manager.
