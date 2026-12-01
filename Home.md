# Laravel ShareLink

**Laravel ShareLink** lets you generate, manage, and secure **temporary share links** to any resource in your Laravel app: files, model previews, routes, or even API endpoints. It centralizes issuance, expiration, revocation, access limits, and usage analytics — all with clean helpers and a simple facade.

- **Laravel:** 11.x, 12.x
- **PHP:** 8.3+

**Quick links**
- [[Install]] · [[Configuration]] · [[Quickstart]] · [[Endpoints]] · [[API]] · [[Security]] · [[Events]] · [[CLI]] · [[Migration Issues]]

> **⚡ Latest Update (v1.1.0)**: Fixed migration compatibility with UUID/ULID user systems. User tracking is now configurable and disabled by default for maximum compatibility. See [[Migration Issues]] for details.

## Key Features

### 🔐 Advanced Security
- **Tokenized links** with expiration (date/duration) and click limits
- **Optional password protection** (bcrypt hashed)
- **Laravel signed URLs** (optional/required)
- **Per-token rate limiting** and password attempt throttling
- **IP allow/deny lists** (global and per-link via metadata)

### 📁 Flexible File Delivery
- **Local files**: direct delivery with proper headers
- **Laravel Storage**: streaming via private disks
- **HTTP Range support**: partial downloads for large files
- **X-Sendfile/X-Accel-Redirect**: web server integration
- **Resource types**: files, named routes, model previews

### 🛠️ Management & Monitoring
- **Management endpoints**: revoke/extend (configurable with gates)
- **"Burn after reading"**: auto-revocation after first access
- **Standardized JSON format**: errors and success via API Resources
- **Events**: created/accessed/revoked/expired
- **Artisan commands**: create, list, revoke, prune
- **Built-in scheduler**: daily automatic cleanup

### 📊 Audit & Observability
- **Usage tracking**: click counters, access timestamps, IPs
- **Optional logging**: events without PII
- **Metrics**: built-in cache or log counters, or your own sink for monitoring systems

## Compatibility
- **Laravel**: 11.x, 12.x (via illuminate/support)
- **PHP**: 8.3+
- **Database**: MySQL, PostgreSQL, SQLite
- **Testing**: PHPUnit/Pest with Testbench 9/10

## Quick Installation

```bash
composer require grazulex/laravel-sharelink
php artisan vendor:publish --tag=sharelink-config
php artisan vendor:publish --tag=sharelink-migrations
php artisan migrate
```

> See [[Install]] to get started or [[Quickstart]] for quick examples.
