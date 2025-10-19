# Product Requirements Document (PRD)
## GuildHub - Modern Guild Management Platform
### Ruby on Rails Implementation

**Project Name:** GuildHub (Rails Implementation of EQdkpPlus)
**Version:** 1.0
**Date:** October 19, 2025
**Status:** Planning Phase
**Target Launch:** Q2 2026
**License:** GNU Affero General Public License v3

---

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Project Vision & Goals](#project-vision--goals)
3. [Why Ruby on Rails?](#why-ruby-on-rails)
4. [Core Features & Requirements](#core-features--requirements)
5. [Modern Enhancements](#modern-enhancements)
6. [Technical Requirements](#technical-requirements)
7. [Success Metrics](#success-metrics)
8. [Project Phases](#project-phases)

---

## 1. Executive Summary

### 1.1 Problem Statement

EQdkpPlus, a widely-used guild management system for MMORPG communities, has been **archived and is no longer maintained**. Despite this, a large active community continues to rely on it for:
- Managing guild rosters and character relationships
- DKP (Dragon Kill Points) systems for fair loot distribution
- Raid scheduling and attendance tracking
- Community engagement through news and events
- Multi-game support with flexible point systems

**The community needs a modern, actively maintained solution that preserves familiar workflows while leveraging contemporary web technologies.**

### 1.2 Solution Overview

**GuildHub** is a complete reimplementation of EQdkpPlus using Ruby on Rails 8.x, providing:

✅ **100% Feature Parity** with EQdkpPlus core functionality
✅ **Data Migration Tools** for seamless transition from PHP version
✅ **Modern Technology Stack** for long-term maintainability
✅ **Enhanced User Experience** with contemporary UI/UX
✅ **API-First Architecture** for mobile apps and integrations
✅ **Active Development & Support** from the community
✅ **Cloud-Ready Deployment** (Docker, Heroku, AWS, etc.)

### 1.3 Target Audience

**Primary Users:**
- Existing EQdkpPlus guilds seeking continued support
- New MMORPG guilds looking for management solutions
- Multi-guild alliances requiring scalable infrastructure

**Geographic Focus:** Global (multi-language support)

**Community Size:** 500+ active EQdkpPlus installations representing 10,000+ guilds

---

## 2. Project Vision & Goals

### 2.1 Vision Statement

> "To become the premier open-source guild management platform for MMORPG communities, combining the battle-tested workflows of EQdkpPlus with modern web technologies and an engaged development community."

### 2.2 Project Goals

#### Short-Term Goals (6 months)
1. **MVP Release** with core DKP and member management
2. **Migration Tools** for existing EQdkpPlus users
3. **Documentation** comprehensive enough for self-hosting
4. **Community Feedback** from 10+ pilot guilds

#### Mid-Term Goals (12 months)
1. **Feature Parity** with EQdkpPlus core
2. **Mobile Apps** (iOS/Android) or responsive PWA
3. **Hosting Platform** for guilds not wanting to self-host
4. **Plugin Ecosystem** for extensibility

#### Long-Term Goals (24 months)
1. **Market Leader** in guild management software
2. **Integration Marketplace** (Discord, game APIs, etc.)
3. **Advanced Analytics** for guild performance
4. **Multi-Game Templates** for instant setup

### 2.3 Success Criteria

| Metric | Target | Timeline |
|--------|--------|----------|
| Active Guilds Migrated | 50+ | 6 months |
| New Guild Signups | 100+ | 12 months |
| Monthly Active Users | 5,000+ | 12 months |
| Plugin/Extensions | 10+ | 18 months |
| GitHub Stars | 500+ | 12 months |
| Community Contributors | 20+ | 18 months |

---

## 3. Why Ruby on Rails?

### 3.1 Technical Advantages

| Advantage | Benefit |
|-----------|---------|
| **Convention over Configuration** | Faster development, less boilerplate |
| **ActiveRecord ORM** | Elegant database interactions, migrations |
| **Built-in Testing** | RSpec, MiniTest for quality assurance |
| **Asset Pipeline** | Modern frontend tooling (Webpack, esbuild) |
| **Security Defaults** | CSRF, XSS, SQL injection prevention built-in |
| **Scalability** | Battle-tested at scale (GitHub, Shopify, Airbnb) |
| **Community & Gems** | Vast ecosystem of well-maintained libraries |
| **Modern Ruby (3.x)** | Performance improvements, pattern matching |

### 3.2 Comparison: PHP vs Rails

| Aspect | EQdkpPlus (PHP) | GuildHub (Rails) |
|--------|-----------------|------------------|
| **Language** | PHP 5.6-7.4 | Ruby 3.x |
| **Framework** | Custom/Bespoke | Rails 8.x |
| **ORM** | Custom DB wrapper | ActiveRecord |
| **Template Engine** | Custom | ERB/Haml/Slim |
| **Package Manager** | Manual/Composer | Bundler (Gems) |
| **Asset Pipeline** | Manual | Sprockets/Webpacker/esbuild |
| **Testing Framework** | Limited/Custom | RSpec/MiniTest |
| **API Support** | Basic/Custom | Rails API mode, GraphQL |
| **WebSockets** | Manual | ActionCable built-in |
| **Background Jobs** | Cron scripts | Sidekiq/Resque |
| **Deployment** | FTP/Manual | Capistrano/Docker/Heroku |
| **Cloud Native** | Limited | Native support |

### 3.3 Long-Term Maintainability

**Rails Advantages:**
- **Active Development**: Rails 8.0+ with regular updates
- **Security Patches**: Rapid CVE response from core team
- **Ecosystem Health**: 6,000+ actively maintained gems
- **Developer Pool**: Large community of Rails developers
- **Modern Standards**: Follows web best practices
- **Documentation**: Extensive guides, books, tutorials

---

## 4. Core Features & Requirements

### 4.1 Feature Parity Matrix

All features from EQdkpPlus will be implemented with modern equivalents:

#### Phase 1: MVP (Months 1-4)

| EQdkpPlus Feature | GuildHub Implementation | Priority | Notes |
|-------------------|------------------------|----------|-------|
| User Registration | Devise gem | **P0** | Email confirmation, OAuth optional |
| Authentication | Devise + JWT | **P0** | API tokens for mobile |
| RBAC Permissions | Pundit/CanCanCan | **P0** | Policy-based authorization |
| Member Management | ActiveRecord models | **P0** | Main/alt relationships |
| Member Ranks | Polymorphic associations | **P0** | Flexible hierarchy |
| DKP Pools | Multi-tenancy pattern | **P0** | Separate pools per guild |
| Events Library | CRUD with templates | **P0** | Reusable event types |
| Raid Creation | Complex form with nested attrs | **P0** | Attendance tracking |
| Item Awards | Transaction pattern | **P0** | Point deduction with rollback |
| Point Adjustments | Audit trail with PaperTrail | **P0** | Full history tracking |

#### Phase 2: Core Features (Months 5-8)

| EQdkpPlus Feature | GuildHub Implementation | Priority | Notes |
|-------------------|------------------------|----------|-------|
| Calendar System | FullCalendar.js integration | **P1** | Recurring events |
| Event Signups | AJAX-driven UI | **P1** | Role selection, status |
| Articles/News | ActionText (Trix editor) | **P1** | Rich content |
| Comments | Acts_as_commentable gem | **P1** | Threaded comments |
| Portal Modules | ViewComponent pattern | **P1** | Reusable widgets |
| Portal Layouts | Dynamic layout engine | **P1** | Drag-drop in future |
| File Uploads | ActiveStorage (S3/local) | **P1** | Images, attachments |
| Notifications | ActionCable + Push | **P1** | Real-time updates |

#### Phase 3: Advanced Features (Months 9-12)

| EQdkpPlus Feature | GuildHub Implementation | Priority | Notes |
|-------------------|------------------------|----------|-------|
| Plugin System | Engines + Gems | **P2** | Modular architecture |
| Theme System | ViewComponent + CSS vars | **P2** | Customizable UI |
| Multi-language | I18n built-in | **P2** | Community translations |
| Data Export | CSV/JSON/XML APIs | **P2** | GDPR compliance |
| Backup/Restore | Rake tasks + Cloud backups | **P2** | Automated backups |
| Email System | ActionMailer + Sidekiq | **P2** | Background delivery |
| Cronjobs | Whenever gem | **P2** | Scheduled tasks |
| API Access | Rails API + Grape/GraphQL | **P2** | Full API coverage |

### 4.2 Detailed Requirements

#### 4.2.1 User Management

**REQ-USER-001**: User Registration
- Email/password registration with Devise
- Email confirmation required
- Optional OAuth providers (Discord, Battle.net, Steam)
- Honeypot spam protection
- reCAPTCHA v3 integration

**REQ-USER-002**: Authentication
- Secure password hashing (bcrypt)
- JWT tokens for API access
- Session management with Redis
- "Remember Me" with signed cookies
- Two-factor authentication (optional)

**REQ-USER-003**: User Profiles
- Timezone selection (ActiveSupport::TimeZone)
- Language preference (I18n)
- Theme selection
- Avatar upload (ActiveStorage)
- Privacy settings

**REQ-USER-004**: Authorization (RBAC)
- Role-based access control (Pundit)
- Group-based permissions
- Per-object permissions
- Permission inheritance
- Audit logging with PaperTrail

#### 4.2.2 Member Management

**REQ-MEM-001**: Character Profiles
- Polymorphic User ↔ Character relationship
- Game-specific profile fields (JSONB storage)
- Main/Alt character linking
- Character status (active, inactive, deleted)
- Rank assignment
- Profile pictures (ActiveStorage)
- Custom notes (ActionText)

**REQ-MEM-002**: Ranks
- Hierarchical rank structure (Ancestry gem)
- Custom rank names, icons, colors
- Prefix/suffix display options
- Sortable positions
- Rank permissions

**REQ-MEM-003**: Profile Fields
- Dynamic field definitions (JSONB schema)
- Field types: text, number, select, multi-select, date, URL
- Game-specific field sets
- Conditional visibility
- Validation rules

#### 4.2.3 DKP System

**REQ-DKP-001**: Multi-Pool Support
- Unlimited DKP pools per guild
- Pool-specific configurations
- Pool ↔ Event mapping (many-to-many)
- Pool ↔ ItemPool mapping
- Point history tracking

**REQ-DKP-002**: Events
- Event type library
- Default point values
- Custom icons (upload or icon library)
- Item pool association
- Visibility settings

**REQ-DKP-003**: Raids
- Raid instance management
- Attendance tracking (many-to-many)
- Attendee roles
- Point value override
- Custom notes (ActionText)
- Auto Point Adjustments (APA) engine
- Raid groups/compositions

**REQ-DKP-004**: Items
- Item award tracking
- Game item ID integration
- Point cost (manual or automatic)
- Item pool categorization
- Award history
- Rollback capability

**REQ-DKP-005**: Adjustments
- Manual point adjustments
- Adjustment reasons (required)
- Mass adjustments (bulk operations)
- Audit trail with PaperTrail
- Adjustment approval workflow (optional)

**REQ-DKP-006**: Point Calculation
- Real-time point balance
- Historical point tracking
- Earned vs. Spent reporting
- Point decay rules (optional)
- Point caps (optional)

#### 4.2.4 Calendar & Events

**REQ-CAL-001**: Calendar System
- Multiple calendar support
- Calendar colors and icons
- Public/private calendars
- Permission-based visibility
- External calendar sync (iCal)

**REQ-CAL-002**: Events
- Event creation with rich forms
- Start/end timestamps (timezone-aware)
- All-day events
- Recurring events (IceCube gem)
- Event capacity limits
- Role requirements
- Signup deadlines

**REQ-CAL-003**: Signups
- Member signup with role selection
- Signup status (confirmed, tentative, declined)
- Notes on signup
- Raid group assignment
- Guest signup support
- Signup notifications
- Auto-confirmation rules

#### 4.2.5 Content Management

**REQ-CMS-001**: Articles
- Rich text editor (ActionText/Trix)
- Article categories (nested)
- Featured articles
- Scheduled publishing
- Draft/published states
- Tags (Acts_as_taggable_on)
- Preview images
- View tracking
- SEO-friendly URLs (FriendlyId)

**REQ-CMS-002**: Comments
- Nested/threaded comments
- Comment moderation
- Markdown support
- @ mentions
- Comment voting (optional)
- Spam protection (Akismet)

#### 4.2.6 Portal System

**REQ-PORTAL-001**: Modules
- Widget/module framework (ViewComponent)
- Drag-and-drop layout builder (Stimulus.js)
- Widget permissions
- Widget settings (JSONB)
- Collapsible widgets
- Widget caching

**REQ-PORTAL-002**: Layouts
- Multiple layout templates
- Route-based layout assignment
- Responsive grid system (Tailwind CSS)
- Layout preview

---

## 5. Modern Enhancements

### 5.1 Features Beyond EQdkpPlus

#### 5.1.1 Mobile Experience

**REQ-MOB-001**: Progressive Web App (PWA)
- Service worker for offline support
- Add to home screen
- Push notifications
- Responsive design (mobile-first)
- Touch-optimized interfaces

**REQ-MOB-002**: Mobile API
- RESTful JSON API
- GraphQL endpoint (optional)
- JWT authentication
- Optimized payloads
- Image CDN integration

#### 5.1.2 Real-Time Features

**REQ-RT-001**: Live Updates
- ActionCable WebSocket integration
- Real-time raid updates
- Live signup changes
- Activity feed
- Online user presence

**REQ-RT-002**: Notifications
- In-app notifications
- Email notifications (queued)
- Browser push notifications
- Discord webhooks
- Notification preferences

#### 5.1.3 Integration Platform

**REQ-INT-001**: Discord Integration
- OAuth login with Discord
- Role sync
- Event announcements
- Raid reminders
- Slash commands

**REQ-INT-002**: Game API Integration
- WoW Armory integration
- FFXIV Lodestone integration
- GW2 API integration
- Character auto-import
- Achievement tracking

#### 5.1.4 Analytics & Reporting

**REQ-ANA-001**: Guild Analytics
- Attendance reports
- Loot distribution analysis
- Point balance charts
- Activity trends
- Member retention metrics

**REQ-ANA-002**: Export & Reports
- CSV exports
- PDF reports
- Data visualization (Chart.js)
- Custom report builder
- Scheduled reports

#### 5.1.5 Developer Features

**REQ-DEV-001**: API Platform
- RESTful API (full coverage)
- GraphQL API (optional)
- API documentation (Swagger/OpenAPI)
- Rate limiting
- API versioning

**REQ-DEV-002**: Webhook System
- Event webhooks
- Webhook security (HMAC)
- Retry logic
- Webhook logs

---

## 6. Technical Requirements

### 6.1 Technology Stack

#### Backend
- **Ruby**: 3.2+ (latest stable)
- **Rails**: 7.1+ (with Hotwire)
- **Database**: PostgreSQL 14+ (primary), MySQL 8+ (optional support)
- **Cache**: Redis 7+
- **Background Jobs**: Sidekiq
- **Search**: PostgreSQL full-text search (or Elasticsearch for large deployments)

#### Frontend
- **JavaScript**: Modern ES6+ with esbuild
- **CSS Framework**: Tailwind CSS 3+
- **UI Components**: ViewComponent
- **Interactivity**: Stimulus.js (Hotwire)
- **Real-time**: Turbo Streams (Hotwire)
- **Icons**: Heroicons or FontAwesome

#### Infrastructure
- **Web Server**: Puma (concurrent)
- **Reverse Proxy**: Nginx or Caddy
- **Deployment**: Docker, Kamal, or Capistrano
- **Cloud Platforms**: AWS, Heroku, DigitalOcean, Railway
- **Storage**: S3-compatible (AWS S3, Backblaze B2, MinIO)
- **CDN**: CloudFlare or AWS CloudFront

### 6.2 System Requirements

#### Development
- Ruby 3.3+
- PostgreSQL 14+ or MySQL 8+
- Redis 7+
- Node.js 18+ (for asset compilation)
- Git

#### Production (Minimum)
- 2 CPU cores
- 4GB RAM
- 20GB SSD storage
- 5GB monthly bandwidth

#### Production (Recommended)
- 4 CPU cores
- 8GB RAM
- 50GB SSD storage
- 50GB monthly bandwidth
- CDN integration

### 6.3 Security Requirements

**REQ-SEC-001**: Authentication Security
- bcrypt password hashing (cost factor 12)
- JWT tokens with expiration
- Session encryption
- Rate limiting on login
- Account lockout after failed attempts

**REQ-SEC-002**: Data Protection
- HTTPS required (Let's Encrypt)
- Content Security Policy (CSP)
- CORS configuration
- Encrypted environment variables
- Secure cookie flags

**REQ-SEC-003**: Input Validation
- Strong parameters (Rails default)
- SQL injection prevention (ActiveRecord)
- XSS prevention (Rails escaping)
- CSRF protection (Rails default)
- File upload validation

**REQ-SEC-004**: Compliance
- GDPR compliance (data export, deletion)
- Cookie consent
- Privacy policy
- Terms of service
- Audit logging

### 6.4 Performance Requirements

**REQ-PERF-001**: Response Times
- Page load: < 200ms (cached)
- API requests: < 100ms (p95)
- Database queries: < 50ms (average)
- Asset delivery: < 50ms (CDN)

**REQ-PERF-002**: Scalability
- Support 10,000 concurrent users
- Handle 100,000 members per guild
- Process 1,000 raids/day
- Store 1M+ item awards

**REQ-PERF-003**: Optimization
- Fragment caching (Russian Doll)
- Database query optimization
- N+1 query prevention (Bullet gem)
- Asset minification and compression
- Image optimization (ImageOptim)

---

## 7. Success Metrics

### 7.1 Technical Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| **Test Coverage** | > 90% | SimpleCov |
| **Page Load Time** | < 200ms | Skylight/NewRelic |
| **API Response Time** | < 100ms | APM tools |
| **Uptime** | > 99.9% | Uptime monitoring |
| **Error Rate** | < 0.1% | Sentry/Rollbar |
| **Security Score** | A+ | Brakeman, bundler-audit |

### 7.2 Business Metrics

| Metric | 6 Months | 12 Months | 24 Months |
|--------|----------|-----------|-----------|
| **Active Guilds** | 50 | 250 | 1,000 |
| **Monthly Active Users** | 2,000 | 10,000 | 50,000 |
| **Migration Completions** | 25 | 100 | 500 |
| **GitHub Stars** | 100 | 500 | 2,000 |
| **Contributors** | 5 | 20 | 50 |

### 7.3 User Satisfaction

| Metric | Target | Method |
|--------|--------|--------|
| **User Satisfaction (NPS)** | > 50 | Quarterly surveys |
| **Feature Adoption** | > 80% | Analytics |
| **Support Ticket Resolution** | < 24hrs | Help desk |
| **Documentation Quality** | > 4.5/5 | User feedback |

---

## 8. Project Phases

### Phase 1: Foundation (Months 1-4)

**Goals:**
- MVP with core DKP functionality
- Basic member management
- Simple raid tracking

**Deliverables:**
- Rails app scaffold
- Database schema
- User authentication
- Member CRUD
- DKP pools and events
- Raid creation
- Item awards
- Basic UI

**Success Criteria:**
- Can track DKP for a single guild
- 10 pilot users testing

### Phase 2: Feature Completeness (Months 5-8)

**Goals:**
- Calendar and event signups
- Content management
- Portal system
- Enhanced UI/UX

**Deliverables:**
- Calendar integration
- Event signup system
- Articles and comments
- Portal widgets
- Responsive design
- Email notifications

**Success Criteria:**
- Feature parity with 70% of EQdkpPlus core
- 50 active guilds

### Phase 3: Migration & Parity (Months 9-12)

**Goals:**
- Complete feature parity
- Migration tools
- Plugin system

**Deliverables:**
- Data migration scripts
- Plugin/extension API
- Theme system
- Advanced permissions
- API documentation
- Admin tools

**Success Criteria:**
- 100% core feature parity
- Successful migration of 100 guilds

### Phase 4: Enhancement (Months 13-18)

**Goals:**
- Mobile optimization
- Advanced integrations
- Analytics platform

**Deliverables:**
- PWA implementation
- Discord integration
- Game API integrations
- Analytics dashboard
- Advanced reporting

**Success Criteria:**
- Mobile traffic > 40%
- 500 active guilds

### Phase 5: Scale & Ecosystem (Months 19-24)

**Goals:**
- Plugin marketplace
- Hosting platform
- Community growth

**Deliverables:**
- Plugin marketplace
- Managed hosting option
- Advanced analytics
- Mobile apps (optional)
- Community forums

**Success Criteria:**
- 1,000 active guilds
- Self-sustaining community

---

## 9. Migration Strategy

### 9.1 Data Migration

**REQ-MIG-001**: Migration Tools
- Ruby scripts to import EQdkpPlus MySQL dumps
- Field mapping documentation
- Data validation and cleanup
- Rollback capability
- Migration testing framework

**REQ-MIG-002**: Migration Process
1. Export EQdkpPlus database
2. Run validation checks
3. Import to GuildHub staging
4. Manual review and testing
5. Import to production
6. Verify data integrity
7. Archive EQdkpPlus installation

### 9.2 User Training

- Video tutorials
- Migration guide documentation
- Side-by-side comparison guide
- Webinar series
- Community support forum

---

## 10. Risk Analysis

### 10.1 Technical Risks

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Rails learning curve | Medium | Medium | Comprehensive documentation, community support |
| Performance at scale | High | Low | Early load testing, optimization focus |
| Plugin system complexity | Medium | Medium | Start simple, iterate based on needs |
| Data migration errors | High | Medium | Extensive testing, validation scripts |

### 10.2 Business Risks

| Risk | Impact | Probability | Mitigation |
|------|--------|-------------|------------|
| Low user adoption | High | Medium | Early community engagement, pilot program |
| Competition from alternatives | Medium | Medium | Focus on migration path, community building |
| Volunteer burnout | High | Medium | Sustainable development pace, clear goals |
| Funding for hosting | Medium | Low | Multiple deployment options, sponsorships |

---

## 11. Open Questions

1. **Hosting Model**: Self-hosted only, or offer managed hosting service?
2. **Pricing**: Free and open-source only, or freemium model with premium hosting?
3. **Plugin Licensing**: Require open-source plugins, or allow commercial plugins?
4. **Game Priorities**: Which games to support first? (WoW, FFXIV, ESO, GW2, etc.)
5. **Mobile Strategy**: PWA only, or native mobile apps?
6. **API Strategy**: REST only, or add GraphQL?

---

## 12. Appendices

### 12.1 Reference Documents
- Original EQdkpPlus Documentation
- EQdkpPlus ERD
- Rails Best Practices
- Community Survey Results

### 12.2 Glossary

| Term | Definition |
|------|------------|
| **DKP** | Dragon Kill Points - reward system for tracking member contributions |
| **Main/Alt** | Primary and alternate characters for the same player |
| **APA** | Auto Point Adjustments - automated point calculation rules |
| **PWA** | Progressive Web App - web app with native app features |
| **Hotwire** | Rails framework for SPA-like experiences without JavaScript frameworks |

---

**Document Control**

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2025-10-19 | Planning Team | Initial PRD for Rails implementation |

---

**Next Steps:**
1. ✅ Review and approve PRD
2. ⬜ Create technical architecture document
3. ⬜ Design database schema
4. ⬜ Create wireframes and mockups
5. ⬜ Set up development environment
6. ⬜ Begin Sprint 1 development

