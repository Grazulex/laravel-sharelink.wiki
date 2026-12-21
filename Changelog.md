# Changelog

All notable changes to Laravel ShareLink are documented here following [Semantic Versioning](https://semver.org/).

## [v1.10.4] - 2026-12-21
- Internal: development dependency policy maintenance (no change for package users)

## [v1.9.0] - 2026-12-01
- Feature: add default cache and log metrics sinks (#22)

## [v1.7.0] - 2026-11-16
- Feature: add owner notifications for share link events (#21)

## [v1.6.0] - 2026-11-13
- Feature: add separate download counter and max_downloads limit (#19)

## [v1.1.0] - 2025-08-20 - Migration Fix

### Fixed
- **Foreign Key Constraint Issue (#3)**: Fixed migration failure when users table uses non-bigint primary keys (UUIDs, ULIDs, etc.)

### Added
- **Flexible User Tracking Configuration**: New configuration options for user tracking compatibility
  - `user_tracking.enabled`: Enable/disable user tracking entirely (default: false)
  - `user_tracking.user_id_type`: Support for bigint, uuid, ulid ID types
  - `user_tracking.user_table`: Customizable user table name
  - `user_tracking.add_foreign_key`: Control foreign key constraint creation

### Changed
- **User tracking is now disabled by default** for maximum backward compatibility
- Migration now dynamically handles different user ID types
- ShareLink model now conditionally includes user tracking features

### Configuration Examples
```env
# Standard Laravel with bigint IDs
SHARELINK_USER_TRACKING_ENABLED=true
SHARELINK_USER_ID_TYPE=bigint

# UUID-based applications
SHARELINK_USER_TRACKING_ENABLED=true
SHARELINK_USER_ID_TYPE=uuid

# Disable tracking completely (default)
SHARELINK_USER_TRACKING_ENABLED=false
```

### Backward Compatibility
- 100% backward compatible - existing installations continue working unchanged
- No breaking changes to existing APIs or functionality

## [v1.0.0] - 2024-01-05 - Initial Release

### Added
- **Core Models**: ShareLink Eloquent model with comprehensive migration
- **Link Management**: ShareLinkManager service with fluent builder pattern
- **Validation Middleware**: Comprehensive request validation and security checks
- **Web Controller**: HTTP endpoint for secure file/resource access
- **Event System**: Complete event lifecycle (Created, Accessed, Revoked, Expired)
- **CLI Commands**: Artisan commands for link management and maintenance
- **Testing Suite**: Comprehensive test suite with feature and unit tests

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
- **Testing**: Comprehensive test framework coverage
- **Documentation**: Complete README and inline documentation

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

## Version Compatibility

| Laravel ShareLink | Laravel | PHP | Status |
|-------------------|---------|-----|--------|
| v1.1.x | 11.x, 12.x | 8.3+ | Current |
| v1.0.x | 11.x, 12.x | 8.3+ | Maintenance |

## Upgrade Guide

### Upgrading to v1.1.0 from v1.0.x

#### Configuration Changes (Optional)
If you want to enable user tracking, add to your `.env`:

```env
# Enable user tracking
SHARELINK_USER_TRACKING_ENABLED=true
SHARELINK_USER_ID_TYPE=bigint  # or uuid, ulid based on your users table

# Optional: customize user table or foreign key behavior
SHARELINK_USER_TABLE=users
SHARELINK_ADD_FOREIGN_KEY=true
```

#### Migration Compatibility
- **No action required for existing installations** - user tracking is disabled by default
- **Fresh installations** can configure user tracking before running migrations
- **UUID/ULID projects** can now enable user tracking without migration errors

#### Breaking Changes
- None - all changes are backward compatible

## Contributing

We welcome contributions! Please see our [Contributing Guide](https://github.com/Grazulex/laravel-sharelink/blob/main/CONTRIBUTING.md) for details.

### Reporting Issues
- Use GitHub Issues for bug reports and feature requests
- Include Laravel and PHP versions in reports
- Provide minimal reproduction examples when possible

### Security Vulnerabilities
Please report security vulnerabilities privately via GitHub Security Advisories.

## License

Laravel ShareLink is open-source software licensed under the [MIT License](https://github.com/Grazulex/laravel-sharelink/blob/main/LICENSE).

> **Next steps:** See [[Install]] to get started or [[Configuration]] for setup options.
