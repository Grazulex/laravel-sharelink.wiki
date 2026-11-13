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

### 2. Configure User Tracking (optional)

**Since v1.0.1**, user tracking is disabled by default for maximum compatibility. If you want to track which user created each share link, configure it before running migrations:

```bash
# For standard Laravel with bigint user IDs
SHARELINK_USER_TRACKING_ENABLED=true
SHARELINK_USER_ID_TYPE=bigint

# For UUID-based user systems
SHARELINK_USER_TRACKING_ENABLED=true
SHARELINK_USER_ID_TYPE=uuid
SHARELINK_ADD_FOREIGN_KEY=false  # Optional: disable FK if needed

# For ULID-based user systems
SHARELINK_USER_TRACKING_ENABLED=true
SHARELINK_USER_ID_TYPE=ulid

# Or keep it disabled (default)
SHARELINK_USER_TRACKING_ENABLED=false
```

### 3. Publish and run migrations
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
- `download_count` (integer, default 0 - actual file downloads, see [[Configuration]])
- `first_access_at`, `last_access_at` (audit timestamps)
- `last_ip` (string 45 characters for IPv6)
- `revoked_at` (nullable timestamp)
- `metadata` (nullable JSON)
- `created_by` (optional, only when user tracking is enabled)
- `created_at`, `updated_at`

> **Note**: The `created_by` column is only created when user tracking is enabled via `SHARELINK_USER_TRACKING_ENABLED=true`. The column type (bigint, uuid, char) adapts to your configuration.

### Upgrading: add the `download_count` column

If your `share_links` table was created before the download counter existed, publish and run the upgrade migration (do not re-publish `sharelink-migrations`, which would duplicate the table creation):

```bash
php artisan vendor:publish --tag=sharelink-migrations-download-count
php artisan migrate
```

The migration is a no-op when the column already exists. Until it runs, links keep working: downloads are simply not counted and `max_downloads` is not enforced.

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
# User tracking (since v1.0.1)
SHARELINK_USER_TRACKING_ENABLED=false
SHARELINK_USER_ID_TYPE=bigint  # Options: bigint, uuid, ulid
SHARELINK_USER_TABLE=users
SHARELINK_ADD_FOREIGN_KEY=true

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
