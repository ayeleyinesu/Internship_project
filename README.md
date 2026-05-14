# Service Request Management System

A comprehensive web-based service request management system for NIFAS SILK LAFTO SUB-CITY ADMINISTRATION's Innovation and Technology Development Office.

## Features

### For Users
- Submit service requests with multiple service types
- Track request progress in real-time
- Provide feedback with 5-star rating system
- Change password securely

### For Technicians
- View assigned tasks
- Submit work reports with completion dates
- View user feedback on completed tasks
- Track time differences between request and completion

### For Administrators
- Complete user management (Create, Edit, Delete users)
- Assign technicians to service requests
- Monitor all requests and work reports
- Submit completed tasks to users for feedback
- Configure email notification settings
- View email sending logs

### Email Notifications
- Admin receives email when new request submitted
- Technician receives email when task assigned
- User receives email when task completed

## Technologies Used

| Technology | Purpose |
|------------|---------|
| PHP 7.4+ | Backend logic |
| MySQL/MariaDB | Database storage |
| Bootstrap 5 | Responsive UI |
| JavaScript | Interactive features |
| Gmail SMTP | Email delivery |

## Installation Guide

### Step 1: Install XAMPP
Download XAMPP from https://www.apachefriends.org/

### Step 2: Copy Project
Move the project folder to: `C:\xampp\htdocs\ay\`

### Step 3: Start Services
Open XAMPP Control Panel and start:
- Apache
- MySQL

### Step 4: Create Database
1. Open phpMyAdmin: `http://localhost/phpmyadmin`
2. Create database: `service_requests_db`
3. Import the SQL file provided

### Step 5: Access Application
Open browser and go to: `http://localhost/ay/`

## Default Login Credentials

| Role | Username | Password |
|------|----------|----------|
| Admin | admin | Admin@123 |
| User | (Create via admin panel) | (Set during creation) |
| Technician | (Create via admin panel) | (Set during creation) |

## Email Configuration

### Getting Gmail App Password
1. Go to https://myaccount.google.com/
2. Enable **2-Step Verification**
3. Go to **Security** → **App Passwords**
4. Select "Mail" and "Other (Custom name)"
5. Copy the 16-digit password

### Update Email Settings
Edit `email_functions.php`:
```php
define('GMAIL_USER', 'your-email@gmail.com');
define('GMAIL_PASS', 'your-16-digit-app-password');
define('BASE_URL', 'http://localhost/ay/');
