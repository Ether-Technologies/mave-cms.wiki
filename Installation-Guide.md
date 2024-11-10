# Installation Guide

Follow these steps to install Mave CMS on your local or production environment.

## Prerequisites
- **Node.js**: v16.0.0 or higher
- **Laravel**: v9.0 or higher
- **MySQL**: v5.7 or higher
- **Git**
- **NPM/Yarn**

## Installation Steps
1. **Clone the Repository**
   ```bash
   git clone https://github.com/ether-technologies/mave-cms.git
   cd mave-cms
   ```

2. **Install Dependencies**
   ```bash
   npm install
   composer install
   ```

3. **Configure Environment**
   - Duplicate `.env.example` to `.env`:
     ```bash
     cp .env.example .env
     ```
   - Update database and other settings.

4. **Run Migrations**
   ```bash
   php artisan migrate
   ```

5. **Start the Development Server**
   ```bash
   npm run dev
   php artisan serve
   ```

6. **Access Mave CMS**
   - Visit `http://localhost:3000`.

For detailed installation guides for specific environments (e.g., Docker, AWS), visit the [Advanced Installation](./Advanced-Installation) page.