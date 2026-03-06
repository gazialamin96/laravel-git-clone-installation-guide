# Laravel Git Clone & Installation Guide

[![Laravel](https://img.shields.io/badge/Laravel-11.x-FF2D20?logo=laravel&logoColor=white)](https://laravel.com)
[![PHP](https://img.shields.io/badge/PHP-%3E%3D%208.2-777BB4?logo=php&logoColor=white)](https://www.php.net/)
[![Node](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)](https://nodejs.org/)
[![NPM](https://img.shields.io/badge/NPM-9%2B-CB3837?logo=npm&logoColor=white)](https://www.npmjs.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Issues](https://img.shields.io/github/issues/your-username/your-laravel-project.svg)](https://github.com/your-username/your-laravel-project/issues)
[![Stars](https://img.shields.io/github/stars/your-username/your-laravel-project.svg?style=social)](https://github.com/your-username/your-laravel-project/stargazers)

> A step-by-step guide to cloning and setting up this Laravel project using **Git Bash in VS Code**.

---

## 📋 Table of Contents

- [Prerequisites](#-prerequisites)
- [Quick Start (Git Bash in VS Code)](#-quick-start-git-bash-in-vs-code)
- [Environment Setup](#-environment-setup)
- [Database & Migrations](#-database--migrations)
- [Frontend (Vite)](#-frontend-vite)
- [Run the Laravel Server](#-Run-the-Laravel-Server)
- [Screenshots](#-screenshots)
- [Troubleshooting](#-troubleshooting)
- [Contributing](#-contributing)
- [License](#-license)

---

## ✅ Prerequisites

Make sure these are installed on your machine:

- **PHP** ≥ 8.2 (recommended for Laravel 11)  
  Check: `php -v`
- **Composer** 2.x  
  Check: `composer -V`
- **Node.js** 18+ and **npm** 9+  
  Check: `node -v` and `npm -v`
- **Git**  
  Check: `git --version`
- **MySQL/MariaDB** (or **XAMPP** for Windows)  
  Check: `mysql --version`

**Download links (official):**
- PHP: https://www.php.net/downloads.php  
- Composer: https://getcomposer.org/download/  
- Node.js: https://nodejs.org/  
- Git: https://git-scm.com/downloads  
- XAMPP (Windows/macOS/Linux): https://www.apachefriends.org/

> **Windows Tip (XAMPP):** Ensure `php` and `composer` are available in PATH, or use full paths (e.g., `C:\xampp\php\php.exe`). You can also use **Git Bash** from VS Code.

---

## 🚀 Quick Start (Git Bash in VS Code)

1. **Open VS Code** → **Terminal → New Terminal**
2. From terminal dropdown, select **Git Bash**
3. Navigate to the folder where you want the project:

   ```bash
   # Windows (Git Bash example)
   cd /d/Projects

**# Clone the repository and enter the folder:**
- git clone https://github.com/your-username/your-laravel-project.git
- cd your-laravel-project

**# Install PHP dependencies:**
- composer install

**# Copy environment file & generate key:**
- cp .env.example .env
- php artisan key:generate

**# Set file permissions (Linux/macOS only):**
- chmod -R 775 storage bootstrap/cache

# Environment Setup
Open .env and configure these values:

APP_NAME="Your App"
APP_ENV=local
APP_KEY= # generated automatically
APP_DEBUG=true
APP_URL=http://127.0.0.1:8000

# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_db_name
DB_USERNAME=root
DB_PASSWORD=

# Mail (optional)
MAIL_MAILER=smtp
MAIL_HOST=mailpit
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
MAIL_FROM_ADDRESS="no-reply@example.com"
MAIL_FROM_NAME="${APP_NAME}"

**Tip: If using XAMPP, your MySQL defaults may be root with an empty password and port 3306.**

## 🗄 Database & Migrations
Create the database (via **phpMyAdmin/MySQL CLI**)
**Run migrations** (and seeders if available):
- php artisan migrate
         # or
- php artisan migrate --seed

**Note: **If you see SQLSTATE[HY000] [1049] Unknown database, create the DB or fix DB_DATABASE in .env.


## 🎨 Frontend (Vite):
Install JS dependencies:
- npm install

**Start Vite dev server (for HMR):**
- npm run dev

**Build production assets:**
- npm run build

# Make sure your Blade templates include Vite tags, e.g.:
- @vite(['resources/css/app.css', 'resources/js/app.js'])

## Run the Laravel Server
- php artisan serve

**Visit:**
- http://127.0.0.1:8000
  
**In development, run both:**
- Terminal 1: php artisan serve
- Terminal 2: npm run dev

# Optional quality-of-life commands:
- php artisan storage:link         # Link storage
- php artisan config:clear         # Clear cached config
- php artisan cache:clear          # Clear app cache
- php artisan route:clear          # Clear route cache
- php artisan view:clear           # Clear compiled views

## Screenshots
- Place images under a screenshots/ folder at the project root:
  <img width="954" height="484" alt="image" src="https://github.com/user-attachments/assets/f0098669-b46a-4dcc-821b-6150def52498" />
  - Embed them in Markdown:
   -  ![Home](screenshots/home.png)
   -  ![Login](screenshots/login.png)
   -  ![Dashboard](screenshots/dashboard.png)
      - If hosting on GitHub, relative paths like screenshots/home.png will render automatically.
        
# 🧰 Troubleshooting
**php or composer not found (Windows):**
Add them to PATH or run from their absolute paths. If using XAMPP, php is often at C:\xampp\php\php.exe.


**Port already in use (8000/5173):**
- php artisan serve --port=8001
- npm run dev -- --port=5174

**Vite error manifest not found or assets not loading:**
- Run npm run build (prod) or npm run dev (dev), ensure @vite tags exist.

**SQLSTATE[HY000] [1045] Access denied for user:**
Check DB username/password in .env. Restart MySQL if necessary.

**Composer memory issues:**
- COMPOSER_MEMORY_LIMIT=-1 composer install

**Permission denied (Linux/macOS):**
- sudo chown -R $USER:www-data storage bootstrap/cache
- chmod -R 775 storage bootstrap/cache

**Env/config changes not reflecting:**
- Run php artisan config:clear
  &&
- php artisan cache:clear

# 🤝 Contributing
- Fork the repo
- Create a feature branch: git checkout -b feat/awesome-thing
- Commit: git commit -m "feat: add awesome thing"
- Push: git push origin feat/awesome-thing
- Open a Pull Request

Please follow conventional commits if possible (e.g., feat:, fix:, docs:).

# 📝 License
This project is open-sourced under the MIT License. See the LICENSE file for details.

# 🔗 Repo Metadata (Replace with yours)
- Repository: https://github.com/your-username/your-laravel-project
- Issues: https://github.com/your-username/your-laravel-project/issues
- Pull Requests: https://github.com/your-username/your-laravel-project/pulls

