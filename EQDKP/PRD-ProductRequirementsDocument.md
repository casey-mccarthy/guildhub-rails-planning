# Product Requirements Document (PRD)
## EQdkpPlus - Guild Management System

**Version:** 1.0
**Date:** October 19, 2025
**Status:** Analysis of Existing System
**License:** GNU Affero General Public License v3

---

## 1. Executive Summary

EQdkpPlus (EverQuest Dragon Kill Points Plus) is a comprehensive guild management system designed for MMORPG (Massively Multiplayer Online Role-Playing Game) gaming communities. The system provides tools for managing guild members, tracking raid attendance, distributing loot, managing DKP (Dragon Kill Points) systems, and fostering community engagement through articles, calendars, and portal features.

### 1.1 Purpose
To provide gaming guilds with a centralized, web-based platform for managing all aspects of guild operations, including:
- Member management and roster tracking
- DKP/point system management
- Raid scheduling and attendance tracking
- Loot distribution and item tracking
- Community portal with news and articles
- Event calendar and raid planning

### 1.2 Target Audience
- MMORPG gaming guilds and clans
- Guild leaders and officers
- Raid leaders
- Guild members
- Multi-guild alliances

---

## 2. Product Overview

### 2.1 Product Vision
A flexible, extensible guild management platform that adapts to various gaming communities' needs through a robust plugin architecture and multi-game support.

### 2.2 Product Goals
1. **Simplify Guild Management**: Streamline administrative tasks for guild leadership
2. **Fair Loot Distribution**: Provide transparent systems for item distribution
3. **Community Engagement**: Foster guild community through integrated communication tools
4. **Flexibility**: Support multiple games, DKP systems, and organizational structures
5. **Extensibility**: Allow customization through plugins and themes

---

## 3. Core Features & Requirements

### 3.1 User Management

#### 3.1.1 User Accounts
- **REQ-USER-001**: System shall support user registration and authentication
- **REQ-USER-002**: Users shall have customizable profiles with timezone, language, and style preferences
- **REQ-USER-003**: System shall support email confirmation for new accounts
- **REQ-USER-004**: System shall track user login history and last visit timestamps
- **REQ-USER-005**: Users shall have customizable privacy settings
- **REQ-USER-006**: System shall support away mode with start/end dates and notes

#### 3.1.2 Authorization & Permissions
- **REQ-AUTH-001**: System shall implement role-based access control (RBAC)
- **REQ-AUTH-002**: Permissions shall be assignable to individual users or groups
- **REQ-AUTH-003**: System shall support user groups with hierarchical permissions
- **REQ-AUTH-004**: Each permission shall have configurable default settings

#### 3.1.3 Session Management
- **REQ-SESS-001**: System shall manage user sessions with timeout capabilities
- **REQ-SESS-002**: Sessions shall track IP address and browser information
- **REQ-SESS-003**: System shall support failed login attempt tracking and lockout
- **REQ-SESS-004**: Persistent sessions shall be available via "Remember Me" functionality

### 3.2 Member Management

#### 3.2.1 Character/Member Profiles
- **REQ-MEM-001**: System shall distinguish between users (accounts) and members (characters)
- **REQ-MEM-002**: Members shall have customizable profile data specific to game
- **REQ-MEM-003**: System shall support main/alt character relationships
- **REQ-MEM-004**: Members shall have status indicators (active, inactive, etc.)
- **REQ-MEM-005**: Members shall be assigned to ranks with customizable hierarchy
- **REQ-MEM-006**: System shall track member creation date and last update timestamp
- **REQ-MEM-007**: Members shall support profile pictures and notes

#### 3.2.2 Profile Fields
- **REQ-PROF-001**: System shall support custom profile fields per game
- **REQ-PROF-002**: Profile fields shall support multiple data types (text, dropdown, number, etc.)
- **REQ-PROF-003**: Profile fields shall be categorizable and sortable
- **REQ-PROF-004**: Profile fields shall be optionally visible on member profiles

#### 3.2.3 Member Ranks
- **REQ-RANK-001**: System shall support unlimited member ranks
- **REQ-RANK-002**: Ranks shall have customizable names, icons, prefixes, and suffixes
- **REQ-RANK-003**: Ranks shall be sortable and hideable
- **REQ-RANK-004**: One rank shall be designated as default for new members

### 3.3 DKP & Points Management

#### 3.3.1 Multi-DKP System
- **REQ-DKP-001**: System shall support multiple independent DKP pools
- **REQ-DKP-002**: Each DKP pool shall have a name and description
- **REQ-DKP-003**: Events shall be assignable to one or more DKP pools
- **REQ-DKP-004**: System shall track current, earned, spent points per member per pool

#### 3.3.2 Events
- **REQ-EVENT-001**: System shall maintain a library of event types
- **REQ-EVENT-002**: Events shall have configurable point values
- **REQ-EVENT-003**: Events shall support custom icons
- **REQ-EVENT-004**: Events shall be linkable to item pools
- **REQ-EVENT-005**: Events shall be optionally visible on member profiles

#### 3.3.3 Raids
- **REQ-RAID-001**: System shall track individual raid instances with date, event type, and value
- **REQ-RAID-002**: Raids shall support attendance tracking for multiple members
- **REQ-RAID-003**: Raids shall support custom notes and additional data
- **REQ-RAID-004**: Raid point values can override event defaults
- **REQ-RAID-005**: System shall support auto-point adjustments (APA)

#### 3.3.4 Adjustments
- **REQ-ADJ-001**: System shall support manual point adjustments for members
- **REQ-ADJ-002**: Adjustments shall require a reason and track who made them
- **REQ-ADJ-003**: Adjustments shall be linkable to events or raids
- **REQ-ADJ-004**: Adjustments shall support group operations (mass adjustments)

#### 3.3.5 Items & Loot
- **REQ-ITEM-001**: System shall track items awarded to members
- **REQ-ITEM-002**: Items shall have point costs and be linked to raids
- **REQ-ITEM-003**: Items shall support game item IDs for integration
- **REQ-ITEM-004**: Items shall be categorized by item pools
- **REQ-ITEM-005**: Items shall support custom colors for display

#### 3.3.6 Item Pools
- **REQ-POOL-001**: System shall support multiple item pools
- **REQ-POOL-002**: Item pools shall be linkable to DKP pools (many-to-many)
- **REQ-POOL-003**: Item pools shall have names and descriptions

### 3.4 Calendar & Event Management

#### 3.4.1 Calendar System
- **REQ-CAL-001**: System shall support multiple calendars
- **REQ-CAL-002**: Calendars shall have custom colors and visibility settings
- **REQ-CAL-003**: Calendars shall support external feed integration
- **REQ-CAL-004**: Calendars shall be restrictable by permissions

#### 3.4.2 Calendar Events
- **REQ-CALEV-001**: Events shall have start and end timestamps
- **REQ-CALEV-002**: Events shall support all-day event flag
- **REQ-CALEV-003**: Events shall support repeating events
- **REQ-CALEV-004**: Events shall support private/public visibility
- **REQ-CALEV-005**: Events shall be closable to prevent further signups
- **REQ-CALEV-006**: Events shall support custom timezones

#### 3.4.3 Raid Signups
- **REQ-SIGNUP-001**: Members shall be able to signup for calendar events
- **REQ-SIGNUP-002**: Signups shall support multiple status types (confirmed, tentative, declined)
- **REQ-SIGNUP-003**: Signups shall support role selection
- **REQ-SIGNUP-004**: Signups shall support optional notes
- **REQ-SIGNUP-005**: Signups shall be modifiable by raid leaders
- **REQ-SIGNUP-006**: System shall support guest signups (non-members)
- **REQ-SIGNUP-007**: Signups shall be organizable into raid groups

### 3.5 Content Management

#### 3.5.1 Articles
- **REQ-ART-001**: System shall support article creation with rich text editor
- **REQ-ART-002**: Articles shall support categorization
- **REQ-ART-003**: Articles shall support featured status
- **REQ-ART-004**: Articles shall support publish/unpublish with date ranges
- **REQ-ART-005**: Articles shall support comments and voting
- **REQ-ART-006**: Articles shall support preview images and tags
- **REQ-ART-007**: Articles shall support custom URL aliases
- **REQ-ART-008**: Articles shall track view counts and edit history

#### 3.5.2 Article Categories
- **REQ-ARTCAT-001**: Categories shall support hierarchical organization
- **REQ-ARTCAT-002**: Categories shall have custom portal layouts
- **REQ-ARTCAT-003**: Categories shall support pagination settings
- **REQ-ARTCAT-004**: Categories shall have permission controls
- **REQ-ARTCAT-005**: Categories shall support RSS feed generation

#### 3.5.3 Comments
- **REQ-COM-001**: System shall support threaded comments
- **REQ-COM-002**: Comments shall be attachable to various content types
- **REQ-COM-003**: Comments shall track author and timestamp
- **REQ-COM-004**: Comments shall support reply functionality

### 3.6 Portal System

#### 3.6.1 Portal Modules
- **REQ-PORT-001**: System shall support modular portal widgets
- **REQ-PORT-002**: Portal modules shall be positionable in layouts
- **REQ-PORT-003**: Portal modules shall support visibility permissions
- **REQ-PORT-004**: Portal modules shall be collapsible

#### 3.6.2 Portal Layouts
- **REQ-PORTLAY-001**: System shall support multiple portal layout templates
- **REQ-PORTLAY-002**: Layouts shall define block structure and positioning
- **REQ-PORTLAY-003**: Layouts shall be assignable to different routes/pages
- **REQ-PORTLAY-004**: Layouts shall support custom module configurations

#### 3.6.3 Links & Menus
- **REQ-LINK-001**: System shall support custom menu links
- **REQ-LINK-002**: Links shall support internal and external URLs
- **REQ-LINK-003**: Links shall support target window configuration
- **REQ-LINK-004**: Links shall be sortable and have visibility controls

### 3.7 Plugin & Extension System

#### 3.7.1 Plugin Architecture
- **REQ-PLUG-001**: System shall support third-party plugins
- **REQ-PLUG-002**: Plugins shall be enable/disable without code modification
- **REQ-PLUG-003**: Plugins shall support version tracking
- **REQ-PLUG-004**: Plugins shall integrate with core permission system

#### 3.7.2 Repository
- **REQ-REPO-001**: System shall maintain a repository of available extensions
- **REQ-REPO-002**: Repository shall track plugin metadata (version, author, description)
- **REQ-REPO-003**: Repository shall support plugin ratings
- **REQ-REPO-004**: Repository shall track PHP and core version dependencies

### 3.8 Theming & Styles

#### 3.8.1 Template System
- **REQ-THEME-001**: System shall support multiple themes
- **REQ-THEME-002**: Themes shall be switchable without code changes
- **REQ-THEME-003**: Users shall be able to select preferred theme (if allowed)

#### 3.8.2 Style Customization
- **REQ-STYLE-001**: Styles shall support extensive color customization
- **REQ-STYLE-002**: Styles shall support custom background images
- **REQ-STYLE-003**: Styles shall support custom logos and favicons
- **REQ-STYLE-004**: Styles shall support custom CSS/LESS additions
- **REQ-STYLE-005**: Styles shall support layout width customization

### 3.9 Administrative Features

#### 3.9.1 Logging & Audit
- **REQ-LOG-001**: System shall log all significant actions
- **REQ-LOG-002**: Logs shall track user, timestamp, IP address, and session ID
- **REQ-LOG-003**: Logs shall support categorization by tags and plugins
- **REQ-LOG-004**: Logs shall be searchable and filterable

#### 3.9.2 Backup & Restore
- **REQ-BACKUP-001**: System shall support database backups
- **REQ-BACKUP-002**: Backups shall be downloadable
- **REQ-BACKUP-003**: System shall support automated backup scheduling

#### 3.9.3 Configuration
- **REQ-CONFIG-001**: System shall store configuration in database
- **REQ-CONFIG-002**: Configuration shall be plugin-aware
- **REQ-CONFIG-003**: Configuration changes shall be persistent across sessions

#### 3.9.4 Maintenance
- **REQ-MAINT-001**: System shall support cache clearing
- **REQ-MAINT-002**: System shall support user maintenance operations
- **REQ-MAINT-003**: System shall provide database information viewing

### 3.10 Integration & Interoperability

#### 3.10.1 Bridge System
- **REQ-BRIDGE-001**: System shall support integration with external platforms (forums, CMS)
- **REQ-BRIDGE-002**: Bridge shall synchronize user accounts
- **REQ-BRIDGE-003**: Bridge shall support configurable field mappings

#### 3.10.2 API
- **REQ-API-001**: System shall provide API endpoints for external access
- **REQ-API-002**: API shall support authentication via exchange keys
- **REQ-API-003**: API shall support data export functionality

#### 3.10.3 Data Import/Export
- **REQ-EXPORT-001**: System shall support data export in multiple formats
- **REQ-EXPORT-002**: System shall support calendar export (iCal format)
- **REQ-EXPORT-003**: System shall support RSS feed generation

### 3.11 Notifications & Messaging

#### 3.11.1 Notification System
- **REQ-NOTIF-001**: System shall support user notifications
- **REQ-NOTIF-002**: Notifications shall be categorizable by type
- **REQ-NOTIF-003**: Users shall configure notification preferences
- **REQ-NOTIF-004**: Notifications shall support grouping to reduce spam

#### 3.11.2 Email System
- **REQ-EMAIL-001**: System shall support email notifications
- **REQ-EMAIL-002**: System shall support mass email functionality
- **REQ-EMAIL-003**: Emails shall use customizable templates

#### 3.11.3 Messenger
- **REQ-MSG-001**: System shall support internal messaging
- **REQ-MSG-002**: Messages shall support multiple delivery methods

### 3.12 Automation & Jobs

#### 3.12.1 Cron Jobs
- **REQ-CRON-001**: System shall support scheduled tasks
- **REQ-CRON-002**: Cron jobs shall support repeating schedules
- **REQ-CRON-003**: Cron jobs shall be enable/disable individually
- **REQ-CRON-004**: Cron jobs shall track last run and next run times
- **REQ-CRON-005**: Cron jobs shall support external and AJAX execution

#### 3.12.2 Auto Point Adjustments
- **REQ-APA-001**: System shall support automated point calculations
- **REQ-APA-002**: Auto adjustments shall be configurable per event
- **REQ-APA-003**: Auto adjustments shall be auditable

---

## 4. Non-Functional Requirements

### 4.1 Performance
- **NFR-PERF-001**: Pages shall load within 2 seconds under normal load
- **NFR-PERF-002**: System shall support caching to improve performance
- **NFR-PERF-003**: Database queries shall be optimized with proper indexing

### 4.2 Scalability
- **NFR-SCALE-001**: System shall support guilds with 500+ members
- **NFR-SCALE-002**: System shall handle 1000+ concurrent sessions
- **NFR-SCALE-003**: Database shall support 100,000+ raid records

### 4.3 Security
- **NFR-SEC-001**: All passwords shall be hashed using secure algorithms
- **NFR-SEC-002**: System shall prevent SQL injection attacks
- **NFR-SEC-003**: System shall prevent XSS attacks
- **NFR-SEC-004**: System shall implement CSRF protection
- **NFR-SEC-005**: Failed login attempts shall be rate-limited

### 4.4 Reliability
- **NFR-REL-001**: System uptime shall be 99.5% or greater
- **NFR-REL-002**: Data shall be backed up regularly
- **NFR-REL-003**: System shall handle errors gracefully without data loss

### 4.5 Usability
- **NFR-USE-001**: Interface shall be intuitive for non-technical users
- **NFR-USE-002**: System shall support multiple languages
- **NFR-USE-003**: System shall be accessible on desktop and tablet devices
- **NFR-USE-004**: Help documentation shall be available

### 4.6 Maintainability
- **NFR-MAINT-001**: Code shall follow established PHP coding standards
- **NFR-MAINT-002**: Code shall be well-commented and documented
- **NFR-MAINT-003**: System shall support easy version upgrades

### 4.7 Compatibility
- **NFR-COMPAT-001**: System shall support MySQL 5.5+
- **NFR-COMPAT-002**: System shall support PHP 5.6+ (with recommendations for 7.x+)
- **NFR-COMPAT-003**: System shall support modern web browsers (Chrome, Firefox, Safari, Edge)

---

## 5. User Roles & Personas

### 5.1 Guild Leader
**Primary Goals**: Manage guild, configure system, oversee all operations
**Key Features**: Full administrative access, user management, configuration

### 5.2 Officer/Administrator
**Primary Goals**: Manage raids, members, and DKP
**Key Features**: Member management, raid creation, item awards, DKP adjustments

### 5.3 Raid Leader
**Primary Goals**: Schedule raids, manage attendance, distribute loot
**Key Features**: Calendar events, raid attendee management, item tracking

### 5.4 Class Leader
**Primary Goals**: Manage class-specific members and feedback
**Key Features**: Member viewing, limited administrative functions

### 5.5 Guild Member
**Primary Goals**: View DKP, sign up for raids, participate in community
**Key Features**: Profile viewing, raid signup, article reading, commenting

### 5.6 Guest/Applicant
**Primary Goals**: View guild information, potentially apply
**Key Features**: Limited public viewing, registration

---

## 6. Use Cases

### 6.1 UC-001: Create and Schedule Raid Event
**Actor**: Raid Leader
**Flow**:
1. Raid leader logs into system
2. Navigates to calendar
3. Creates new event with details (date, time, description)
4. Sets signup roles and limits
5. Publishes event
6. Members receive notifications
7. Members sign up for event

### 6.2 UC-002: Award Loot After Raid
**Actor**: Officer
**Flow**:
1. Officer completes raid
2. Creates raid record with attendees
3. Awards items to members
4. System automatically deducts DKP
5. System logs transaction
6. Member points updated in real-time

### 6.3 UC-003: View Member DKP Standing
**Actor**: Guild Member
**Flow**:
1. Member logs in
2. Navigates to standings page
3. Views current, earned, spent points across all pools
4. Filters by DKP pool or time period
5. Exports data if needed

### 6.4 UC-004: Publish Guild News Article
**Actor**: Officer
**Flow**:
1. Officer creates new article
2. Adds title, content, images, tags
3. Selects category
4. Sets publish date/time
5. Enables comments
6. Publishes article
7. Members see article on portal
8. Notifications sent to subscribers

---

## 7. Technical Constraints

### 7.1 Technology Stack
- **Backend**: PHP 5.6+ (recommended 7.x+)
- **Database**: MySQL 5.5+
- **Frontend**: HTML5, CSS3, JavaScript
- **Character Encoding**: UTF-8

### 7.2 Server Requirements
- Web server with PHP support (Apache/Nginx)
- MySQL database server
- Minimum 256MB PHP memory limit
- File upload support
- Cron job capability (optional but recommended)

### 7.3 Third-Party Dependencies
- Various PHP libraries (located in /libraries directory)
- JavaScript libraries for UI components
- Game-specific integration libraries

---

## 8. Future Enhancements

### 8.1 Potential Features (Not in Current Scope)
- Mobile native applications (iOS/Android)
- Real-time chat integration
- Advanced analytics and reporting dashboards
- Machine learning for loot distribution optimization
- Discord/Slack integration
- OAuth2 authentication
- REST API with comprehensive documentation
- GraphQL support
- Progressive Web App (PWA) capabilities

### 8.2 Scalability Improvements
- Microservices architecture
- Redis/Memcached integration
- CDN integration for static assets
- Horizontal scaling support

---

## 9. Success Metrics

### 9.1 Adoption Metrics
- Number of active guilds using system
- Number of active users per guild
- User retention rate (30/60/90 day)

### 9.2 Engagement Metrics
- Daily/weekly active users
- Average session duration
- Number of raids tracked per month
- Number of items awarded per month
- Article views and comments

### 9.3 Performance Metrics
- Page load time (target: <2s)
- Server response time (target: <500ms)
- Database query performance
- Error rate (target: <0.1%)

### 9.4 User Satisfaction
- User feedback scores
- Support ticket volume
- Feature request tracking
- Community activity level

---

## 10. Risks & Mitigation

### 10.1 Technical Risks
| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Database performance degradation with large datasets | High | Medium | Implement caching, optimize queries, add indexes |
| Security vulnerabilities | Critical | Medium | Regular security audits, updates, input validation |
| PHP version compatibility | Medium | Low | Maintain compatibility layers, test across versions |
| Plugin conflicts | Medium | Medium | Plugin sandboxing, dependency management |

### 10.2 Business Risks
| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Game changes breaking integration | High | High | Abstraction layers, plugin updates |
| Competing solutions | Medium | High | Maintain feature parity, focus on extensibility |
| Declining MMORPG market | Medium | Medium | Expand to other game genres |
| Maintenance challenges | High | Medium | Clear documentation, community involvement |

---

## 11. Assumptions & Dependencies

### 11.1 Assumptions
- Users have basic web browsing knowledge
- Guild leadership has server access for installation
- Internet connectivity is reliable
- Game APIs remain stable or accessible

### 11.2 Dependencies
- MySQL database availability
- PHP hosting environment
- External game data sources (where applicable)
- Email server for notifications

---

## 12. Glossary

| Term | Definition |
|------|------------|
| **DKP** | Dragon Kill Points - a point system for tracking member contributions and loot priority |
| **Raid** | A large-scale group activity in MMORPGs, typically requiring coordination of many players |
| **Loot** | Items or rewards obtained from completing game content |
| **Guild/Clan** | An organized group of players in an MMORPG |
| **Alt** | An alternate character played by the same person as their main character |
| **Main** | The primary character a player uses |
| **Item Pool** | A categorization of items for management purposes |
| **Bridge** | Integration mechanism with external platforms |
| **Portal Module** | A widget or component displayed on the guild website |
| **APA** | Auto Point Adjustment - automated calculation of points |

---

## 13. Appendices

### 13.1 Related Documents
- Entity Relationship Diagram (ERD)
- System Architecture Document
- Component Diagram
- Technical Specifications
- API Documentation

### 13.2 References
- EQdkpPlus GitHub Repository: https://github.com/EQdkpPlus/core
- EQdkpPlus Wiki: https://eqdkpplus.github.io/wiki/
- GNU Affero General Public License v3: https://www.gnu.org/licenses/agpl-3.0.html

---

**Document Control**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-10-19 | System Analysis | Initial PRD based on codebase analysis |

