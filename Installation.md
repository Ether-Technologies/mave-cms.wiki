# Installation Guide

Welcome to the Mave CMS installation guide! Follow these steps to set up Mave CMS on your local machine or production environment.

---

## **System Requirements**

### **Minimum Requirements**
- **CPU**: 2 cores
- **RAM**: 4 GB
- **Storage**: 20 GB SSD
- **Operating System**: Ubuntu 18.04+, Windows 10+, macOS 10.15+
- **Browser**: Any modern browser (e.g., Google Chrome)

### **Recommended Requirements**
- **CPU**: 4 cores
- **RAM**: 8 GB
- **Storage**: 50 GB SSD
- **Operating System**: Ubuntu 20.04+, Windows 11, macOS 11+
- **Browser**: Latest version of Google Chrome

---

## **Prerequisites**
Before installing Mave CMS, ensure the following tools are installed on your system:

- [Node.js](https://nodejs.org/) (v16.0.0 or higher)
- [Laravel](https://laravel.com/) (v9.0 or higher)
- [MySQL](https://www.mysql.com/) (v5.7 or higher)
- [Git](https://git-scm.com/)
- [Composer](https://getcomposer.org/)
- [NPM](https://www.npmjs.com/) or [Yarn](https://yarnpkg.com/)

---

## **Installation Steps**

### **1. Clone the Repository**
Clone the Mave CMS repository from GitHub:
```bash
git clone https://github.com/ether-technologies/mave-cms.git
cd mave-cms
```

---

### **2. Install Dependencies**
Run the following commands to install frontend and backend dependencies:

#### **Frontend (Next.js)**
```bash
npm install
```

#### **Backend (Laravel)**
```bash
composer install
```

---

### **3. Configure Environment Variables**
Duplicate the `.env.example` file to create a new `.env` file and update the necessary configurations:
```bash
cp .env.example .env
```

Edit the `.env` file and set your database credentials:
```plaintext
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=mave
DB_USERNAME=root
DB_PASSWORD=your_password
```

---

### **4. Generate Application Key**
Generate the Laravel application key:
```bash
php artisan key:generate
```

---

### **5. Run Migrations**
Run the database migrations to set up the database schema:
```bash
php artisan migrate
```

---

### **6. Start the Development Server**

#### **Frontend (Next.js)**
```bash
npm run dev
```

#### **Backend (Laravel)**
```bash
php artisan serve
```

---

### **7. Access the Application**
- Frontend: Open your browser and navigate to `http://localhost:3000`
- Backend API: Access `http://127.0.0.1:8000`

---

## **Additional Steps (Optional)**

### **Set Up Storage Links**
To link the public storage for media management, run:
```bash
php artisan storage:link
```

---

### **Seed the Database**
If you need sample data for testing, use the seeder:
```bash
php artisan db:seed
```

---

### **Using Docker**
For a containerized setup, refer to the [Docker Deployment Guide](./Advanced-Installation.md).

---

## **Troubleshooting**

### **Common Issues**
1. **`npm install` fails**
   - Ensure you have the correct version of Node.js installed.
   - Try clearing the npm cache:
     ```bash
     npm cache clean --force
     ```

2. **Database connection error**
   - Verify your `.env` file has the correct database credentials.
   - Ensure your MySQL server is running.

3. **Laravel errors**
   - Run `composer dump-autoload` to refresh the Laravel autoloader.

### **Need Help?**
If you encounter any issues, visit our [FAQ](./FAQ.md) or contact support at [support@mavecms.com](mailto:support@mavecms.com).

---

## **Next Steps**
- Explore the [Features Overview](./Features-Overview.md).
- Learn how to customize your content with the [Page Builder Guide](./Page-Builder.md).

---

Thank you for installing Mave CMS! 🎉 If you have any feedback or suggestions, please let us know.

### Highlights:
- **Step-by-step guide** ensures users can set up Mave CMS easily.
- Includes system requirements, prerequisites, and troubleshooting.
- Optional steps for additional configurations like storage links and database seeding.
- Guides users to explore further documentation after installation.

This file is user-friendly and ensures a smooth installation experience for developers.