# Nour Amkieh — Interior Architecture & Design Portfolio

## Project Overview

**Nour Amkieh** is a full-stack bilingual (English / Arabic) web application built with **Laravel 12** for an interior architecture, space planning, and design strategy studio based in Doha, Qatar. It combines a responsive editorial portfolio website with a role-protected content management dashboard for managing architectural projects, multi-image galleries, floor plans, material boards, services, categories, custom pages, site settings, and live translation files.

### Problem It Solves

Architecture and interior design studios need to showcase high-resolution project photography alongside technical floor plans, material boards, and bilingual copy without relying on third-party website builders or hardcoding portfolio updates. This platform centralizes all portfolio media, bilingual metadata (`en` / `ar`), and consultation intake in a self-hosted Laravel application.

### Main Purpose & Target Audience

- **Prospective Clients & Visitors:** Browse interior architecture services, filter commercial and residential projects, inspect floor plans and material boards, view full-screen project galleries, and submit consultation inquiries directly via WhatsApp.
- **Studio Administrators:** Manage services, project categories, projects (images, plans, materials), dynamic CMS pages, social links, branding assets, and bilingual translation strings from an authenticated dashboard.

---

## Screenshots

### Public Portfolio (Light Mode — English)

#### Hero Section & Navigation Bar
![Homepage Hero and Navigation](Screenshot%20From%202026-12-09%2006-55-54.webp)

#### About Section
![About Nour Amkieh Section](Screenshot%20From%202026-12-09%2006-56-11.webp)

#### Services & Portfolio Categories
![Services and Portfolio Categories](Screenshot%20From%202026-12-09%2006-56-15.webp)

#### Project Inquiry Form & Footer
![Project Inquiry Form and Footer](Screenshot%20From%202026-12-09%2006-56-18.webp)

### Projects Catalog & Project Details

#### Filtered Projects Listing
![Projects Catalog Filtered by Category](Screenshot%20From%202026-12-09%2006-56-38.webp)

#### Project Details — Plans & Material Board
![Project Details Plans and Material Board](Screenshot%20From%202026-12-09%2006-56-45.webp)

#### Project Details — Gallery Grid
![Project Details Gallery Grid](Screenshot%20From%202026-12-09%2006-56-50.webp)

#### Project Details — Interactive Lightbox Modal
![Project Gallery Lightbox Modal](Screenshot%20From%202026-12-09%2006-56-59.webp)

### Theme Switching & Bilingual Localization (RTL / LTR)

#### Dark Mode — About Section (English)
![Dark Mode About Section](Screenshot%20From%202026-12-09%2006-57-20.webp)

#### Arabic RTL Mode — About Section (Dark Mode)
![Arabic RTL About Section](Screenshot%20From%202026-12-09%2006-57-41.webp)

#### Arabic RTL Mode — Services & Categories (Dark Mode)
![Arabic RTL Services and Categories](Screenshot%20From%202026-12-09%2006-57-45.webp)

### Admin Dashboard

#### Services Management
![Admin Services Management](Screenshot%20From%202026-12-09%2006-58-08.webp)

#### Categories Management
![Admin Categories Management](Screenshot%20From%202026-12-09%2006-58-18.webp)

#### Add Category Form
![Admin Add Category Form](Screenshot%20From%202026-12-09%2006-58-23.webp)

#### Add Project Form
![Admin Add Project Form](Screenshot%20From%202026-12-09%2006-58-39.webp)

> **Note on Additional Pages:** Authentication screens (`login`, `register`, `verify-email`, `password/email`, `password/reset`), the User Account & Active Sessions page, Admin Site Settings, Social Icons, Custom CMS Pages, and the Admin Translation Editor are implemented in the codebase and documented below from source inspection, but do not have supplied screenshots.

---

## Features

- **Bilingual Localization (EN / AR) with Automatic RTL/LTR:** Dynamic locale discovery from `lang/`, trailing locale URL routing via `LanguageMiddleware`, session persistence, and automatic `dir="rtl"` / `dir="ltr"` switching.
- **Light & Dark Theme Toggle:** Client-side Bootstrap theme switching (`data-bs-theme` and `data-theme`) persisted in `localStorage`, dynamically swapping dark and light brand logos (`data-logo-dark`, `data-logo-light`).
- **Editorial Portfolio Landing Page:** Full-viewport hero header, About biography section, dynamic Services showcase, Category showcase with nested project thumbnails, and responsive navigation with Bootstrap offcanvas drawers.
- **Projects Catalog & Detail View:** Category filtering (`category_id`), project overview, architectural floor plans, material boards, 4-column image grid, and a Swiper-powered lightbox modal with slide counter and thumbnail strip.
- **WhatsApp Project Inquiry Form:** Structured consultation form (`client_name`, `email`, `phone`, `project_type`, `project_name`, `location`, `preferred_service`, `project_brief`) that formats and opens a pre-filled WhatsApp (`wa.me`) message using the configured studio WhatsApp number.
- **Authentication, OTP Verification & Session Control:** Login via email or phone number (formatted with country code helper), registration, 6-digit OTP email verification (`AccountVerification` mailable), password reset, profile/avatar updates, and active session inspection with remote sign-out of other sessions via `jenssegers/agent`.
- **Role-Based Admin Dashboard (`role == 1`):**
  - Site settings management (bilingual SEO title/description, keywords, custom `<head>` injection, contact email, WhatsApp number, dark/light logos, OG image, favicon).
  - CRUD management for **Services**, **Categories**, **Projects** (with batch uploads and selective deletion for images, plans, and materials), **Social Icons**, and **Custom Pages** (TinyMCE rich-text content with auto-generated slugs).
  - Live paginated **Translation Editor** reading/writing `lang/{locale}/messages.php` while preserving placeholder variables such as `:count` or `:name`.

---

## Technologies Used

### Frontend

- **HTML5 & Laravel Blade** — server-rendered views, layouts, and reusable components (`resources/views/`).
- **CSS3** — custom CSS variables for light/dark themes, responsive `@media` queries, and custom local typefaces (`Clash Display`, `Bright Starla`, `Tamil MN`) alongside `Alexandria` and `Inter` from Google Fonts.
- **JavaScript (ES6+)** — modular scripts in `public/frontend/js/basic/` for theme toggling, image previews, navbar scroll state, smooth scrolling, TinyMCE initialization, gallery modal synchronization, and WhatsApp inquiry submission.

### Backend

- **PHP `^8.2`** (verified running on PHP 8.5.4).
- **Laravel Framework `^12.0`** — routing, Eloquent ORM, Blade rendering, validation, mail, migrations, and file storage.

### Database

- **MySQL** — relational storage with JSON columns for bilingual fields and foreign-key constraints (`nullOnDelete` / `cascadeOnDelete`), plus database-backed `sessions`, `cache`, and `jobs` tables.

### Frameworks & Libraries

- **Bootstrap `5.3.3`** & **Bootstrap Icons `1.11.3`** — responsive grid, offcanvas navigation, modals, and UI icons (loaded via CDN).
- **Swiper `11`** — touch-friendly sliders and lightbox gallery synchronization (loaded via CDN).
- **jQuery `3.6.0`** — DOM utilities and form/UI helpers (loaded via CDN).
- **TinyMCE** — self-hosted WYSIWYG editor in `public/frontend/js/tinymce/` for admin page content.
- **`jenssegers/agent` (`^2.6`)** — user-agent parsing to display device/browser details in active user sessions.
- **`laravel/tinker` (`^2.10.1`)**, **`laravel-lang/publisher` (`^16.6`)**, **`laravel/pint` (`^1.13`)**, **`laravel/pail` (`^1.2.2`)**, **`laravel/sail` (`^1.41`)**, **`phpunit/phpunit` (`^11.5.3`)**, **`mockery/mockery` (`^1.6`)** — framework and development tooling in `composer.json`.

### Tools & APIs

- **Composer** — PHP dependency management and `composer run dev` script.
- **Vite `^6.2.4` & Tailwind CSS `^4.0.0`** — configured in `package.json` and `vite.config.js` (note: current Blade templates load Bootstrap and local `public/frontend/style/style.css` directly without `@vite`).
- **WhatsApp Click-to-Chat (`https://wa.me/...`)** — client-side inquiry dispatch in `public/frontend/js/basic/contact-whatsapp.js`.
- **Internal Admin Translation Endpoint** — authenticated `GET /api/admin/translation/items` JSON endpoint for paginated translation search.

---

## Project Structure

```text
.
├── app/
│   ├── Helpers/
│   │   └── helpers.php                 # available_locales() helper scanning lang/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── admin/                  # Category, Project, Service, SettingSite, SocialIcon, Translation controllers
│   │   │   ├── auth/                   # UserController, ForgotPasswordController, ResetPasswordController
│   │   │   ├── DashboardController.php # User dashboard, profile, password, active sessions
│   │   │   ├── HomeController.php      # Landing page and language switcher
│   │   │   ├── PageController.php      # Public dynamic pages + admin page CRUD
│   │   │   └── ProjectController.php   # Public project catalog and project detail view
│   │   └── Middleware/
│   │       ├── AdminMiddleware.php     # Restricts admin routes to role == 1
│   │       └── LanguageMiddleware.php  # Resolves trailing /{lang?} segment & session locale
│   ├── Mail/
│   │   └── AccountVerification.php     # Sends 6-digit OTP verification email
│   ├── Models/                         # User, SettingSite, Service, Category, Project, ProjectImage, Plan, Material, Page, SocialIcon
│   └── Providers/
│       └── AppServiceProvider.php      # Storage symlink check, HTTPS forcing, localizedGet macro, View composers
├── bootstrap/
│   └── app.php                         # Route registration and middleware pipeline configuration
├── config/                             # Laravel configuration (app, auth, cache, database, filesystems, mail, queue, session)
├── database/
│   ├── migrations/                     # 13 schema migration files
│   └── seeders/
│       └── DatabaseSeeder.php          # Idempotent seeder copying frontend images to public storage
├── documentation/                      # Project README and supplied UI screenshots
├── lang/
│   ├── ar/                             # Arabic localization files
│   └── en/                             # English localization files
├── public/
│   ├── frontend/
│   │   ├── fonts/                      # Custom webfont files (Clash Display, Bright Starla, Tamil MN)
│   │   ├── images/                     # Static hero, portrait, service icons, category & project images
│   │   ├── js/                         # Modular JS utilities and bundled TinyMCE
│   │   └── style/                      # Custom CSS stylesheets and theme variables
│   └── storage -> ../storage/app/public # Public storage symlink
├── resources/
│   └── views/
│       ├── auth/                       # Login, signup, OTP verify, forgot/reset password views
│       ├── components/                 # Home and project Blade partials
│       ├── dashboard/                  # User account and admin CRUD views
│       ├── emails/                     # Verification email template
│       ├── errors/                     # Custom HTTP error views (401–503)
│       ├── layouts/                    # Master layout, navbar, footer, alerts, loading screen
│       └── pages/                      # Projects catalog, project details, custom CMS page views
├── routes/
│   ├── web.php                         # Aggregates global, user auth, account, and admin route files
│   └── web/
│       ├── admin/web.php               # Admin CMS and translation routes
│       ├── global/home.php             # Public portfolio, pages, language switch, OTP routes
│       └── users/                      # Auth (guest) and authenticated user account routes
├── composer.json
├── package.json
└── vite.config.js
```

---

## Application Architecture

1. **Request & Locale Pipeline (`bootstrap/app.php`, `LanguageMiddleware`, `AppServiceProvider`):**
   - Incoming web requests pass through `LanguageMiddleware` (except `api/*`).
   - `AppServiceProvider` registers the `Route::localizedGet($uri, $action)` macro, generating `GET {uri}/{lang?}` routes.
   - `LanguageMiddleware` inspects the trailing URL segment against `available_locales()` (`ar`, `en`). If missing on a `GET` request, it redirects to `/{path}/{locale}`; otherwise it sets `App::setLocale()` and stores the choice in the session.
   - A global `View::composer('*')` shares `$settings` (`SettingSite::first()`), `$languages`, and `$version` across all Blade views, while `View::composer('layouts.footer')` injects `$socialIcons`.

2. **Public Portfolio Layer (`HomeController`, `ProjectController`, `PageController`):**
   - `HomeController@index` loads `Service` records and `Category` records with eager-loaded `projects.images` for `resources/views/index.blade.php`.
   - `ProjectController@index` filters `Project` records by optional `category_id` (or `category`) query parameter; `ProjectController@show` eager-loads `category`, `images`, `plans`, and `materials` for `resources/views/pages/details-project.blade.php`.
   - `PageController@index` resolves dynamic CMS pages by `link` slug.

3. **Authentication & Authorization Layer (`UserController`, `DashboardController`, `AdminMiddleware`):**
   - Guest routes handle login (by email or phone), registration, OTP verification, and password resets.
   - Authenticated routes require `['web', 'auth', 'verified']`.
   - Admin routes additionally require `'admin'` (`AdminMiddleware`), verifying `Auth::check() && Auth::user()->role == 1`.

4. **Media Storage Layer (`config/filesystems.php`):**
   - Uploaded assets are stored on the `public` disk (`storage/app/public`) and served via the `public/storage` symlink using `Storage::url(...)`.
   - `AppServiceProvider::boot()` automatically executes `Artisan::call('storage:link')` if `public/storage` does not exist.

---

## How It Works

1. **Visitor Browsing & Filtering:** Opening `/` redirects to the active locale (e.g., `/en` or `/ar`). Visitors scroll through the hero banner, Nour Amkieh biography, numbered services, and project categories. Clicking a category or "View Projects" opens `/projects/{lang}` filtered by category, and selecting a project opens `/projects/{project}/{lang}` with floor plans, material boards, and a click-to-zoom Swiper gallery modal.
2. **Theme & Language Switching:** Clicking the navbar language button posts to `POST /change-language` and redirects to the equivalent localized URL. Clicking the moon/sun toggle updates `localStorage.theme`, swaps CSS theme variables, and switches `.logo` `src` attributes between dark and light assets.
3. **Consultation Inquiry:** Submitting the "Start Your Project" form validates inputs in the browser, verifies a configured WhatsApp number (`data-whatsapp-number`), formats all field labels and values into a structured text payload, and opens `https://wa.me/{number}?text=...` in a new tab.
4. **Admin Content Management:** Authenticated administrators (`role == 1`) open the slide-out navigation drawer to manage settings, services, categories, projects, custom pages, social icons, and translation keys. File replacements and deletions automatically remove obsolete files from `Storage::disk('public')`.

---

## Installation & Setup

### Prerequisites

- **PHP** `>= 8.2` with `pdo_mysql`, `mbstring`, `openssl`, `fileinfo`, and `xml` extensions.
- **Composer**
- **MySQL** (or compatible MariaDB instance)
- **Node.js & npm** *(optional — only needed if running `composer run dev` or compiling Vite assets)*

### Setup Steps

1. **Install PHP dependencies:**

   ```bash
   composer install
   ```

2. **Create and configure the environment file:**

   Create `.env` from a standard Laravel `.env` template (note: `.env.example` is not currently committed in this directory) and generate the application encryption key:

   ```bash
   php artisan key:generate
   ```

   Update `.env` with your local `APP_URL`, database connection (`DB_CONNECTION=mysql`, `DB_HOST`, `DB_PORT`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`), and mail settings.

3. **Create the public storage symbolic link:**

   ```bash
   php artisan storage:link
   ```

4. **Run database migrations and seeders:**

   ```bash
   php artisan migrate
   php artisan db:seed
   ```

   `DatabaseSeeder` creates an initial admin account (`role = 1`), seeds site settings, 3 services, 2 categories, and sample projects, and copies the bundled images from `public/frontend/images/` into `storage/app/public/`. (Change the seeded admin credentials immediately after first login.)

5. **Start the local development server:**

   ```bash
   php artisan serve
   ```

   Visit `http://127.0.0.1:8000` in your browser.

   *(Optional)* If Node dependencies are installed (`npm install`), `composer.json` also provides a combined development runner:

   ```bash
   composer run dev
   ```

   *(Note: running `composer run dev` requires `npm install` first because `concurrently` and Vite packages are not pre-installed in `node_modules`.)*

---

## Configuration

Important environment variables read by Laravel configuration files (`config/`):

| Variable | Purpose |
| --- | --- |
| `APP_NAME` | Application display name (`config/app.php`) |
| `APP_ENV` | Environment name (`local`, `production`). Non-`local` environments force HTTPS in `AppServiceProvider` |
| `APP_KEY` | Application encryption key generated via `php artisan key:generate` |
| `APP_DEBUG` | Enables or disables detailed error output |
| `APP_URL` | Base URL used by `Storage::url()` and Artisan CLI |
| `APP_LOCALE` / `APP_FALLBACK_LOCALE` | Default and fallback language (`en` or `ar`) |
| `DB_CONNECTION` / `DB_HOST` / `DB_PORT` / `DB_DATABASE` / `DB_USERNAME` / `DB_PASSWORD` | MySQL database connection settings |
| `SESSION_DRIVER` | Session storage backend (`database` uses the `sessions` table) |
| `QUEUE_CONNECTION` | Queue backend (`database` uses `jobs` / `failed_jobs`) |
| `CACHE_STORE` | Cache backend (`database` uses `cache` / `cache_locks`) |
| `FILESYSTEM_DISK` | Default storage disk (`local`); uploaded media explicitly uses the `public` disk |
| `MAIL_MAILER`, `MAIL_HOST`, `MAIL_PORT`, `MAIL_USERNAME`, `MAIL_PASSWORD`, `MAIL_FROM_ADDRESS` | Mail transport for account OTP verification and password resets |

---

## Main Features Explained

### Bilingual Localization (`LanguageMiddleware` & `TranslationController`)

- Available locales are dynamically detected by `available_locales()` in `app/Helpers/helpers.php`, which scans subdirectories in `lang/` (`ar`, `en`).
- In the admin panel, `TranslationController` flattens `lang/{lang}/messages.php`, supports paginated AJAX search, merges partial edits without dropping unedited keys, automatically restores missing `:variable` placeholders, invalidates OPcache, and reloads the translator.

### Project Media Management (`admin/ProjectController`)

- Each project belongs to a `Category` and owns three separate media relations: `images` (`project_images`), `plans` (`project_plans`), and `materials` (`project_materials`).
- Creating or editing a project supports multi-file uploads (`jpg`, `jpeg`, `png`, `webp`, max `4096` KB per file) inside a `DB::transaction`, as well as checkbox-based selective deletion (`delete_images[]`, `delete_plans[]`, `delete_materials[]`) that deletes files from `storage/app/public`.

### Custom OTP Verification & Session Management (`UserController`, `DashboardController`)

- Email logins for unverified accounts trigger `AccountVerification` and redirect to `/email/verify` with a cookie-backed `user_id` and a 3-minute resend cooldown.
- Authenticated users can view active database sessions in `/account`, parsed via `jenssegers/agent` to display browser/platform details, and terminate all other active sessions.

---

## Database Design

The schema is defined across 13 migration files in `database/migrations/`:

| Table | Key Columns | Relationships & Constraints |
| --- | --- | --- |
| `users` | `id`, `avatar`, `name`, `email` (unique), `phone`, `role` (default `3`; admin is `1`), `email_verified_at`, `password`, `otp`, `otp_expires_at`, `remember_token` | Has active rows in `sessions` (`user_id`) |
| `sessions` | `id` (PK), `user_id` (indexed), `ip_address`, `user_agent`, `payload`, `last_activity` | Stores active user sessions |
| `setting_sites` | `id`, `title` (JSON), `description` (JSON), `favicon`, `logo_og`, `logo_site_dark`, `logo_site_light`, `keywords`, `sending_mail`, `whatsapp_number` (added in migration `2026_10_18_120000`), `head` | Global site configuration (single record) |
| `social_icons` | `id`, `link`, `icon` | Rendered in global footer |
| `pages` | `id`, `name` (JSON), `content` (JSON, nullable), `link` | Dynamic CMS pages |
| `services` | `id`, `img`, `title` (JSON), `description` (JSON) | Displayed on home page |
| `categories` | `id`, `img`, `title` (JSON) | `hasMany(Project::class)` |
| `projects` | `id`, `category_id` (nullable FK), `name` (JSON), `description` (JSON) | `belongsTo(Category::class)` (`nullOnDelete`); `hasMany` images, plans, materials |
| `project_images` | `id`, `project_id` (FK), `img` | `belongsTo(Project::class)` (`cascadeOnDelete`) |
| `project_plans` | `id`, `project_id` (FK), `img` | `belongsTo(Project::class)` (`cascadeOnDelete`) |
| `project_materials` | `id`, `project_id` (FK), `img` | `belongsTo(Project::class)` (`cascadeOnDelete`) |
| `cache`, `cache_locks`, `jobs`, `job_batches`, `failed_jobs` | Standard Laravel framework tables | Backing tables for cache and queues |

---

## API Documentation

This application is primarily server-rendered via web routes (`routes/web.php`) and does not register a public `routes/api.php` file in `bootstrap/app.php`. It exposes one internal JSON endpoint for the Admin Translation Editor:

### List Paginated Translation Items

- **Endpoint:** `GET /api/admin/translation/items`
- **Route Name:** `admin.translation.items`
- **Controller:** `App\Http\Controllers\admin\TranslationController@items` (`app/Http/Controllers/admin/TranslationController.php`)
- **Authentication & Middleware:** `web`, `auth`, `verified`, `admin` (`Auth::user()->role == 1`)
- **Query Parameters:**
  - `translation_lang` *(optional, string)* — target locale code (e.g., `en`, `ar`); defaults to current locale.
  - `q` *(optional, string)* — case-insensitive search filter matching translation key labels or values.
  - `page` *(optional, integer, default `1`)* — 1-based page number (`50` items per page).
- **Expected Response (`200 OK`, JSON):**

  ```json
  {
    "items": [
      {
        "label": "home",
        "input_name": "translations[home]",
        "error_key": "translations.home",
        "value": "Home",
        "variables": [],
        "is_long": false
      }
    ],
    "has_more": true,
    "next_page": 2
  }
  ```

---

## Future Improvements

These are suggested enhancements based on inspecting the current codebase and are **not** currently implemented:

- **Fix Missing Translation Key:** Add the `no_category` key to `lang/en/messages.php` and `lang/ar/messages.php` (currently renders raw `messages.no_category` in the Admin Add Project category selector).
- **Wire the "More About Nour" Button:** Link the button in `resources/views/components/home/about.blade.php` (currently `href="#"`) to a CMS page managed via `PageController` or an expanded biography modal.
- **Persist Contact Inquiries in Database:** Store submitted consultation inquiries in a dedicated `inquiries` table (and optionally dispatch email notifications) before opening WhatsApp so leads are not lost if a visitor cancels WhatsApp.
- **Automated Test Coverage:** Expand `tests/Feature/` and `tests/Unit/` beyond the default Laravel `ExampleTest` files to cover `LanguageMiddleware`, `AdminMiddleware`, project CRUD uploads, and `TranslationController`.
- **Unify Asset Tooling:** Either remove unused Vite/Tailwind dev dependencies from `package.json` or integrate Vite bundling if migrating away from CDN-hosted Bootstrap/jQuery/Swiper scripts.

---

## Author

No developer or repository author metadata is declared in `composer.json` or application source headers. All brand copy and architectural portfolio content presented in the interface belong to **Nour Amkieh**.
