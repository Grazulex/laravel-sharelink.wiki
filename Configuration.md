# Configuration

Publish the configuration file to customize the package behavior:

```bash
php artisan vendor:publish --tag=sharelink-config
```

This creates `config/sharelink.php` with all configurable options.

## Routes and Middleware

### Basic configuration
```php
'route' => [
    'prefix' => 'share',                    // URLs: /share/{token}
    'middleware' => [
        \Grazulex\ShareLink\Http\Middleware\EnsureShareLinkIsValid::class,
    ],
],
```

### Custom middleware
```php
'route' => [
    'middleware' => [
        'web',
        'throttle:60,1',                    // General rate limiting
        \Grazulex\ShareLink\Http\Middleware\EnsureShareLinkIsValid::class,
    ],
],
```

## Management Endpoints

```php
'management' => [
    'enabled' => env('SHARELINK_MANAGEMENT_ENABLED', true),
    'middleware' => [
        'web',
        'auth',                             // Authentication required
    ],
    'gate' => env('SHARELINK_MANAGEMENT_GATE', null), // Optional gate
],
```

### Define a gate for authorization
```php
// AppServiceProvider
use Illuminate\Support\Facades\Gate;
use Grazulex\ShareLink\Models\ShareLink;

Gate::define('manage-sharelinks', function ($user, ShareLink $link) {
    return $user->id === $link->created_by || $user->hasRole('admin');
});
```

## User Tracking

**Since v1.0.1**, user tracking is configurable and disabled by default for maximum compatibility.

```php
'user_tracking' => [
    'enabled' => env('SHARELINK_USER_TRACKING_ENABLED', false),
    'user_id_type' => env('SHARELINK_USER_ID_TYPE', 'bigint'),
    'user_table' => env('SHARELINK_USER_TABLE', 'users'),
    'add_foreign_key' => env('SHARELINK_ADD_FOREIGN_KEY', true),
],
```

### Configuration Options

- **`enabled`**: Enable/disable user tracking completely
- **`user_id_type`**: Type of user ID column (`bigint`, `uuid`, `ulid`)
- **`user_table`**: Name of the users table (default: `users`)
- **`add_foreign_key`**: Whether to add foreign key constraint

### Examples

**Standard Laravel with bigint IDs:**
```env
SHARELINK_USER_TRACKING_ENABLED=true
SHARELINK_USER_ID_TYPE=bigint
```

**UUID-based applications:**
```env
SHARELINK_USER_TRACKING_ENABLED=true
SHARELINK_USER_ID_TYPE=uuid
SHARELINK_ADD_FOREIGN_KEY=false  # Optional if FK issues
```

**Completely disabled (default):**
```env
SHARELINK_USER_TRACKING_ENABLED=false
```

### Model Behavior

When user tracking is enabled:
- `created_by` is automatically included in fillable attributes
- `createdBy()` relationship is available
- Foreign key constraint is optionally created

When disabled:
- No `created_by` column in database
- `createdBy()` relationship returns `null`
- 100% backward compatible behavior

## Laravel Signed URLs

```php
'signed' => [
    'enabled' => env('SHARELINK_SIGNED_ENABLED', true),   // Enable helpers
    'required' => env('SHARELINK_SIGNED_REQUIRED', false), // Force usage
    'ttl' => env('SHARELINK_SIGNED_TTL', 15),             // Default minutes
],
```

### Usage
```php
// Temporary signed URL (30 minutes)
$signedUrl = app(ShareLinkManager::class)->signedUrl($link, 30);

// Forced access with signature if required=true
// GET /share/{token}?expires=...&signature=...
```

## Limits and Security

### Download limit (views vs downloads)

Two counters are kept per link:

- `click_count` counts every successful access (views, previews, redirects, downloads) and is limited by `max_clicks`.
- `download_count` counts only actual file deliveries (local files and `disk:path` resources) and is limited by `max_downloads`.

```php
'limits' => [
    // Default download limit for every link (null or 0 = unlimited)
    'max_downloads' => env('SHARELINK_MAX_DOWNLOADS', null),
],
```

What counts as a download:

- a full `GET` of a file (including X-Sendfile / X-Accel-Redirect delivery);
- a `Range` request starting at byte 0 (later chunks of the same transfer are not counted again).

What does **not** count: `HEAD` requests, `Range` requests that do not start at byte 0, route redirects and model previews.

Once the limit is reached, file requests are answered with `429` and the code `sharelink.download_limit_reached`. Rejected requests do not increment either counter. Leave `max_clicks` empty and set a download limit if previews must not consume the link.

#### Per-link override via metadata
```php
$link = ShareLink::create('/file.pdf')
    ->maxDownloads(3)          // stored as metadata.max_downloads
    ->generate();

// 0 disables the global default for this link
$link = ShareLink::create('/file.pdf')->maxDownloads(0)->generate();
```

> Existing installations need the `download_count` column, see [[Install]] (upgrading). Without it, downloads are not counted and the download limit is not enforced; everything else keeps working.

### Per-token rate limiting
```php
'limits' => [
    'rate' => [
        'enabled' => env('SHARELINK_RATE_ENABLED', false),
        'max' => env('SHARELINK_RATE_MAX', 60),           // Max requests
        'decay' => env('SHARELINK_RATE_DECAY', 60),       // Period in seconds
    ],
],
```

### Password throttling
```php
'limits' => [
    'password' => [
        'enabled' => env('SHARELINK_PASSWORD_LIMIT_ENABLED', true),
        'max' => env('SHARELINK_PASSWORD_LIMIT_MAX', 5),      // Max attempts
        'decay' => env('SHARELINK_PASSWORD_LIMIT_DECAY', 600), // 10 minutes
    ],
],
```

### IP filtering
```php
'limits' => [
    'ip' => [
        'allow' => [],                      // Global whitelist
        'deny' => ['192.168.1.100'],        // Global blacklist
    ],
],
```

#### Per-link overrides via metadata
```php
$link = ShareLink::create('/file.pdf')
    ->metadata([
        'ip_allow' => ['192.168.1.0/24'],  // Whitelist for this link
        'ip_deny' => ['192.168.1.50'],     // Blacklist for this link
    ])
    ->generate();
```

## File Delivery

### Basic configuration
```php
'delivery' => [
    'x_sendfile' => env('SHARELINK_X_SENDFILE', false),
    'x_accel_redirect' => env('SHARELINK_X_ACCEL_REDIRECT', null),
],
```

### X-Sendfile (Apache/Lighttpd)
```php
'delivery' => [
    'x_sendfile' => true,   // X-Sendfile headers instead of PHP streaming
],
```

### X-Accel-Redirect (Nginx)
```php
'delivery' => [
    'x_accel_redirect' => '/protected',  // Nginx internal location
],
```

#### Corresponding Nginx configuration
```nginx
location /protected/ {
    internal;
    alias /path/to/files/;
}
```

## Burn After Reading

```php
'burn' => [
    'enabled' => env('SHARELINK_BURN_ENABLED', true),
    'auto_max_clicks' => env('SHARELINK_BURN_AUTO_MAX_CLICKS', true),
    'strategy' => env('SHARELINK_BURN_STRATEGY', 'revoke'), // 'revoke' or 'delete'
    'flag_key' => env('SHARELINK_BURN_FLAG_KEY', 'burn_after_reading'),
],
```

### Usage
```php
// Method 1: Dedicated helper
$link = ShareLink::create('/file.pdf')->burnAfterReading()->generate();

// Method 2: Click limit of 1
$link = ShareLink::create('/file.pdf')->maxClicks(1)->generate();
```

## Owner Notifications

Opt-in notifications for first access, reached limits and missed deadlines:

```env
SHARELINK_NOTIFICATIONS_ENABLED=true
SHARELINK_NOTIFICATIONS_TO=owner@example.com
SHARELINK_SCHEDULE_NOTIFY_MISSED=true
SHARELINK_SCHEDULE_NOTIFY_MISSED_EXPRESSION="0 * * * *"
```

See the `notifications` section of `config/sharelink.php` and [[Events]] for details.

## Automatic Cleanup (Scheduler)

```php
'schedule' => [
    'prune' => [
        'enabled' => env('SHARELINK_SCHEDULE_PRUNE', true),
        'expression' => env('SHARELINK_SCHEDULE_PRUNE_EXPRESSION', '0 3 * * *'),
        'description' => 'sharelink:prune',
    ],
],
```

### Manual command
```bash
# Clean expired and revoked links
php artisan sharelink:prune

# Clean only revoked links older than 7 days
php artisan sharelink:prune --days=7
```

## Observability

```php
'observability' => [
    'enabled' => env('SHARELINK_OBSERVABILITY_ENABLED', true),
    'log' => env('SHARELINK_OBSERVABILITY_LOG', true),         // Laravel logs
    'metrics' => env('SHARELINK_OBSERVABILITY_METRICS', false), // Metrics
    'sink' => [
        'driver' => env('SHARELINK_METRICS_DRIVER', 'cache'),       // cache, log, null or a class name
        'cache_store' => env('SHARELINK_METRICS_CACHE_STORE', null), // null = default cache store
        'prefix' => env('SHARELINK_METRICS_PREFIX', 'sharelink:metrics:'),
        'ttl' => env('SHARELINK_METRICS_TTL', null),                 // seconds, null = forever
        'log_channel' => env('SHARELINK_METRICS_LOG_CHANNEL', null), // null = default log channel
        'log_level' => env('SHARELINK_METRICS_LOG_LEVEL', 'info'),
    ],
],
```

### Generated logs
```php
// Events automatically logged (without PII)
// - ShareLinkCreated
// - ShareLinkAccessed  
// - ShareLinkRevoked
// - ShareLinkExpired
```

### Metrics

When `SHARELINK_OBSERVABILITY_METRICS=true`, these counters are incremented:

| Metric | Tags |
|--------|------|
| `sharelink.created` | `has_password` (0/1) |
| `sharelink.accessed` | – |
| `sharelink.revoked` | – |
| `sharelink.expired` | – |

The sink that receives them is selected by `observability.sink.driver`:

- **`cache`** (default): `Grazulex\ShareLink\Metrics\CacheMetricsSink` keeps counters in the cache. Each counter has a total key (`sharelink:metrics:sharelink.created`) and, when tags are given, a key per tag set (`sharelink:metrics:sharelink.created{has_password=1}`). Gauges keep the last value; timings keep a count, a total and the last duration. Use a persistent store (redis, database, file) so counters survive between requests; the `array` store only lives for one request.
- **`log`**: `Grazulex\ShareLink\Metrics\LogMetricsSink` writes one `ShareLink metric` entry per metric (`metric`, `type`, `value`, `tags`) to `log_channel` at `log_level`.
- **`null`**: metrics are discarded.
- **a class name**: any class implementing `MetricsSink`, resolved from the container.

```env
SHARELINK_OBSERVABILITY_METRICS=true
SHARELINK_METRICS_DRIVER=cache
SHARELINK_METRICS_CACHE_STORE=redis
```

#### Reading the cache counters
```php
use Grazulex\ShareLink\Contracts\MetricsSink;
use Grazulex\ShareLink\Metrics\CacheMetricsSink;

$sink = app(MetricsSink::class);

if ($sink instanceof CacheMetricsSink) {
    $sink->get('sharelink.accessed');                      // e.g. 42 (null if never recorded)
    $sink->get('sharelink.created', ['has_password' => 1]);
    $sink->timings('my.timing');                           // ['count' => .., 'total_ms' => .., 'avg_ms' => .., 'last_ms' => ..]
}
```

### Custom metrics sink
```php
// Implement MetricsSink for your monitoring systems
use Grazulex\ShareLink\Contracts\MetricsSink;

class PrometheusMetrics implements MetricsSink
{
    public function increment(string $metric, int $value = 1, array $tags = []): void
    {
        // Your Prometheus/InfluxDB/etc. implementation
    }

    public function gauge(string $metric, float|int $value, array $tags = []): void {}

    public function timing(string $metric, float|int $ms, array $tags = []): void {}
}
```

Either set `SHARELINK_METRICS_DRIVER="App\Metrics\PrometheusMetrics"`, or bind it in a service provider. An application binding always takes precedence over the configured driver:

```php
$this->app->bind(MetricsSink::class, PrometheusMetrics::class);
```

## Complete Environment Variables

```bash
# .env

# User tracking (since v1.0.1)
SHARELINK_USER_TRACKING_ENABLED=false
SHARELINK_USER_ID_TYPE=bigint  # Options: bigint, uuid, ulid
SHARELINK_USER_TABLE=users
SHARELINK_ADD_FOREIGN_KEY=true

# Management endpoints
SHARELINK_MANAGEMENT_ENABLED=true
SHARELINK_MANAGEMENT_GATE=manage-sharelinks

# Signed URLs
SHARELINK_SIGNED_ENABLED=true
SHARELINK_SIGNED_REQUIRED=false
SHARELINK_SIGNED_TTL=15

# Rate limiting and security
SHARELINK_MAX_DOWNLOADS=
SHARELINK_RATE_ENABLED=false
SHARELINK_RATE_MAX=60
SHARELINK_RATE_DECAY=60

SHARELINK_PASSWORD_LIMIT_ENABLED=true
SHARELINK_PASSWORD_LIMIT_MAX=5
SHARELINK_PASSWORD_LIMIT_DECAY=600

# File delivery
SHARELINK_X_SENDFILE=false
SHARELINK_X_ACCEL_REDIRECT=

# Burn after reading
SHARELINK_BURN_ENABLED=true
SHARELINK_BURN_AUTO_MAX_CLICKS=true
SHARELINK_BURN_STRATEGY=revoke
SHARELINK_BURN_FLAG_KEY=burn_after_reading

# Scheduling
SHARELINK_SCHEDULE_PRUNE=true
SHARELINK_SCHEDULE_PRUNE_EXPRESSION="0 3 * * *"

# Observability
SHARELINK_OBSERVABILITY_ENABLED=true
SHARELINK_OBSERVABILITY_LOG=true
SHARELINK_OBSERVABILITY_METRICS=false
SHARELINK_METRICS_DRIVER=cache  # Options: cache, log, null, or a MetricsSink class
SHARELINK_METRICS_CACHE_STORE=
SHARELINK_METRICS_PREFIX="sharelink:metrics:"
SHARELINK_METRICS_TTL=
SHARELINK_METRICS_LOG_CHANNEL=
SHARELINK_METRICS_LOG_LEVEL=info
```

> **Next steps:** See [[Security]] for security best practices or [[API]] for advanced usage.
