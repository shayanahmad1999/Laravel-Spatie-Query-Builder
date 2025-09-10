# Laravel Spatie Query Builder Demo

A Laravel 12 application demonstrating the integration and usage of Spatie's Laravel Query Builder package for advanced API querying and filtering.

## Features

This application showcases a complete content management system with advanced querying capabilities:

### Core Functionality

- **User Management**: User roles, statuses, and profile management
- **Content Management**: Posts with categories, statuses, and view tracking
- **Admin Dashboard**: Comprehensive admin interface with analytics
- **Authentication System**: Login, registration, password reset, email verification
- **Settings Management**: Profile, password, and appearance preferences

### Advanced Querying with Spatie Query Builder

- Flexible filtering on posts, users, and categories
- Sorting capabilities across multiple fields
- Search functionality
- Relationship-based queries
- Custom query parameters

## Technologies Used

- **Laravel 12**: PHP framework
- **Spatie Laravel Query Builder**: Advanced API querying
- **Blade Templates**: Server-side rendering
- **Alpine.js**: Lightweight JavaScript framework
- **Tailwind CSS**: Utility-first CSS framework
- **MySQL/SQLite**: Database support
- **Pest**: PHP testing framework

## Installation

1. **Clone the repository**

    ```bash
    git clone <repository-url>
    cd Laravel-Spatie-Query-Builder
    ```

2. **Install PHP dependencies**

    ```bash
    composer install
    ```

3. **Install Node.js dependencies**

    ```bash
    npm install
    ```

4. **Environment Setup**

    ```bash
    cp .env.example .env
    php artisan key:generate
    ```

5. **Database Setup**

    ```bash
    # Configure your database in .env file
    php artisan migrate
    php artisan db:seed
    ```

6. **Build Assets**

    ```bash
    npm run build
    # or for development
    npm run dev
    ```

7. **Start the Application**
    ```bash
    php artisan serve
    ```

## Usage

### API Endpoints with Query Builder

The application demonstrates various query builder features:

#### Posts API

```bash
# Filter posts by status
GET /api/posts?filter[status]=published

# Search posts
GET /api/posts?filter[search]=laravel

# Sort posts
GET /api/posts?sort=created_at

# Include relationships
GET /api/posts?include=category,user

# Complex queries
GET /api/posts?filter[category_id]=1&filter[status]=published&sort=-created_at&include=user
```

#### Users API

```bash
# Filter users by role
GET /api/users?filter[role]=admin

# Search users
GET /api/users?filter[search]=john
```

### Admin Interface

Access the admin dashboard at `/admin` to:

- View analytics and statistics
- Manage posts and users
- Configure system settings
- Monitor post views and engagement

## Project Structure

```
app/
├── Http/Controllers/
│   ├── Admin/          # Admin controllers (Analytics, Dashboard, Posts, Users)
│   ├── Auth/           # Authentication controllers
│   └── Settings/       # User settings controllers
├── Models/             # Eloquent models (User, Post, Category, etc.)
└── Providers/         # Service providers

database/
├── migrations/         # Database migrations
├── seeders/           # Database seeders
└── factories/         # Model factories

resources/
├── views/             # Blade templates
│   ├── admin/         # Admin interface views
│   ├── auth/          # Authentication views
│   └── settings/      # Settings views
└── js/                # JavaScript assets

routes/
├── web.php            # Web routes
├── auth.php           # Authentication routes
└── api.php            # API routes (if applicable)
```

## Testing

Run the test suite using Pest:

```bash
composer test
```

Or run specific test files:

```bash
php artisan test tests/Feature/
php artisan test tests/Unit/
```

## Development

### Available Commands

- `composer dev`: Start development servers (Laravel, Queue, Logs, Vite)
- `npm run dev`: Start Vite development server
- `php artisan serve`: Start Laravel development server
- `php artisan queue:work`: Process queued jobs

### Code Quality

- **PHPStan**: Static analysis

    ```bash
    ./vendor/bin/phpstan analyse
    ```

- **Laravel Pint**: Code formatting
    ```bash
    ./vendor/bin/pint
    ```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Ensure all tests pass
6. Submit a pull request

## License

This project is open-sourced software licensed under the [MIT license](https://opensource.org/licenses/MIT).

## Acknowledgments

- [Laravel](https://laravel.com/) - The PHP framework
- [Spatie Laravel Query Builder](https://spatie.be/docs/laravel-query-builder) - Advanced querying package
- [Laravel Daily](https://laraveldaily.com/) - Original starter kit inspiration

# Laravel + Blade Starter Kit

---

## Introduction

Our Laravel 12 + Blade starter kit provides the typical functionality found in the Laravel Starter kits, but with a few key differences:

- A CoreUI/AdminLTE inspired design layout
- Blade + AlpineJS code

This kit aims to fill the gap where there is no simple **Blade only** starter kit available.

Our internal goal at Laravel Daily is to start using this starter kit for our Demo applications, to avoid overwhelming our audience with Vue/Livewire/React if we had used one of the official Laravel 12 starter kits.

**Note:** This is Work in Progress kit, so it will get updates and fixes/features as we go.

---

## Screenshots

![](https://laraveldaily.com/uploads/2025/05/LoginPage.png)

![](https://laraveldaily.com/uploads/2025/05/RegisterPage.png)

![](https://laraveldaily.com/uploads/2025/05/DashboardPage.png)

![](https://laraveldaily.com/uploads/2025/05/ProfilePage.png)

---

## What is Inside?

Inside you will find all the functions that you would expect:

- Authentication
    - Login
    - Registration
    - Password Reset Flow
    - Email Confirmation Flow
- Dashboard Page
- Profile Settings
    - Profile Information Page
    - Password Update Page
    - Appearance Preferences

---

## How to use it?

To use this kit, you can install it using:

```bash
laravel new --using=laraveldaily/starter-kit
```

From there, you can modify the kit to your needs.

---

## Design Elements

If you want to see examples of what design elements we have, you can [visit the Wiki](<https://github.com/LaravelDaily/starter-kit/wiki/Design-Examples-(Raw-Files)>) and see the raw HTML files.

---

## Licence

Starter kit is open-sourced software licensed under the MIT license.
