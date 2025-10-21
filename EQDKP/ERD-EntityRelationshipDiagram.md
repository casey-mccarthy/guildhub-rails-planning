# Entity Relationship Diagram (ERD)
## EQdkpPlus - Guild Management System Database

**Version:** 1.0
**Date:** October 19, 2025
**Database:** MySQL 5.5+

---

## Table of Contents
1. [Overview](#overview)
2. [Complete ERD](#complete-erd)
3. [Domain-Specific ERDs](#domain-specific-erds)
4. [Table Definitions](#table-definitions)
5. [Relationships](#relationships)

---

## Overview

The EQdkpPlus database is organized into several functional domains:
- **User & Authentication**: User accounts, permissions, sessions
- **Member Management**: Characters, ranks, profiles
- **DKP System**: Events, raids, items, adjustments, points
- **Calendar**: Events, calendars, signups
- **Content**: Articles, categories, comments
- **Portal**: Layouts, modules, blocks
- **System**: Configuration, plugins, logs, notifications

---

## Complete ERD

### Core System Overview

```mermaid
erDiagram
    %% User & Authentication Domain
    users ||--o{ auth_users : has
    users ||--o{ groups_users : belongs_to
    users ||--o{ member_user : links
    users ||--o{ sessions : has
    users ||--o{ notifications : receives

    groups_user ||--o{ groups_users : contains
    groups_user ||--o{ auth_groups : has

    auth_options ||--o{ auth_users : grants
    auth_options ||--o{ auth_groups : grants

    %% Member Domain
    members ||--o{ member_user : linked_by
    members ||--|| member_ranks : has_rank
    members ||--o{ members : has_alts
    members ||--o{ member_points : tracks

    %% DKP Domain
    members ||--o{ adjustments : receives
    members ||--o{ items : receives
    members ||--o{ raid_attendees : attends

    raids ||--o{ raid_attendees : has
    raids ||--|| events : based_on
    raids ||--o{ items : awards

    events ||--o{ adjustments : generates
    events ||--o{ multidkp2event : linked_to

    multidkp ||--o{ multidkp2event : contains
    multidkp ||--o{ multidkp2itempool : uses
    multidkp ||--o{ member_points : tracks

    itempool ||--o{ multidkp2itempool : used_by
    itempool ||--o{ items : categorizes

    %% Calendar Domain
    calendars ||--o{ calendar_events : contains
    calendar_events ||--o{ calendar_raid_attendees : has
    calendar_events ||--o{ calendar_raid_guests : has

    members ||--o{ calendar_raid_attendees : signs_up

    %% Content Domain
    articles ||--|| article_categories : in_category
    articles ||--|| users : authored_by
    articles ||--o{ comments : has

    article_categories ||--o{ article_categories : has_parent

    comments ||--|| users : written_by

    %% Portal Domain
    portal_layouts ||--o{ portal_blocks : defines
    portal ||--o{ portal_blocks : assigned_to
```

---

## Domain-Specific ERDs

### 1. User & Authentication Domain

```mermaid
erDiagram
    users {
        INT user_id PK
        VARCHAR username UK
        VARCHAR user_password
        VARCHAR user_email
        VARCHAR user_login_key
        INT user_lastvisit
        INT user_registered
        TINYINT user_active
        TEXT custom_fields
        TEXT plugin_settings
        TEXT privacy_settings
        VARCHAR exchange_key
        TEXT notifications
        TINYINT awaymode_enabled
        INT awaymode_startdate
        INT awaymode_enddate
    }

    sessions {
        VARCHAR session_id PK
        INT session_user_id FK
        INT session_last_visit
        INT session_start
        INT session_current
        VARCHAR session_ip
        TEXT session_browser
        VARCHAR session_key
        INT session_failed_logins
        MEDIUMTEXT session_vars
    }

    auth_options {
        INT auth_id PK
        VARCHAR auth_value UK
        ENUM auth_default
    }

    auth_users {
        INT user_id FK
        INT auth_id FK
        ENUM auth_setting
    }

    auth_groups {
        INT group_id FK
        INT auth_id FK
        ENUM auth_setting
    }

    groups_user {
        INT groups_user_id PK
        VARCHAR groups_user_name
        VARCHAR groups_user_desc
        TINYINT groups_user_deletable
        TINYINT groups_user_default
        INT groups_user_sortid
    }

    groups_users {
        INT group_id FK
        INT user_id FK
        INT grpleader
    }

    users ||--o{ sessions : has
    users ||--o{ auth_users : has
    groups_user ||--o{ groups_users : contains
    groups_user ||--o{ auth_groups : has
    users ||--o{ groups_users : belongs_to
    auth_options ||--o{ auth_users : grants
    auth_options ||--o{ auth_groups : grants
```

### 2. Member Management Domain

```mermaid
erDiagram
    members {
        INT member_id PK
        VARCHAR member_name
        TINYINT member_status
        INT member_rank_id FK
        INT member_main_id FK
        INT member_creation_date
        VARCHAR picture
        TEXT notes
        TEXT profiledata
        TINYINT require_confirm
        TINYINT defaultrole
        TEXT points
        TEXT points_apa
    }

    member_user {
        INT member_id FK
        INT user_id FK
    }

    member_ranks {
        INT rank_id PK
        VARCHAR rank_name
        TINYINT rank_hide
        VARCHAR rank_prefix
        VARCHAR rank_suffix
        INT rank_sortid
        TINYINT rank_default
        VARCHAR rank_icon
    }

    member_profilefields {
        INT id PK
        VARCHAR name
        VARCHAR type
        VARCHAR category
        VARCHAR lang
        INT size
        INT sort
        TINYINT enabled
        TINYINT custom
        TEXT data
    }

    member_points {
        INT id PK
        INT time
        INT member_id FK
        INT mdkp_id FK
        FLOAT current
        FLOAT earned
        FLOAT spent
        FLOAT adjustments
        TEXT misc
        VARCHAR type
    }

    roles {
        INT c_index PK
        INT role_id
        VARCHAR role_name
        VARCHAR role_classes
        VARCHAR role_icon
    }

    members ||--|| member_ranks : has
    members ||--o{ members : has_alts
    members ||--o{ member_user : linked_by
    users ||--o{ member_user : links
    members ||--o{ member_points : tracks
```

### 3. DKP System Domain

```mermaid
erDiagram
    events {
        INT event_id PK
        VARCHAR event_name
        FLOAT event_value
        VARCHAR event_added_by
        VARCHAR event_updated_by
        VARCHAR event_icon
        INT default_itempool FK
        TINYINT event_show_profile
    }

    raids {
        INT raid_id PK
        INT event_id FK
        INT raid_date
        TEXT raid_note
        FLOAT raid_value
        TEXT raid_apa_value
        VARCHAR raid_added_by
        VARCHAR raid_updated_by
        TEXT raid_additional_data
    }

    raid_attendees {
        INT raid_id FK
        INT member_id FK
    }

    items {
        INT item_id PK
        VARCHAR item_name
        INT member_id FK
        INT raid_id FK
        FLOAT item_value
        TEXT item_apa_value
        INT item_date
        VARCHAR item_added_by
        VARCHAR item_group_key
        VARCHAR game_itemid
        INT itempool_id FK
        VARCHAR item_color
    }

    adjustments {
        INT adjustment_id PK
        FLOAT adjustment_value
        TEXT adjustment_apa_value
        INT adjustment_date
        INT member_id FK
        VARCHAR adjustment_reason
        VARCHAR adjustment_added_by
        VARCHAR adjustment_group_key
        VARCHAR event_id FK
        INT raid_id FK
    }

    multidkp {
        INT multidkp_id PK
        VARCHAR multidkp_name
        TEXT multidkp_desc
        INT multidkp_sortid
    }

    multidkp2event {
        INT multidkp2event_multi_id FK
        INT multidkp2event_event_id FK
        INT multidkp2event_no_attendance
    }

    itempool {
        INT itempool_id PK
        VARCHAR itempool_name
        TEXT itempool_desc
    }

    multidkp2itempool {
        INT multidkp2itempool_itempool_id FK
        INT multidkp2itempool_multi_id FK
    }

    groups_raid {
        INT groups_raid_id PK
        VARCHAR groups_raid_name
        VARCHAR groups_raid_color
        VARCHAR groups_raid_desc
        TINYINT groups_raid_system
        INT groups_raid_sortid
    }

    groups_raid_members {
        INT group_id FK
        INT member_id FK
        INT grpleader
    }

    raids ||--|| events : based_on
    raids ||--o{ raid_attendees : has
    raids ||--o{ items : awards
    raids ||--o{ adjustments : generates
    members ||--o{ raid_attendees : attends
    members ||--o{ items : receives
    members ||--o{ adjustments : receives
    events ||--o{ adjustments : categorizes
    events ||--o{ multidkp2event : linked_to
    multidkp ||--o{ multidkp2event : contains
    multidkp ||--o{ multidkp2itempool : uses
    itempool ||--o{ multidkp2itempool : used_by
    itempool ||--o{ items : categorizes
    groups_raid ||--o{ groups_raid_members : contains
    members ||--o{ groups_raid_members : in
```

### 4. Calendar Domain

```mermaid
erDiagram
    calendars {
        INT id PK
        VARCHAR name
        VARCHAR color
        TINYINT private
        VARCHAR feed
        TINYINT system
        TINYINT type
        TINYINT restricted
        VARCHAR affiliation
        VARCHAR permissions
    }

    calendar_events {
        INT id PK
        INT cloneid
        INT calendar_id FK
        VARCHAR name
        INT creator FK
        INT timestamp_start
        INT timestamp_end
        TINYINT allday
        TINYINT private
        TINYINT visible
        TINYINT closed
        TEXT extension
        TEXT notes
        INT repeating
        VARCHAR timezone
    }

    calendar_raid_attendees {
        INT id PK
        INT calendar_events_id FK
        INT member_id FK
        INT member_role FK
        VARCHAR signup_status
        INT status_changedby
        VARCHAR note
        INT timestamp_signup
        INT timestamp_change
        INT raidgroup
        INT random_value
        TINYINT signedbyadmin
    }

    calendar_raid_guests {
        INT id PK
        INT calendar_events_id FK
        VARCHAR name
        VARCHAR email
        VARCHAR note
        INT timestamp_signup
        INT raidgroup
        INT class
        INT creator FK
        TINYINT status
        INT role
    }

    calendar_raid_templates {
        INT id PK
        VARCHAR name
        TEXT tpldata
    }

    calendars ||--o{ calendar_events : contains
    calendar_events ||--o{ calendar_raid_attendees : has
    calendar_events ||--o{ calendar_raid_guests : has
    members ||--o{ calendar_raid_attendees : signs_up
    users ||--o{ calendar_events : creates
    users ||--o{ calendar_raid_guests : creates
```

### 5. Content Management Domain

```mermaid
erDiagram
    articles {
        INT id PK
        TEXT title
        MEDIUMTEXT text
        INT category FK
        TINYINT featured
        TINYINT comments
        TINYINT published
        VARCHAR show_from
        VARCHAR show_to
        INT user_id FK
        INT date
        TEXT previewimage
        VARCHAR alias
        INT hits
        INT sort_id
        TEXT tags
        INT votes_count
        INT votes_sum
        TEXT votes_users
        INT last_edited
        INT last_edited_user FK
        TEXT page_objects
        TINYINT hide_header
        TINYINT undeletable
    }

    article_categories {
        INT id PK
        TEXT name
        VARCHAR alias
        INT portal_layout FK
        TEXT description
        INT per_page
        TEXT permissions
        TINYINT published
        INT parent FK
        INT sort_id
        INT list_type
        TEXT aggregation
        TINYINT featured_only
        TINYINT notify_on_onpublished_articles
        TINYINT social_share_buttons
        TINYINT hide_header
    }

    comments {
        INT id PK
        VARCHAR attach_id
        INT userid FK
        VARCHAR date
        TEXT text
        VARCHAR page
        INT reply_to FK
    }

    articles ||--|| article_categories : in
    articles ||--|| users : authored_by
    articles ||--o{ comments : has
    article_categories ||--o{ article_categories : parent_of
    comments ||--|| users : written_by
    comments ||--o{ comments : reply_to
```

### 6. Portal & Layout Domain

```mermaid
erDiagram
    portal {
        INT id PK
        VARCHAR name
        VARCHAR path
        VARCHAR contact
        VARCHAR url
        VARCHAR autor
        VARCHAR version
        VARCHAR plugin
        VARCHAR visibility
        TINYINT collapsable
        TINYINT child
    }

    portal_blocks {
        INT id PK
        VARCHAR name
        TINYINT wide_content
    }

    portal_layouts {
        INT id PK
        VARCHAR name
        TEXT blocks
        TEXT modules
        TEXT routes
    }

    links {
        INT link_id PK
        VARCHAR link_url
        VARCHAR link_name
        VARCHAR link_window
        TINYINT link_menu
        INT link_sortid
        TEXT link_visibility
        INT link_height
    }

    portal_layouts ||--o{ portal_blocks : uses
    portal ||--o{ portal_blocks : assigned_to
```

### 7. System & Configuration Domain

```mermaid
erDiagram
    config {
        VARCHAR config_name PK
        VARCHAR config_plugin PK
        TEXT config_value
    }

    plugins {
        VARCHAR code PK
        TINYINT status
        VARCHAR version
    }

    styles {
        INT style_id PK
        VARCHAR style_name
        VARCHAR style_version
        VARCHAR style_author
        ENUM enabled
        VARCHAR template_path
        VARCHAR favicon_img
        VARCHAR banner_img
        VARCHAR background_img
        TEXT additional_less
        TEXT additional_fields
    }

    logs {
        INT log_id PK
        INT log_date
        MEDIUMTEXT log_value
        VARCHAR log_ipaddress
        VARCHAR log_sid
        INT log_result
        VARCHAR log_tag
        VARCHAR log_plugin
        INT user_id FK
        VARCHAR username
        VARCHAR log_record
        VARCHAR log_record_id
        TEXT trace
    }

    cronjobs {
        VARCHAR id PK
        INT start_time
        TINYINT repeat
        VARCHAR repeat_type
        INT repeat_interval
        TINYINT extern
        TINYINT ajax
        TINYINT active
        VARCHAR path
        TEXT params
        INT last_run
        INT next_run
    }

    notifications {
        INT id PK
        VARCHAR type FK
        INT user_id FK
        INT time
        TINYINT read
        TEXT username
        VARCHAR dataset_id
        TEXT link
        TEXT additional_data
    }

    notification_types {
        VARCHAR id PK
        VARCHAR name
        VARCHAR category
        INT prio
        VARCHAR default
        TINYINT group
        VARCHAR group_name
        VARCHAR icon
        VARCHAR default_method
    }

    repository {
        INT id PK
        VARCHAR plugin
        INT plugin_id
        VARCHAR name
        VARCHAR date
        VARCHAR author
        TEXT description
        VARCHAR version
        VARCHAR category
        TEXT changelog
        VARCHAR dep_php
        VARCHAR dep_coreversion
        INT rating
        VARCHAR updated
        TEXT bugtracker_url
        TEXT tags
    }

    user_profilefields {
        INT id PK
        VARCHAR name
        VARCHAR lang_var
        VARCHAR type
        INT length
        INT minlength
        TEXT validation
        TINYINT required
        TINYINT show_on_registration
        TINYINT enabled
        INT sort_order
        TINYINT is_contact
        TEXT contact_url
        TEXT options
        TINYINT editable
    }

    users ||--o{ logs : generates
    users ||--o{ notifications : receives
    notification_types ||--o{ notifications : categorizes
```

---

## Table Definitions

### User & Authentication Tables

#### users
**Purpose**: Stores user account information
**Primary Key**: user_id
**Unique Keys**: username
**Relationships**:
- Has many: sessions, auth_users, groups_users, member_user, notifications, articles, comments
- Generates: logs

#### sessions
**Purpose**: Tracks active user sessions
**Primary Key**: session_id
**Foreign Keys**: session_user_id → users(user_id)
**Indexes**: session_current, session_start, session_user_id

#### auth_options
**Purpose**: Defines available permissions/capabilities
**Primary Key**: auth_id
**Unique Keys**: auth_value
**Relationships**: Referenced by auth_users, auth_groups

#### auth_users
**Purpose**: Assigns permissions directly to users
**Foreign Keys**:
- user_id → users(user_id)
- auth_id → auth_options(auth_id)

#### auth_groups
**Purpose**: Assigns permissions to user groups
**Foreign Keys**:
- group_id → groups_user(groups_user_id)
- auth_id → auth_options(auth_id)

#### groups_user
**Purpose**: Defines user groups
**Primary Key**: groups_user_id

#### groups_users
**Purpose**: Assigns users to groups
**Foreign Keys**:
- group_id → groups_user(groups_user_id)
- user_id → users(user_id)

---

### Member Management Tables

#### members
**Purpose**: Stores game character/member information
**Primary Key**: member_id
**Foreign Keys**:
- member_rank_id → member_ranks(rank_id)
- member_main_id → members(member_id) (self-referencing for alts)

#### member_user
**Purpose**: Links users to members (many-to-many)
**Foreign Keys**:
- member_id → members(member_id)
- user_id → users(user_id)

#### member_ranks
**Purpose**: Defines member rank hierarchy
**Primary Key**: rank_id
**Unique Keys**: rank_id

#### member_profilefields
**Purpose**: Defines custom profile field definitions
**Primary Key**: id

#### member_points
**Purpose**: Tracks point history for members
**Primary Key**: id
**Foreign Keys**:
- member_id → members(member_id)
- mdkp_id → multidkp(multidkp_id)

#### roles
**Purpose**: Defines roles for raid composition
**Primary Key**: c_index

---

### DKP System Tables

#### events
**Purpose**: Defines event types (boss kills, raids, etc.)
**Primary Key**: event_id
**Foreign Keys**: default_itempool → itempool(itempool_id)

#### raids
**Purpose**: Records individual raid instances
**Primary Key**: raid_id
**Foreign Keys**: event_id → events(event_id)
**Indexes**: raid_value, event_id

#### raid_attendees
**Purpose**: Tracks who attended which raids
**Foreign Keys**:
- raid_id → raids(raid_id)
- member_id → members(member_id)

#### items
**Purpose**: Records items awarded to members
**Primary Key**: item_id
**Foreign Keys**:
- member_id → members(member_id)
- raid_id → raids(raid_id)
- itempool_id → itempool(itempool_id)
**Indexes**: member_id, item_value, itempool_id

#### adjustments
**Purpose**: Manual point adjustments
**Primary Key**: adjustment_id
**Foreign Keys**:
- member_id → members(member_id)
- event_id → events(event_id)
- raid_id → raids(raid_id)
**Indexes**: adjustment_value, event_id, member_id

#### multidkp
**Purpose**: Defines multiple DKP pools
**Primary Key**: multidkp_id

#### multidkp2event
**Purpose**: Links DKP pools to events (many-to-many)
**Primary Keys**: multidkp2event_multi_id, multidkp2event_event_id
**Foreign Keys**:
- multidkp2event_multi_id → multidkp(multidkp_id)
- multidkp2event_event_id → events(event_id)

#### itempool
**Purpose**: Categorizes items into pools
**Primary Key**: itempool_id

#### multidkp2itempool
**Purpose**: Links DKP pools to item pools (many-to-many)
**Primary Keys**: multidkp2itempool_itempool_id, multidkp2itempool_multi_id
**Foreign Keys**:
- multidkp2itempool_itempool_id → itempool(itempool_id)
- multidkp2itempool_multi_id → multidkp(multidkp_id)

---

### Calendar Tables

#### calendars
**Purpose**: Defines calendar containers
**Primary Key**: id

#### calendar_events
**Purpose**: Individual calendar events
**Primary Key**: id
**Foreign Keys**:
- calendar_id → calendars(id)
- creator → users(user_id)

#### calendar_raid_attendees
**Purpose**: Member signups for calendar events
**Primary Key**: id
**Unique Keys**: (calendar_events_id, member_id)
**Foreign Keys**:
- calendar_events_id → calendar_events(id)
- member_id → members(member_id)
- member_role → roles(role_id)

#### calendar_raid_guests
**Purpose**: Guest/non-member signups
**Primary Key**: id
**Foreign Keys**:
- calendar_events_id → calendar_events(id)
- creator → users(user_id)

#### calendar_raid_templates
**Purpose**: Reusable raid templates
**Primary Key**: id

---

### Content Management Tables

#### articles
**Purpose**: News articles and content
**Primary Key**: id
**Foreign Keys**:
- category → article_categories(id)
- user_id → users(user_id)
- last_edited_user → users(user_id)

#### article_categories
**Purpose**: Hierarchical article organization
**Primary Key**: id
**Foreign Keys**:
- portal_layout → portal_layouts(id)
- parent → article_categories(id) (self-referencing)

#### comments
**Purpose**: User comments on content
**Primary Key**: id
**Foreign Keys**:
- userid → users(user_id)
- reply_to → comments(id) (self-referencing for threading)

---

### Portal Tables

#### portal
**Purpose**: Portal module definitions
**Primary Key**: id

#### portal_blocks
**Purpose**: Layout block definitions
**Primary Key**: id

#### portal_layouts
**Purpose**: Page layout templates
**Primary Key**: id

#### links
**Purpose**: Menu links
**Primary Key**: link_id

---

### System Tables

#### config
**Purpose**: System configuration storage
**Primary Keys**: config_name, config_plugin

#### plugins
**Purpose**: Installed plugin tracking
**Primary Key**: code

#### styles
**Purpose**: Theme/style definitions
**Primary Key**: style_id

#### logs
**Purpose**: System activity logging
**Primary Key**: log_id
**Foreign Keys**: user_id → users(user_id)
**Indexes**: user_id, log_tag, log_ipaddress

#### cronjobs
**Purpose**: Scheduled task management
**Primary Key**: id

#### notifications
**Purpose**: User notifications
**Primary Key**: id
**Foreign Keys**:
- type → notification_types(id)
- user_id → users(user_id)

#### notification_types
**Purpose**: Notification type definitions
**Primary Key**: id

#### repository
**Purpose**: Available extension repository
**Primary Key**: id

#### user_profilefields
**Purpose**: Custom user profile field definitions
**Primary Key**: id

---

## Relationships

### Cardinality Summary

| Parent Table | Relationship | Child Table | Type |
|-------------|--------------|-------------|------|
| users | 1:N | sessions | One-to-Many |
| users | N:M | members | Many-to-Many (via member_user) |
| users | N:M | groups_user | Many-to-Many (via groups_users) |
| users | 1:N | articles | One-to-Many |
| users | 1:N | calendar_events | One-to-Many |
| members | 1:N | items | One-to-Many |
| members | 1:N | adjustments | One-to-Many |
| members | N:M | raids | Many-to-Many (via raid_attendees) |
| members | 1:1 | member_ranks | Many-to-One |
| members | 1:N | members | One-to-Many (main/alt) |
| events | 1:N | raids | One-to-Many |
| events | N:M | multidkp | Many-to-Many (via multidkp2event) |
| raids | 1:N | items | One-to-Many |
| raids | 1:N | adjustments | One-to-Many |
| multidkp | N:M | itempool | Many-to-Many (via multidkp2itempool) |
| itempool | 1:N | items | One-to-Many |
| calendars | 1:N | calendar_events | One-to-Many |
| calendar_events | 1:N | calendar_raid_attendees | One-to-Many |
| calendar_events | 1:N | calendar_raid_guests | One-to-Many |
| article_categories | 1:N | articles | One-to-Many |
| article_categories | 1:N | article_categories | One-to-Many (hierarchical) |
| articles | 1:N | comments | One-to-Many |
| comments | 1:N | comments | One-to-Many (threading) |

---

## Database Constraints & Indexes

### Primary Keys
All tables use AUTO_INCREMENT for integer primary keys where applicable.

### Foreign Key Constraints
The schema uses indexed foreign keys but does not enforce CASCADE constraints at the database level. Application logic handles referential integrity.

### Indexes
Critical indexes for performance:
- **sessions**: session_current, session_start, session_user_id
- **items**: member_id, item_value, itempool_id
- **adjustments**: adjustment_value, event_id, member_id
- **raids**: raid_value, event_id
- **logs**: user_id, log_tag, log_ipaddress

### Unique Constraints
- **users**: username
- **auth_options**: auth_value
- **member_ranks**: rank_id
- **calendar_raid_attendees**: (calendar_events_id, member_id)

---

## Data Types & Storage

### Character Encoding
All tables use UTF-8 encoding with utf8_bin collation for case-sensitive comparisons.

### Common Field Patterns

#### Timestamps
- Stored as INT(11) UNIX timestamps
- Examples: user_registered, raid_date, adjustment_date

#### Boolean Flags
- Stored as TINYINT(1)
- Examples: user_active, member_status, published

#### JSON/Serialized Data
- Stored as TEXT fields
- Examples: custom_fields, plugin_settings, profiledata, raid_additional_data

#### Monetary/Point Values
- Stored as FLOAT(11,2) or FLOAT(6,2)
- Examples: adjustment_value, item_value, raid_value

---

## Schema Evolution Considerations

### Extensibility Points
1. **Custom Fields**: TEXT columns for JSON storage (custom_fields, plugin_settings)
2. **Plugin Data**: config table supports plugin-specific settings
3. **Serialized Data**: Multiple tables support extensible data structures

### Migration Patterns
- Schema uses table prefixes (__ placeholder) for multi-instance support
- Version tracking in plugins table
- Backward compatibility maintained through optional fields

---

**Document Control**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-10-19 | System Analysis | Initial ERD based on schema analysis |
