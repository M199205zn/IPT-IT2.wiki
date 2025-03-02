
## **How to Install Laravel on Windows**

Laravel is a PHP framework that requires PHP, Composer, and a database like MySQL. Follow these steps to install Laravel on Windows:

---

### **Step 1: Install XAMPP (PHP & MySQL)**
Laravel requires PHP and MySQL, which can be easily installed using XAMPP.

1. **Download XAMPP** from the official website:  
   👉 [https://www.apachefriends.org/index.html](https://www.apachefriends.org/index.html)
2. Run the installer and select the following components:
   - **Apache** (for the web server)
   - **MySQL** (for the database)
   - **PHP** (Laravel requires PHP 8.1 or later)
3. After installation, open **XAMPP Control Panel** and **start Apache and MySQL**.

---

### **Step 2: Install Composer (Dependency Manager for PHP)**
Laravel uses Composer to manage dependencies.

1. **Download Composer** from the official website:  
   👉 [https://getcomposer.org/](https://getcomposer.org/)
2. Run the installer and ensure that:
   - It detects the **PHP.exe** file (found in `C:\xampp\php\php.exe` if using XAMPP).
   - The installer completes successfully.
3. Open **Command Prompt** (`cmd`) and type:
   ```sh
   composer -V
   ```
   If installed correctly, it will display the Composer version.

---

### **Step 3: Install Laravel via Composer**
Now that you have PHP and Composer installed, install Laravel using Composer.

1. Open **Command Prompt (cmd)** and navigate to the folder where you want to install Laravel:
   ```sh
   cd C:\xampp\htdocs
   ```
2. Run the following command to install Laravel:
   ```sh
   composer create-project --prefer-dist laravel/laravel myapp
   ```
   Replace **"myapp"** with your preferred project name.

3. Once the installation is complete, navigate into your Laravel project:
   ```sh
   cd myapp
   ```

---

### **Step 4: Configure Environment Variables**
1. **Set up `.env` file** (Environment configuration):
   - Copy the `.env.example` file and rename it to `.env`:
     ```sh
     copy .env.example .env
     ```
   - Open the `.env` file and update database settings:
     ```env
     DB_CONNECTION=mysql
     DB_HOST=127.0.0.1
     DB_PORT=3306
     DB_DATABASE=your_database_name
     DB_USERNAME=root
     DB_PASSWORD=
     ```
   - Replace `your_database_name` with your actual database name.

2. Generate the application key:
   ```sh
   php artisan key:generate
   ```

---

### **Step 5: Start the Development Server**
To start Laravel's built-in development server, run:
```sh
php artisan serve
```
This will output a URL like:
```
Laravel development server started: http://127.0.0.1:8000
```
Open this URL in your web browser to see your Laravel application.

---

### **Step 6: Setup Database (Optional)**
If you want to run migrations to create database tables, run:
```sh
php artisan migrate
```
Ensure that MySQL is running in XAMPP before running this command.

---

## **Troubleshooting**
- **If "composer" is not recognized**  
  - Close and reopen `cmd`, or add `C:\ProgramData\ComposerSetup\bin` to your system **PATH**.
- **If PHP version is outdated**  
  - Run `php -v` to check PHP version.
  - If outdated, download and install PHP 8.1 or later.

---

Tutorial Link for guidance: https://www.youtube.com/watch?v=Ox8VSz-AOnY

## **Conclusion**
You have successfully installed Laravel on Windows! 🎉 You can now start building web applications using Laravel.
