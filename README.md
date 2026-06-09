# 🔐 Python Password Manager

A secure, web-based password manager built with Flask. Stores and encrypts your credentials locally using AES-256, protects your vault with bcrypt-hashed master passwords, and supports two-factor login via email OTP.

---

## Features

- **AES-256 Encryption** — Every saved credential is encrypted with AES-256-CBC. The key is derived from your master password using PBKDF2-HMAC-SHA256 (100,000 iterations), so your vault is useless without it.
- **bcrypt Hashing** — Login and master passwords are stored as bcrypt hashes, never in plaintext.
- **Dual-Factor OTP Login** — Optionally log in using a one-time password sent to your registered email, verified alongside your master password.
- **Password Strength Checker** — Real-time scoring (0–100) with verdict labels (Very Weak → Strong), factoring in length, character variety, repetition, and common password blacklisting.
- **Password Generator** — Generates strong random passwords at a configurable length.
- **Full CRUD for Credentials** — Add, view, and delete saved site credentials, all decrypted on-demand with your master password.
- **Single-Page UI** — Clean browser interface served via Flask + Jinja2, no frontend framework needed.

---

## Project Structure

```
Python Password Manager/
├── app.py                  # Flask app — all API routes and logic
├── AES.py                  # AES-256-CBC encrypt/decrypt with PBKDF2 key derivation
├── hash_with_bcrypt.py     # bcrypt password hashing and verification
├── password_strength.py    # Password strength scoring engine
├── random_pass.py          # Random password generator
├── OTP.py                  # 8-digit OTP generator
├── email_sender.py         # Gmail SMTP OTP delivery
├── templates/
│   └── index.html          # Main UI
├── static/
│   ├── script.js           # Frontend logic
│   └── style.css           # Styles
├── users.json              # Registered users (bcrypt hashes + email)
└── secured.json            # Encrypted credentials vault
```

---

## Getting Started

### Prerequisites

- Python 3.8+
- A Gmail account with an [App Password](https://support.google.com/accounts/answer/185833) enabled (for OTP login)

### Installation

```bash
git clone https://github.com/your-username/python-password-manager.git
cd python-password-manager
pip install flask flask-cors bcrypt cryptography
```

### Configuration

Before running, open `app.py` and update two values:

```python
app.secret_key = 'your_very_secret_key_here_change_this'  # Use a long random string

SENDER_EMAIL = "your_gmail@gmail.com"
APP_PASSWORD = "your_gmail_app_password"
```

> ⚠️ Do **not** commit real credentials. Use environment variables or a `.env` file in production.

### Run

```bash
python app.py
```

Then open [http://localhost:8080](http://localhost:8080) in your browser.

---

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/register` | Register a new user |
| `POST` | `/api/login` | Login with username + password + master password |
| `POST` | `/api/login/otp/start` | Send OTP to registered email |
| `POST` | `/api/login/otp/verify` | Verify OTP + master password |
| `POST` | `/api/accounts` | Add a new credential |
| `POST` | `/api/accounts/all` | Retrieve and decrypt all credentials |
| `DELETE` | `/api/accounts` | Delete a stored credential |
| `GET` | `/api/suggest-password` | Generate a random password (`?length=N`) |
| `POST` | `/api/check-strength` | Check password strength score |
| `GET` | `/api/suggest-pin` | Generate a random 8-digit PIN |

---

## Security Notes

- Credentials are encrypted with AES-256-CBC. The encryption key is derived per-entry from your master password + a random salt — the same master password always produces a different ciphertext.
- The `users.json` and `secured.json` files are stored locally. Keep them private and back them up securely.
- OTP sessions are stored server-side (Flask session); OTPs are not persisted to disk.
- This is a local-use/learning project. For production deployment, use HTTPS, move secrets to environment variables, and consider a proper database.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Python, Flask, Flask-CORS |
| Encryption | `cryptography` (AES-256-CBC, PBKDF2-HMAC-SHA256) |
| Password hashing | `bcrypt` |
| Email / OTP | `smtplib`, Gmail SMTP |
| Frontend | HTML, CSS, Vanilla JS |
| Data storage | JSON files |

---

## Author

**Garvit Joshi**
B.Tech Computer Science — Graphic Era Hill University (2024–2028)
[GitHub](https://github.com/Garvitj48) 

---

## License

MIT License — free to use, modify, and distribute.
