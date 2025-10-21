# System Architecture Document
## EQdkpPlus - Guild Management System

**Version:** 1.0
**Date:** October 19, 2025
**Architecture Pattern:** Modular Monolith with MVC-inspired design

---

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [System Context](#system-context)
3. [High-Level Architecture](#high-level-architecture)
4. [Layer Architecture](#layer-architecture)
5. [Component Architecture](#component-architecture)
6. [Deployment Architecture](#deployment-architecture)
7. [Security Architecture](#security-architecture)
8. [Integration Architecture](#integration-architecture)

---

## Architecture Overview

### Architectural Style
EQdkpPlus follows a **Modular Monolithic Architecture** with clear separation of concerns:
- **Presentation Layer**: Templates and frontend assets
- **Application Layer**: Business logic and controllers
- **Data Access Layer**: Database abstraction and models
- **Infrastructure Layer**: Core utilities and services

### Key Architectural Principles
1. **Modularity**: Plugin-based extensibility
2. **Separation of Concerns**: Clear layer boundaries
3. **Single Responsibility**: Each class has one primary purpose
4. **Registry Pattern**: Central service locator
5. **Factory Pattern**: Object creation abstraction

---

## System Context

### System Context Diagram

```mermaid
C4Context
    title System Context Diagram - EQdkpPlus

    Person(guildLeader, "Guild Leader", "Manages guild operations")
    Person(officer, "Officer", "Manages raids and members")
    Person(member, "Guild Member", "Views stats, signs up for raids")
    Person(guest, "Guest/Applicant", "Views public information")

    System(eqdkp, "EQdkpPlus", "Guild Management System")

    System_Ext(game, "Game API", "External game data")
    System_Ext(forum, "Forum System", "phpBB, vBulletin, etc")
    System_Ext(email, "Email Server", "SMTP Server")
    System_Ext(browser, "Web Browser", "Client interface")

    Rel(guildLeader, eqdkp, "Manages", "HTTPS")
    Rel(officer, eqdkp, "Administers", "HTTPS")
    Rel(member, eqdkp, "Uses", "HTTPS")
    Rel(guest, eqdkp, "Views", "HTTPS")

    Rel(eqdkp, game, "Fetches data", "HTTP/API")
    Rel(eqdkp, forum, "Syncs users", "Bridge")
    Rel(eqdkp, email, "Sends notifications", "SMTP")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

---

## High-Level Architecture

### Three-Tier Architecture

```mermaid
graph TB
    subgraph "Presentation Tier"
        A[Web Browser]
        B[Templates]
        C[CSS/JS Assets]
    end

    subgraph "Application Tier"
        D[Front Controller]
        E[Routing System]
        F[Controllers/Pages]
        G[Core Business Logic]
        H[Plugin System]
        I[Service Registry]
    end

    subgraph "Data Tier"
        J[Database Abstraction Layer]
        K[MySQL Database]
        L[File Storage]
        M[Cache Layer]
    end

    A --> B
    A --> C
    B --> D
    C --> D
    D --> E
    E --> F
    F --> G
    G --> I
    I --> H
    G --> J
    H --> J
    J --> K
    G --> L
    I --> M

    style A fill:#e1f5ff
    style K fill:#ffe1e1
    style G fill:#e1ffe1
```

---

## Layer Architecture

### Detailed Layer Diagram

```mermaid
graph TB
    subgraph "Presentation Layer"
        T1[Templates - HTML/CSS]
        T2[JavaScript/AJAX]
        T3[Portal Modules]
        T4[Theme Engine]
    end

    subgraph "Application Layer"
        A1[Front Controller - index.php]
        A2[Routing System]
        A3[Page Controllers]
        A4[Admin Controllers]
        A5[API Endpoints]
    end

    subgraph "Business Logic Layer"
        B1[Core Classes]
        B2[User Management]
        B3[Member Management]
        B4[DKP Management]
        B5[Calendar System]
        B6[Article System]
        B7[Portal System]
        B8[Plugin Manager]
    end

    subgraph "Service Layer"
        S1[Authentication Service]
        S2[Authorization Service]
        S3[Session Management]
        S4[Cache Service]
        S5[File Handler]
        S6[Email Service]
        S7[Notification Service]
        S8[Cron Service]
    end

    subgraph "Data Access Layer"
        D1[Database Wrapper]
        D2[PDH - Plus Data Handler]
        D3[Data Handlers]
        D4[Repository Pattern]
    end

    subgraph "Data Storage Layer"
        DS1[(MySQL Database)]
        DS2[File System]
        DS3[Cache Storage]
    end

    subgraph "Cross-Cutting Concerns"
        C1[Logging]
        C2[Error Handling]
        C3[Security/ACL]
        C4[Configuration]
    end

    T1 --> A1
    T2 --> A2
    A1 --> A2
    A2 --> A3
    A2 --> A4
    A2 --> A5

    A3 --> B1
    A4 --> B2
    A3 --> B3
    A3 --> B4
    A3 --> B5
    A3 --> B6
    A3 --> B7

    B1 --> S1
    B2 --> S2
    B3 --> S3
    B4 --> S4
    B5 --> S5

    S1 --> D1
    S2 --> D2
    S3 --> D3

    D1 --> DS1
    D2 --> DS1
    D3 --> DS2
    S4 --> DS3

    C1 -.-> B1
    C2 -.-> B1
    C3 -.-> A3
    C4 -.-> B1

    style B1 fill:#c8e6c9
    style S1 fill:#fff9c4
    style D1 fill:#ffccbc
    style DS1 fill:#f8bbd0
```

### Layer Responsibilities

#### 1. Presentation Layer
- **Purpose**: User interface rendering
- **Components**:
  - Template engine (Smarty-like)
  - CSS frameworks
  - JavaScript libraries
  - Theme system
- **Technology**: HTML5, CSS3, JavaScript, jQuery

#### 2. Application Layer
- **Purpose**: Request handling and routing
- **Components**:
  - Front controller (index.php)
  - Routing system
  - Page controllers
  - Admin controllers
- **Pattern**: Front Controller Pattern

#### 3. Business Logic Layer
- **Purpose**: Core business rules and operations
- **Components**:
  - Domain models
  - Business services
  - Validation logic
  - Workflow orchestration
- **Key Classes**: Core, User, Member, Game, Article, Portal

#### 4. Service Layer
- **Purpose**: Reusable application services
- **Components**:
  - Authentication
  - Authorization (ACL)
  - Caching
  - Email
  - File handling
  - Notifications
- **Pattern**: Service Locator (Registry)

#### 5. Data Access Layer
- **Purpose**: Database abstraction and data management
- **Components**:
  - Database wrapper
  - PDH (Plus Data Handler) - caching layer
  - Data handlers
  - Query builders
- **Pattern**: Repository Pattern, Data Mapper

#### 6. Cross-Cutting Concerns
- **Logging**: Comprehensive activity logging
- **Security**: ACL system, input validation
- **Error Handling**: Centralized exception handling
- **Configuration**: Database-driven configuration

---

## Component Architecture

### Core Components Diagram

```mermaid
graph TB
    subgraph "Core System"
        CORE[Core Class - Application Kernel]
        REG[Registry - Service Locator]
        SREG[Super Registry - Global State]
        ENV[Environment - System Info]
        CONFIG[Config - Settings Manager]
    end

    subgraph "User & Security"
        USER[User Class]
        AUTH[Authentication]
        ACL[Access Control List]
        SESSION[Session Manager]
        BRIDGE[Bridge - External Auth]
    end

    subgraph "Member Management"
        MEMBER[Member Class]
        RANK[Ranks]
        PROFILE[Profile Fields]
        PDH[Plus Data Handler - Cache]
    end

    subgraph "DKP System"
        EVENT[Events]
        RAID[Raids]
        ITEM[Items]
        ADJ[Adjustments]
        APA[Auto Point Adjustments]
        MDKP[Multi-DKP]
    end

    subgraph "Content & Portal"
        ARTICLE[Articles]
        PORTAL[Portal System]
        CALENDAR[Calendar]
        COMMENT[Comments]
    end

    subgraph "Plugin System"
        PLUGIN_MGR[Plugin Manager]
        PLUGIN_BASE[Plugin Base Class]
        HOOKS[Hook System]
        REPO[Repository]
    end

    subgraph "Utilities"
        TIME[Time Handling]
        FORM[Form Builder]
        INPUT[Input Validation]
        UPLOAD[File Uploader]
        EMAIL[Email Service]
        NOTIF[Notifications]
        CRON[Cron Jobs]
    end

    CORE --> REG
    REG --> SREG
    CORE --> ENV
    CORE --> CONFIG

    USER --> AUTH
    USER --> ACL
    USER --> SESSION
    AUTH --> BRIDGE

    MEMBER --> RANK
    MEMBER --> PROFILE
    MEMBER --> PDH

    RAID --> EVENT
    RAID --> ITEM
    RAID --> ADJ
    EVENT --> APA
    EVENT --> MDKP

    ARTICLE --> COMMENT
    PORTAL --> ARTICLE

    PLUGIN_MGR --> PLUGIN_BASE
    PLUGIN_BASE --> HOOKS
    PLUGIN_MGR --> REPO

    CORE --> USER
    CORE --> PLUGIN_MGR
    CORE --> TIME

    style CORE fill:#ff6b6b
    style REG fill:#4ecdc4
    style PLUGIN_MGR fill:#ffe66d
    style PDH fill:#a8e6cf
```

### Component Interaction Flow

```mermaid
sequenceDiagram
    participant Browser
    participant FrontController
    participant Routing
    participant Core
    participant Registry
    participant User
    participant ACL
    participant PageController
    participant DataHandler
    participant Database
    participant Template

    Browser->>FrontController: HTTP Request
    FrontController->>Core: Initialize
    Core->>Registry: Register Services
    Core->>User: Initialize Session
    User->>Database: Load User Data
    Database-->>User: User Record
    User->>ACL: Load Permissions

    FrontController->>Routing: Route Request
    Routing->>PageController: Execute Action

    PageController->>ACL: Check Permission
    ACL-->>PageController: Authorized

    PageController->>DataHandler: Fetch Data
    DataHandler->>Database: Query
    Database-->>DataHandler: Result Set
    DataHandler-->>PageController: Processed Data

    PageController->>Template: Render View
    Template-->>Browser: HTML Response
```

---

## Core Class Structure

### Registry Pattern Implementation

```mermaid
classDiagram
    class SuperRegistry {
        -instances: array
        +getInstance(key): object
        +register(key, object): void
        +exists(key): bool
    }

    class Registry {
        -services: array
        +register(name, service): void
        +retrieve(name): service
        +alias(name, alias): void
    }

    class Core {
        -db: database
        -user: User
        -config: Config
        -time: Time
        -env: Environment
        +__construct()
        +init(): void
        +get_db(): database
        +get_user(): User
    }

    class User {
        -id: int
        -username: string
        -permissions: array
        +login(username, password): bool
        +check_auth(permission): bool
        +is_logged_in(): bool
    }

    class ACL {
        -permissions: array
        +check_permission(user_id, auth_id): bool
        +get_user_permissions(user_id): array
        +set_permission(user_id, auth_id, value): void
    }

    SuperRegistry --> Registry
    Registry --> Core
    Core --> User
    Core --> ACL
    User --> ACL
```

---

## Deployment Architecture

### Standard Deployment

```mermaid
graph TB
    subgraph "Client Layer"
        Browser[Web Browser]
    end

    subgraph "Web Server - Apache/Nginx"
        WebServer[HTTP Server]
        PHP[PHP-FPM/mod_php]
        Files[Static Files]
    end

    subgraph "Application Server"
        App[EQdkpPlus Application]
        Plugins[Plugin Instances]
        Cache[File Cache]
        Sessions[Session Storage]
    end

    subgraph "Database Server"
        MySQL[(MySQL Database)]
    end

    subgraph "External Services"
        SMTP[Email Server]
        GameAPI[Game APIs]
        CDN[CDN - Optional]
    end

    Browser <-->|HTTPS| WebServer
    WebServer --> PHP
    WebServer --> Files
    PHP --> App
    App --> Plugins
    App --> Cache
    App --> Sessions
    App --> MySQL
    App --> SMTP
    App --> GameAPI
    Browser -.->|Static Assets| CDN

    style Browser fill:#e3f2fd
    style MySQL fill:#ffebee
    style App fill:#e8f5e9
```

### High-Availability Deployment

```mermaid
graph TB
    subgraph "Load Balancer"
        LB[HAProxy/Nginx LB]
    end

    subgraph "Web Tier - Multiple Nodes"
        Web1[Web Server 1]
        Web2[Web Server 2]
        Web3[Web Server N]
    end

    subgraph "Application Tier"
        App1[EQdkpPlus Instance 1]
        App2[EQdkpPlus Instance 2]
        App3[EQdkpPlus Instance N]
    end

    subgraph "Shared Storage"
        NFS[NFS/Shared FileSystem]
        Redis[Redis Cache - Optional]
        SessionStore[Centralized Sessions]
    end

    subgraph "Database Tier"
        MasterDB[(MySQL Master)]
        SlaveDB1[(MySQL Slave 1)]
        SlaveDB2[(MySQL Slave 2)]
    end

    LB --> Web1
    LB --> Web2
    LB --> Web3

    Web1 --> App1
    Web2 --> App2
    Web3 --> App3

    App1 --> NFS
    App2 --> NFS
    App3 --> NFS

    App1 --> Redis
    App2 --> Redis
    App3 --> Redis

    App1 --> SessionStore
    App2 --> SessionStore
    App3 --> SessionStore

    App1 --> MasterDB
    App2 --> MasterDB
    App3 --> MasterDB

    MasterDB --> SlaveDB1
    MasterDB --> SlaveDB2

    style LB fill:#fff3e0
    style MasterDB fill:#ffcdd2
    style Redis fill:#c8e6c9
```

---

## Security Architecture

### Security Layers

```mermaid
graph TB
    subgraph "Authentication Layer"
        A1[Login Form]
        A2[Password Hashing]
        A3[Session Token]
        A4[Remember Me Cookie]
        A5[Bridge Authentication]
    end

    subgraph "Authorization Layer"
        B1[ACL System]
        B2[Permission Checking]
        B3[Group Permissions]
        B4[User Permissions]
        B5[Default Permissions]
    end

    subgraph "Input Validation Layer"
        C1[Input Class]
        C2[Type Validation]
        C3[XSS Prevention]
        C4[SQL Injection Prevention]
        C5[CSRF Tokens]
    end

    subgraph "Session Security"
        D1[Session Fixation Protection]
        D2[Session Timeout]
        D3[IP Validation]
        D4[Browser Fingerprinting]
        D5[Failed Login Throttling]
    end

    subgraph "Data Protection"
        E1[Encrypted Passwords]
        E2[Secure Config Storage]
        E3[Access Logs]
        E4[Audit Trail]
    end

    A1 --> A2
    A2 --> A3
    A3 --> D1
    A4 --> D2

    B1 --> B2
    B2 --> B3
    B2 --> B4
    B3 --> B5

    C1 --> C2
    C2 --> C3
    C2 --> C4
    C1 --> C5

    D1 --> E3
    B2 --> E4

    style A2 fill:#ffcdd2
    style B1 fill:#c5cae9
    style C3 fill:#fff9c4
    style E1 fill:#c8e6c9
```

### Security Flow

```mermaid
sequenceDiagram
    participant User
    participant LoginPage
    participant Auth
    participant ACL
    participant Session
    participant Database
    participant AuditLog

    User->>LoginPage: Submit Credentials
    LoginPage->>Auth: Validate Input
    Auth->>Database: Check Username
    Database-->>Auth: User Record
    Auth->>Auth: Verify Password Hash

    alt Authentication Success
        Auth->>Session: Create Session
        Session->>Database: Store Session
        Auth->>AuditLog: Log Success
        Auth-->>User: Redirect to Dashboard
    else Authentication Failure
        Auth->>AuditLog: Log Failed Attempt
        Auth->>Session: Increment Failed Count
        alt Too Many Failures
            Auth-->>User: Account Locked
        else
            Auth-->>User: Invalid Credentials
        end
    end

    User->>LoginPage: Access Protected Page
    LoginPage->>Session: Validate Session
    Session->>ACL: Check Permission

    alt Authorized
        ACL-->>User: Grant Access
    else Unauthorized
        ACL->>AuditLog: Log Unauthorized Access
        ACL-->>User: Access Denied
    end
```

---

## Integration Architecture

### External System Integration

```mermaid
graph TB
    subgraph "EQdkpPlus Core"
        CORE[Core System]
    end

    subgraph "Bridge System"
        BRIDGE[Bridge Manager]
        BRIDGE_PHPBB[phpBB Bridge]
        BRIDGE_VB[vBulletin Bridge]
        BRIDGE_WP[WordPress Bridge]
        BRIDGE_CUSTOM[Custom Bridge]
    end

    subgraph "API Layer"
        API[REST API]
        EXCHANGE[Exchange System]
        EXPORT[Data Export]
    end

    subgraph "External Systems"
        FORUM[Forum Systems]
        CMS[CMS Systems]
        DISCORD[Discord Bots]
        EXTERNAL_APPS[External Applications]
        GAME_APIS[Game APIs]
    end

    subgraph "Data Exchange"
        RSS[RSS Feeds]
        ICAL[iCal Calendar Export]
        JSON[JSON Export]
        XML[XML Export]
    end

    CORE --> BRIDGE
    BRIDGE --> BRIDGE_PHPBB
    BRIDGE --> BRIDGE_VB
    BRIDGE --> BRIDGE_WP
    BRIDGE --> BRIDGE_CUSTOM

    CORE --> API
    API --> EXCHANGE
    API --> EXPORT

    BRIDGE_PHPBB --> FORUM
    BRIDGE_VB --> FORUM
    BRIDGE_WP --> CMS

    API --> DISCORD
    API --> EXTERNAL_APPS
    CORE --> GAME_APIS

    EXPORT --> RSS
    EXPORT --> ICAL
    EXPORT --> JSON
    EXPORT --> XML

    style CORE fill:#e1f5ff
    style BRIDGE fill:#fff9c4
    style API fill:#c8e6c9
```

### Plugin Architecture

```mermaid
graph TB
    subgraph "Core System"
        PLUGIN_MGR[Plugin Manager]
        HOOK_SYS[Hook System]
        CORE_EVENTS[Core Events]
    end

    subgraph "Plugin Types"
        PLUGIN_GENERIC[Generic Plugin]
        PLUGIN_PORTAL[Portal Module]
        PLUGIN_PAGE[Page Object]
        PLUGIN_GAME[Game Plugin]
    end

    subgraph "Plugin Lifecycle"
        INSTALL[Install]
        ACTIVATE[Activate]
        CONFIGURE[Configure]
        EXECUTE[Execute]
        DEACTIVATE[Deactivate]
        UNINSTALL[Uninstall]
    end

    subgraph "Plugin Features"
        DB_CHANGES[Database Changes]
        CONFIG_OPTS[Configuration Options]
        PERMISSIONS[Custom Permissions]
        TEMPLATES[Custom Templates]
        HOOKS[Event Hooks]
    end

    PLUGIN_MGR --> HOOK_SYS
    HOOK_SYS --> CORE_EVENTS

    PLUGIN_MGR --> PLUGIN_GENERIC
    PLUGIN_MGR --> PLUGIN_PORTAL
    PLUGIN_MGR --> PLUGIN_PAGE
    PLUGIN_MGR --> PLUGIN_GAME

    PLUGIN_GENERIC --> INSTALL
    INSTALL --> ACTIVATE
    ACTIVATE --> CONFIGURE
    CONFIGURE --> EXECUTE
    EXECUTE --> DEACTIVATE
    DEACTIVATE --> UNINSTALL

    PLUGIN_GENERIC --> DB_CHANGES
    PLUGIN_GENERIC --> CONFIG_OPTS
    PLUGIN_GENERIC --> PERMISSIONS
    PLUGIN_GENERIC --> TEMPLATES
    PLUGIN_GENERIC --> HOOKS

    style PLUGIN_MGR fill:#ff6b6b
    style HOOK_SYS fill:#4ecdc4
    style PLUGIN_GENERIC fill:#95e1d3
```

---

## Caching Strategy

### Cache Architecture

```mermaid
graph TB
    subgraph "Application Layer"
        APP[Application]
    end

    subgraph "Cache Layer"
        PDH[Plus Data Handler - PDH]
        FILE_CACHE[File Cache]
        TEMPLATE_CACHE[Template Cache]
        DATA_CACHE[Data Cache]
    end

    subgraph "Cache Types"
        USER_CACHE[User Cache]
        MEMBER_CACHE[Member Cache]
        CONFIG_CACHE[Config Cache]
        QUERY_CACHE[Query Cache]
    end

    subgraph "Storage"
        DISK[File System]
        MEMORY[Memory - Optional]
    end

    APP --> PDH
    PDH --> FILE_CACHE
    PDH --> TEMPLATE_CACHE
    PDH --> DATA_CACHE

    DATA_CACHE --> USER_CACHE
    DATA_CACHE --> MEMBER_CACHE
    DATA_CACHE --> CONFIG_CACHE
    DATA_CACHE --> QUERY_CACHE

    FILE_CACHE --> DISK
    TEMPLATE_CACHE --> DISK
    DATA_CACHE --> DISK
    DATA_CACHE -.Optional.-> MEMORY

    style PDH fill:#a8e6cf
    style DATA_CACHE fill:#ffd3b6
```

---

## Scalability Considerations

### Horizontal Scaling Strategy

1. **Stateless Application Tier**
   - Session storage in database or Redis
   - Shared file storage (NFS/S3)
   - Load balancer distribution

2. **Database Scaling**
   - Master-slave replication
   - Read/write splitting
   - Query optimization
   - Connection pooling

3. **Caching Strategy**
   - Centralized cache (Redis/Memcached)
   - CDN for static assets
   - Template caching
   - Query result caching

4. **Asset Optimization**
   - CSS/JS minification
   - Image optimization
   - Lazy loading
   - CDN integration

---

## Technology Stack Summary

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | HTML5, CSS3, JavaScript | User Interface |
| **JavaScript** | jQuery, AJAX | Dynamic interactions |
| **Backend** | PHP 5.6+ (7.x+ recommended) | Application logic |
| **Database** | MySQL 5.5+ | Data persistence |
| **Template** | Custom template engine | View rendering |
| **Web Server** | Apache/Nginx | HTTP serving |
| **Cache** | File-based cache | Performance optimization |
| **Session** | Database/File sessions | State management |

---

## Design Patterns Used

1. **Front Controller**: Single entry point (index.php)
2. **Registry/Service Locator**: Central service access
3. **Factory**: Object creation
4. **Repository**: Data access abstraction
5. **Template Method**: Page rendering
6. **Observer**: Hook/Event system
7. **Singleton**: Core service instances
8. **Strategy**: Plugin extensibility
9. **Adapter**: Bridge implementations

---

**Document Control**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-10-19 | System Analysis | Initial architecture documentation |
