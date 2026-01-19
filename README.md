# 🛍️ Toko Online Laravel

A comprehensive e-commerce application built with **Laravel 10** that provides a complete online store solution with admin management, product catalog, shopping cart, and secure payment integration.

![Laravel](https://img.shields.io/badge/Laravel-10.50-red?logo=laravel)
![PHP](https://img.shields.io/badge/PHP-8.1%2B-blue?logo=php)
![MySQL](https://img.shields.io/badge/MySQL-8.0%2B-blue?logo=mysql)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📋 Table of Contents

- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Project Structure](#-project-structure)
- [Menu & Routes](#-menu--routes)
- [Database](#-database)
- [License](#-license)

---

## ✨ Features

### 🛒 Customer Features
- **Product Catalog** - Browse and search products with filters and categories
- **Product Details** - View detailed product information, images, and attributes
- **Shopping Cart** - Add/remove items, update quantities with persistent cart
- **Wishlist** - Save favorite products for later purchase
- **User Authentication** - Register, login, and manage user accounts
- **Order Management** - Track order history and status
- **Secure Checkout** - Complete purchasing process with validation
- **Payment Integration** - Midtrans payment gateway integration for secure transactions
- **Responsive Design** - Fully responsive design for mobile, tablet, and desktop

### 👨‍💼 Admin Features
- **Dashboard** - Overview of sales, orders, and business metrics
- **Product Management** - Create, read, update, delete products with images
- **Category Management** - Manage product categories
- **Attribute Management** - Create and manage product attributes and options
- **Inventory Management** - Track stock levels and inventory updates
- **Order Management** - View, process, and track orders
- **Shipment Management** - Manage shipping information and tracking
- **Slider/Banner Management** - Create promotional banners
- **User Management** - Manage customer accounts and roles
- **Reports** - Generate comprehensive business reports:
  - Revenue Reports
  - Product Performance Reports
  - Inventory Reports
  - Payment Reports
- **Export to Excel** - Export reports and data to Excel format
- **PDF Generation** - Generate PDF documents for invoices and reports

---

## 🛠️ Tech Stack

### Backend
- **Laravel 10.50** - PHP Web Framework
- **PHP 8.1+** - Server-side language
- **MySQL 8.0+** - Database
- **Eloquent ORM** - Database abstraction layer

### Frontend
- **Blade Templates** - Laravel templating engine
- **Bootstrap/Tailwind** - CSS Framework
- **JavaScript/jQuery** - Client-side scripting
- **Vite** - Build tool and module bundler

### Key Dependencies
- **Laravel Sanctum** - API authentication
- **Maatwebsite Excel** - Excel import/export
- **DOMPDF** - PDF generation
- **Midtrans PHP** - Payment gateway integration
- **Eloquent Sluggable** - URL-friendly slugs
- **Shopping Cart** - Shopping cart functionality

### Development Tools
- **Laravel Tinker** - REPL for Laravel
- **Laravel Debugbar** - Debugging toolbar
- **PHPUnit** - Testing framework
- **Laravel Pint** - Code style formatter
- **Faker** - Test data generation

---

## 📦 Installation

### Prerequisites
- PHP 8.1 or higher
- MySQL 8.0 or higher
- Composer
- Git
- Node.js & npm (for frontend assets)

### Step 1: Clone the Repository

```bash
git clone https://github.com/radeennndsp/toko-online-laravel.git
cd toko-online-laravel
```

### Step 2: Install Dependencies

```bash
# Install PHP dependencies
composer install

# Install Node.js dependencies
npm install
```

### Step 3: Create Environment Configuration

```bash
# Copy the example environment file
cp .env.example .env

# Generate application key
php artisan key:generate
```

### Step 4: Database Configuration

Edit the `.env` file and configure your database connection:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=db-toko-online
DB_USERNAME=root
DB_PASSWORD=
```

### Step 5: Run Database Migrations & Seeders

```bash
# Run migrations and seed data
php artisan migrate:fresh --seed

# Or run migrations only
php artisan migrate

# Or seed data only
php artisan db:seed
```

### Step 6: Build Frontend Assets

```bash
# Development
npm run dev

# Production
npm run build
```

### Step 7: Start the Development Server

```bash
# Using Laravel's built-in server
php artisan serve

# Or using Artisan with specific host/port
php artisan serve --host=127.0.0.1 --port=8000
```

The application will be available at `http://localhost:8000`

### Step 8 (Optional): Configure Payment Gateway

1. Create a Midtrans account at https://midtrans.com
2. Add your Midtrans credentials to `.env`:

```env
MIDTRANS_SERVER_KEY=your_server_key
MIDTRANS_CLIENT_KEY=your_client_key
MIDTRANS_IS_PRODUCTION=false
```

---

## ⚙️ Configuration

### Email Configuration
Update your mail settings in `.env`:

```env
MAIL_MAILER=smtp
MAIL_HOST=mailpit
MAIL_PORT=1025
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_FROM_ADDRESS=hello@example.com
```

### File Storage
```env
FILESYSTEM_DISK=local
```

---

## 📁 Project Structure

```
toko-online-laravel/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Admin/          # Admin controllers
│   │   │   ├── Auth/           # Authentication controllers
│   │   │   └── Frontend/       # Customer-facing controllers
│   │   ├── Requests/           # Form requests & validation
│   │   ├── Middleware/         # HTTP middleware
│   │   └── Kernel.php
│   ├── Models/                 # Eloquent models
│   ├── Exports/                # Excel export classes
│   ├── Exceptions/             # Custom exceptions
│   ├── Helpers/                # Helper functions
│   └── Providers/              # Service providers
├── database/
│   ├── migrations/             # Database migrations
│   ├── seeders/                # Database seeders
│   └── factories/              # Model factories
├── resources/
│   ├── views/                  # Blade templates
│   ├── css/                    # Stylesheets
│   ├── js/                     # JavaScript files
│   └── sass/                   # Sass files
├── routes/
│   ├── web.php                 # Web routes
│   ├── api.php                 # API routes
│   └── console.php             # Console routes
├── public/                      # Public assets
├── storage/                     # Logs, uploads, cache
├── tests/                       # Test files
├── config/                      # Configuration files
├── bootstrap/                   # Bootstrap files
├── .env.example                # Example environment file
├── composer.json               # PHP dependencies
├── package.json                # Node dependencies
├── vite.config.js              # Vite configuration
├── phpunit.xml                 # PHPUnit configuration
└── README.md                    # This file
```

---

## 🗺️ Menu & Routes

### 🌐 Public Routes (Frontend)
| Route | Function |
|-------|----------|
| `/` | Homepage with product listings |
| `/products` | Product catalog page |
| `/products/{slug}` | Product detail page |
| `/cart` | Shopping cart page |
| `/checkout` | Checkout process |
| `/orders` | Order history (authenticated) |
| `/wishlist` | Wishlist page (authenticated) |
| `/login` | User login |
| `/register` | User registration |
| `/password/reset` | Password reset |

### 🔐 Admin Routes (Protected by Auth & Admin Middleware)
Prefix: `/admin`

| Route | Feature |
|-------|---------|
| `GET /admin/dashboard` | Admin dashboard |
| `GET/POST /admin/categories` | Category management |
| `GET/POST /admin/attributes` | Attribute management |
| `GET/POST /admin/attributes/{id}/attribute_options` | Attribute options |
| `GET/POST /admin/products` | Product management |
| `GET/POST /admin/products/{id}/product_images` | Product images |
| `GET/POST /admin/slides` | Slider/Banner management |
| `GET/POST /admin/orders` | Order management |
| `GET /admin/orders/trashed` | Deleted orders |
| `GET /admin/orders/{id}/cancel` | Cancel order |
| `POST /admin/orders/{id}/complete` | Complete order |
| `GET/POST /admin/shipments` | Shipment management |
| `GET /admin/reports/revenue` | Revenue reports |
| `GET /admin/reports/product` | Product reports |
| `GET /admin/reports/inventory` | Inventory reports |
| `GET /admin/reports/payment` | Payment reports |
| `GET /admin/users` | User management |
| `GET /admin/profile` | Admin profile |

---

## 🗄️ Database

### Key Models & Tables

1. **Users** - Customer and admin accounts
2. **Products** - Product catalog
3. **Categories** - Product categories
4. **Attributes** - Product attributes (size, color, etc.)
5. **AttributeOptions** - Values for attributes
6. **ProductAttributeValues** - Attribute values per product
7. **ProductImages** - Product image gallery
8. **ProductCategories** - Product-category relationships
9. **ProductInventories** - Stock tracking
10. **Orders** - Customer orders
11. **OrderItems** - Products in orders
12. **Payments** - Payment records
13. **Shipments** - Shipment information
14. **WishLists** - Customer wishlists
15. **Slides** - Homepage banners/sliders

### Default Seeded Data

The application comes with sample data after running migrations:
- Admin user account (for testing)
- Sample products and categories
- Sample attributes

---

## 🚀 Available Commands

```bash
# Artisan commands
php artisan serve                  # Start development server
php artisan migrate               # Run migrations
php artisan migrate:rollback      # Rollback migrations
php artisan db:seed               # Seed database
php artisan tinker                # Open REPL
php artisan cache:clear           # Clear cache
php artisan config:cache          # Cache configuration

# Frontend
npm run dev                        # Development with hot reload
npm run build                      # Production build
npm run watch                      # Watch for changes

# Testing
php artisan test                   # Run tests
```

---

## 🔒 Security Features

- **Authentication** - Secure user registration and login
- **Authorization** - Role-based access control (Admin/Customer)
- **Password Hashing** - Bcrypt password hashing
- **CSRF Protection** - Cross-Site Request Forgery protection
- **SQL Injection Prevention** - Prepared statements via Eloquent
- **Secure Headers** - Security middleware
- **Payment Security** - Secure payment gateway integration with Midtrans

---

## 📝 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

The MIT License is a permissive open-source license that allows you to:
- ✅ Use commercially
- ✅ Modify the code
- ✅ Distribute copies
- ✅ Use privately

With the condition that:
- 📋 Include the license notice

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 🐛 Bug Reports & Support

If you encounter any issues, please:

1. Check the [Issues](https://github.com/radeennndsp/toko-online-laravel/issues) page
2. Create a detailed bug report with:
   - Description of the issue
   - Steps to reproduce
   - Expected behavior
   - Actual behavior
   - Screenshots (if applicable)

---

## 📚 Documentation

For more information about Laravel, visit:
- [Laravel Official Documentation](https://laravel.com/docs)
- [Laravel API Documentation](https://laravel.com/api)

---

## 👥 Author

**Your Name / Your Organization**

- GitHub: [@radeenndsp_](https://github.com/radeenndsp)
- Email: radeennndsp@gmail.com

---

## 🙏 Acknowledgments

- Laravel community
- Open-source contributors
- Midtrans for payment gateway integration

---

## 📊 Project Status

- ✅ Currently Active & Maintained
- Latest Update: January 2026
- Version: 1.0.0

---

**Made with ❤️ using Laravel**

---

*Last Updated: January 19, 2026*
