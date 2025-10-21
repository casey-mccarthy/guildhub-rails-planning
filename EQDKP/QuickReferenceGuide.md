# EQdkpPlus Quick Reference Guide
## System Engineering Cheat Sheet

**Last Updated:** October 19, 2025

---

## System At a Glance

```mermaid
mindmap
  root((EQdkpPlus))
    User Management
      Authentication
      Authorization
      Sessions
      Groups
    Member Management
      Characters
      Ranks
      Main/Alt
      Profiles
    DKP System
      Events
      Raids
      Items
      Points
      Adjustments
    Calendar
      Events
      Signups
      Templates
    Content
      Articles
      Categories
      Comments
    Portal
      Modules
      Layouts
      Widgets
    Extensions
      Plugins
      Bridges
      Themes
```

---

## Core Statistics

| Metric | Value |
|--------|-------|
| **Database Tables** | 40+ |
| **Core PHP Classes** | 75+ |
| **Main Entry Point** | index.php |
| **Language** | PHP 5.6+ |
| **Database** | MySQL 5.5+ |
| **Architecture** | Modular Monolith |
| **License** | AGPL v3 |

---

## Key Directory Structure

```
eqdkp-plus/
├── index.php           → Front Controller
├── common.php          → Bootstrap
├── api.php             → API Endpoint
├── admin/              → Admin Interface
├── core/               → Core Classes (75+ files)
│   ├── *.class.php    → Business Logic
│   ├── auth/          → Authentication
│   ├── bridges/       → External Integration
│   ├── cache/         → Cache Handlers
│   ├── data_handler/  → Data Access
│   ├── hooks/         → Hook System
│   └── pageobjects/   → Controllers
├── data/              → User Data
│   ├── cache/         → Cache Files
│   ├── logs/          → Log Files
│   └── uploads/       → Uploaded Files
├── plugins/           → Plugin Directory
├── templates/         → Themes
├── install/           → Installation
│   └── schemas/       → Database Schemas
└── libraries/         → Third-party Libs
```

---

## Database Quick Reference

### Core Tables by Domain

**User & Authentication (7 tables)**
- `users` - User accounts
- `sessions` - Active sessions
- `auth_options` - Available permissions
- `auth_users` - User permissions
- `auth_groups` - Group permissions
- `groups_user` - Group definitions
- `groups_users` - User-group mapping

**Member Management (5 tables)**
- `members` - Character/member data
- `member_user` - User-member linking
- `member_ranks` - Rank definitions
- `member_profilefields` - Profile field definitions
- `member_points` - Point history

**DKP System (11 tables)**
- `events` - Event types
- `raids` - Raid instances
- `raid_attendees` - Attendance records
- `items` - Item awards
- `adjustments` - Point adjustments
- `multidkp` - DKP pools
- `multidkp2event` - Pool-event mapping
- `itempool` - Item pools
- `multidkp2itempool` - Pool-itempool mapping
- `groups_raid` - Raid groups
- `groups_raid_members` - Raid group members

**Calendar (5 tables)**
- `calendars` - Calendar definitions
- `calendar_events` - Events
- `calendar_raid_attendees` - Member signups
- `calendar_raid_guests` - Guest signups
- `calendar_raid_templates` - Templates

**Content (3 tables)**
- `articles` - Articles/news
- `article_categories` - Categories
- `comments` - Comments

**Portal (4 tables)**
- `portal` - Portal modules
- `portal_blocks` - Layout blocks
- `portal_layouts` - Layout definitions
- `links` - Menu links

**System (9 tables)**
- `config` - Configuration
- `plugins` - Installed plugins
- `styles` - Themes/styles
- `logs` - Activity logs
- `cronjobs` - Scheduled tasks
- `notifications` - User notifications
- `notification_types` - Notification types
- `repository` - Extension repository
- `user_profilefields` - User profile fields

---

## Essential Classes

### Core System

| Class | File | Size | Purpose |
|-------|------|------|---------|
| `core` | core.class.php | 60KB | Application kernel |
| `registry` | registry.class.php | 5KB | Service locator |
| `user` | user.class.php | 33KB | User management |
| `acl` | acl.class.php | 18KB | Access control |
| `config` | config.class.php | 10KB | Configuration |

### Business Logic

| Class | File | Size | Purpose |
|-------|------|------|---------|
| `game` | game.class.php | 58KB | Game-specific logic |
| `article` | article.class.php | 54KB | Article management |
| `auth` | auth.class.php | 24KB | Authentication |
| `bridge` | bridge.class.php | 22KB | External integration |
| `form` | form.class.php | 21KB | Form handling |

### Services

| Class | File | Size | Purpose |
|-------|------|------|---------|
| `time` | time.class.php | 28KB | Time handling |
| `portal` | portal.class.php | 18KB | Portal system |
| `comments` | comments.class.php | 24KB | Comment system |
| `notifications` | notifications.class.php | 20KB | Notifications |
| `cronjobs` | cronjobs.class.php | 11KB | Scheduled tasks |

---

## Common Code Patterns

### Database Query
```php
$sql = "SELECT * FROM __users WHERE user_id = ?";
$result = $this->db->query($sql, array($user_id));
```

### Configuration Access
```php
$value = $this->config->get('setting_name');
$this->config->set('setting_name', $value);
```

### Permission Check
```php
if ($this->user->check_auth('permission_name')) {
    // Authorized
}
```

### Template Assignment
```php
$this->tpl->assign_vars(array(
    'VARIABLE' => $value
));
```

### Logging
```php
$this->log_action('tag', 'Description', $id, 'type', $result);
```

### Cache (PDH)
```php
$pdh = registry::register('plus_datahandler');
$data = $pdh->get('module', 'method', array($params));
```

---

## API Quick Reference

### Authentication
```http
X-API-Key: {user_exchange_key}
```

### Get Member
```http
GET /api.php?action=getMember&member_id={id}
```

### Response Format
```json
{
    "status": "success|error",
    "data": {},
    "message": "string"
}
```

---

## Plugin Development Checklist

- [ ] Create plugin directory: `/plugins/my_plugin/`
- [ ] Create main class: `my_plugin_plugin.class.php`
- [ ] Extend `plugin_generic` class
- [ ] Implement `install()` method
- [ ] Define metadata (version, author, etc.)
- [ ] Create `install.sql` for database changes
- [ ] Add language files in `language/`
- [ ] Create templates in `templates/`
- [ ] Implement `hooks()` method if needed
- [ ] Test installation and activation
- [ ] Test uninstallation

### Minimal Plugin Template
```php
<?php
class my_plugin_plugin extends plugin_generic {
    public $version = '1.0.0';
    public $author = 'Your Name';

    public function install($install_data) {
        // Installation logic
    }
}
?>
```

---

## Security Checklist

- [ ] Use prepared statements for all queries
- [ ] Validate all input with `$this->in->get()`
- [ ] Check permissions with `check_auth()`
- [ ] Generate CSRF tokens for forms
- [ ] Validate CSRF on form submission
- [ ] Escape output in templates
- [ ] Hash passwords with `password_hash()`
- [ ] Log security events
- [ ] Implement rate limiting for login
- [ ] Use HTTPS in production

---

## Performance Optimization

### Caching Strategy
1. **Database Queries:** Use PDH for frequently accessed data
2. **Templates:** Template compilation cache
3. **File Cache:** Store serialized data
4. **Indexes:** Ensure all FK columns indexed

### Database Indexes
```sql
-- Critical indexes
CREATE INDEX idx_user_id ON __sessions(session_user_id);
CREATE INDEX idx_member_id ON __items(member_id);
CREATE INDEX idx_event_id ON __raids(event_id);
CREATE INDEX idx_log_tag ON __logs(log_tag);
```

---

## Common Operations Flow

### User Login Flow
```
Request → Front Controller → Routing → Auth
        ↓
Validate Credentials → Create Session → Load Permissions
        ↓
Redirect to Dashboard
```

### Raid Creation Flow
```
Select Event → Set Date → Add Attendees → Set Points
        ↓
Save Raid → Award Points → Update History → Send Notifications
```

### Item Award Flow
```
Select Item → Select Member → Check Points Balance
        ↓
Deduct Points → Record Award → Update Member → Log Transaction
```

---

## State Machine Reference

### User Session States
```
Anonymous → Authenticating → Authenticated → Active
                ↓                             ↓
          FailedAttempt                     Idle → Expired
                ↓                             ↓
              Locked                     LoggingOut
```

### Member States
```
PendingCreation → PendingApproval → Active
                        ↓              ↓
                   Rejected        Inactive → Deleted
```

---

## Troubleshooting Quick Guide

| Issue | Likely Cause | Solution |
|-------|-------------|----------|
| White screen | PHP error | Check `/data/logs/error.log` |
| DB connection error | Wrong credentials | Verify `config.php` |
| Permission denied | File permissions | Set 755/644 |
| Cache issues | Stale cache | Clear `/data/cache/` |
| Session problems | Session config | Check session settings |
| Plugin not loading | Wrong location | Verify `/plugins/` path |

---

## Important File Locations

| Purpose | Location |
|---------|----------|
| **Error Logs** | `/data/logs/error.log` |
| **Cache Files** | `/data/cache/` |
| **Uploaded Files** | `/data/uploads/` |
| **Session Files** | `/data/sessions/` |
| **Backups** | `/data/backups/` |
| **Config** | Stored in `__config` table |
| **Plugins** | `/plugins/` |
| **Templates** | `/templates/` |

---

## Configuration Keys Reference

Common configuration keys:
- `guild_name` - Guild name
- `default_lang` - Default language
- `timezone` - Server timezone
- `date_format` - Date format
- `enable_registration` - Allow registration
- `enable_bridge` - Bridge enabled
- `max_login_attempts` - Login attempt limit
- `session_timeout` - Session lifetime

---

## Language System

### PHP Code
```php
$text = $this->user->lang('language_key');
```

### Template
```html
{L_LANGUAGE_KEY}
```

### Language File
```php
$lang = array(
    'language_key' => 'Translated text'
);
```

---

## Deployment Commands

```bash
# Set permissions
find . -type f -exec chmod 644 {} \;
find . -type d -exec chmod 755 {} \;
chmod 777 data/cache data/logs data/uploads

# Clear cache
rm -rf data/cache/*

# Backup database
mysqldump -u user -p database > backup.sql

# Import database
mysql -u user -p database < backup.sql
```

---

## Useful SQL Queries

### Check User Permissions
```sql
SELECT u.username, ao.auth_value, au.auth_setting
FROM __users u
JOIN __auth_users au ON u.user_id = au.user_id
JOIN __auth_options ao ON au.auth_id = ao.auth_id
WHERE u.user_id = ?;
```

### Get Member DKP
```sql
SELECT m.member_name, mp.current, mp.earned, mp.spent
FROM __members m
JOIN __member_points mp ON m.member_id = mp.member_id
WHERE m.member_id = ?;
```

### Recent Raids
```sql
SELECT r.raid_id, e.event_name, r.raid_date, r.raid_value
FROM __raids r
JOIN __events e ON r.event_id = e.event_id
ORDER BY r.raid_date DESC
LIMIT 10;
```

---

## Extension Points

### Hooks Available
- `user_login` - After login
- `user_logout` - Before logout
- `member_create` - After member creation
- `raid_create` - After raid creation
- `item_award` - After item award
- `points_update` - After points change

### Bridges Available
- phpBB
- vBulletin
- WordPress
- Custom bridge interface

---

## Version Compatibility

| Component | Min Version | Recommended |
|-----------|------------|-------------|
| PHP | 5.6 | 7.4+ |
| MySQL | 5.5 | 5.7/8.0 |
| Apache | 2.2 | 2.4+ |
| Nginx | 1.8 | 1.18+ |

---

## Support Resources

- **Repository:** https://github.com/EQdkpPlus/core
- **Wiki:** https://eqdkpplus.github.io/wiki/
- **Extensions:** https://eqdkpplus.github.io/
- **License:** GNU AGPL v3

---

**Quick Reference Version 1.0 - October 2025**

*For complete details, refer to the full documentation package.*
