# Version Compatibility Matrix

This page provides detailed compatibility information for Laravel ShareLink across different versions of Laravel, PHP, and related dependencies.

## Package Compatibility

| Laravel ShareLink | Laravel | PHP | Status | Support Until |
|:-----------------:|:-------:|:---:|:------:|:-------------:|
| **v1.2.x** | 11.x, 12.x | 8.3+ | ✅ **Current** | Dec 2025 |
| **v1.1.x** | 11.x, 12.x | 8.3+ | 🔒 Security Only | Jun 2024 |
| **v1.0.x** | 11.x, 12.x | 8.3+ | ❌ End of Life | Jan 2024 |

## Laravel Framework Support

### Laravel 12.x (LTS - Recommended)
- **ShareLink Support**: v1.1.0+
- **Features**: Full feature compatibility
- **Performance**: Optimized for latest Laravel features
- **Support**: Long-term support until 2027

### Laravel 11.x 
- **ShareLink Support**: v1.0.0+
- **Features**: Full feature compatibility  
- **Performance**: Excellent performance
- **Support**: Until Laravel 12.x adoption

### Laravel 10.x and Earlier
- **ShareLink Support**: ❌ Not supported
- **Reason**: Package requires Laravel 11+ features
- **Alternative**: Use legacy file sharing solutions

## PHP Version Requirements

### PHP 8.3+ (Required)
- **Required Features**:
  - Typed class constants
  - `readonly` class support
  - Enhanced enum capabilities
  - Performance improvements
- **Recommended**: PHP 8.3.0 or higher for optimal performance

### PHP 8.2 and Earlier
- **Support**: ❌ Not supported
- **Reason**: Package uses PHP 8.3+ specific features
- **Migration**: Upgrade to PHP 8.3+ required

## Database Compatibility

### Supported Databases
| Database | Minimum Version | Status | Notes |
|----------|----------------|--------|-------|
| **MySQL** | 8.0 | ✅ Fully Supported | Recommended for production |
| **PostgreSQL** | 13.0 | ✅ Fully Supported | Excellent JSON support |
| **SQLite** | 3.35 | ✅ Supported | Development and testing |
| **MariaDB** | 10.6 | ✅ Supported | MySQL-compatible |
| **SQL Server** | 2019 | ⚠️ Limited Testing | Community support |

### Migration Compatibility
- All migrations use Laravel's schema builder
- Compatible with all Laravel-supported databases
- Foreign key constraints properly handled
- Index optimization for performance

## Web Server Requirements

### Supported Servers
| Server | Version | Status | Notes |
|--------|---------|--------|-------|
| **Apache** | 2.4+ | ✅ Fully Supported | With mod_rewrite |
| **Nginx** | 1.18+ | ✅ Fully Supported | Recommended |
| **Caddy** | 2.0+ | ✅ Supported | Built-in HTTPS |
| **IIS** | 10.0+ | ⚠️ Limited | Windows environments |

### Server Features
- **X-Sendfile Support**: Apache mod_xsendfile
- **X-Accel-Redirect**: Nginx acceleration
- **Range Requests**: HTTP/1.1 partial content
- **HTTPS**: Required for production (signed URLs)

## Dependency Matrix

### Core Dependencies
| Package | Version | Purpose | Status |
|---------|---------|---------|--------|
| `laravel/framework` | 11.x \| 12.x | Core framework | Required |
| `illuminate/support` | 11.x \| 12.x | Helper utilities | Required |
| `illuminate/database` | 11.x \| 12.x | Database ORM | Required |
| `illuminate/http` | 11.x \| 12.x | HTTP handling | Required |

### Development Dependencies
| Package | Version | Purpose | Environment |
|---------|---------|---------|-------------|
| `pestphp/pest` | ^2.0 | Testing framework | Development |
| `laravel/pint` | ^1.0 | Code formatting | Development |
| `phpstan/phpstan` | ^1.9 | Static analysis | Development |
| `rector/rector` | ^0.18 | Code refactoring | Development |

### Optional Dependencies
| Package | Version | Purpose | Notes |
|---------|---------|---------|-------|
| `league/flysystem-*` | ^3.0 | Cloud storage | For S3, etc. |
| `symfony/http-client` | ^6.0 | HTTP requests | For URL resources |
| `predis/predis` | ^2.0 | Redis cache | For rate limiting |

## Feature Support by Version

### Version 1.2.x Features
| Feature | v1.0 | v1.1 | v1.2 | Notes |
|---------|:----:|:----:|:----:|-------|
| **Core Link Management** | ✅ | ✅ | ✅ | Base functionality |
| **Password Protection** | ✅ | ✅ | ✅ | Bcrypt hashing |
| **File Delivery** | ✅ | ✅ | ✅ | Stream and headers |
| **JSON API** | ❌ | ✅ | ✅ | RESTful responses |
| **Management Endpoints** | ❌ | ✅ | ✅ | Revoke/extend |
| **HTTP Range Support** | ❌ | ✅ | ✅ | Partial content |
| **X-Sendfile Support** | ❌ | ✅ | ✅ | Server acceleration |
| **Signed URLs** | ❌ | ❌ | ✅ | Tamper protection |
| **Rate Limiting** | ❌ | ❌ | ✅ | Abuse prevention |
| **IP Filtering** | ❌ | ❌ | ✅ | Access control |
| **Burn After Reading** | ❌ | ❌ | ✅ | One-time access |
| **Password Throttling** | ❌ | ❌ | ✅ | Brute force protection |

## Environment Compatibility

### Production Environments
| Environment | Compatibility | Notes |
|-------------|---------------|-------|
| **AWS** | ✅ Excellent | EC2, ECS, Lambda |
| **Google Cloud** | ✅ Excellent | Compute Engine, Cloud Run |
| **Azure** | ✅ Good | App Service, Container Instances |
| **DigitalOcean** | ✅ Excellent | Droplets, App Platform |
| **Heroku** | ✅ Good | Dyno filesystem limitations |
| **Laravel Forge** | ✅ Excellent | Optimized configuration |
| **Shared Hosting** | ⚠️ Limited | Depends on PHP version |

### Development Environments
| Tool | Compatibility | Notes |
|------|---------------|-------|
| **Laravel Sail** | ✅ Excellent | Docker-based development |
| **Homestead** | ✅ Good | Vagrant-based VM |
| **Valet** | ✅ Excellent | macOS development |
| **XAMPP/WAMP** | ⚠️ Limited | Windows development |
| **Docker** | ✅ Excellent | Custom containers |

## Storage Driver Support

### File Storage
| Driver | Support | Performance | Notes |
|--------|---------|-------------|-------|
| **Local** | ✅ Full | Excellent | Best for single server |
| **S3** | ✅ Full | Good | Requires league/flysystem-aws-s3-v3 |
| **Google Cloud** | ✅ Full | Good | Requires league/flysystem-google-cloud-storage |
| **Azure Blob** | ✅ Full | Good | Requires league/flysystem-azure-blob-storage |
| **FTP/SFTP** | ✅ Basic | Fair | Not recommended for production |

### Cache Drivers
| Driver | Rate Limiting | Performance | Scalability |
|--------|---------------|-------------|-------------|
| **Redis** | ✅ Excellent | Excellent | High |
| **Memcached** | ✅ Good | Good | Medium |
| **Database** | ✅ Fair | Fair | Low |
| **File** | ✅ Poor | Poor | Very Low |

## Security Considerations

### Encryption Requirements
| Feature | Requirement | Version |
|---------|-------------|---------|
| **APP_KEY** | Required | All versions |
| **HTTPS** | Recommended | All versions |
| **Signed URLs** | Optional | v1.2+ |
| **Password Hashing** | Automatic | All versions |

### Security Features by Version
| Security Feature | v1.0 | v1.1 | v1.2 |
|------------------|:----:|:----:|:----:|
| Token Generation | ✅ | ✅ | ✅ |
| Password Hashing | ✅ | ✅ | ✅ |
| Access Validation | ✅ | ✅ | ✅ |
| Error Sanitization | ✅ | ✅ | ✅ |
| Rate Limiting | ❌ | ❌ | ✅ |
| IP Filtering | ❌ | ❌ | ✅ |
| Signed URLs | ❌ | ❌ | ✅ |
| Password Throttling | ❌ | ❌ | ✅ |

## Performance Benchmarks

### Typical Performance (per request)
| Operation | Response Time | Memory Usage |
|-----------|---------------|--------------|
| **Link Creation** | < 5ms | < 2MB |
| **File Access (1MB)** | < 50ms | < 10MB |
| **File Access (100MB)** | ~500ms | < 10MB |
| **JSON API Response** | < 10ms | < 5MB |

### Scalability Limits
| Metric | Recommended Limit | Notes |
|--------|-------------------|-------|
| **Concurrent Links** | 1M+ | Database dependent |
| **File Size** | 5GB | Server memory dependent |
| **Requests/Second** | 1000+ | With proper caching |
| **Storage Size** | Unlimited | Driver dependent |

## Migration Paths

### From v1.1 to v1.2
- ✅ Zero-downtime upgrade
- ✅ Backward compatible
- ✅ Optional feature activation
- ⚠️ Config additions recommended

### From v1.0 to v1.2
- ✅ Database compatible
- ✅ API compatible
- ✅ Configuration migration required
- ⚠️ Test new features thoroughly

### From Legacy Solutions
- ❌ No automatic migration
- ⚠️ Custom migration scripts needed
- ✅ Can run alongside existing solutions
- ✅ Gradual replacement strategy recommended

## Testing Compatibility

### Test Framework Support
| Framework | Compatibility | Features |
|-----------|---------------|----------|
| **Pest** | ✅ Native | Recommended testing framework |
| **PHPUnit** | ✅ Full | Standard Laravel testing |
| **Dusk** | ✅ Full | Browser testing support |
| **Mockery** | ✅ Full | Mocking framework |

### CI/CD Compatibility
| Platform | Status | Configuration |
|----------|--------|---------------|
| **GitHub Actions** | ✅ Tested | Laravel workflow |
| **GitLab CI** | ✅ Compatible | Standard PHP setup |
| **Jenkins** | ✅ Compatible | Docker recommended |
| **Travis CI** | ✅ Compatible | Legacy support |

## Getting Help

### Version-Specific Documentation
- **v1.2.x**: Current documentation (this wiki)
- **v1.1.x**: Available in git tags
- **v1.0.x**: End of life - upgrade recommended

### Support Channels
- **GitHub Issues**: Bug reports and feature requests
- **GitHub Discussions**: General questions and community support
- **Security Issues**: Private reporting via email

> **Next steps:** See [[Changelog]] for detailed version history or [[Install]] to get started with the latest version.
