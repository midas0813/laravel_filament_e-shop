# Product Management System

A modern product management application built with Laravel 12 and Filament 3, providing an intuitive admin panel for managing products and categories.

## About This Project

This is a full-featured product management system that allows you to organize and manage products with their associated categories through a beautiful, user-friendly admin interface powered by Filament. The application is built on Laravel 12, utilizing the latest PHP 8.2 features and best practices.

## Features

- **Product Management**: Create, read, update, and delete products with detailed information
  - Product name and description
  - Price management with Indonesian Rupiah (IDR) currency formatting
  - Category assignment with searchable dropdown
  - Sortable and searchable product listings
  
- **Category Management**: Organize products into categories
  - Unique category names
  - Simple category creation and management
  - Relationship tracking with products

- **Filament Admin Panel**: Modern, responsive admin interface
  - Intuitive forms with validation
  - Advanced table features (sorting, searching, filtering)
  - Bulk actions for efficient management
  - Clean and professional UI

## Tech Stack

- **Framework**: Laravel 12.x
- **PHP**: 8.2+
- **Admin Panel**: Filament 3.3
- **Database**: MySQL/PostgreSQL/SQLite (configurable)
- **Frontend**: Vite, Tailwind CSS (via Filament)

## Database Schema

### Products Table
- `id`: Primary key
- `name`: Product name (string)
- `description`: Product description (text, nullable)
- `price`: Product price (decimal)
- `category_id`: Foreign key to categories
- `timestamps`: Created at & Updated at

### Categories Table
- `id`: Primary key
- `name`: Category name (string, unique)
- `timestamps`: Created at & Updated at

## Installation

1. Clone the repository
```bash
git clone <repository-url>
cd <project-directory>
```

2. Install dependencies
```bash
composer install
npm install
```

3. Configure environment
```bash
cp .env.example .env
php artisan key:generate
```

4. Configure your database in `.env` file
```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=your_database
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

5. Run migrations
```bash
php artisan migrate
```

6. Create an admin user for Filament
```bash
php artisan make:filament-user
```

7. Build assets
```bash
npm run build
```

8. Start the development server
```bash
php artisan serve
```

9. Access the admin panel at `http://localhost:8000/admin`

## Development

For development with hot reload:
```bash
composer run dev
```

This command runs the Laravel server, queue listener, and Vite dev server concurrently.

## Project Structure

```
app/
├── Filament/
│   └── Resources/
│       ├── ProductResource.php      # Product CRUD interface
│       └── CategoryResource.php     # Category CRUD interface
├── Models/
│   ├── Product.php                  # Product model with category relationship
│   └── Category.php                 # Category model with products relationship
database/
├── migrations/
│   ├── 2025_04_07_100633_create_products_table.php
│   ├── 2025_04_07_105536_create_categories_table.php
│   └── 2025_04_07_110108_add_category_id_to_product_table.php
```

## Key Features Implementation

- **Eloquent Relationships**: One-to-Many relationship between Categories and Products
- **Form Validation**: Built-in validation for all inputs
- **Currency Formatting**: Custom IDR formatting for prices
- **Search & Sort**: Full-text search and column sorting on all tables
- **Bulk Operations**: Delete multiple records at once
- **Responsive Design**: Mobile-friendly admin interface

## Requirements

- PHP >= 8.2
- Composer
- Node.js & NPM
- MySQL 5.7+ / PostgreSQL 9.6+ / SQLite 3.8.8+

## License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).
