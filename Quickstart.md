# Quickstart

## Basic Usage with Facade

### Create a link for a local file

```php
use Grazulex\ShareLink\Facades\ShareLink;

// Simple link expiring in 1 hour
$link = ShareLink::create('/absolute/path/to/document.pdf')
    ->expiresIn(1)
    ->generate();

echo $link->url; // https://app.test/share/abc123xyz...
```

### Link with password protection

```php
$link = ShareLink::create('/path/to/confidential.pdf')
    ->expiresIn(hours: 24)
    ->maxClicks(5)
    ->withPassword('secret123')
    ->generate();

echo $link->url; // Will require password on access
```

### "Burn after reading" link

```php
$link = ShareLink::create('/tmp/sensitive.txt')
    ->burnAfterReading()  // Auto-revokes after first access
    ->expiresIn(2)        // Double security: 2h expiration
    ->generate();
```

## Usage with Manager (Dependency Injection)

```php
use Grazulex\ShareLink\Services\ShareLinkManager;

class DocumentController
{
    public function shareDocument(ShareLinkManager $manager, Document $document)
    {
        $link = $manager->create($document->file_path)
            ->expiresIn(hours: 48)
            ->maxClicks(10)
            ->metadata([
                'document_id' => $document->id,
                'shared_by' => auth()->id(),
            ])
            ->generate();

        return response()->json(['share_url' => $link->url]);
    }
}
```

## Resource Types

### 1. Laravel Storage Files

```php
// File on a private disk
$link = ShareLink::create('private:documents/report.pdf')
    ->expiresIn(hours: 6)
    ->generate();

// Equivalent to Storage::disk('private')->path('documents/report.pdf')
```

### 2. Named Routes

```php
// Redirect to a route with parameters
$link = ShareLink::create([
    'type' => 'route',
    'name' => 'documents.preview',
    'params' => ['document' => 123, 'format' => 'pdf']
])
->expiresIn(hours: 12)
->generate();

// Access redirects to route('documents.preview', ['document' => 123, 'format' => 'pdf'])
```

### 3. Model Previews

```php
// For development/debug - returns JSON
$link = ShareLink::create([
    'type' => 'model',
    'class' => 'App\\Models\\Post',
    'id' => 456
])
->expiresIn(hours: 1)
->generate();

// Useful for sharing model data in debug mode
```

## Signed URLs (Enhanced Security)

```php
// Create the link
$link = ShareLink::create('/secure/file.pdf')
    ->expiresIn(hours: 2)
    ->generate();

// Generate temporary signed URL (15 minutes default)
$signedUrl = app(ShareLinkManager::class)->signedUrl($link, minutes: 30);

// Signed URL adds an extra security layer
```

## HTTP Access

### Simple access
```http
GET /share/{token}
```

### Access with password
```http
GET /share/{token}?password=secret123
```

### JSON response (if Accept: application/json)
```json
{
    "token": "abc123...",
    "resource": "/path/to/file.pdf",
    "metadata": {...},
    "clicks": 3
}
```

## Link Management (if enabled)

### Revoke a link
```http
POST /share/{token}/revoke
```

### Extend expiration
```http
POST /share/{token}/extend
Content-Type: application/json

{"hours": 24}
```

## Custom Metadata

```php
$link = ShareLink::create('/report.pdf')
    ->metadata([
        'department' => 'Finance',
        'classification' => 'Internal',
        'ip_allow' => ['192.168.1.0/24'], // IP restriction
        'custom_data' => ['key' => 'value']
    ])
    ->generate();
```

## Complete Example

```php
<?php

use Grazulex\ShareLink\Facades\ShareLink;
use Grazulex\ShareLink\Services\ShareLinkManager;

class ReportSharingService
{
    public function shareQuarterlyReport(int $reportId, ?string $password = null): string
    {
        $reportPath = storage_path("reports/quarterly_{$reportId}.pdf");
        
        $linkBuilder = ShareLink::create($reportPath)
            ->expiresIn(hours: 72)  // 3 days
            ->maxClicks(50)
            ->metadata([
                'report_id' => $reportId,
                'generated_at' => now()->toISOString(),
                'shared_by' => auth()->id(),
            ]);

        if ($password) {
            $linkBuilder->withPassword($password);
        }

        $link = $linkBuilder->generate();

        // Activity logging
        \Log::info('Report shared', [
            'report_id' => $reportId,
            'token' => $link->token,
            'expires_at' => $link->expires_at,
        ]);

        return $link->url;
    }
}
```

> **Next steps:** See [[Configuration]] to customize behavior, [[API]] for advanced usage, or [[Security]] for security best practices.
