# Component and Data Flow Diagrams
## EQdkpPlus - Guild Management System

**Version:** 1.0
**Date:** October 19, 2025

---

## Table of Contents
1. [Component Diagrams](#component-diagrams)
2. [Data Flow Diagrams](#data-flow-diagrams)
3. [Use Case Flows](#use-case-flows)
4. [State Diagrams](#state-diagrams)

---

## Component Diagrams

### 1. Core Application Components

```mermaid
graph TB
    subgraph "Frontend Components"
        UI[User Interface Layer]
        TEMPLATES[Template System]
        ASSETS[Static Assets - CSS/JS/Images]
        PORTAL_UI[Portal Widgets]
    end

    subgraph "Controller Components"
        FRONT_CTRL[Front Controller - index.php]
        ROUTING[Routing Component]
        PAGE_OBJ[Page Objects]
        ADMIN_PAGES[Admin Pages]
        API_CTRL[API Controllers]
    end

    subgraph "Business Logic Components"
        CORE_ENGINE[Core Engine]
        USER_MGR[User Manager]
        MEMBER_MGR[Member Manager]
        DKP_MGR[DKP Manager]
        RAID_MGR[Raid Manager]
        ITEM_MGR[Item Manager]
        CALENDAR_MGR[Calendar Manager]
        ARTICLE_MGR[Article Manager]
        PORTAL_MGR[Portal Manager]
    end

    subgraph "Service Components"
        AUTH_SVC[Authentication Service]
        ACL_SVC[Authorization Service - ACL]
        SESSION_SVC[Session Service]
        CACHE_SVC[Cache Service - PDH]
        EMAIL_SVC[Email Service]
        NOTIF_SVC[Notification Service]
        FILE_SVC[File Handler Service]
        TIME_SVC[Time Service]
        CRON_SVC[Cron Service]
    end

    subgraph "Data Access Components"
        DB_WRAPPER[Database Wrapper]
        PDH[Plus Data Handler]
        DATA_HANDLERS[Data Handlers]
        QUERY_BUILDER[Query Builder]
    end

    subgraph "Plugin Components"
        PLUGIN_MGR[Plugin Manager]
        PLUGIN_LOADER[Plugin Loader]
        HOOK_SYSTEM[Hook System]
        PLUGIN_REGISTRY[Plugin Registry]
    end

    subgraph "Integration Components"
        BRIDGE_MGR[Bridge Manager]
        EXCHANGE_API[Exchange API]
        GAME_CONNECTOR[Game Connector]
        EXPORT_SVC[Export Service]
    end

    UI --> FRONT_CTRL
    TEMPLATES --> ROUTING
    FRONT_CTRL --> ROUTING
    ROUTING --> PAGE_OBJ
    ROUTING --> ADMIN_PAGES

    PAGE_OBJ --> CORE_ENGINE
    ADMIN_PAGES --> USER_MGR
    PAGE_OBJ --> MEMBER_MGR
    PAGE_OBJ --> DKP_MGR

    CORE_ENGINE --> AUTH_SVC
    USER_MGR --> ACL_SVC
    MEMBER_MGR --> CACHE_SVC
    DKP_MGR --> SESSION_SVC

    AUTH_SVC --> DB_WRAPPER
    ACL_SVC --> PDH
    CACHE_SVC --> DATA_HANDLERS

    CORE_ENGINE --> PLUGIN_MGR
    PLUGIN_MGR --> HOOK_SYSTEM
    PLUGIN_LOADER --> PLUGIN_REGISTRY

    BRIDGE_MGR --> EXCHANGE_API
    GAME_CONNECTOR --> EXPORT_SVC

    style CORE_ENGINE fill:#ff6b6b
    style AUTH_SVC fill:#4ecdc4
    style DB_WRAPPER fill:#ffe66d
    style PLUGIN_MGR fill:#95e1d3
```

### 2. User Management Component Detail

```mermaid
graph TB
    subgraph "User Component"
        USER_CLASS[User Class]
        USER_DATA[User Data Model]
        USER_PROFILE[User Profile]
        USER_SETTINGS[User Settings]
    end

    subgraph "Authentication Component"
        LOGIN[Login Handler]
        PASSWORD[Password Manager]
        TOKEN[Token Generator]
        BRIDGE_AUTH[Bridge Auth]
    end

    subgraph "Authorization Component"
        ACL[Access Control List]
        PERMISSIONS[Permission Manager]
        GROUPS[Group Manager]
        AUTH_CHECK[Authorization Checker]
    end

    subgraph "Session Component"
        SESSION_MGR[Session Manager]
        SESSION_STORE[Session Storage]
        SESSION_VALIDATE[Session Validator]
        REMEMBER_ME[Remember Me]
    end

    USER_CLASS --> USER_DATA
    USER_CLASS --> USER_PROFILE
    USER_CLASS --> USER_SETTINGS

    LOGIN --> PASSWORD
    LOGIN --> TOKEN
    LOGIN --> BRIDGE_AUTH

    ACL --> PERMISSIONS
    ACL --> GROUPS
    ACL --> AUTH_CHECK

    SESSION_MGR --> SESSION_STORE
    SESSION_MGR --> SESSION_VALIDATE
    SESSION_MGR --> REMEMBER_ME

    USER_CLASS --> LOGIN
    USER_CLASS --> ACL
    USER_CLASS --> SESSION_MGR

    style USER_CLASS fill:#ffd3b6
    style ACL fill:#c7ceea
```

### 3. DKP Management Component Detail

```mermaid
graph TB
    subgraph "Event Management"
        EVENT_MGR[Event Manager]
        EVENT_TYPES[Event Types]
        EVENT_VALUES[Event Values]
    end

    subgraph "Raid Management"
        RAID_MGR[Raid Manager]
        RAID_CREATE[Raid Creator]
        ATTENDANCE[Attendance Tracker]
        RAID_GROUPS[Raid Groups]
    end

    subgraph "Item Management"
        ITEM_MGR[Item Manager]
        ITEM_AWARD[Item Award]
        ITEM_POOL[Item Pool Manager]
        ITEM_HISTORY[Item History]
    end

    subgraph "Point Management"
        POINT_CALC[Point Calculator]
        ADJUSTMENT[Adjustment Manager]
        APA[Auto Point Adjustment]
        POINT_HISTORY[Point History]
    end

    subgraph "Multi-DKP"
        MDKP_MGR[Multi-DKP Manager]
        POOL_MGR[Pool Manager]
        POOL_ASSIGNMENT[Pool Assignment]
    end

    EVENT_MGR --> EVENT_TYPES
    EVENT_MGR --> EVENT_VALUES

    RAID_MGR --> RAID_CREATE
    RAID_MGR --> ATTENDANCE
    RAID_MGR --> RAID_GROUPS

    ITEM_MGR --> ITEM_AWARD
    ITEM_MGR --> ITEM_POOL
    ITEM_MGR --> ITEM_HISTORY

    POINT_CALC --> ADJUSTMENT
    POINT_CALC --> APA
    POINT_CALC --> POINT_HISTORY

    MDKP_MGR --> POOL_MGR
    MDKP_MGR --> POOL_ASSIGNMENT

    RAID_MGR --> EVENT_MGR
    ITEM_MGR --> ITEM_POOL
    POINT_CALC --> MDKP_MGR

    style RAID_MGR fill:#a8e6cf
    style POINT_CALC fill:#ffaaa5
```

---

## Data Flow Diagrams

### Level 0: Context Diagram

```mermaid
flowchart TB
    GL[Guild Leader]
    OFF[Officer]
    MEM[Member]
    GUEST[Guest]

    EQDKP((EQdkpPlus<br/>System))

    GAME[Game API]
    FORUM[Forum System]
    EMAIL[Email System]

    GL -->|Manages Guild| EQDKP
    OFF -->|Manages Raids & Members| EQDKP
    MEM -->|Views Stats, Signs Up| EQDKP
    GUEST -->|Views Public Info| EQDKP

    EQDKP -->|Sends Notifications| EMAIL
    EQDKP <-->|Syncs Users| FORUM
    EQDKP <-->|Fetches Game Data| GAME

    EQDKP -->|Reports & Stats| GL
    EQDKP -->|DKP Info| MEM
    EQDKP -->|Member Info| OFF

    style EQDKP fill:#4ecdc4
```

### Level 1: Major Processes

```mermaid
flowchart TB
    USER[Users]

    subgraph "EQdkpPlus System"
        P1[1.0 User Management]
        P2[2.0 Member Management]
        P3[3.0 DKP Management]
        P4[4.0 Raid Management]
        P5[5.0 Content Management]
        P6[6.0 Calendar Management]
        P7[7.0 Portal Management]
    end

    DS1[(User Database)]
    DS2[(Member Database)]
    DS3[(DKP Database)]
    DS4[(Content Database)]

    USER -->|Login Request| P1
    P1 -->|User Data| DS1
    DS1 -->|Auth Info| P1

    USER -->|Member Info| P2
    P2 -->|Member Data| DS2

    USER -->|Raid/Item Data| P3
    P3 -->|DKP Transactions| DS3
    P4 -->|Raid Records| DS3

    USER -->|Article Request| P5
    P5 -->|Content| DS4

    USER -->|Event Signup| P6
    P6 -->|Calendar Data| DS4

    P1 --> P2
    P2 --> P3
    P3 --> P4

    style P1 fill:#ffd3b6
    style P3 fill:#c7ceea
    style P5 fill:#a8e6cf
```

### Level 2: User Authentication Flow

```mermaid
flowchart TB
    START([User Visits Site])

    CHECK_SESSION{Session<br/>Exists?}
    VALIDATE{Valid<br/>Session?}
    LOAD_USER[Load User Data]
    LOAD_PERMS[Load Permissions]
    GUEST_MODE[Set Guest Mode]

    LOGIN_FORM{User Wants<br/>to Login?}
    SHOW_LOGIN[Display Login Form]
    SUBMIT[Submit Credentials]

    VALIDATE_INPUT{Input<br/>Valid?}
    CHECK_CREDS{Credentials<br/>Correct?}
    CHECK_BRIDGE{Bridge<br/>Enabled?}

    BRIDGE_AUTH[Bridge Authentication]
    LOCAL_AUTH[Local Authentication]

    CREATE_SESSION[Create Session]
    SET_COOKIE[Set Remember Me Cookie]
    LOG_SUCCESS[Log Successful Login]

    FAILED_ATTEMPT[Increment Failed Attempts]
    CHECK_LOCKOUT{Too Many<br/>Attempts?}
    LOCKOUT[Lock Account]
    SHOW_ERROR[Show Error]

    REDIRECT[Redirect to Dashboard]

    START --> CHECK_SESSION
    CHECK_SESSION -->|Yes| VALIDATE
    CHECK_SESSION -->|No| GUEST_MODE

    VALIDATE -->|Yes| LOAD_USER
    VALIDATE -->|No| GUEST_MODE

    LOAD_USER --> LOAD_PERMS
    LOAD_PERMS --> REDIRECT

    GUEST_MODE --> LOGIN_FORM
    LOGIN_FORM -->|Yes| SHOW_LOGIN
    LOGIN_FORM -->|No| REDIRECT

    SHOW_LOGIN --> SUBMIT
    SUBMIT --> VALIDATE_INPUT

    VALIDATE_INPUT -->|Yes| CHECK_BRIDGE
    VALIDATE_INPUT -->|No| SHOW_ERROR

    CHECK_BRIDGE -->|Yes| BRIDGE_AUTH
    CHECK_BRIDGE -->|No| LOCAL_AUTH

    BRIDGE_AUTH --> CHECK_CREDS
    LOCAL_AUTH --> CHECK_CREDS

    CHECK_CREDS -->|Yes| CREATE_SESSION
    CHECK_CREDS -->|No| FAILED_ATTEMPT

    CREATE_SESSION --> SET_COOKIE
    SET_COOKIE --> LOG_SUCCESS
    LOG_SUCCESS --> LOAD_USER

    FAILED_ATTEMPT --> CHECK_LOCKOUT
    CHECK_LOCKOUT -->|Yes| LOCKOUT
    CHECK_LOCKOUT -->|No| SHOW_ERROR
    LOCKOUT --> SHOW_ERROR
    SHOW_ERROR --> SHOW_LOGIN

    style CHECK_CREDS fill:#ffaaa5
    style CREATE_SESSION fill:#a8e6cf
    style LOCKOUT fill:#ff6b6b
```

### Level 2: Raid Creation and Item Award Flow

```mermaid
flowchart TB
    START([Officer Creates Raid])

    SELECT_EVENT[Select Event Type]
    SET_DATE[Set Raid Date/Time]
    ADD_ATTENDEES[Add Raid Attendees]
    SET_VALUE{Override<br/>Point Value?}
    USE_DEFAULT[Use Event Default]
    SET_CUSTOM[Set Custom Value]
    APPLY_APA{Apply Auto<br/>Adjustments?}
    CALC_APA[Calculate APA Values]

    SAVE_RAID[Save Raid Record]
    AWARD_POINTS[Award Attendance Points]
    UPDATE_HISTORY[Update Point History]

    AWARD_ITEMS{Award<br/>Items?}
    SELECT_ITEM[Select/Enter Item]
    SELECT_RECIPIENT[Select Recipient]
    SET_COST[Set DKP Cost]
    CHECK_POOL[Check Item Pool]
    VALIDATE_POINTS{Sufficient<br/>Points?}

    DEDUCT_POINTS[Deduct Points]
    RECORD_ITEM[Record Item Award]
    UPDATE_MEMBER[Update Member Points]

    NOTIFY{Send<br/>Notifications?}
    SEND_NOTIF[Send Notifications]

    LOG_TRANS[Log Transactions]
    COMPLETE([Raid Complete])

    ERROR[Show Error]

    START --> SELECT_EVENT
    SELECT_EVENT --> SET_DATE
    SET_DATE --> ADD_ATTENDEES
    ADD_ATTENDEES --> SET_VALUE

    SET_VALUE -->|Yes| SET_CUSTOM
    SET_VALUE -->|No| USE_DEFAULT

    SET_CUSTOM --> APPLY_APA
    USE_DEFAULT --> APPLY_APA

    APPLY_APA -->|Yes| CALC_APA
    APPLY_APA -->|No| SAVE_RAID
    CALC_APA --> SAVE_RAID

    SAVE_RAID --> AWARD_POINTS
    AWARD_POINTS --> UPDATE_HISTORY
    UPDATE_HISTORY --> AWARD_ITEMS

    AWARD_ITEMS -->|Yes| SELECT_ITEM
    AWARD_ITEMS -->|No| NOTIFY

    SELECT_ITEM --> SELECT_RECIPIENT
    SELECT_RECIPIENT --> SET_COST
    SET_COST --> CHECK_POOL
    CHECK_POOL --> VALIDATE_POINTS

    VALIDATE_POINTS -->|Yes| DEDUCT_POINTS
    VALIDATE_POINTS -->|No| ERROR

    DEDUCT_POINTS --> RECORD_ITEM
    RECORD_ITEM --> UPDATE_MEMBER
    UPDATE_MEMBER --> AWARD_ITEMS

    ERROR --> SELECT_ITEM

    NOTIFY -->|Yes| SEND_NOTIF
    NOTIFY -->|No| LOG_TRANS
    SEND_NOTIF --> LOG_TRANS
    LOG_TRANS --> COMPLETE

    style SAVE_RAID fill:#a8e6cf
    style DEDUCT_POINTS fill:#ffaaa5
    style ERROR fill:#ff6b6b
```

### Level 2: Calendar Event Signup Flow

```mermaid
flowchart TB
    START([Member Views Calendar])

    BROWSE_CAL[Browse Calendar Events]
    SELECT_EVENT[Select Event]
    CHECK_AUTH{Authorized<br/>to View?}
    VIEW_DETAILS[View Event Details]

    CHECK_CLOSED{Event<br/>Closed?}
    CHECK_MEMBER{Has<br/>Character?}

    SELECT_CHAR[Select Character]
    SELECT_ROLE[Select Role]
    SELECT_STATUS[Select Status<br/>Confirmed/Tentative/Decline]
    ADD_NOTE[Add Optional Note]

    SUBMIT_SIGNUP[Submit Signup]

    VALIDATE{Valid<br/>Signup?}

    CHECK_DUPLICATE{Already<br/>Signed Up?}
    UPDATE_SIGNUP[Update Existing Signup]
    CREATE_SIGNUP[Create New Signup]

    ASSIGN_GROUP{Auto Assign<br/>to Group?}
    ASSIGN_RAID_GROUP[Assign to Raid Group]

    CALC_RANDOM[Calculate Random Value]
    SAVE_SIGNUP[Save Signup]

    NOTIFY_LEADERS{Notify<br/>Leaders?}
    SEND_NOTIFICATION[Send Leader Notification]

    LOG_ACTION[Log Signup Action]
    SHOW_SUCCESS[Show Success Message]
    REFRESH_VIEW[Refresh Event View]

    ACCESS_DENIED[Access Denied]
    ERROR[Show Error]
    CLOSED_MSG[Event Closed Message]

    START --> BROWSE_CAL
    BROWSE_CAL --> SELECT_EVENT
    SELECT_EVENT --> CHECK_AUTH

    CHECK_AUTH -->|Yes| VIEW_DETAILS
    CHECK_AUTH -->|No| ACCESS_DENIED

    VIEW_DETAILS --> CHECK_CLOSED
    CHECK_CLOSED -->|No| CHECK_MEMBER
    CHECK_CLOSED -->|Yes| CLOSED_MSG

    CHECK_MEMBER -->|Yes| SELECT_CHAR
    CHECK_MEMBER -->|No| ERROR

    SELECT_CHAR --> SELECT_ROLE
    SELECT_ROLE --> SELECT_STATUS
    SELECT_STATUS --> ADD_NOTE
    ADD_NOTE --> SUBMIT_SIGNUP

    SUBMIT_SIGNUP --> VALIDATE
    VALIDATE -->|Yes| CHECK_DUPLICATE
    VALIDATE -->|No| ERROR

    CHECK_DUPLICATE -->|Yes| UPDATE_SIGNUP
    CHECK_DUPLICATE -->|No| CREATE_SIGNUP

    UPDATE_SIGNUP --> ASSIGN_GROUP
    CREATE_SIGNUP --> CALC_RANDOM
    CALC_RANDOM --> SAVE_SIGNUP

    ASSIGN_GROUP -->|Yes| ASSIGN_RAID_GROUP
    ASSIGN_GROUP -->|No| SAVE_SIGNUP
    ASSIGN_RAID_GROUP --> SAVE_SIGNUP

    SAVE_SIGNUP --> NOTIFY_LEADERS
    NOTIFY_LEADERS -->|Yes| SEND_NOTIFICATION
    NOTIFY_LEADERS -->|No| LOG_ACTION
    SEND_NOTIFICATION --> LOG_ACTION

    LOG_ACTION --> SHOW_SUCCESS
    SHOW_SUCCESS --> REFRESH_VIEW

    style SAVE_SIGNUP fill:#a8e6cf
    style ERROR fill:#ff6b6b
    style CLOSED_MSG fill:#ffd3b6
```

---

## Use Case Flows

### Use Case 1: Member Registration and Approval

```mermaid
sequenceDiagram
    participant User
    participant RegistrationForm
    participant UserManager
    participant MemberManager
    participant Database
    participant EmailService
    participant Officer

    User->>RegistrationForm: Access Registration
    RegistrationForm->>User: Display Form
    User->>RegistrationForm: Submit Registration Data

    RegistrationForm->>UserManager: Validate Input
    UserManager->>Database: Check Username Uniqueness
    Database-->>UserManager: Username Available

    UserManager->>UserManager: Hash Password
    UserManager->>Database: Create User Account
    Database-->>UserManager: User ID

    UserManager->>EmailService: Send Confirmation Email
    EmailService-->>User: Confirmation Link

    User->>UserManager: Click Confirmation Link
    UserManager->>Database: Activate Account

    alt Character Creation Required
        User->>MemberManager: Create Character
        MemberManager->>Database: Create Member Record
        MemberManager->>Database: Link User to Member
        Database-->>MemberManager: Member ID

        alt Approval Required
            MemberManager->>Officer: Send Approval Request
            Officer->>MemberManager: Review Application
            Officer->>MemberManager: Approve/Reject

            alt Approved
                MemberManager->>Database: Update Member Status
                MemberManager->>EmailService: Send Approval Email
                EmailService-->>User: Approval Notification
            else Rejected
                MemberManager->>EmailService: Send Rejection Email
                EmailService-->>User: Rejection Notification
            end
        end
    end

    MemberManager-->>User: Registration Complete
```

### Use Case 2: Complete Raid Lifecycle

```mermaid
sequenceDiagram
    participant RaidLeader
    participant Calendar
    participant RaidManager
    participant Member
    participant ItemManager
    participant PointCalculator
    participant Database
    participant Notifier

    Note over RaidLeader,Calendar: Planning Phase
    RaidLeader->>Calendar: Create Raid Event
    Calendar->>Database: Save Event
    Calendar->>Notifier: Notify Members
    Notifier->>Member: Event Notification

    Note over Member,Calendar: Signup Phase
    Member->>Calendar: View Event
    Member->>Calendar: Signup with Role/Status
    Calendar->>Database: Save Signup

    Note over RaidLeader,Database: Execution Phase
    RaidLeader->>Calendar: Close Signups
    RaidLeader->>RaidManager: Create Raid Record
    RaidManager->>Database: Load Event Details
    Database-->>RaidManager: Event Configuration

    RaidLeader->>RaidManager: Add Attendees
    RaidManager->>Database: Save Attendees

    Note over RaidLeader,PointCalculator: Point Award Phase
    RaidManager->>PointCalculator: Calculate Points
    PointCalculator->>Database: Check APA Rules
    Database-->>PointCalculator: APA Configuration
    PointCalculator->>PointCalculator: Apply Calculations
    PointCalculator->>Database: Award Points
    Database-->>PointCalculator: Points Updated

    Note over RaidLeader,ItemManager: Loot Phase
    RaidLeader->>ItemManager: Award Item
    ItemManager->>Database: Check Member Points
    Database-->>ItemManager: Point Balance

    alt Sufficient Points
        ItemManager->>PointCalculator: Deduct Points
        PointCalculator->>Database: Update Points
        ItemManager->>Database: Record Item Award
        Database-->>ItemManager: Item Recorded
        ItemManager->>Notifier: Notify Member
        Notifier->>Member: Item Award Notification
    else Insufficient Points
        ItemManager-->>RaidLeader: Error: Insufficient Points
    end

    Note over RaidManager,Database: Completion Phase
    RaidManager->>Database: Log All Transactions
    RaidManager->>Notifier: Send Summary
    Notifier->>Member: Raid Summary
```

### Use Case 3: Plugin Installation and Execution

```mermaid
sequenceDiagram
    participant Admin
    participant PluginManager
    participant Repository
    participant Database
    participant FileSystem
    participant HookSystem
    participant Plugin

    Admin->>PluginManager: Browse Available Plugins
    PluginManager->>Repository: Fetch Plugin List
    Repository-->>PluginManager: Plugin Catalog
    PluginManager-->>Admin: Display Plugins

    Admin->>PluginManager: Install Plugin
    PluginManager->>Repository: Download Plugin
    Repository-->>PluginManager: Plugin Package

    PluginManager->>FileSystem: Extract to /plugins
    FileSystem-->>PluginManager: Files Extracted

    PluginManager->>Plugin: Run Install Script
    Plugin->>Database: Create Tables
    Plugin->>Database: Insert Default Config
    Plugin->>Database: Register Permissions
    Database-->>Plugin: Installation Complete

    PluginManager->>Database: Update Plugin Status
    PluginManager-->>Admin: Installation Success

    Admin->>PluginManager: Activate Plugin
    PluginManager->>Plugin: Initialize
    Plugin->>HookSystem: Register Hooks
    HookSystem-->>Plugin: Hooks Registered
    PluginManager->>Database: Set Status Active
    PluginManager-->>Admin: Plugin Activated

    Note over HookSystem,Plugin: Runtime Execution
    HookSystem->>HookSystem: Core Event Triggered
    HookSystem->>Plugin: Call Hook Handler
    Plugin->>Plugin: Execute Plugin Logic
    Plugin->>Database: Access Plugin Data
    Database-->>Plugin: Plugin Data
    Plugin-->>HookSystem: Hook Complete
    HookSystem-->>HookSystem: Continue Core Flow
```

---

## State Diagrams

### User Session State

```mermaid
stateDiagram-v2
    [*] --> Anonymous

    Anonymous --> Authenticating: Login Attempt
    Authenticating --> Authenticated: Success
    Authenticating --> FailedAttempt: Invalid Credentials
    Authenticating --> Locked: Too Many Failures

    FailedAttempt --> Anonymous: Return to Login
    FailedAttempt --> Authenticating: Retry

    Locked --> ContactAdmin: Account Locked
    ContactAdmin --> [*]: Admin Unlocks

    Authenticated --> Active: Valid Session
    Active --> Idle: No Activity
    Idle --> Active: User Action
    Idle --> Expired: Timeout
    Expired --> Anonymous: Session Ended

    Active --> LoggingOut: User Logout
    LoggingOut --> Anonymous: Logout Complete

    Active --> AwayMode: Set Away
    AwayMode --> Active: Return
    AwayMode --> Expired: Timeout
```

### Member Status State

```mermaid
stateDiagram-v2
    [*] --> PendingCreation

    PendingCreation --> PendingApproval: Submit Application
    PendingCreation --> Cancelled: User Cancels

    PendingApproval --> Active: Approved by Officer
    PendingApproval --> Rejected: Application Rejected
    PendingApproval --> Cancelled: User Withdraws

    Rejected --> [*]
    Cancelled --> [*]

    Active --> Inactive: Leave Guild
    Active --> Deleted: Marked for Deletion

    Inactive --> Active: Rejoin
    Inactive --> Deleted: Permanent Removal

    Deleted --> [*]
```

### Raid Event State

```mermaid
stateDiagram-v2
    [*] --> Draft

    Draft --> Scheduled: Publish Event
    Draft --> Cancelled: Cancel Before Publish

    Scheduled --> OpenSignup: Signups Open
    OpenSignup --> ClosedSignup: Signups Closed
    OpenSignup --> Cancelled: Event Cancelled

    ClosedSignup --> InProgress: Event Start Time
    ClosedSignup --> Cancelled: Last Minute Cancel

    InProgress --> Completed: Event Ends
    InProgress --> Failed: Event Failed/Abandoned

    Completed --> PointsAwarded: Award Attendance
    PointsAwarded --> LootDistributed: Award Items
    LootDistributed --> Finalized: Close Raid

    Finalized --> [*]
    Failed --> [*]
    Cancelled --> [*]
```

### Article Publication State

```mermaid
stateDiagram-v2
    [*] --> Draft

    Draft --> Editing: Author Working
    Editing --> Draft: Save Draft
    Editing --> Review: Submit for Review

    Review --> Editing: Needs Changes
    Review --> Scheduled: Schedule Publication
    Review --> Published: Publish Immediately

    Scheduled --> Published: Publish Date Reached
    Scheduled --> Draft: Unscheduled

    Published --> Featured: Mark as Featured
    Featured --> Published: Unfeature

    Published --> Unpublished: Take Offline
    Unpublished --> Published: Republish

    Published --> Archived: Archive
    Archived --> Published: Unarchive
    Archived --> [*]: Delete
```

### DKP Transaction State

```mermaid
stateDiagram-v2
    [*] --> Pending

    Pending --> Validating: Process Transaction

    Validating --> Valid: Checks Pass
    Validating --> Invalid: Validation Failed

    Invalid --> Rejected: Log Error
    Rejected --> [*]

    Valid --> Processing: Apply Transaction
    Processing --> PointsUpdated: Update Member Points
    PointsUpdated --> HistoryLogged: Log to History
    HistoryLogged --> NotificationQueued: Queue Notification
    NotificationQueued --> Completed: Mark Complete

    Completed --> Disputed: Member Disputes
    Disputed --> UnderReview: Officer Reviews
    UnderReview --> Completed: Dispute Rejected
    UnderReview --> Reversal: Dispute Accepted

    Reversal --> ReversalProcessing: Create Reversal
    ReversalProcessing --> Reversed: Reversal Complete

    Reversed --> [*]
    Completed --> [*]
```

---

## Data Transformation Flows

### Point Calculation Data Flow

```mermaid
graph LR
    subgraph "Input Data"
        A1[Event Configuration]
        A2[Raid Attendees]
        A3[Time Attended]
        A4[Member Status]
        A5[APA Rules]
    end

    subgraph "Processing"
        B1[Load Base Values]
        B2[Apply Multipliers]
        B3[Calculate APA]
        B4[Apply Bonuses/Penalties]
        B5[Round Values]
    end

    subgraph "Output Data"
        C1[Point Awards]
        C2[Transaction Records]
        C3[Member Point Updates]
        C4[History Entries]
        C5[Audit Logs]
    end

    A1 --> B1
    A2 --> B1
    A3 --> B2
    A4 --> B4
    A5 --> B3

    B1 --> B2
    B2 --> B3
    B3 --> B4
    B4 --> B5

    B5 --> C1
    C1 --> C2
    C2 --> C3
    C3 --> C4
    C4 --> C5

    style B3 fill:#a8e6cf
    style C3 fill:#ffaaa5
```

---

**Document Control**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-10-19 | System Analysis | Initial component and data flow documentation |
