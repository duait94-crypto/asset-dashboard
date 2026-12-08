# Personal Asset Dashboard (Encrypted)

Client-side AES-256-GCM encrypted static dashboard hosted via GitHub Pages.

- **Security:** PBKDF2-SHA256 (600,000 iterations) + AES-256-GCM client-side decryption via Web Crypto API.
- **Privacy:** No plaintext data or credentials are stored in this repository. All decryption happens locally in the browser.
