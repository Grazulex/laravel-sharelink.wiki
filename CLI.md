# CLI

## Pr# CLI Commands

Laravel ShareLink provides several Artisan commands for managing share links from the command line.

## Available Commands

List all available commands:
```bash
php artisan list sharelink
```

## Create Links

Create a new share link with various options:

```bash
php artisan sharelink:create <resource> [options]
```

### Basic examples

```bash
# Simple file link expiring in 2 hours
php artisan sharelink:create /path/to/document.pdf --expires=2

# Password-protected link with click limit
php artisan sharelink:create /secure/file.pdf 
    --expires=24 
    --max-clicks=5 
    --password=secret123

# Burn after reading link
php artisan sharelink:create /tmp/sensitive.txt --burn

# Storage disk reference
php artisan sharelink:create "private:documents/report.pdf" --expires=6
```

### Available options

- `--expires=HOURS` : Expiration in hours from now
- `--max-clicks=INT` : Maximum number of clicks allowed
- `--max-downloads=INT` : Maximum number of actual file downloads, counted separately from clicks (`0` = unlimited, overrides the global default)
- `--password=SECRET` : Password protection (will be bcrypt hashed)
- `--metadata='{"key":"value"}'` : JSON metadata
- `--burn` : Burn after reading (auto-revoke after first access)
- `--signed-minutes=MIN` : Also output a temporary signed URL

### Advanced example with metadata

```bash
php artisan sharelink:create /reports/quarterly.pdf 
    --expires=72 
    --max-clicks=10 
    --password=Q4Report2024 
    --metadata='{"department":"Finance","classification":"Internal","ip_allow":["192.168.1.0/24"]}' 
    --signed-minutes=30
```

### Output example

```
Share link created
Token: abc123xyz789...
URL:   https://app.test/share/abc123xyz789...
Signed URL (30m): https://app.test/share/abc123xyz789...?expires=...&signature=...
```

## List Links

View existing share links:

```bash
# List all links (latest 50)
php artisan sharelink:list

# List only active (non-expired, non-revoked) links
php artisan sharelink:list --active
```

### Output example

```
+------------------+-------------------------+----------------------+----------+--------+
| Token            | Resource                | Expires              | Revoked  | Clicks |
+------------------+-------------------------+----------------------+----------+--------+
| abc123xyz...     | /path/to/document.pdf   | 2024-08-09 15:30:00 |          | 3      |
| def456uvw...     | {"type":"route",...}    | 2024-08-10 09:00:00 |          | 0      |
| ghi789rst...     | /tmp/temp.txt           |                      | revoked  | 1      |
+------------------+-------------------------+----------------------+----------+--------+
```

## Revoke Links

Revoke a specific link by token:

```bash
php artisan sharelink:revoke <token>
```

### Example

```bash
php artisan sharelink:revoke abc123xyz789
```

The link will be immediately revoked (sets `revoked_at` timestamp) and will no longer be accessible.

## Notify Missed Deadlines

```bash
php artisan sharelink:notify-missed
```

Notifies the owner of each link that passed its expiration without any access and was not revoked. Each link is notified once. Requires `sharelink.notifications.enabled`; scheduled hourly by default (`SHARELINK_SCHEDULE_NOTIFY_MISSED`, `SHARELINK_SCHEDULE_NOTIFY_MISSED_EXPRESSION`). See [[Events]] for recipient resolution.

## Prune Expired/Revoked Links

Clean up expired and revoked links from the database:

```bash
# Remove all expired and revoked links
php artisan sharelink:prune

# Only remove revoked links older than 7 days
php artisan sharelink:prune --days=7

# Only remove revoked links older than 30 days
php artisan sharelink:prune --days=30
```

### What gets pruned

- **Expired links**: Links where `expires_at` is in the past
- **Revoked links**: Links where `revoked_at` is set (optionally filtered by age)

### Events

The prune command emits `ShareLinkExpired` events for each expired link before deletion, allowing you to handle cleanup logic in listeners.

## Automatic Scheduling

By default, the package automatically registers a daily prune job at 03:00. This can be configured in `config/sharelink.php`:

```php
'schedule' => [
    'prune' => [
        'enabled' => env('SHARELINK_SCHEDULE_PRUNE', true),
        'expression' => env('SHARELINK_SCHEDULE_PRUNE_EXPRESSION', '0 3 * * *'),
    ],
],
```

### Disable auto-scheduling

```bash
# .env
SHARELINK_SCHEDULE_PRUNE=false
```

### Custom schedule

```bash
# .env - Run every hour
SHARELINK_SCHEDULE_PRUNE_EXPRESSION="0 * * * *"

# .env - Run twice daily (6 AM and 6 PM)
SHARELINK_SCHEDULE_PRUNE_EXPRESSION="0 6,18 * * *"
```

## Batch Operations

### Create multiple links from a script

```bash
#!/bin/bash

# Create links for multiple files
for file in /reports/*.pdf; do
    php artisan sharelink:create "$file" 
        --expires=48 
        --metadata="{"batch":"$(date +%Y%m%d)"}"
done
```

### Revoke all links for a specific resource

```php
// In a custom command or script
use Grazulex\ShareLink\Models\ShareLink;

ShareLink::where('resource', '/path/to/file.pdf')
    ->whereNull('revoked_at')
    ->each(function ($link) {
        app(\Grazulex\ShareLink\Services\ShareLinkRevoker::class)
            ->revoke($link);
    });
```

## Integration with CI/CD

### Deploy hook example

```bash
# After deployment, create links for new documentation
php artisan sharelink:create storage/docs/api-documentation.pdf 
    --expires=720 \  # 30 days
    --metadata='{"version":"'$DEPLOY_VERSION'","environment":"production"}'

# Clean up old temporary links
php artisan sharelink:prune --days=1
```

### Monitoring example

```bash
# Check for links expiring soon
php artisan sharelink:list --active | grep "$(date -d '+1 day' '+%Y-%m-%d')"
```

## Error Handling

All commands return appropriate exit codes:

- `0`: Success
- `1`: General error (e.g., invalid JSON metadata)
- `2`: Not found (e.g., token doesn't exist for revoke)

### Example with error handling

```bash
#!/bin/bash

if php artisan sharelink:create /important/file.pdf --expires=24; then
    echo "Link created successfully"
else
    echo "Failed to create link" >&2
    exit 1
fi
```

> **Next steps:** See [[Events]] for event handling or [[Security]] for security best practices.hp artisan sharelink:prune
```
- Removes expired and revoked links (expired dispatches `ShareLinkExpired`).

## Scheduler
- Package wires a daily prune by default (03:00). Override cron in config.

## Create
```
php artisan sharelink:create <resource> \
	--expires=HOURS \
	--max-clicks=INT \
	--password=SECRET \
	--metadata='{"key":"value"}' \
	--burn \
	--signed-minutes=MIN
```

## Revoke
```
php artisan sharelink:revoke <token>
```

## List
```
php artisan sharelink:list [--active]
```
