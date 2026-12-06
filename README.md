# Password Manager

A lightweight, browser-based password manager built with vanilla HTML, CSS, and JavaScript. It encrypts the vault in the browser and stores the encrypted data in browser local storage. No custom backend is required.

 > **Status:** Personal learning project. It has not undergone an independent security audit and should not be treated as a production-grade password manager.
>
> **Repository status:** The application source, `Vault.html`, has not yet been added to this GitHub repository. Until it is uploaded, cloning the repository alone will not run the app.

## Implemented features

- **Vault creation and unlock:** Create a vault with a master password and unlock it later.
- **AES-256-GCM encryption:** Encrypts the serialized vault before it is saved.
- **PBKDF2 key derivation:** Derives an AES-256 key from the master password using PBKDF2 with SHA-256 and 600,000 iterations.
- **Per-vault salt and random IV:** Uses a random 16-byte salt for key derivation and a fresh 12-byte IV when encrypting the vault.
- **Credential management:** Add, edit, delete, search, reveal, and copy saved credentials.
- **Password generator:** Generates passwords using the browser's cryptographically secure random source.
- **Strength estimate and hygiene hints:** Displays a heuristic strength estimate and flags weak or reused passwords.
- **Encrypted backup export/import:** Exports the encrypted vault envelope as a JSON file and imports a backup after password verification and confirmation.
- **Master-password change:** Re-encrypts the current vault using a newly derived key and fresh salt after verifying the current master password.
- **Breach check:** Checks a password against the Have I Been Pwned Pwned Passwords range API using the k-anonymity model: only the first five hexadecimal characters of the SHA-1 hash are sent.
- **Persistent failed-unlock throttling:** Stores failed-attempt count and the next permitted attempt time in browser local storage.
- **Auto-lock:** Locks after five minutes without detected activity; also locks after the page remains hidden for one minute.
- **Best-effort clipboard clearing:** Attempts to clear a copied value after 15 seconds if clipboard access is available and the clipboard still contains that same value.

## Getting started

1. Download or clone this repository.
2. Serve the project from **localhost or HTTPS**. Browser cryptography and clipboard APIs may be restricted outside secure contexts.
3. Open `Vault.html` in a modern browser.
4. Create a strong, unique master password of at least 12 characters.
5. Add your credential entries.
6. Export an encrypted backup and store it somewhere safe.

For local testing, run this from the project directory:

```bash
python -m http.server 8000
```

Then open [http://localhost:8000/Vault.html](http://localhost:8000/Vault.html).

## How encryption works

1. When the vault is created, the app generates a random 16-byte salt.
2. PBKDF2 derives a 256-bit AES key from the master password, salt, and 600,000 iterations using SHA-256.
3. The vault entries are serialized as JSON.
4. AES-GCM encrypts the JSON using a fresh random 12-byte IV and authenticated additional data containing the format/KDF metadata.
5. The app stores an envelope containing the version, KDF name, iteration count, salt, IV, and ciphertext in browser local storage.
6. When unlocking, the app derives the key again and attempts authenticated decryption. A wrong password or modified ciphertext causes decryption to fail.
7. Backup export saves this encrypted envelope, not plaintext credentials. Import verifies and decrypts the selected backup before replacing the open vault.

## Important limitations

- **Not independently audited:** do not rely on this project as the sole store for critical credentials.
- **Device/browser compromise:** malware, malicious extensions, browser compromise, or access to an unlocked session can expose credentials.
- **Local storage is not tamper-proof:** anyone with sufficient access to the browser profile can copy, delete, or replace the stored encrypted envelope.
- **Backup safety is the user's responsibility:** exported backups remain encrypted, but anyone who obtains the backup and guesses the master password can attempt offline attacks. Store backups securely and test restoration.
- **Failed-login throttling is client-side:** the counter and delay are stored in local storage. Someone who can modify browser storage or copy the vault can bypass this control and attempt offline password guessing; it is not a substitute for a strong master password.
- **Breach-check privacy and availability:** the app sends only the first five hexadecimal characters of the password's SHA-1 hash to the Pwned Passwords range API, not the full password or full hash. This still makes an external network request and depends on that service being available. SHA-1 is used for the service's lookup protocol, not for vault encryption.
- **Strength estimates are heuristic:** the displayed bit estimate is not a guarantee of password resistance.
- **Clipboard clearing is best effort:** browser and operating-system restrictions may prevent clearing, and another application may copy the value first.
- **No server-side synchronization:** vault data stays in the browser profile and is not synced between devices.
- **Import replaces the currently open vault:** confirm the replacement carefully and keep a separate backup if you need to preserve both vaults.

Use a strong, unique master password and keep at least one encrypted backup in a secure location. Losing both the master password and access to the original vault makes the data unrecoverable.

## Technologies

HTML5 · CSS · Vanilla JavaScript · Web Crypto API · AES-GCM · PBKDF2 · Browser local storage · Have I Been Pwned Pwned Passwords range API

## Repository files

- `Vault.html` — password manager application (source upload pending).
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
