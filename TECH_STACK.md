# RMNHSS Tech Stack Analysis

This project is built using the **LAMP stack** (Linux/Apache/MySQL/PHP), deployed in a XAMPP local environment.

## Detailed Breakdown

### Backend
- **Language**: Vanilla PHP (procedural style)
  - Common patterns: `require_once`, `include`, `$_GET`, `$_POST`, `$_SESSION`
  - No frameworks detected (no Laravel, CodeIgniter, Symfony, Yii, Zend)
- **Database**: MySQL
  - ORM/Driver: MySQLi procedural (`new mysqli()`, `mysqli_query()`, `mysqli_fetch_assoc()`)
  - SQL dump: `rmnhs.sql`
- **Email**: PHPMailer (Composer package with PSR-4 autoloading)

### Frontend
- **Technologies**: HTML5, CSS3, Vanilla JavaScript (ES6+)
  - Dynamic features: `fetch` API, `async/await` for AJAX calls to PHP endpoints (e.g., `fetch('includes/fetch_announcements_news.php')`)
  - Styling: Page-specific CSS files (e.g., `index.css`, `department.css`), Font Awesome CDN icons
  - No frameworks: No React, Vue, Angular, Bootstrap JS detected

### Server & Deployment
- **Web Server**: Apache
  - Configuration: `.htaccess` for rewrites/security
- **Environment**: XAMPP (htdocs folder confirms local PHP/Apache/MySQL stack)

### Project Structure Highlights
```
RMNHSS/
├── index.php (main entry)
├── admin/ (admin panel: login.php, publish_*.php)
├── connection/ (db_connection.php, smtp_config.php)
├── includes/ (fetch_announcements_news.php)
├── assets/css/ (shared styles)
├── phpmailer/ (email library)
├── uploads/ (file uploads: announcements, news, etc.)
├── userimages/ (static images)
├── header/, footer/, navbar/ (includes)
└── rmnhs.sql (DB schema)
```
- Admin features: CRUD for news, memos, research, transparency seal.
- Features: Search, pagination, file uploads, dynamic loading.

### Key Files Confirming Stack
- `connection/db_connection.php`: `$conn = new mysqli(...);`
- PHP pages: `mysqli_query($conn, $query)`
- JS: Modern fetch from PHP APIs
- `phpmailer/composer.json`: Email dependency



## Verification Method
Stack identified via file structure analysis and regex searches across `*.php` files for DB drivers, sessions, frameworks.

Last analyzed: Current project state.

## Deployment Guide

### Recommended Models
1. **Shared Hosting** (Easiest): Hostinger/Bluehost/SiteGround
   - Upload via FTP/cPanel, import SQL via phpMyAdmin.

2. **VPS** (Flexible): DigitalOcean/Linode/AWS Lightsail
   ```bash
   sudo apt update && sudo apt install apache2 mysql-server php php-mysql libapache2-mod-php
   sudo mysql_secure_installation
   # Upload files, import rmnhs.sql
   ```

3. **PaaS**: Heroku (add ClearDB MySQL).

### Steps
- Update `db_connection.php` with prod DB creds.
- Secure `.htaccess`.
- HTTPS via Let's Encrypt.
- Backup `uploads/`.


