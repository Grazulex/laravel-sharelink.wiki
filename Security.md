# Security Guide

Laravel ShareLink is designed with security as a primary concern. This guide covers the security features and best practices for secure deployment.

## Password Protection

### Automatic Hashing
All passwords are automatically hashed using Laravel's default hasher (bcrypt/argon2):

```php
// Password is automatically hashed before storage
$link = ShareLink::create('/sensitive.pdf')
    ->withPassword('my-secret-password')  // Stored as bcrypt hash
    ->generate();
```

### Access Control
- Password is required via `password` query parameter
- Failed attempts return standardized JSON errors (no password leak)
- Incorrect passwords never expose the actual file/resource

```http
GET /share/abc123?password=wrong-password
HTTP/1.1 401 Unauthorized
{
    "status": 401,
    "code": "password.invalid",
    "title": "Password required or invalid",
    "detail": "Provide a valid password to access this resource."
}
```

### Password Throttling
Protects against brute force attacks:

```php
// config/sharelink.php
'limits' => [
    'password' => [
        'enabled' => true,
        'max' => 5,        // 5 attempts
        'decay' => 600,    // per 10 minutes
    ],
],
```

After exceeding the limit:
```json
{
    "status": 429,
    "code": "password.throttled",
    "title": "Too many password attempts",
    "detail": "Try again in 573 seconds."
}
```

## Signed URLs

### Laravel URL Signing
Adds cryptographic signatures to prevent URL tampering:

```php
// config/sharelink.php
'signed' => [
    'enabled' => true,   // Enable signed URL helpers
    'required' => false, // Don't force all links to be signed
    'ttl' => 15,        // Default TTL in minutes
],
```

### Usage
```php
// Generate a temporary signed URL (30 minutes)
$signedUrl = app(ShareLinkManager::class)->signedUrl($link, 30);

// URL includes signature: /share/abc123?expires=1234567890&signature=...
```

### Required Signatures
Force all access to use signed URLs:

```php
'signed' => [
    'required' => true,  // All access must be signed
],
```

## Rate Limiting

### Per-Token Rate Limiting
Prevents abuse of individual links:

```php
// config/sharelink.php
'limits' => [
    'rate' => [
        'enabled' => true,
        'max' => 60,      // 60 requests
        'decay' => 60,    // per minute
    ],
],
```

Rate limiting is applied per combination of token + IP address.

### Global Middleware
Add additional rate limiting via middleware:

```php
'route' => [
    'middleware' => [
        'throttle:100,1',  // 100 requests per minute globally
        \Grazulex\ShareLink\Http\Middleware\EnsureShareLinkIsValid::class,
    ],
],
```

## IP Access Control

### Global IP Filtering
Configure global allow/deny lists:

```php
// config/sharelink.php
'limits' => [
    'ip' => [
        'allow' => [
            '192.168.1.0/24',    // Office network
            '10.0.0.0/8',        // VPN network
        ],
        'deny' => [
            '192.168.1.50',      // Specific blocked IP
            '203.0.113.0/24',    // Blocked subnet
        ],
    ],
],
```

### Per-Link IP Control
Override global settings via metadata:

```php
$link = ShareLink::create('/restricted-file.pdf')
    ->metadata([
        'ip_allow' => ['203.0.113.100'],     // Only this IP
        'ip_deny' => ['192.168.1.0/24'],     // Block office network
    ])
    ->generate();
```

### Supported Formats
- IPv4 exact: `192.168.1.100`
- IPv4 CIDR: `192.168.1.0/24`
- IPv6 exact: `2001:db8::1`
- IPv6 CIDR: `2001:db8::/32`

## Burn After Reading

### Secure Self-Destruction
Links automatically revoke themselves after first access:

```php
// Method 1: Explicit burn after reading
$link = ShareLink::create('/one-time-secret.pdf')
    ->burnAfterReading()
    ->generate();

// Method 2: Auto-detected (if configured)
$link = ShareLink::create('/one-time-secret.pdf')
    ->maxClicks(1)  // Treated as burn-after-reading
    ->generate();
```

### Configuration
```php
// config/sharelink.php
'burn' => [
    'enabled' => true,
    'auto_max_clicks' => true,    // Treat maxClicks(1) as burn
    'strategy' => 'revoke',       // 'revoke' or 'delete'
    'flag_key' => 'burn_after_reading',
],
```

### Strategies
- **`revoke`** (default): Sets `revoked_at`, preserves audit trail
- **`delete`**: Completely removes from database

## Token Security

### Cryptographically Secure Tokens
Tokens are generated using Laravel's secure random string generator:

```php
// 32 characters, cryptographically secure
$token = \Illuminate\Support\Str::random(32);
```

### Token Entropy
- 32 characters from base62 alphabet (a-z, A-Z, 0-9)
- ~190 bits of entropy
- Practically immune to brute force attacks

### No Token Prediction
Tokens are completely random and cannot be predicted or enumerated.

## Audit Trail

### Access Logging
All access attempts are tracked:

```php
// Automatically recorded on access
$link->first_access_at;  // First successful access
$link->last_access_at;   // Most recent access
$link->last_ip;          // IP of last access
$link->click_count;      // Total successful accesses
```

### Event Logging
Security events are logged without PII:

```php
// Logged events (configurable)
ShareLinkCreated::class;   // Link creation
ShareLinkAccessed::class;  // Successful access
ShareLinkRevoked::class;   // Manual revocation
ShareLinkExpired::class;   // Expiration reached
```

## Privacy Protection

### No PII in Logs
Error responses and logs avoid exposing sensitive information:

```php
// ❌ Never logged
- Passwords (plain or hashed)
- Token values
- File contents
- User IP addresses (in error logs)

// ✅ Safe to log
- Generic error codes
- Timestamp of events
- Resource types (not paths)
```

### Error Response Design
Standardized error responses prevent information leakage:

```json
{
    "status": 410,
    "code": "sharelink.invalid",
    "title": "Share link is no longer valid",
    "detail": "The link is expired or revoked."
}
```

## Production Deployment

### HTTPS Only
Always use HTTPS in production:

```nginx
# Nginx - Redirect HTTP to HTTPS
server {
    listen 80;
    return 301 https://$server_name$request_uri;
}
```

### Secure Headers
Add security headers:

```php
// Middleware or web server config
'headers' => [
    'X-Content-Type-Options' => 'nosniff',
    'X-Frame-Options' => 'DENY',
    'X-XSS-Protection' => '1; mode=block',
    'Referrer-Policy' => 'strict-origin-when-cross-origin',
],
```

### File Storage Security
For sensitive files:

```php
// Use private disk
$link = ShareLink::create('private:sensitive/document.pdf');

// Or absolute path outside web root
$link = ShareLink::create('/var/app/private/document.pdf');
```

### Database Security
- Use dedicated database user with minimal privileges
- Enable query logging for audit
- Regular backups with encryption

### Environment Variables
Secure sensitive configuration:

```bash
# .env - Use strong, unique values
APP_KEY=base64:strong-random-key-here
DB_PASSWORD=strong-database-password

# Don't commit .env to version control
echo ".env" >> .gitignore
```

## Security Checklist

### ✅ Configuration
- [ ] HTTPS enabled in production
- [ ] Strong `APP_KEY` set
- [ ] Database credentials secured
- [ ] File permissions properly set
- [ ] Error reporting disabled in production

### ✅ ShareLink Settings
- [ ] Password throttling enabled
- [ ] Rate limiting configured appropriately
- [ ] IP filtering configured if needed
- [ ] Signed URLs enabled/required as needed
- [ ] Automatic pruning enabled
- [ ] Observability logs enabled

### ✅ Application Security
- [ ] Authentication on management endpoints
- [ ] Authorization gates configured
- [ ] Input validation on metadata
- [ ] File upload restrictions (if applicable)
- [ ] Regular security updates

### ✅ Monitoring
- [ ] Failed access attempts monitored
- [ ] Unusual access patterns detected
- [ ] Regular audit of active links
- [ ] Backup and recovery procedures tested

## Threat Model

### Protected Against
- ✅ Token brute force attacks (entropy + rate limiting)
- ✅ Password brute force attacks (throttling)
- ✅ URL tampering (signed URLs)
- ✅ Information disclosure (standardized errors)
- ✅ Unauthorized access (expiration + revocation)
- ✅ Link abuse (click limits + rate limiting)

### Not Protected Against
- ❌ Compromised application server
- ❌ Database breach (tokens are not encrypted at rest)
- ❌ Social engineering of link recipients
- ❌ Man-in-the-middle attacks (use HTTPS)
- ❌ Client-side token exposure (use short TTL)

> **Next steps:** See [[Events]] for event handling or [[Endpoints]] for HTTP API reference.
