# HTTP Endpoints Reference

Laravel ShareLink provides HTTP endpoints for accessing shared resources and managing links. All endpoints support standardized JSON error responses and comprehensive validation.

## Base Configuration

### Route Prefix
The default prefix is `/share` but can be customized:

```php
// config/sharelink.php
'route' => [
    'prefix' => 'share',        // Routes: /share/{token}
    'name' => 'sharelink.',     // Route names: sharelink.show
],
```

### Middleware Stack
Default middleware provides security and validation:

```php
'route' => [
    'middleware' => [
        'web',  // Session, CSRF protection, etc.
        \Grazulex\ShareLink\Http\Middleware\EnsureShareLinkIsValid::class,
    ],
],
```

## Access Endpoint

### GET /share/{token}
Primary endpoint for accessing shared resources.

#### Request Format
```http
GET /share/abc123def456?password=secret&other=params
Accept: text/html
User-Agent: Mozilla/5.0...
```

#### Query Parameters
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `password` | string | conditional | Required if link has password protection |
| `expires` | integer | conditional | Unix timestamp (for signed URLs) |
| `signature` | string | conditional | Cryptographic signature (for signed URLs) |

#### Content Negotiation
Response format depends on `Accept` header:

```http
# File download (default)
Accept: text/html, */*
# Returns: File stream with appropriate headers

# JSON metadata
Accept: application/json
# Returns: ShareLinkResource JSON
```

#### Success Response (File Download)
```http
HTTP/1.1 200 OK
Content-Type: application/pdf
Content-Disposition: attachment; filename="document.pdf"
Content-Length: 1024000
Cache-Control: no-store, no-cache, must-revalidate
X-Sharelink-Token: abc123def456

[Binary file content]
```

#### Success Response (JSON)
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
    "token": "abc123def456",
    "resource_type": "file",
    "resource_identifier": "documents/report.pdf",
    "expires_at": "2024-01-15T12:00:00Z",
    "is_protected": true,
    "click_count": 5,
    "max_clicks": 10,
    "first_access_at": "2024-01-10T10:30:00Z",
    "last_access_at": "2024-01-14T16:45:00Z",
    "metadata": {
        "title": "Monthly Report",
        "department": "Finance"
    }
}
```

#### Error Responses

**Invalid/Missing Password (401)**
```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json

{
    "status": 401,
    "code": "password.invalid",
    "title": "Password required or invalid",
    "detail": "Provide a valid password to access this resource."
}
```

**Password Throttled (429)**
```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 300

{
    "status": 429,
    "code": "password.throttled",
    "title": "Too many password attempts",
    "detail": "Try again in 300 seconds."
}
```

**Signature Required (403)**
```http
HTTP/1.1 403 Forbidden
Content-Type: application/json

{
    "status": 403,
    "code": "sharelink.signature_required",
    "title": "Signed URL required",
    "detail": "This resource requires a valid signature."
}
```

**Invalid Signature (403)**
```http
HTTP/1.1 403 Forbidden
Content-Type: application/json

{
    "status": 403,
    "code": "sharelink.signature_invalid",
    "title": "Invalid signature",
    "detail": "The provided signature is invalid or expired."
}
```

**IP Address Denied (403)**
```http
HTTP/1.1 403 Forbidden
Content-Type: application/json

{
    "status": 403,
    "code": "sharelink.ip_denied",
    "title": "Access denied from this IP",
    "detail": "Your IP address is not authorized to access this resource."
}
```

**Link Invalid/Expired/Revoked (410)**
```http
HTTP/1.1 410 Gone
Content-Type: application/json

{
    "status": 410,
    "code": "sharelink.invalid",
    "title": "Share link is no longer valid",
    "detail": "The link is expired or revoked."
}
```

**Usage Limit Reached (429)**
```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json

{
    "status": 429,
    "code": "sharelink.limit_reached",
    "title": "Link usage limit reached",
    "detail": "This link has reached its maximum number of uses."
}
```

**Download Limit Reached (429)**

Returned for file links (local path or `disk:path`) once `download_count` reaches the link's download limit (`metadata.max_downloads` or `sharelink.limits.max_downloads`). Only full downloads and `Range` requests starting at byte 0 are counted; `HEAD` requests and other accesses are not. See [[Configuration]].
```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json

{
    "status": 429,
    "code": "sharelink.download_limit_reached",
    "title": "Download limit reached",
    "detail": "This link has reached its maximum number of downloads."
}
```

**Rate Limited (429)**
```http
HTTP/1.1 429 Too Many Requests
Content-Type: application/json
Retry-After: 60

{
    "status": 429,
    "code": "sharelink.rate_limited",
    "title": "Too many requests",
    "detail": "Rate limit exceeded. Try again in 60 seconds."
}
```

## Management Endpoints

Management endpoints are disabled by default for security:

```php
// config/sharelink.php
'management' => [
    'enabled' => env('SHARELINK_MANAGEMENT_ENABLED', false),
    'middleware' => ['auth'], // Add authentication
],
```

### POST /share/{token}/revoke
Manually revoke a share link.

#### Request
```http
POST /share/abc123def456/revoke
Authorization: Bearer your-api-token
Content-Type: application/json
```

#### Success Response
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
    "token": "abc123def456",
    "resource_type": "file",
    "resource_identifier": "documents/report.pdf",
    "revoked_at": "2024-01-14T10:30:00Z",
    "is_revoked": true,
    "click_count": 3,
    "metadata": {
        "revoked_by": "admin@example.com"
    }
}
```

### POST /share/{token}/extend
Extend the expiration time of a share link.

#### Request
```http
POST /share/abc123def456/extend
Authorization: Bearer your-api-token
Content-Type: application/json

{
    "hours": 24
}
```

#### Request Body
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `hours` | integer | yes | Number of hours to extend (positive integer) |

#### Success Response
```http
HTTP/1.1 200 OK
Content-Type: application/json

{
    "token": "abc123def456",
    "resource_type": "file",
    "resource_identifier": "documents/report.pdf",
    "expires_at": "2024-01-16T10:30:00Z",
    "extended_at": "2024-01-14T10:30:00Z",
    "extension_hours": 24,
    "click_count": 3
}
```

#### Error Responses

**Management Disabled (404)**
```http
HTTP/1.1 404 Not Found
Content-Type: application/json

{
    "status": 404,
    "code": "not_found",
    "title": "Not Found",
    "detail": "The requested resource was not found."
}
```

**Invalid Extension Hours (422)**
```http
HTTP/1.1 422 Unprocessable Entity
Content-Type: application/json

{
    "status": 422,
    "code": "validation.failed",
    "title": "Validation Failed",
    "detail": "The hours field must be a positive integer.",
    "errors": {
        "hours": ["The hours field must be a positive integer."]
    }
}
```

## Request Validation

### Validation Pipeline
All requests go through comprehensive validation:

1. **Token Format**: 32-character alphanumeric string
2. **Link Existence**: Must exist in database
3. **Revocation Status**: Must not be revoked
4. **Expiration**: Must not be expired
5. **Usage Limits**: Must not exceed max clicks
6. **Signature** (if required): Must be valid and not expired
7. **IP Filtering**: Must pass allow/deny rules
8. **Rate Limiting**: Must not exceed rate limits
9. **Password**: Must match if protected
10. **Download Limit** (file links only): Must not exceed max downloads

### Security Headers
Response includes security headers:

```http
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-XSS-Protection: 1; mode=block
Cache-Control: no-store, no-cache, must-revalidate
Pragma: no-cache
```

## Signed URL Access

When signed URLs are required, append signature parameters:

```php
// Generate signed URL
$signedUrl = app(ShareLinkManager::class)->signedUrl($link, 60); // 60 minutes
```

### Signed URL Format
```
/share/abc123def456?expires=1705234567&signature=a1b2c3d4e5f6...
```

### Parameters
- `expires`: Unix timestamp when signature expires
- `signature`: HMAC-SHA256 signature of URL + expiration

## Error Response Format

All errors follow a consistent JSON structure:

```json
{
    "status": 400,           // HTTP status code
    "code": "error.code",    // Machine-readable error code
    "title": "Error Title",  // Human-readable title
    "detail": "Detailed description of the error."
}
```

### Error Codes Reference
| Code | Status | Description |
|------|--------|-------------|
| `password.invalid` | 401 | Password required or incorrect |
| `password.throttled` | 429 | Too many password attempts |
| `sharelink.signature_required` | 403 | Signed URL required |
| `sharelink.signature_invalid` | 403 | Invalid or expired signature |
| `sharelink.ip_denied` | 403 | IP address not allowed |
| `sharelink.invalid` | 410 | Link expired, revoked, or not found |
| `sharelink.limit_reached` | 429 | Maximum clicks exceeded |
| `sharelink.download_limit_reached` | 429 | Maximum file downloads exceeded |
| `sharelink.rate_limited` | 429 | Rate limit exceeded |
| `validation.failed` | 422 | Request validation failed |

## Custom Middleware

You can add custom middleware to the route stack:

```php
// app/Http/Middleware/LogShareLinkAccess.php
class LogShareLinkAccess
{
    public function handle($request, Closure $next)
    {
        $response = $next($request);
        
        if ($response->isSuccessful()) {
            \Log::info('ShareLink accessed', [
                'token' => $request->route('token'),
                'ip' => $request->ip(),
                'user_agent' => $request->userAgent(),
            ]);
        }
        
        return $response;
    }
}

// config/sharelink.php
'route' => [
    'middleware' => [
        'web',
        \App\Http\Middleware\LogShareLinkAccess::class,
        \Grazulex\ShareLink\Http\Middleware\EnsureShareLinkIsValid::class,
    ],
],
```

## CORS Configuration

For cross-origin requests, configure CORS:

```php
// config/cors.php
'paths' => ['share/*'],
'allowed_origins' => ['https://yourapp.com'],
'allowed_headers' => ['*'],
'allowed_methods' => ['GET'],
```

## Rate Limiting Examples

### Per-IP Global Rate Limiting
```php
// routes/web.php
Route::middleware(['throttle:60,1'])->group(function () {
    // ShareLink routes will inherit this throttling
});
```

### Custom Rate Limiting
```php
// app/Http/Middleware/ShareLinkThrottle.php
use Illuminate\Routing\Middleware\ThrottleRequests;

class ShareLinkThrottle extends ThrottleRequests
{
    protected function resolveRequestSignature($request)
    {
        // Rate limit by IP + token combination
        return sha1($request->ip() . '|' . $request->route('token'));
    }
}
```

> **Next steps:** See [[Security]] for security considerations or [[CLI]] for command-line management tools.
