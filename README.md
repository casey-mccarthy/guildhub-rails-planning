# GuildHub - Modern Guild Management Platform
## Rails 8.x Implementation Plan for EQdkpPlus Successor

> **🎯 Mission:** Build a modern, actively maintained successor to EQdkpPlus using Rails 8.x

[![Rails](https://img.shields.io/badge/Rails-8.x-red.svg)](https://rubyonrails.org/)
[![Ruby](https://img.shields.io/badge/Ruby-3.3+-red.svg)](https://www.ruby-lang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-blue.svg)](https://www.postgresql.org/)
[![License](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)

---

## 📖 About This Repository

This repository contains **comprehensive planning documentation** for GuildHub, a modern Ruby on Rails implementation of the EQdkpPlus guild management system.

### Why GuildHub?

**EQdkpPlus has been archived** and is no longer actively maintained. However, thousands of MMORPG guilds still rely on it daily for:
- DKP (Dragon Kill Points) tracking
- Raid scheduling and attendance
- Loot distribution
- Guild rosters and character management
- Community engagement

**GuildHub aims to:**
- ✅ Provide 100% feature parity with EQdkpPlus core
- ✅ Modernize the technology stack (Rails 8.x, Hotwire, Tailwind)
- ✅ Enable seamless data migration from EQdkpPlus
- ✅ Support active development and community growth
- ✅ Add modern features (real-time updates, mobile, API-first, etc.)

---

## 📚 Documentation Index

This repository contains complete system engineering documentation:

### 1. **Product Requirements Document (PRD)**
[`PRD-GuildHub-RailsVersion.md`](PRD-GuildHub-RailsVersion.md)

**Purpose:** Comprehensive product requirements and vision

**Contents:**
- Executive summary and problem statement
- Complete feature specifications (250+ requirements)
- Modern enhancements beyond EQdkpPlus
- Technology stack justification (Rails 8.x)
- Success metrics and project phases
- Risk analysis

**Target Audience:** Product Managers, Stakeholders, Developers

### 2. **Migration Strategy**
[`MigrationStrategy.md`](MigrationStrategy.md)

**Purpose:** Guide for migrating from EQdkpPlus to GuildHub

**Contents:**
- 7-phase migration approach
- Data transformation scripts (PHP → Rails)
- Database schema mapping (MySQL → PostgreSQL)
- File migration strategy
- User communication plan
- Testing and validation
- Rollback procedures

**Target Audience:** Technical Leads, DevOps Engineers, Guild Administrators

### 3. **Modern Architecture Plan**
[`ModernArchitecture.md`](ModernArchitecture.md)

**Purpose:** Technical architecture using Rails 8.x best practices

**Contents:**
- Application structure (Rails 8.x conventions)
- Layer architecture diagrams (Mermaid)
- Core design patterns (Service Objects, ViewComponents, etc.)
- Technology stack specifications
- Database design with PostgreSQL 16+
- API architecture (REST + optional GraphQL)
- Frontend architecture (Hotwire, Tailwind CSS)
- Security architecture
- Deployment architecture (Docker, Cloud)

**Target Audience:** Software Architects, Senior Developers

### 4. **Implementation Roadmap**
[`ImplementationRoadmap.md`](ImplementationRoadmap.md)

**Purpose:** Sprint-by-sprint development plan (24 sprints / 12 months)

**Contents:**
- Complete sprint breakdown with stories
- Story point estimates
- Gantt chart timeline
- Milestone definitions
- Sprint templates
- Definition of Done
- Velocity tracking

**Target Audience:** Project Managers, Development Teams, Scrum Masters

---

## 🚀 Quick Start

### For Contributors

1. **Review the Documents**
   - Start with `PRD-GuildHub-RailsVersion.md` to understand the vision
   - Read `ModernArchitecture.md` for technical approach
   - Check `ImplementationRoadmap.md` for development plan

2. **Set Up Development Environment** (when ready to code)
   ```bash
   # Clone the main application repo (to be created)
   git clone https://github.com/[org]/guildhub.git
   cd guildhub

   # Install dependencies
   bundle install
   yarn install

   # Set up database
   rails db:setup

   # Run tests
   rspec

   # Start server
   ./bin/dev
   ```

3. **Join the Community**
   - Discord: [Link TBD]
   - GitHub Discussions: [Link TBD]
   - Weekly video standup: [Link TBD]

### For Guild Administrators

**Current Status:** Planning Phase

We're currently in the planning stage. If you're interested in:
- Being a pilot guild for testing
- Providing feedback on requirements
- Contributing to the project

Please watch this repository or join our Discord.

---

## 🏗️ Technology Stack

### Core Stack (Rails 8.x)

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| **Framework** | Ruby on Rails | 8.0+ | Web application framework |
| **Language** | Ruby | 3.3+ | Programming language |
| **Database** | PostgreSQL | 16+ | Primary database |
| **Cache** | Redis | 7+ | Caching and real-time |
| **Background Jobs** | Solid Queue | Built-in Rails 8 | Async processing |
| **Web Server** | Puma | 6+ | Concurrent web server |
| **Asset Pipeline** | Propshaft | Built-in Rails 8 | Asset management |

### Frontend Stack

| Component | Technology | Version | Purpose |
|-----------|-----------|---------|---------|
| **CSS Framework** | Tailwind CSS | 4.0+ | Utility-first CSS |
| **JavaScript** | Hotwire (Turbo + Stimulus) | Latest | SPA-like experience |
| **UI Components** | ViewComponent | 3+ | Reusable components |
| **Icons** | Heroicons | 2+ | SVG icons |
| **Charts** | Chart.js | 4+ | Data visualization |
| **Calendar** | FullCalendar | 6+ | Event calendar |

### Key Gems

```ruby
# Authentication & Authorization
gem 'devise', '~> 4.9'          # User authentication
gem 'pundit', '~> 2.3'          # Authorization

# Rich Features
gem 'action_text'               # Rich text (Rails 8 built-in)
gem 'active_storage'            # File uploads (Rails 8 built-in)

# Search & Filtering
gem 'ransack', '~> 4.1'         # Advanced search
gem 'pg_search', '~> 2.3'       # PostgreSQL full-text search

# State & Auditing
gem 'aasm', '~> 5.5'            # State machines
gem 'paper_trail', '~> 15.0'    # Audit trail
gem 'acts-as-taggable-on'       # Tagging

# API
gem 'jsonapi-serializer'        # Fast JSON:API

# Utilities
gem 'friendly_id', '~> 5.5'     # SEO-friendly URLs
gem 'kaminari', '~> 1.2'        # Pagination
gem 'ice_cube', '~> 0.16'       # Recurring events
```

---

## 📋 Project Status

### Current Phase: Planning & Documentation ✅

**Completed:**
- ✅ Product Requirements Document
- ✅ Migration Strategy
- ✅ Modern Architecture Plan
- ✅ Implementation Roadmap
- ✅ Technology Stack Selection

**Next Steps:**
- ⬜ Set up GitHub organization
- ⬜ Create Rails 8 application skeleton
- ⬜ Assemble core team
- ⬜ Begin Sprint 1 (Foundation)
- ⬜ Recruit beta testing guilds

### Timeline

| Phase | Duration | Status |
|-------|----------|--------|
| **Phase 0: Planning** | Oct 2025 | ✅ Complete |
| **Phase 1: Foundation** | Nov-Jan 2026 | 🔜 Next |
| **Phase 2: Core Features** | Feb-May 2026 | ⏳ Planned |
| **Phase 3: Advanced** | Jun-Sep 2026 | ⏳ Planned |
| **Launch** | September 2026 | 🎯 Target |

---

## 🤝 Contributing

We welcome contributions! Here's how you can help:

### 1. **Code Contributions**
- Review the architecture and roadmap
- Pick up issues tagged `good-first-issue`
- Submit pull requests with tests
- Follow Rails 8 best practices

### 2. **Documentation**
- Improve planning documents
- Write user guides
- Create video tutorials
- Translate to other languages

### 3. **Testing**
- Beta test the application
- Report bugs and issues
- Provide UX feedback
- Test migration from EQdkpPlus

### 4. **Community**
- Answer questions in Discord
- Help other guilds
- Share your use cases
- Spread the word

### Contribution Guidelines

```markdown
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Write tests for your changes
4. Ensure all tests pass (`rspec`)
5. Commit with conventional commits (`feat:`, `fix:`, `docs:`, etc.)
6. Push to your branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request
```

---

## 🎯 Milestones

### M1: Foundation (Nov 2025)
- Rails 8 app with authentication
- Basic models (User, Guild, Character)
- Core database schema

### M2: MVP (Jan 2026)
- DKP tracking functional
- Raid creation and management
- Item awards and point calculation

### M3: Feature Complete (May 2026)
- Calendar and event signups
- Content management system
- Portal with widgets
- Migration tools

### M4: Production Ready (Jul 2026)
- Performance optimized
- Security audited
- Mobile optimized
- Documentation complete

### M5: Public Launch (Sep 2026)
- 10+ pilot guilds migrated
- Marketing campaign
- Support infrastructure
- Community forums

---

## 📊 Feature Comparison

| Feature | EQdkpPlus (PHP) | GuildHub (Rails 8) | Status |
|---------|-----------------|-------------------|--------|
| **Core DKP System** | ✅ | ✅ | Planned |
| **Multiple DKP Pools** | ✅ | ✅ | Planned |
| **Raid Tracking** | ✅ | ✅ | Planned |
| **Item Awards** | ✅ | ✅ | Planned |
| **Character Management** | ✅ | ✅ | Planned |
| **Calendar & Events** | ✅ | ✅ | Planned |
| **Event Signups** | ✅ | ✅ | Planned |
| **Articles/News** | ✅ | ✅ | Planned |
| **Comments** | ✅ | ✅ | Planned |
| **Portal System** | ✅ | ✅ | Planned |
| **Plugin System** | ✅ | ✅ (Engines) | Planned |
| **Themes** | ✅ | ✅ (Tailwind) | Planned |
| **Multi-language** | ✅ | ✅ (i18n) | Planned |
| **Real-time Updates** | ❌ | ✅ (ActionCable) | Enhancement |
| **Mobile Optimized** | ❌ | ✅ (PWA) | Enhancement |
| **RESTful API** | Limited | ✅ (Full API) | Enhancement |
| **Discord Integration** | ❌ | ✅ | Enhancement |
| **Game API Integration** | Limited | ✅ | Enhancement |
| **Advanced Analytics** | ❌ | ✅ | Enhancement |

---

## 🔐 Security

Security is a top priority:

- ✅ **Authentication**: Devise with bcrypt (cost factor 12)
- ✅ **Authorization**: Pundit policy-based access control
- ✅ **HTTPS**: Required in production (Let's Encrypt)
- ✅ **CSRF Protection**: Rails 8 built-in
- ✅ **XSS Prevention**: Auto-escaping templates
- ✅ **SQL Injection**: Parameterized queries (ActiveRecord)
- ✅ **Rate Limiting**: Rack::Attack
- ✅ **Security Headers**: Content Security Policy, etc.
- ✅ **Dependency Scanning**: Bundler-audit, Brakeman
- ✅ **Audit Logging**: PaperTrail for all changes

### Security Audits

- **Automated**: Brakeman (static analysis), Bundler-audit (dependencies)
- **Manual**: Quarterly security reviews
- **Community**: Bug bounty program (post-launch)

---

## 📈 Success Metrics

### Technical Metrics

| Metric | Target |
|--------|--------|
| Test Coverage | > 90% |
| Page Load Time | < 200ms |
| API Response Time | < 100ms |
| Uptime | > 99.9% |
| Error Rate | < 0.1% |
| Security Score | A+ (Mozilla Observatory) |

### Business Metrics (12 months post-launch)

| Metric | Target |
|--------|--------|
| Active Guilds | 250+ |
| Monthly Active Users | 10,000+ |
| Migrations from EQdkpPlus | 100+ |
| GitHub Stars | 500+ |
| Community Contributors | 20+ |

---

## 📞 Contact & Community

### Maintainers
- Project Lead: [TBD]
- Technical Lead: [TBD]

### Community Channels
- **Discord**: [Link TBD] - Real-time chat
- **GitHub Discussions**: [Link TBD] - Q&A and ideas
- **Email**: [TBD] - For private inquiries
- **Twitter**: [TBD] - Updates and announcements

### Support
- **Documentation**: [Link TBD]
- **FAQ**: [Link TBD]
- **Issue Tracker**: GitHub Issues
- **Office Hours**: Weekly video Q&A (Fridays 3pm UTC)

---

## 🙏 Acknowledgments

- **EQdkpPlus Team** (2006-2021) - For creating and maintaining the original system
- **Gaming Community** - For years of support and feedback
- **Open Source Community** - For the amazing Ruby/Rails ecosystem

---

## 📜 License

This project is licensed under the **GNU Affero General Public License v3.0** - see the [LICENSE](LICENSE) file for details.

### Why AGPL v3?

AGPL v3 ensures that:
1. Source code must be made available
2. Network use is considered distribution
3. Modifications must be shared
4. Commercial use is allowed (with compliance)

This protects the community-driven nature of the project while allowing commercial hosting services.

---

## 🗺️ Roadmap

### 2025
- **Q4**: Planning, team assembly, Rails 8 skeleton

### 2026
- **Q1**: Foundation and MVP
- **Q2**: Core features and migration tools
- **Q3**: Advanced features and beta testing
- **Q4**: Public launch and community growth

### 2027+
- Plugin marketplace
- Mobile apps (native iOS/Android)
- Advanced analytics platform
- Multi-tenant SaaS offering
- Expand to other game genres

---

## ⚡ Quick Links

- **📖 Full Documentation**: See document index above
- **🐛 Report a Bug**: [GitHub Issues]
- **💡 Request a Feature**: [GitHub Discussions]
- **🤔 Get Help**: [Discord]
- **🎯 View Roadmap**: [`ImplementationRoadmap.md`](ImplementationRoadmap.md)
- **🏗️ Architecture**: [`ModernArchitecture.md`](ModernArchitecture.md)
- **📦 Migration Guide**: [`MigrationStrategy.md`](MigrationStrategy.md)

---

## 🌟 Show Your Support

If you believe in this project:
- ⭐ Star this repository
- 👀 Watch for updates
- 🍴 Fork and contribute
- 📢 Share with your guild
- 💬 Join the community

---

**Built with ❤️ for the MMORPG community**

*This is a community-driven project. We welcome all contributions, feedback, and support!*

---

**Last Updated:** October 19, 2025
**Status:** Planning Phase
**Next Milestone:** Foundation (M1) - November 2025
