# Migration Issues & Solutions

This page documents known migration issues and their solutions for Laravel ShareLink.

## Issue #3: Foreign Key Constraint Incompatibility (Fixed in v1.1.0)

### Problem Description

The original migration failed when the `users` table used non-bigint primary keys (UUIDs, ULIDs, etc.) due to incompatible foreign key constraint:

```sql
SQLSTATE[HY000]: General error: 3780 Referencing column 'created_by' and referenced column 'id' 
in foreign key constraint 'share_links_created_by_foreign' are incompatible.
```

This occurred because the migration assumed all Laravel applications use `bigint unsigned` user IDs, but many modern applications use UUIDs or ULIDs.

### Root Cause

The problematic migration code was:
```php
$table->foreignId('created_by')->nullable()->constrained('users')->nullOnDelete();
```

This line:
- Always created a `bigint unsigned` column
- Attempted to reference the `users.id` column regardless of its actual type
- Failed when `users.id` was `char(36)` (UUID) or `char(26)` (ULID)

### Solution (v1.1.0)

The solution implements a **flexible user tracking system** that can be:

1. **Completely disabled** (default for backward compatibility)
2. **Configured for different ID types** (bigint, uuid, ulid)
3. **Customized for different table names**

#### Configuration Options

```php
// config/sharelink.php
'user_tracking' => [
    'enabled' => env('SHARELINK_USER_TRACKING_ENABLED', false),
    'user_id_type' => env('SHARELINK_USER_ID_TYPE', 'bigint'),
    'user_table' => env('SHARELINK_USER_TABLE', 'users'),
    'add_foreign_key' => env('SHARELINK_ADD_FOREIGN_KEY', true),
],
```

#### Usage Examples

**Standard Laravel with bigint IDs:**
```env
SHARELINK_USER_TRACKING_ENABLED=true
SHARELINK_USER_ID_TYPE=bigint
```

**UUID-based applications:**
```env
SHARELINK_USER_TRACKING_ENABLED=true
SHARELINK_USER_ID_TYPE=uuid
SHARELINK_ADD_FOREIGN_KEY=false  # Optional: disable FK if needed
```

**ULID-based applications:**
```env
SHARELINK_USER_TRACKING_ENABLED=true
SHARELINK_USER_ID_TYPE=ulid
```

**Disable tracking completely (default):**
```env
SHARELINK_USER_TRACKING_ENABLED=false
```

### Migration Behavior

- **When disabled**: No `created_by` column is created
- **When enabled with bigint**: Creates `foreignId` with proper constraint
- **When enabled with uuid**: Creates `char(36)` column with optional FK
- **When enabled with ulid**: Creates `char(26)` column with optional FK

### Model Adaptations

The `ShareLink` model now:

1. **Dynamically includes `created_by`** in fillable attributes only when tracking is enabled
2. **Provides conditional relationship**: `createdBy()` returns `null` when tracking is disabled
3. **Maintains backward compatibility**: Existing installations work unchanged

### Backward Compatibility

✅ **100% backward compatible**:
- Existing installations without user tracking continue working unchanged
- No breaking changes to existing APIs
- The `created_by` column is only created when explicitly enabled

### Migration Recovery

If you encountered this error:

#### For Fresh Installations
1. Configure user tracking before running migrations:
   ```env
   SHARELINK_USER_TRACKING_ENABLED=true
   SHARELINK_USER_ID_TYPE=uuid  # or your actual user ID type
   ```
2. Run migrations normally:
   ```bash
   php artisan migrate
   ```

#### For Failed Migrations
1. Rollback the failed migration:
   ```bash
   php artisan migrate:rollback
   ```
2. Configure user tracking appropriately
3. Re-run migrations:
   ```bash
   php artisan migrate
   ```

#### For Production Systems
If you want to keep existing installations working without user tracking:
```env
SHARELINK_USER_TRACKING_ENABLED=false
```

No database changes are required - the package will work exactly as before.

### Credits

- **Issue reported by**: [@UnrulyNatives](https://github.com/UnrulyNatives)
- **Fixed in**: v1.1.0 (2025-08-20)
- **GitHub Issue**: [#3](https://github.com/Grazulex/laravel-sharelink/issues/3)

## General Migration Tips

### Before Running Migrations

1. **Always backup your database** before running package migrations
2. **Review the migration files** to understand what will be created
3. **Check compatibility** with your existing user system
4. **Test in a development environment** first

### Troubleshooting

If you encounter migration issues:

1. **Check Laravel logs** for detailed error messages
2. **Verify database permissions** for the migration user
3. **Ensure table names don't conflict** with existing tables
4. **Check for naming collisions** with columns or indexes

### Getting Help

If you encounter migration issues not covered here:

1. Check the [GitHub Issues](https://github.com/Grazulex/laravel-sharelink/issues)
2. Create a new issue with:
   - Laravel version
   - Database type and version
   - User ID type in your application
   - Complete error message
   - Migration configuration used

> **Next steps:** See [[Install]] for installation instructions or [[Configuration]] for setup options.
