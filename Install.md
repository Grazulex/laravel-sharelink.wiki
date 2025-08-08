# Installation

## Requirements

- **PHP**: 8.3 or higher
- **Laravel**: 11.x or 12.x
- **Database**: MySQL, PostgreSQL, SQLite

## Install via Composer

```bash
composer require grazulex/laravel-sharelink
```

## Publish and Migrate

### 1. Publish configuration (optional)
```bash
php artisan vendor:publish --tag=sharelink-config
```

This creates the `config/sharelink.php` file with all configuration options.

### 2. Publish and run migrations
```bash
php artisan vendor:publish --tag=sharelink-migrations
php artisan migrate
```

The migration creates the `share_links` table with columns:
- `id` (UUID, primary key)
- `resource` (JSON - file path, route, or model)
- `token` (unique string, 64 characters)
- `password` (nullable, bcrypt hashed)
- `expires_at` (nullable timestamp)
- `max_clicks` (nullable integer)
- `click_count` (integer, default 0)
- `first_access_at`, `last_access_at` (audit timestamps)
- `last_ip` (string 45 characters for IPv6)
- `revoked_at` (nullable timestamp)
- `metadata` (nullable JSON)
- `created_by` (foreign key to users, nullable)
- `created_at`, `updated_at`

### 3. Configure scheduler (optional)

By default, the package automatically schedules the `sharelink:prune` command daily at 03:00.

To customize or disable:

```php
// config/sharelink.php
'schedule' => [
    'prune' => [
        'enabled' => env('SHARELINK_SCHEDULE_PRUNE', true),
        'expression' => env('SHARELINK_SCHEDULE_PRUNE_EXPRESSION', '0 3 * * *'),
    ],
],
```

## Environment Variables

Add these variables to your `.env` if needed:

```bash
# Link management
SHARELINK_MANAGEMENT_ENABLED=true
SHARELINK_MANAGEMENT_GATE=manage-sharelinks

# Signed URLs
SHARELINK_SIGNED_ENABLED=true
SHARELINK_SIGNED_REQUIRED=false

# Security limitations
SHARELINK_RATE_ENABLED=false
SHARELINK_PASSWORD_LIMIT_ENABLED=true

# File delivery
SHARELINK_X_SENDFILE=false
SHARELINK_X_ACCEL_REDIRECT=

# Observability
SHARELINK_OBSERVABILITY_ENABLED=true
SHARELINK_OBSERVABILITY_LOG=true

# Automatic cleanup
SHARELINK_SCHEDULE_PRUNE=true
SHARELINK_SCHEDULE_PRUNE_EXPRESSION="0 3 * * *"
```

## Service Provider Registration

The `ShareLinkServiceProvider` is auto-discovered by Laravel. If using an older version or have specific needs, add it manually:

```php
// config/app.php
'providers' => [
    // ...
    Grazulex\ShareLink\ShareLinkServiceProvider::class,
],
```

## Facade Registration (optional)

```php
// config/app.php
'aliases' => [
    // ...
    'ShareLink' => Grazulex\ShareLink\Facades\ShareLink::class,
],
```

## Verify Installation

Test that everything works:

```bash
# List available commands
php artisan list sharelink

# Create a test link
php artisan sharelink:create /tmp/test.txt --expires=1

# List links
php artisan sharelink:list
```

> **Next steps:** See [[Configuration]] to customize behavior or [[Quickstart]] for your first links.
