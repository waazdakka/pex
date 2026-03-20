# CLAUDE.md — AI Assistant Guide for StarLord (pex)

## Project Overview

**StarLord** (repository: `pex`) is a secure, self-hosted web application for temporarily sharing passwords in encrypted form. It is written in **PHP 8.2+** and uses **MariaDB/MySQL** for storage.

Key capabilities:
- Encrypt passwords using libsodium (ChaCha20-Poly1305)
- Time-limited sharing links (10 minutes to 1 month)
- View-count limits (auto-delete after N views)
- Automatic password generation (12, 18, 24 characters)
- Optional email delivery of share links via SMTP
- Automatic cleanup of expired entries via cron

**Language of documentation:** The README and most user-facing text are in French.

---

## Repository State

This repository currently contains **documentation only**. The application source code is not yet committed. The intended source tree (described in README.md) is:

```
starlord/
├── config/
│   ├── database.php       # PDO database connection
│   └── env.php            # .env file loader
├── includes/
│   ├── functions.php      # Business logic (encrypt, generate token, etc.)
│   └── mailer.php         # SMTP email sending
├── assets/
│   ├── css/style.css      # Custom styles (CSS variables for theming)
│   ├── js/main.js         # Frontend JavaScript
│   └── img/               # Logo and images
├── api/
│   ├── delete.php         # DELETE endpoint for a stored password
│   └── send-mail.php      # Endpoint to email a share link
├── logs/                  # Cleanup cron logs
├── .env                   # Runtime secrets (never commit)
├── .htaccess              # Apache security headers + HTTPS redirect
├── index.php              # Main form (create / generate password)
├── view.php               # View a shared password by token
├── install.php            # One-time DB table installer (delete after use)
├── cleanup.php            # Cron script — removes expired rows
└── README.md              # French-language user documentation
```

---

## Tech Stack

| Layer      | Technology                                    |
|------------|-----------------------------------------------|
| Language   | PHP 8.2+                                      |
| Database   | MariaDB / MySQL (utf8mb4)                     |
| Encryption | PHP Sodium extension (ChaCha20-Poly1305)      |
| DB access  | PDO with prepared statements                  |
| Frontend   | Bootstrap 5, vanilla JS                       |
| Email      | SMTP (PHPMailer or native `mail()`)           |
| Web server | Apache (`.htaccess` required)                 |

---

## Environment Configuration

The application reads from a `.env` file in the project root. **Never commit `.env`.**

```env
DB_HOST=localhost
DB_NAME=starlord
DB_USER=starlord
DB_PASS=your_db_password

SODIUM_KEY=<base64-encoded 32-byte key>

MAIL_FROM=starlord@sender.com
MAIL_SMTP_HOST=smtp.sender.com
MAIL_SMTP_USER=username
MAIL_SMTP_PASS=your_smtp_password
MAIL_SMTP_PORT=587
```

Generate a new Sodium key:
```php
<?php echo base64_encode(sodium_crypto_secretbox_keygen());
```

---

## Development Setup

### Prerequisites

- PHP 8.2+ with extensions: `sodium`, `pdo_mysql`
- MariaDB or MySQL server
- Apache web server (for `.htaccess` support)
- SMTP credentials (optional for local dev)

### Initial Installation

1. Deploy files to your web root.
2. Create `.env` with DB and SMTP credentials (see above).
3. Create the database:
   ```sql
   CREATE DATABASE starlord CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
   CREATE USER 'starlord'@'localhost' IDENTIFIED BY 'your_password';
   GRANT ALL PRIVILEGES ON starlord.* TO 'starlord'@'localhost';
   FLUSH PRIVILEGES;
   ```
4. Run the installation wizard: `http://your-domain.com/install.php`
5. **Delete `install.php`** after successful setup.
6. Add cron for cleanup:
   ```
   0 */1 * * * php /path/to/starlord/cleanup.php
   ```

---

## Security Conventions

These must be maintained in all contributions:

1. **Encryption** — Always use Sodium (`sodium_crypto_secretbox` / `sodium_crypto_secretbox_open`). Do not use openssl or md5/sha1 for secrets.
2. **SQL** — Always use PDO prepared statements. Never interpolate user input into queries.
3. **Input sanitization** — Sanitize and validate all user input before use.
4. **Tokens** — Use cryptographically secure random token generation (`random_bytes` / `bin2hex`).
5. **HTTP headers** — Maintain `X-XSS-Protection`, `X-Frame-Options`, and `Content-Security-Policy` in `.htaccess`.
6. **File permissions** — Files: `644`, Directories: `755`, `.env`: `600`.
7. **HTTPS** — Enable in `.htaccess` for any production deployment.
8. **`.env` protection** — Ensure `.htaccess` denies direct access to `.env` and `logs/`.

---

## Code Conventions

- **PHP version target:** 8.2+. Use modern PHP features (named arguments, readonly properties, match expressions, etc.) where appropriate.
- **Database name / user:** `starlord`
- **File naming:** snake_case (e.g., `send-mail.php`, `functions.php`)
- **CSS theming:** Use CSS custom properties (variables) in `style.css`:
  ```css
  :root {
      --primary-color: #007bff;
      --secondary-color: #6c757d;
      --danger-color: #dc3545;
      --success-color: #28a745;
  }
  ```
- **No build step** — this is interpreted PHP; there is no compile or bundle step.
- **No dependency manager configured** — if adding Composer, document it here and commit `composer.json` and `composer.lock`.

---

## Git Workflow

- **Main branch:** `main` (tracked as `origin/main`)
- **Feature branches:** Use descriptive names; prefix AI-generated branches with `claude/`
- **Commit messages:** Short imperative present-tense summary (e.g., `Add token expiry validation`)
- **Never commit:** `.env`, database dumps, or any credentials

---

## Testing

No automated test suite exists yet. When adding one:
- Use **PHPUnit** for unit and integration tests
- Place tests in a `tests/` directory
- Document the run command here

---

## Customization Points

| What            | Where                                         |
|-----------------|-----------------------------------------------|
| Logo            | `assets/img/logo.png`                         |
| Subtitle text   | `.subtitle` class in `index.php` / `view.php` |
| Theme colors    | CSS variables in `assets/css/style.css`       |
| Email templates | `includes/mailer.php`                         |

---

## Troubleshooting Reference

| Symptom                   | Check                                                              |
|---------------------------|--------------------------------------------------------------------|
| Emails not sent           | SMTP settings in `.env`; PHP error log; PHPMailer debug output    |
| Database connection error | Credentials in `.env`; user grants; `mysql -u starlord -p` test  |
| Encryption errors         | Regenerate `SODIUM_KEY` in `.env`                                 |
| Expired passwords remain  | Verify cron job for `cleanup.php` is running                      |

---

## License

GNU General Public License v3 (see `LICENSE`).
