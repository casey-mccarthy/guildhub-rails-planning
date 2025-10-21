# Technical Specifications
## EQdkpPlus - Guild Management System

**Version:** 1.0
**Date:** October 19, 2025
**Technology Stack:** PHP, MySQL, JavaScript

---

## Table of Contents
1. [Technical Overview](#technical-overview)
2. [Directory Structure](#directory-structure)
3. [Core Classes](#core-classes)
4. [Database Specifications](#database-specifications)
5. [API Specifications](#api-specifications)
6. [Plugin Development](#plugin-development)
7. [Security Specifications](#security-specifications)
8. [Performance Specifications](#performance-specifications)

---

## Technical Overview

### Technology Stack

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| **Backend Language** | PHP | 5.6+ (7.x+ recommended) | Server-side logic |
| **Database** | MySQL | 5.5+ | Data persistence |
| **Frontend** | HTML5, CSS3, JavaScript | ES5+ | User interface |
| **JavaScript Library** | jQuery | - | DOM manipulation |
| **Template Engine** | Custom | - | View rendering |
| **Web Server** | Apache/Nginx | - | HTTP server |
| **Character Encoding** | UTF-8 | - | Text encoding |

### System Requirements

#### Minimum Requirements
- **PHP**: 5.6 or higher
- **MySQL**: 5.5 or higher
- **PHP Memory**: 256MB minimum
- **Disk Space**: 500MB minimum
- **Web Server**: Apache 2.2+ or Nginx 1.8+

#### Recommended Requirements
- **PHP**: 7.4 or higher
- **MySQL**: 5.7 or 8.0
- **PHP Memory**: 512MB or higher
- **Disk Space**: 2GB for data and backups
- **Web Server**: Apache 2.4+ or Nginx 1.18+

#### PHP Extensions Required
- mysqli or PDO_MySQL
- gd (for image manipulation)
- mbstring (for multi-byte string handling)
- json
- session
- zip (for backup/restore)
- curl (for external API calls)

---

## Directory Structure

### Root Directory Layout

```
eqdkp-plus/
├── admin/                      # Administrative interface
│   ├── manage_*.php           # Management pages
│   └── admin_index.class.php  # Admin dashboard
├── core/                       # Core application classes
│   ├── *.class.php            # Core classes
│   ├── auth/                  # Authentication modules
│   ├── bridges/               # Forum/CMS bridges
│   ├── cache/                 # Cache handlers
│   ├── cronjobs/              # Scheduled tasks
│   ├── data_handler/          # Data access handlers
│   ├── exchange/              # API exchange modules
│   ├── file_handler/          # File management
│   ├── hooks/                 # Hook system
│   ├── html/                  # HTML generation helpers
│   ├── messenger/             # Messaging system
│   ├── notifications/         # Notification handlers
│   └── pageobjects/           # Page controllers
├── data/                       # User-generated data
│   ├── cache/                 # Cached files
│   ├── logs/                  # Log files
│   ├── sessions/              # Session data
│   └── uploads/               # Uploaded files
├── games/                      # Game-specific modules
├── images/                     # Static images
├── infotooltip/               # Item tooltip system
├── install/                    # Installation scripts
│   └── schemas/               # Database schemas
├── language/                   # Language files
├── libraries/                  # Third-party libraries
├── maintenance/               # Maintenance tools
├── plugins/                   # Plugin directory
├── portal/                    # Portal widget system
├── templates/                 # Template files
│   ├── base_template/         # Base template
│   ├── eqdkp_modern/          # Modern theme
│   └── eqdkp_clean/           # Clean theme
├── tests/                     # Unit tests
├── api.php                    # API endpoint
├── common.php                 # Bootstrap file
├── cronjob.php                # Cron job runner
├── email.php                  # Email handler
├── exchange.php               # Exchange API
├── index.php                  # Front controller
└── README.md                  # Documentation
```

### Key Files

| File | Purpose |
|------|---------|
| `index.php` | Front controller - main entry point |
| `common.php` | Bootstrap - initializes core system |
| `api.php` | API endpoint for external access |
| `cronjob.php` | Cron job execution endpoint |
| `exchange.php` | Data exchange API |
| `email.php` | Email processing script |

---

## Core Classes

### Core System Classes

#### Core Class (`core/core.class.php`)

The central application kernel that initializes all core services.

```php
/**
 * Core Application Class
 * Singleton pattern implementation
 */
class core {
    protected $db;              // Database connection
    protected $config;          // Configuration manager
    protected $user;            // Current user
    protected $time;            // Time handler
    protected $env;             // Environment info

    public function __construct();
    public function init();
    public function get_db();
    public function get_user();
    public function get_config();
}
```

**Key Methods:**
- `__construct()`: Initializes core components
- `init()`: Bootstraps the application
- `get_db()`: Returns database connection
- `get_user()`: Returns current user object

**Location:** `/core/core.class.php` (60,889 bytes)

---

#### Registry Class (`core/registry.class.php`)

Service locator pattern for centralized service access.

```php
/**
 * Registry - Service Locator
 */
class registry {
    protected static $instances = array();

    public static function register($name, $object);
    public static function retrieve($name);
    public static function exists($name);
    public static function delete($name);
}
```

**Key Methods:**
- `register($name, $object)`: Register a service
- `retrieve($name)`: Get a registered service
- `exists($name)`: Check if service exists

**Location:** `/core/registry.class.php` (5,391 bytes)

---

#### User Class (`core/user.class.php`)

Manages user authentication, authorization, and session.

```php
/**
 * User Management Class
 */
class user {
    public $id;                 // User ID
    public $data;               // User data array

    public function login($username, $password, $autologin);
    public function check_auth($auth, $compat_mode);
    public function is_signedin();
    public function logout();
    public function get($key);
    public function set_lang($lang_code);
}
```

**Key Properties:**
- `$id`: Current user ID
- `$data`: Array of user information
- `$style`: User's selected style

**Key Methods:**
- `login()`: Authenticate user
- `check_auth()`: Verify permissions
- `is_signedin()`: Check if logged in
- `logout()`: End session

**Location:** `/core/user.class.php` (33,786 bytes)

---

#### ACL Class (`core/acl.class.php`)

Access Control List for permission management.

```php
/**
 * Access Control List
 */
class acl {
    protected $permissions = array();

    public function get_user_permissions($user_id);
    public function get_group_permissions($group_id);
    public function check_permission($user_id, $auth_id);
    public function set_permission($user_id, $auth_id, $value);
}
```

**Location:** `/core/acl.class.php` (18,200 bytes)

---

### Business Logic Classes

#### Member Class

Manages guild member/character information.

**Location:** `/core/members.class.php` (estimated based on typical structure)

**Key Operations:**
- Member CRUD operations
- Main/alt character linking
- Profile field management
- Point tracking

---

#### Game Class (`core/game.class.php`)

Game-specific configurations and data handling.

**Key Features:**
- Multi-game support
- Class/race definitions
- Game-specific profile fields
- Item data structures

**Location:** `/core/game.class.php` (58,332 bytes)

---

#### Article Class (`core/article.class.php`)

Content management for news articles.

**Key Features:**
- Rich text content
- Category management
- Comments integration
- Publishing workflow
- Tagging and search

**Location:** `/core/article.class.php` (54,133 bytes)

---

#### Portal Class (`core/portal.class.php`)

Portal module and layout management.

**Key Features:**
- Widget/module system
- Layout templates
- Dynamic content blocks
- Permission-based visibility

**Location:** `/core/portal.class.php` (17,918 bytes)

---

### Utility Classes

#### Time Class (`core/time.class.php`)

Timezone-aware time handling.

**Features:**
- Timezone conversions
- Date formatting
- Localized timestamps

**Location:** `/core/time.class.php` (28,433 bytes)

---

#### Form Class (`core/form.class.php`)

HTML form generation and validation.

**Features:**
- Form builder
- Input validation
- CSRF protection
- Custom validators

**Location:** `/core/form.class.php` (20,875 bytes)

---

#### Input Class (`core/input.class.php`)

Input sanitization and validation.

**Features:**
- Type validation
- XSS prevention
- SQL injection prevention
- File upload validation

**Location:** `/core/input.class.php` (7,614 bytes)

---

## Database Specifications

### Table Prefix System

EQdkpPlus uses a configurable table prefix (default: `__`) to support multiple installations in one database.

**Pattern:** `{prefix}table_name`
**Example:** `eqdkp_users`, `guild_members`

### Connection Management

```php
/**
 * Database Connection Configuration
 */
$db_config = array(
    'host'     => 'localhost',
    'port'     => 3306,
    'name'     => 'database_name',
    'user'     => 'db_user',
    'password' => 'db_password',
    'prefix'   => 'eqdkp_',
    'charset'  => 'utf8'
);
```

### Query Patterns

#### Select Query
```php
$sql = "SELECT * FROM __users WHERE user_id = ?";
$result = $this->db->query($sql, array($user_id));
```

#### Insert Query
```php
$sql = "INSERT INTO __members SET
    member_name = ?,
    member_rank_id = ?,
    member_status = ?";
$this->db->query($sql, array($name, $rank_id, $status));
$member_id = $this->db->insert_id();
```

#### Update Query
```php
$sql = "UPDATE __raids SET
    raid_note = ?,
    raid_updated_by = ?
    WHERE raid_id = ?";
$this->db->query($sql, array($note, $username, $raid_id));
```

### Prepared Statements

All database queries use prepared statements with parameter binding for security.

---

## API Specifications

### API Endpoint Structure

**Base URL:** `https://yourdomain.com/api.php`

### Authentication

```
Method: Exchange Key
Header: X-API-Key: {exchange_key}
```

Each user has an `exchange_key` field for API authentication.

### API Response Format

```json
{
    "status": "success|error",
    "data": {
        // Response data
    },
    "message": "Human-readable message",
    "timestamp": 1634567890
}
```

### Common API Operations

#### Get Member Information
```http
GET /api.php?action=getMember&member_id={id}
X-API-Key: {exchange_key}
```

**Response:**
```json
{
    "status": "success",
    "data": {
        "member_id": 123,
        "member_name": "CharName",
        "member_rank": "Member",
        "points": {
            "current": 1500.00,
            "earned": 3000.00,
            "spent": 1500.00
        }
    }
}
```

#### Get Raid List
```http
GET /api.php?action=getRaids&start_date={timestamp}&end_date={timestamp}
X-API-Key: {exchange_key}
```

---

## Plugin Development

### Plugin Structure

```
plugins/my_plugin/
├── my_plugin_plugin.class.php   # Main plugin class
├── language/                     # Language files
│   └── english.php
├── templates/                    # Plugin templates
│   └── base_template/
│       └── my_view.html
├── install/                      # Installation
│   ├── install.sql              # Database schema
│   └── config.php               # Default config
└── icon.png                      # Plugin icon
```

### Plugin Base Class

```php
/**
 * Plugin Base Class
 * Location: core/plugin_generic.class.php
 */
class plugin_generic {
    public $version = '1.0.0';
    public $build = '1';

    // Plugin metadata
    public function __get_pre_install_info();

    // Installation
    public function install($install_data);

    // Execution
    public function pre_execute();
    public function execute();

    // Hooks
    public function hooks();
}
```

### Creating a Plugin

**Step 1: Create Plugin Class**

```php
<?php
if (!defined('EQDKP_INC')) {
    die('Do not access this file directly.');
}

class my_plugin_plugin extends plugin_generic {
    public $version    = '1.0.0';
    public $author     = 'Your Name';
    public $description = 'Plugin description';

    public function __construct() {
        parent::__construct();
    }

    public function install($install_data) {
        // Installation logic
        // Create tables, insert data
    }

    public function hooks() {
        return array(
            'some_event' => 'handle_event'
        );
    }

    public function handle_event($params) {
        // Event handler logic
    }
}
?>
```

**Step 2: Register Plugin**

The plugin is automatically discovered when placed in `/plugins/` directory.

**Step 3: Install via Admin Panel**

Navigate to: Admin → Manage Extensions → Install Plugin

---

### Hook System

#### Available Hooks

| Hook Name | When Triggered | Parameters |
|-----------|---------------|------------|
| `user_login` | After successful login | `$user_id` |
| `user_logout` | Before logout | `$user_id` |
| `member_create` | After member creation | `$member_id` |
| `raid_create` | After raid creation | `$raid_id` |
| `item_award` | After item awarded | `$item_id, $member_id` |
| `points_update` | After points change | `$member_id, $value` |
| `article_publish` | After article published | `$article_id` |

#### Registering Hooks

```php
public function hooks() {
    return array(
        'raid_create' => 'on_raid_create',
        'item_award'  => 'on_item_award'
    );
}

public function on_raid_create($raid_id) {
    // Custom logic when raid is created
    $this->log("Raid $raid_id created");
}
```

---

## Security Specifications

### Password Hashing

```php
/**
 * Password hashing uses bcrypt
 */
$hashed = password_hash($password, PASSWORD_BCRYPT);
$valid = password_verify($password, $hashed);
```

### Input Validation

```php
/**
 * Input validation example
 */
$username = $this->in->get('username', '');
$email = $this->in->get('email', 'email');
$user_id = $this->in->get('id', 0);

// Type validation
if (!$this->in->exists('id')) {
    // Handle missing parameter
}
```

**Validation Types:**
- `''` - String
- `0` - Integer
- `email` - Email address
- `url` - URL
- `float` - Floating point
- `date` - Date string
- `bool` - Boolean

### CSRF Protection

```php
/**
 * CSRF token generation
 */
$token = $this->csrf_token();

/**
 * CSRF validation
 */
if (!$this->csrf_validate()) {
    die('CSRF token invalid');
}
```

### XSS Prevention

All output is escaped using template engine:
```html
{USERNAME}           <!-- Auto-escaped -->
{USERNAME_RAW}       <!-- Not escaped - use with caution -->
```

### SQL Injection Prevention

Always use prepared statements:
```php
// CORRECT
$sql = "SELECT * FROM __users WHERE username = ?";
$result = $this->db->query($sql, array($username));

// INCORRECT - Never do this
$sql = "SELECT * FROM __users WHERE username = '$username'";
```

---

## Performance Specifications

### Caching Strategy

#### PDH (Plus Data Handler)

The PDH system provides transparent caching for data access.

```php
/**
 * PDH Usage Example
 */
$pdh = registry::register('plus_datahandler');

// Get member data (cached)
$member_data = $pdh->get('member', 'name', array($member_id));

// Get multiple members
$member_list = $pdh->get('member', 'id_list', array());

// Clear cache
$pdh->clear_cache('member');
```

#### Cache Types

1. **File Cache**: Stores serialized data in `/data/cache/`
2. **Template Cache**: Compiled templates in `/data/cache/templates/`
3. **Query Cache**: MySQL query cache (if enabled)

### Database Optimization

#### Indexes

Critical indexes for performance:
```sql
-- User sessions
CREATE INDEX session_current ON __sessions(session_current);
CREATE INDEX session_user_id ON __sessions(session_user_id);

-- Items
CREATE INDEX member_id ON __items(member_id);
CREATE INDEX itempool_id ON __items(itempool_id);

-- Adjustments
CREATE INDEX member_id ON __adjustments(member_id);
CREATE INDEX event_id ON __adjustments(event_id);

-- Logs
CREATE INDEX user_id ON __logs(user_id);
CREATE INDEX log_tag ON __logs(log_tag);
```

#### Query Optimization Tips

1. **Limit Results**: Always use `LIMIT` for large datasets
2. **Index Foreign Keys**: Ensure all FK columns are indexed
3. **Avoid SELECT ***: Select only needed columns
4. **Use JOINs**: Prefer JOINs over multiple queries
5. **Analyze Queries**: Use `EXPLAIN` to optimize slow queries

---

## File Structure Standards

### Naming Conventions

#### Classes
- **Format:** `lowercase_with_underscores.class.php`
- **Example:** `user_manager.class.php`

#### Functions
- **Format:** `lowercase_with_underscores()`
- **Example:** `get_member_list()`

#### Variables
- **Format:** `lowercase_with_underscores`
- **Example:** `$member_id`, `$raid_data`

#### Constants
- **Format:** `UPPERCASE_WITH_UNDERSCORES`
- **Example:** `EQDKP_VERSION`, `MAX_LOGIN_ATTEMPTS`

### Code Style

```php
<?php
/**
 * Class description
 *
 * @author Your Name
 * @version 1.0.0
 */
class example_class {

    /**
     * Property description
     * @var string
     */
    protected $property;

    /**
     * Constructor
     */
    public function __construct() {
        // Constructor code
    }

    /**
     * Method description
     *
     * @param int $id The ID
     * @return array Result data
     */
    public function get_data($id) {
        // Method code
        return array();
    }
}
?>
```

---

## Configuration Management

### Configuration Storage

Configuration is stored in the `__config` table:

| Column | Type | Description |
|--------|------|-------------|
| `config_name` | VARCHAR(120) | Configuration key |
| `config_plugin` | VARCHAR(40) | Plugin name or 'core' |
| `config_value` | TEXT | Serialized value |

### Accessing Configuration

```php
/**
 * Get configuration value
 */
$value = $this->config->get('setting_name');

/**
 * Set configuration value
 */
$this->config->set('setting_name', $value);

/**
 * Plugin configuration
 */
$value = $this->config->get('my_setting', 'my_plugin');
```

---

## Logging System

### Log Levels

| Level | Flag | Description |
|-------|------|-------------|
| 0 | Critical | System failures |
| 1 | Error | Application errors |
| 2 | Warning | Warnings |
| 3 | Info | Informational |
| 4 | Debug | Debug information |

### Writing Logs

```php
/**
 * Log an action
 */
$this->log_action(
    'action_tag',           // Tag for filtering
    'Description of action', // Human-readable description
    $record_id,             // Related record ID
    $record_type,           // Record type
    $result                 // Success/failure
);
```

### Log Tags

Common log tags:
- `action_user_login`
- `action_member_create`
- `action_raid_create`
- `action_item_award`
- `action_points_update`
- `action_config_change`

---

## Template System

### Template Syntax

```html
<!-- Variable Output -->
{USERNAME}
{L_WELCOME}

<!-- Conditional -->
<!-- IF condition -->
    Content if true
<!-- ELSE -->
    Content if false
<!-- ENDIF -->

<!-- Loops -->
<!-- BEGIN loop_name -->
    {loop_name.VARIABLE}
<!-- END loop_name -->

<!-- Include -->
<!-- INCLUDE template_name.html -->
```

### Template Assignment

```php
/**
 * Assign variables to template
 */
$this->tpl->assign_vars(array(
    'USERNAME'    => $username,
    'MEMBER_NAME' => $member_name,
    'L_WELCOME'   => $this->user->lang('welcome')
));

/**
 * Assign block/loop
 */
$this->tpl->assign_block_vars('members', array(
    'NAME' => $member['name'],
    'RANK' => $member['rank']
));
```

---

## Error Handling

### Error Types

1. **Fatal Errors**: Application crashes
2. **Warnings**: Non-fatal issues
3. **Notices**: Informational messages
4. **Exceptions**: Caught exceptions

### Error Handling Example

```php
try {
    // Risky operation
    $result = $this->process_data($data);
} catch (Exception $e) {
    // Log error
    $this->log_error($e->getMessage());

    // Show user-friendly message
    message_die('An error occurred processing your request');
}
```

---

## Internationalization (i18n)

### Language Files

Location: `/language/{lang_code}/lang_main.php`

```php
<?php
$lang = array(
    'welcome'           => 'Welcome to EQdkpPlus',
    'login_success'     => 'Login successful',
    'error_no_permission' => 'You do not have permission',
);
?>
```

### Using Language Strings

```php
/**
 * In PHP code
 */
$message = $this->user->lang('welcome');

/**
 * In templates
 */
{L_WELCOME}
```

---

## Testing Specifications

### Unit Testing

Test files location: `/tests/`

### Manual Testing Checklist

- [ ] User registration and login
- [ ] Member creation and management
- [ ] Raid creation and attendance
- [ ] Item awards and DKP deduction
- [ ] Article publishing
- [ ] Calendar event signup
- [ ] Plugin installation
- [ ] Permission checking
- [ ] Email notifications

---

## Backup and Restore

### Database Backup

```php
/**
 * Backup class usage
 */
$backup = registry::register('backup');
$backup->create_backup('database');
$file = $backup->get_backup_file();
```

### Backup Storage

Backups stored in: `/data/backups/`

**Naming:** `backup_{timestamp}.sql.gz`

---

## Deployment Checklist

### Pre-Deployment
- [ ] Run database migrations
- [ ] Clear cache
- [ ] Test on staging environment
- [ ] Backup current installation
- [ ] Check PHP version compatibility
- [ ] Verify file permissions

### Deployment
- [ ] Upload files via FTP/SFTP
- [ ] Run installer or update script
- [ ] Verify database connection
- [ ] Test critical functionality

### Post-Deployment
- [ ] Clear browser cache
- [ ] Test user login
- [ ] Verify permissions
- [ ] Check error logs
- [ ] Enable maintenance mode if needed

---

## Troubleshooting

### Common Issues

#### White Screen of Death
**Cause:** PHP error with display_errors off
**Solution:** Check `/data/logs/error.log`

#### Database Connection Error
**Cause:** Incorrect credentials or server down
**Solution:** Verify `config.php` settings

#### Permission Denied
**Cause:** File permissions incorrect
**Solution:** Set directories to 755, files to 644

#### Cache Issues
**Cause:** Stale cache files
**Solution:** Clear `/data/cache/` directory

---

**Document Control**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-10-19 | System Analysis | Initial technical specifications |
