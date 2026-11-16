# Events Guide

Laravel ShareLink dispatches events throughout the link lifecycle, enabling custom logic for auditing, notifications, integrations, and more.

## Available Events

### ShareLinkCreated
Dispatched when a new share link is created.

```php
use Grazulex\ShareLink\Events\ShareLinkCreated;

// Event payload
$event = new ShareLinkCreated($shareLink);
$event->shareLink;  // ShareLink model instance
```

**When dispatched:**
- After successful link generation
- Before returning to calling code
- Only for successfully created links

### ShareLinkAccessed
Dispatched when a share link is successfully accessed.

```php
use Grazulex\ShareLink\Events\ShareLinkAccessed;

// Event payload
$event = new ShareLinkAccessed($shareLink);
$event->shareLink;  // ShareLink model with updated access stats
```

**When dispatched:**
- After successful authentication (password check passed)
- After all access controls passed (IP filtering, rate limits)
- Before file/content delivery
- Updates `first_access_at`, `last_access_at`, `click_count`, `last_ip`

### ShareLinkRevoked
Dispatched when a share link is manually revoked.

```php
use Grazulex\ShareLink\Events\ShareLinkRevoked;

// Event payload
$event = new ShareLinkRevoked($shareLink);
$event->shareLink;  // ShareLink model with revoked_at set
```

**When dispatched:**
- After calling `$link->revoke()` method
- After admin/API revocation
- Before burn-after-reading auto-revocation
- Not dispatched for automatic expiration

### ShareLinkExpired
Dispatched when an expired link is accessed.

```php
use Grazulex\ShareLink\Events\ShareLinkExpired;

// Event payload
$event = new ShareLinkExpired($shareLink);
$event->shareLink;  // Expired ShareLink model
```

**When dispatched:**
- When access is attempted on expired link
- Before returning error response
- Allows custom handling of expired links

## Event Listeners

### Creating Listeners
Generate listeners using Artisan:

```bash
# Generate listener class
php artisan make:listener LogShareLinkAccess --event=ShareLinkAccessed

# Generate listener with queued processing
php artisan make:listener NotifyLinkCreated --event=ShareLinkCreated --queued
```

### Registering Listeners
In your `EventServiceProvider`:

```php
// app/Providers/EventServiceProvider.php
use Grazulex\ShareLink\Events\{
    ShareLinkCreated,
    ShareLinkAccessed,
    ShareLinkRevoked,
    ShareLinkExpired
};

protected $listen = [
    ShareLinkCreated::class => [
        \App\Listeners\LogLinkCreation::class,
        \App\Listeners\NotifyAdmins::class,
    ],
    
    ShareLinkAccessed::class => [
        \App\Listeners\LogAccess::class,
        \App\Listeners\UpdateAnalytics::class,
    ],
    
    ShareLinkRevoked::class => [
        \App\Listeners\CleanupResources::class,
    ],
    
    ShareLinkExpired::class => [
        \App\Listeners\ArchiveExpiredLink::class,
    ],
];
```

## Common Use Cases

### Audit Logging
Track all link activities for compliance:

```php
// app/Listeners/AuditShareLinkActivity.php
class AuditShareLinkActivity
{
    public function handleCreated(ShareLinkCreated $event)
    {
        \Log::info('ShareLink created', [
            'token' => $event->shareLink->token,
            'resource_type' => $event->shareLink->resource_type,
            'user_id' => auth()->id(),
            'expires_at' => $event->shareLink->expires_at,
        ]);
    }
    
    public function handleAccessed(ShareLinkAccessed $event)
    {
        \Log::info('ShareLink accessed', [
            'token' => $event->shareLink->token,
            'access_count' => $event->shareLink->click_count,
            'ip_address' => request()->ip(),
            'user_agent' => request()->userAgent(),
        ]);
    }
    
    public function handleRevoked(ShareLinkRevoked $event)
    {
        \Log::warning('ShareLink revoked', [
            'token' => $event->shareLink->token,
            'revoked_by' => auth()->id(),
            'total_accesses' => $event->shareLink->click_count,
        ]);
    }
}
```

### Built-in owner notifications
The package can notify the link owner without any custom listener. It is opt-in:

```php
// config/sharelink.php
'notifications' => [
    'enabled' => env('SHARELINK_NOTIFICATIONS_ENABLED', false),
    'channels' => ['mail'],
    'to' => env('SHARELINK_NOTIFICATIONS_TO', null), // fallback email
    'owner_model' => null, // defaults to auth.providers.users.model
    'events' => [
        'first_access' => true,
        'limit_reached' => true,
        'deadline_missed' => true,
    ],
],
```

Notifications sent (classes in `Grazulex\ShareLink\Notifications`):

- `ShareLinkAccessed` on the first access, and when the click limit (`max_clicks`) or the download limit (`max_downloads`) is reached. Its `reason` is `first_access`, `click_limit` or `download_limit`.
- `ShareLinkDeadlineMissed` when a link passed `expires_at` without any access and was not revoked. It is sent by the `sharelink:notify-missed` command, which is scheduled hourly when notifications are enabled (see `schedule.notify_missed` in the config). Each link is notified once (`metadata.deadline_missed_notified_at`). Run it more often than `sharelink:prune`, since pruned links can no longer be notified.

Recipient resolution, in order:

1. `metadata.notify`: an email address, or `false` to opt this link out.
2. The user referenced by `created_by` (requires user tracking), if the model is notifiable.
3. `notifications.to`.

If no recipient is found, nothing is sent.

### Notifications (custom listener)
Send alerts for sensitive link activities:

```php
// app/Listeners/NotifySecurityTeam.php
use App\Mail\SensitiveLinkAccessed;
use Illuminate\Support\Facades\Mail;

class NotifySecurityTeam
{
    public function handle(ShareLinkAccessed $event)
    {
        $link = $event->shareLink;
        
        // Notify for password-protected links
        if ($link->password_hash) {
            Mail::to(config('app.security_email'))
                ->send(new SensitiveLinkAccessed($link));
        }
        
        // Alert on high access frequency
        if ($link->click_count > 100) {
            \Slack::to('#security-alerts')
                ->send("High-traffic share link: {$link->token}");
        }
    }
}
```

### Analytics Integration
Send usage data to analytics services:

```php
// app/Listeners/TrackAnalytics.php
class TrackAnalytics
{
    public function handleCreated(ShareLinkCreated $event)
    {
        // Track link creation
        \Analytics::track('share_link_created', [
            'resource_type' => $event->shareLink->resource_type,
            'has_password' => !is_null($event->shareLink->password_hash),
            'has_expiry' => !is_null($event->shareLink->expires_at),
        ]);
    }
    
    public function handleAccessed(ShareLinkAccessed $event)
    {
        // Track access patterns
        \Analytics::track('share_link_accessed', [
            'token' => $event->shareLink->token,
            'click_count' => $event->shareLink->click_count,
            'is_first_access' => $event->shareLink->click_count === 1,
        ]);
    }
}
```

### Automatic Cleanup
Clean up related resources when links are revoked:

```php
// app/Listeners/CleanupLinkResources.php
class CleanupLinkResources
{
    public function handle(ShareLinkRevoked $event)
    {
        $link = $event->shareLink;
        
        // Remove temporary files
        if ($link->resource_type === 'file' && Str::contains($link->resource_identifier, '/temp/')) {
            \Storage::delete($link->resource_identifier);
        }
        
        // Clear caches
        \Cache::forget("link_metadata_{$link->token}");
        
        // Update external systems
        Http::post('https://api.example.com/revoke-link', [
            'token' => $link->token,
        ]);
    }
}
```

### Integration with External Services
Sync link status with external systems:

```php
// app/Listeners/SyncWithCRM.php
class SyncWithCRM
{
    public function handleCreated(ShareLinkCreated $event)
    {
        // Create activity record in CRM
        $this->crmService->createActivity([
            'type' => 'share_link_created',
            'link_token' => $event->shareLink->token,
            'user_id' => auth()->id(),
        ]);
    }
    
    public function handleAccessed(ShareLinkAccessed $event)
    {
        // Track lead engagement
        $this->crmService->trackEngagement([
            'link_token' => $event->shareLink->token,
            'access_time' => now(),
            'ip_address' => request()->ip(),
        ]);
    }
}
```

## Queued Event Processing

For high-traffic applications, process events asynchronously:

```php
// app/Listeners/QueuedAnalyticsListener.php
use Illuminate\Contracts\Queue\ShouldQueue;

class QueuedAnalyticsListener implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;
    
    public $queue = 'analytics';
    
    public function handle(ShareLinkAccessed $event)
    {
        // Heavy analytics processing
        $this->processComplexAnalytics($event->shareLink);
    }
    
    public function failed(ShareLinkAccessed $event, $exception)
    {
        \Log::error('Analytics processing failed', [
            'token' => $event->shareLink->token,
            'error' => $exception->getMessage(),
        ]);
    }
}
```

## Testing Events

### Event Fake
Use Laravel's event fake for testing:

```php
// tests/Feature/ShareLinkEventsTest.php
use Illuminate\Support\Facades\Event;
use Grazulex\ShareLink\Events\ShareLinkCreated;

class ShareLinkEventsTest extends TestCase
{
    public function test_link_creation_dispatches_event()
    {
        Event::fake();
        
        $link = ShareLink::create('/test.pdf')->generate();
        
        Event::assertDispatched(ShareLinkCreated::class, function ($event) use ($link) {
            return $event->shareLink->token === $link->token;
        });
    }
    
    public function test_access_triggers_analytics()
    {
        Event::fake();
        
        $link = ShareLink::create('/test.pdf')->generate();
        $this->get("/share/{$link->token}");
        
        Event::assertDispatched(ShareLinkAccessed::class);
    }
}
```

### Listener Testing
Test listeners independently:

```php
// tests/Unit/Listeners/AuditListenerTest.php
class AuditListenerTest extends TestCase
{
    public function test_audit_listener_logs_creation()
    {
        \Log::shouldReceive('info')
            ->once()
            ->with('ShareLink created', \Mockery::type('array'));
        
        $link = ShareLink::factory()->create();
        $event = new ShareLinkCreated($link);
        
        $listener = new AuditShareLinkActivity();
        $listener->handleCreated($event);
    }
}
```

## Event Data Privacy

### Sensitive Information
Be careful with sensitive data in events:

```php
// ❌ Don't log sensitive information
\Log::info('Link accessed', [
    'password' => $request->password,  // Never log passwords
    'file_content' => $fileContent,    // Don't log file contents
]);

// ✅ Log safe information only
\Log::info('Link accessed', [
    'token' => $link->token,
    'has_password' => !is_null($link->password_hash),
    'resource_type' => $link->resource_type,
    'user_agent' => $request->userAgent(),
]);
```

### GDPR Compliance
Consider data retention in event processing:

```php
// app/Listeners/GDPRCompliantLogger.php
class GDPRCompliantLogger
{
    public function handle(ShareLinkAccessed $event)
    {
        // Log without PII, with automatic cleanup
        \DB::table('share_link_access_log')->insert([
            'token_hash' => hash('sha256', $event->shareLink->token),
            'access_time' => now(),
            'ip_hash' => hash('sha256', request()->ip()),
            'expires_at' => now()->addDays(90), // Auto-cleanup
        ]);
    }
}
```

## Configuration

### Event Broadcasting
Configure event broadcasting if needed:

```php
// config/sharelink.php
'events' => [
    'broadcast' => env('SHARELINK_BROADCAST_EVENTS', false),
    'channel' => 'sharelink.{token}',
],
```

### Custom Event Classes
Override default events by binding custom classes:

```php
// app/Providers/AppServiceProvider.php
public function register()
{
    $this->app->bind(
        \Grazulex\ShareLink\Events\ShareLinkAccessed::class,
        \App\Events\CustomShareLinkAccessed::class
    );
}
```

> **Next steps:** See [[API]] for complete method reference or [[CLI]] for command-line tools.
