# Changelog

All notable changes to Laravel ShareLink are documented here following [Semantic Versioning](https://semver.org/).

## [v1.2.0] - 2024-01-14 - Security & Limits Enhancement

### Added
- **Signed URLs**: Optional Laravel signed route support with helper methods and middleware validation
- **Rate Limiting**: Per-token + IP rate limiting with configurable thresholds and decay periods
- **Password Throttling**: Brute force protection with configurable attempt limits and lockout periods
- **IP Access Control**: Global and per-link IP allow/deny lists supporting IPv4/IPv6 CIDR notation
- **Burn After Reading**: Automatic link destruction after first access with configurable strategies
- **Scheduled Pruning**: Automatic scheduler integration for `sharelink:prune` command
- **Enhanced CLI**: Extended commands with batch operations and filtering options

### Security
- Added cryptographic signature validation for tamper-proof URLs
- Implemented comprehensive IP filtering with subnet support
- Added password attempt rate limiting to prevent brute force attacks
- Enhanced audit trail with detailed access logging

### Configuration
- New `signed` configuration section for URL signing
- Extended `limits` configuration for rate limiting and IP filtering
- New `burn` configuration for burn-after-reading behavior
- Added scheduler configuration options

### Dependencies
- Maintained Laravel 11.x and 12.x compatibility
- Updated minimum PHP requirement verification
- Enhanced testing coverage for security features

## [v1.1.0] - 2024-01-10 - Delivery & API Polish

### Added
- **Storage Streaming**: Efficient file delivery with proper HTTP headers and Content-Length
- **HTTP Range Support**: Partial content delivery for large files and media streaming
- **X-Sendfile Support**: High-performance file delivery via X-Sendfile and X-Accel-Redirect headers
- **JSON API Resources**: Comprehensive JSON API with ShareLinkResource transformation
- **Content Negotiation**: Smart response format based on Accept headers (file vs JSON)
- **Management Endpoints**: RESTful endpoints for link revocation and expiration extension

### Enhanced
- Improved file delivery performance with streaming
- Better error handling with standardized JSON responses
- Enhanced middleware pipeline with comprehensive validation
- Expanded test coverage for file delivery scenarios

### API Changes
- Added `POST /share/{token}/revoke` management endpoint
- Added `POST /share/{token}/extend` management endpoint  
- Enhanced `GET /share/{token}` with JSON response option
- Standardized error response format across all endpoints

### Configuration
- New `management` configuration section for admin endpoints
- Enhanced `delivery` configuration for file serving options
- Added middleware configuration options

## [v1.0.0] - 2024-01-05 - Initial Release (MVP)

### Added
- **Core Models**: ShareLink Eloquent model with comprehensive migration
- **Link Management**: ShareLinkManager service with fluent builder pattern
- **Validation Middleware**: Comprehensive request validation and security checks
- **Web Controller**: HTTP endpoint for secure file/resource access
- **Event System**: Complete event lifecycle (Created, Accessed, Revoked, Expired)
- **CLI Commands**: Artisan commands for link management and maintenance
- **Testing Suite**: Comprehensive Pest test suite with feature and unit tests

### Features
- Secure token generation with high entropy (32 characters, base62)
- Flexible resource support (files, storage disks, URLs, callbacks)
- Password protection with automatic bcrypt hashing
- Expiration handling with automatic cleanup
- Click limits and usage tracking
- Custom metadata support for extended functionality
- Comprehensive audit trail with access logging

### Developer Experience
- **Code Quality**: PHPStan Level 9 static analysis
- **Code Style**: Laravel Pint formatting with PSR-12 compliance
- **Refactoring**: Rector integration for automated code improvements
- **Testing**: Pest framework with extensive coverage
- **Documentation**: Comprehensive README and inline documentation

### Architecture
- Service-oriented design with dependency injection
- Event-driven architecture for extensibility
- Middleware-based security pipeline
- Resource pattern for flexible content delivery
- Builder pattern for fluent API design

### Security
- Cryptographically secure token generation
- Automatic password hashing and verification
- Request validation and sanitization
- Error response standardization to prevent information leakage
- Time-based expiration with precise validation

### Configuration
- Flexible route configuration (prefix, middleware, naming)
- Storage disk configuration for file resources
- Security settings for password and access control
- Pruning configuration for automatic cleanup
- Event configuration for audit and monitoring

## Version Compatibility Matrix

| Laravel ShareLink | Laravel | PHP | Status |
|-------------------|---------|-----|--------|
| v1.2.x | 11.x, 12.x | 8.3+ | Current |
| v1.1.x | 11.x, 12.x | 8.3+ | Security fixes only |
| v1.0.x | 11.x, 12.x | 8.3+ | End of life |

## Upgrade Guides

### Upgrading to v1.2.0 from v1.1.x

#### Configuration Changes
Add new configuration sections to your published config:

```php
// config/sharelink.php

// Add signed URL configuration
'signed' => [
    'enabled' => env('SHARELINK_SIGNED_ENABLED', true),
    'required' => env('SHARELINK_SIGNED_REQUIRED', false),
    'ttl' => env('SHARELINK_SIGNED_TTL', 15),
],

// Add limits configuration
'limits' => [
    'rate' => [
        'enabled' => env('SHARELINK_RATE_LIMIT_ENABLED', true),
        'max' => env('SHARELINK_RATE_LIMIT_MAX', 60),
        'decay' => env('SHARELINK_RATE_LIMIT_DECAY', 60),
    ],
    'password' => [
        'enabled' => env('SHARELINK_PASSWORD_THROTTLE_ENABLED', true),
        'max' => env('SHARELINK_PASSWORD_THROTTLE_MAX', 5),
        'decay' => env('SHARELINK_PASSWORD_THROTTLE_DECAY', 600),
    ],
    'ip' => [
        'allow' => [],
        'deny' => [],
    ],
],

// Add burn after reading configuration
'burn' => [
    'enabled' => env('SHARELINK_BURN_ENABLED', true),
    'auto_max_clicks' => env('SHARELINK_BURN_AUTO_MAX_CLICKS', true),
    'strategy' => env('SHARELINK_BURN_STRATEGY', 'revoke'),
    'flag_key' => 'burn_after_reading',
],
```

#### Environment Variables
Add recommended environment variables:

```bash
# .env
SHARELINK_SIGNED_ENABLED=true
SHARELINK_RATE_LIMIT_ENABLED=true
SHARELINK_PASSWORD_THROTTLE_ENABLED=true
SHARELINK_BURN_ENABLED=true
```

#### Breaking Changes
- None - all changes are backward compatible

### Upgrading to v1.1.0 from v1.0.x

#### Configuration Changes
Add management endpoints configuration:

```php
// config/sharelink.php
'management' => [
    'enabled' => env('SHARELINK_MANAGEMENT_ENABLED', false),
    'middleware' => ['auth'],
],
```

#### New Features Available
- Management endpoints require explicit enabling for security
- JSON API responses available via Accept header
- Enhanced file delivery with streaming and range support

## Contributing

We welcome contributions! Please see our [Contributing Guide](https://github.com/Grazulex/laravel-sharelink/blob/main/CONTRIBUTING.md) for details.

### Reporting Issues
- Use GitHub Issues for bug reports and feature requests
- Include Laravel and PHP versions in reports
- Provide minimal reproduction examples when possible

### Security Vulnerabilities
Please report security vulnerabilities privately to [security@example.com](mailto:security@example.com).

## License

Laravel ShareLink is open-source software licensed under the [MIT License](https://github.com/Grazulex/laravel-sharelink/blob/main/LICENSE).

> **Next steps:** See [[Version Matrix]] for detailed compatibility information or [[Install]] to get started.
