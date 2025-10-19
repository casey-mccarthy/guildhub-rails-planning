# GuildHub - Project 1999 EverQuest DKP System
## Rails 8.x Implementation for P99 Guilds

> **🎯 Mission:** Build a modern, focused DKP tracking system for Project 1999 EverQuest guilds migrating from EQdkpPlus

[![Rails](https://img.shields.io/badge/Rails-8.x-red.svg)](https://rubyonrails.org/)
[![Ruby](https://img.shields.io/badge/Ruby-3.3+-red.svg)](https://www.ruby-lang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-blue.svg)](https://www.postgresql.org/)
[![License](https://img.shields.io/badge/License-AGPL%20v3-blue.svg)](https://www.gnu.org/licenses/agpl-3.0)
[![Project 1999](https://img.shields.io/badge/Game-Project%201999-green.svg)](https://www.project1999.com/)

---

## 📖 About This Repository

This repository contains **comprehensive planning documentation** for GuildHub, a **simplified, P99-focused** DKP tracking system built with Rails 8.x.

### Why GuildHub for P99?

**EQdkpPlus has been archived** and is no longer maintained, but many Project 1999 guilds still use it for DKP tracking. However, EQdkpPlus is:
- ❌ Built for multi-game support (unnecessary complexity)
- ❌ Has calendar/event signups (P99 guilds use Discord)
- ❌ Outdated PHP technology stack
- ❌ No active development or security updates

**GuildHub provides:**
- ✅ **P99-Specific**: EverQuest classes, races, classic zones
- ✅ **Simplified**: Single DKP pool, no calendar (Discord for raids)
- ✅ **Discord-First**: OAuth login + optional Discord bot integration
- ✅ **Modern Stack**: Rails 8.x, Hotwire, Tailwind CSS
- ✅ **Easy Migration**: Import tool from EQdkpPlus
- ✅ **Open Source**: Community-driven development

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

### Timeline (Simplified for P99)

| Phase | Duration | Status | Focus |
|-------|----------|--------|-------|
| **Phase 0: Planning** | Oct 2025 | ✅ Complete | Documentation & design |
| **Phase 1: Foundation** | Nov-Dec 2025 | 🔜 Next | Rails 8 + Discord OAuth |
| **Phase 2: Core DKP** | Jan-Feb 2026 | ⏳ Planned | Raids, items, standings |
| **Phase 3: Polish** | Mar-Apr 2026 | ⏳ Planned | Discord bot, analytics |
| **Phase 4: Launch** | May-Jun 2026 | 🎯 Target | Migration + pilot guilds |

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

## 📊 Feature Comparison (P99-Focused)

| Feature | EQdkpPlus (PHP) | GuildHub (Rails 8) | Status |
|---------|-----------------|-------------------|--------|
| **Core DKP System** | ✅ Multi-pool | ✅ Single pool (simplified) | Planned |
| **Raid Tracking** | ✅ | ✅ P99-specific raids | Planned |
| **Item Awards** | ✅ | ✅ EQ item tracking | Planned |
| **Character Management** | ✅ Generic | ✅ EQ classes/races | Planned |
| **DKP Standings** | ✅ | ✅ Real-time (Turbo) | Planned |
| **Announcements** | ✅ | ✅ Simple posts | Planned |
| **Comments** | ✅ | ✅ On announcements | Planned |
| **Discord OAuth** | ❌ | ✅ Primary auth | Enhancement |
| **Discord Bot** | ❌ | ✅ /dkp commands | Enhancement |
| **Mobile Responsive** | ❌ | ✅ Tailwind CSS | Enhancement |
| **Real-time Updates** | ❌ | ✅ Hotwire/Turbo | Enhancement |
| **Simple API** | Limited | ✅ JSON API | Enhancement |
| **EQdkpPlus Import** | N/A | ✅ Migration tool | Enhancement |
| **Multiple Games** | ✅ | ❌ P99 only | Removed |
| **Calendar/Signups** | ✅ | ❌ Use Discord | Removed |
| **Plugin System** | ✅ | ❌ Core only | Removed |
| **Theme System** | ✅ | ❌ Tailwind only | Removed |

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

## 📈 Success Metrics (P99 Community)

### Technical Metrics

| Metric | Target |
|--------|--------|
| Test Coverage | > 80% |
| Page Load Time | < 300ms |
| API Response Time | < 200ms |
| Uptime | > 99.5% |
| Error Rate | < 0.5% |
| Security Score | A (Brakeman) |

### Adoption Metrics (12 months post-launch)

| Metric | Target | Notes |
|--------|--------|-------|
| Active P99 Guilds | 15-30 | Realistic for niche community |
| Monthly Active Users | 600-1,200 | ~40-80 members/guild avg |
| Migrations from EQdkpPlus | 10-25 | P99 guilds still using EQDKP |
| GitHub Stars | 50-100 | Small but engaged community |
| Contributors | 2-5 | Solo or small team |

**Context:** Project 1999 has ~3,000 concurrent players and ~50-100 active raiding guilds, making this a focused niche market.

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

## 🗺️ Roadmap (P99-Focused, Simplified)

### 2025
- **Q4 (Oct-Dec)**: Planning docs complete, Rails 8 foundation, Discord OAuth

### 2026
- **Q1 (Jan-Mar)**: Core DKP system (raids, items, standings)
- **Q2 (Apr-Jun)**: Polish, Discord bot, migration tools, pilot guilds (2-3)
- **Q3 (Jul-Sep)**: Community launch, support, iteration
- **Q4**: Stable maintenance, bug fixes

### Future Considerations (Post-1.0)
- Multi-guild support (sister guilds, alt guilds)
- Optional calendar/signup (if requested by community)
- EQ item database integration
- Advanced analytics
- Self-hosted vs. managed hosting options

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
**Version:** 2.0 (P99-Focused)
**Status:** Planning Phase (Complete)
**Next Milestone:** Foundation (M1) - December 2025
**Target Game:** Project 1999 EverQuest (Classic)
