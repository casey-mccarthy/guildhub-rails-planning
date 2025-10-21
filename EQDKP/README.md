# EQdkpPlus System Documentation
## Complete System Engineering Documentation Package

> **📊 Interactive Diagrams:** This documentation contains 50+ Mermaid diagrams that render automatically on GitHub!
> Click through the documents below to explore ERDs, architecture diagrams, flowcharts, and more.

**Project:** EQdkpPlus Core - Guild Management System
**Source Repository:** https://github.com/EQdkpPlus/core
**Documentation Date:** October 19, 2025
**License:** GNU Affero General Public License v3

---

## Overview

This documentation package contains comprehensive system engineering documents for the EQdkpPlus guild management system. These documents were created through detailed analysis of the source code and are designed to help system engineers, developers, architects, and project managers understand the system architecture, requirements, and technical specifications.

**EQdkpPlus** (EverQuest Dragon Kill Points Plus) is a sophisticated web-based guild management system for MMORPG gaming communities. It provides comprehensive tools for managing:
- Guild member rosters and character tracking
- DKP (Dragon Kill Points) systems for loot distribution
- Raid scheduling and attendance tracking
- Community content management (news, articles)
- Calendar and event planning
- Plugin-based extensibility

---

## Document Index

### 1. Product Requirements Document (PRD)
**File:** `PRD-ProductRequirementsDocument.md`

**Purpose:** Defines the product vision, features, and requirements

**Contents:**
- Executive Summary and Product Vision
- 250+ Functional Requirements organized by domain
- Non-Functional Requirements (Performance, Security, Scalability)
- User Roles and Personas
- Use Cases and User Stories
- Success Metrics and KPIs
- Risk Analysis and Mitigation Strategies
- Technical Constraints and Dependencies

**Target Audience:** Product Managers, Stakeholders, Business Analysts, Development Teams

**Key Sections:**
- Core Features (12 major domains)
- User Management & Security
- DKP & Points Management
- Calendar & Event System
- Content Management
- Plugin Architecture

---

### 2. Entity Relationship Diagram (ERD)
**File:** `ERD-EntityRelationshipDiagram.md`

**Purpose:** Documents the complete database schema and relationships

**Contents:**
- Complete ERD with Mermaid diagrams
- Domain-specific ERD breakdowns (7 domains)
- Detailed table definitions (40+ tables)
- Relationship cardinality specifications
- Index and constraint documentation
- Data type specifications
- Schema evolution guidelines

**Target Audience:** Database Administrators, Backend Developers, Data Architects

**Key Diagrams:**
- Complete System ERD
- User & Authentication Domain
- Member Management Domain
- DKP System Domain
- Calendar Domain
- Content Management Domain
- Portal & System Domains

---

### 3. System Architecture Document
**File:** `SystemArchitecture.md`

**Purpose:** Describes the overall system architecture and design patterns

**Contents:**
- Architectural overview and patterns
- System context diagrams
- Three-tier architecture breakdown
- Detailed layer architecture (6 layers)
- Core component diagrams
- Deployment architectures (standard and HA)
- Security architecture
- Integration architecture
- Plugin architecture
- Caching strategy
- Technology stack specifications

**Target Audience:** Software Architects, Senior Developers, DevOps Engineers

**Key Diagrams:**
- System Context (C4 Model)
- Layer Architecture
- Component Interaction Flows
- Deployment Diagrams
- Security Layers
- Plugin Architecture

---

### 4. Component and Data Flow Diagrams
**File:** `ComponentAndDataFlowDiagrams.md`

**Purpose:** Illustrates system components and data flow patterns

**Contents:**
- Component hierarchy diagrams
- Detailed component interactions
- Multi-level data flow diagrams (DFD Level 0-2)
- Use case sequence diagrams
- State machine diagrams
- Data transformation flows
- Process flows for key operations

**Target Audience:** Developers, Business Analysts, QA Engineers

**Key Diagrams:**
- Core Application Components
- User Management Components
- DKP Management Components
- Authentication Flow
- Raid Creation Flow
- Calendar Signup Flow
- Plugin Lifecycle
- State Diagrams (5 types)

---

### 5. Technical Specifications
**File:** `TechnicalSpecifications.md`

**Purpose:** Provides detailed technical implementation specifications

**Contents:**
- Technology stack details
- Directory structure and file organization
- Core class documentation (20+ classes)
- Database specifications and patterns
- API documentation
- Plugin development guide
- Security specifications
- Performance optimization guidelines
- Coding standards and conventions
- Testing specifications
- Deployment procedures
- Troubleshooting guide

**Target Audience:** Developers, DevOps Engineers, Technical Leads

**Key Sections:**
- PHP/MySQL specifications
- Core class reference
- API endpoint documentation
- Plugin development tutorial
- Security best practices
- Performance tuning
- Deployment checklist

---

## Quick Start Guide

### For Product Managers
1. Start with `PRD-ProductRequirementsDocument.md` to understand features and requirements
2. Review Use Cases and User Personas sections
3. Check Success Metrics and Risk Analysis

### For Architects
1. Begin with `SystemArchitecture.md` for architectural overview
2. Review `ERD-EntityRelationshipDiagram.md` for data model
3. Study `ComponentAndDataFlowDiagrams.md` for component interactions

### For Developers
1. Read `TechnicalSpecifications.md` for coding standards and APIs
2. Reference `SystemArchitecture.md` for understanding the layer structure
3. Use `ComponentAndDataFlowDiagrams.md` to understand data flows

### For Database Administrators
1. Focus on `ERD-EntityRelationshipDiagram.md` for complete schema
2. Review index and performance sections in `TechnicalSpecifications.md`
3. Check deployment architecture in `SystemArchitecture.md`

### For QA Engineers
1. Review Use Cases in `PRD-ProductRequirementsDocument.md`
2. Study state diagrams in `ComponentAndDataFlowDiagrams.md`
3. Check testing specifications in `TechnicalSpecifications.md`

---

## System Overview at a Glance

### Technology Stack
- **Backend:** PHP 5.6+ (7.x+ recommended)
- **Database:** MySQL 5.5+
- **Frontend:** HTML5, CSS3, JavaScript (jQuery)
- **Template Engine:** Custom
- **Architecture:** Modular Monolith with MVC-inspired design

### Key Capabilities
- **User Management:** Multi-user system with RBAC
- **Member Management:** Character tracking with main/alt relationships
- **DKP System:** Multiple pool support with auto-adjustments
- **Raid Management:** Attendance tracking and loot distribution
- **Calendar:** Event scheduling with role-based signups
- **Content Management:** Articles, categories, comments
- **Portal System:** Customizable widget-based portal
- **Plugin System:** Extensible architecture with hooks
- **Bridge System:** Integration with forums and CMS
- **API:** RESTful API for external integrations

### Database Statistics
- **40+ Tables** covering all domains
- **UTF-8 Encoding** for international support
- **Indexed Foreign Keys** for optimal performance
- **Flexible Schema** supporting multiple games and configurations

### Core Design Patterns
1. Front Controller (index.php)
2. Registry/Service Locator
3. Factory Pattern
4. Repository Pattern
5. Template Method
6. Observer (Hooks)
7. Adapter (Bridges)
8. Strategy (Plugins)

---

## Diagram Types Reference

All diagrams in this documentation use **Mermaid** syntax for easy rendering in modern markdown viewers.

### Supported Viewers
- GitHub (native support)
- GitLab (native support)
- VS Code (with Mermaid extension)
- Obsidian
- Typora
- Any Mermaid-compatible viewer

### Diagram Categories

#### Entity Relationship Diagrams (ERD)
- Show database tables and relationships
- Use Mermaid `erDiagram` syntax
- Include cardinality and field types

#### Component Diagrams
- Illustrate system components and dependencies
- Use Mermaid `graph TB` syntax
- Show component hierarchies

#### Sequence Diagrams
- Display interaction flows between components
- Use Mermaid `sequenceDiagram` syntax
- Show temporal ordering of operations

#### State Diagrams
- Represent state machines and transitions
- Use Mermaid `stateDiagram-v2` syntax
- Show valid state transitions

#### Flowcharts
- Depict process flows and decision trees
- Use Mermaid `flowchart TB` syntax
- Include decision points and loops

#### C4 Context Diagrams
- Show system context and external actors
- Use Mermaid `C4Context` syntax
- Illustrate system boundaries

---

## Key Features by Domain

### User & Authentication
- User registration with email confirmation
- Role-based access control (RBAC)
- Group-based permissions
- Session management with remember-me
- Bridge authentication (phpBB, vBulletin, WordPress)
- Failed login protection
- Away mode

### Member Management
- Character/Member profiles
- Main/Alt character relationships
- Custom profile fields
- Member ranks with hierarchy
- Role assignments
- Point tracking across multiple pools

### DKP System
- Multiple DKP pool support
- Event type library
- Raid instance tracking
- Attendance recording
- Item award tracking
- Manual adjustments
- Auto Point Adjustments (APA)
- Point history

### Calendar & Events
- Multiple calendar support
- Recurring events
- Role-based signups
- Signup status (confirmed/tentative/declined)
- Raid group assignments
- Guest signup support
- iCal export

### Content Management
- Rich text articles
- Hierarchical categories
- Comment system (threaded)
- Article tagging
- Featured articles
- Scheduled publishing
- View tracking
- Voting system

### Portal System
- Widget/module system
- Custom layouts
- Dynamic content blocks
- Permission-based visibility
- Multi-column layouts

---

## Development Status

**Note:** This is documentation of an **existing system**. EQdkpPlus development and maintenance has officially ended as of the date of this documentation, but the system remains functional and in use by many gaming communities.

### Use Cases for This Documentation
1. **Understanding Legacy Systems:** For teams maintaining existing installations
2. **Migration Planning:** For planning migration to newer platforms
3. **Learning Resource:** For studying guild management system architecture
4. **Reference Implementation:** For building similar systems
5. **Reverse Engineering:** For understanding complex PHP applications

---

## Document Conventions

### Formatting Standards
- **Headings:** Hierarchical structure (H1-H4)
- **Code Blocks:** Syntax-highlighted PHP, SQL, JSON
- **Tables:** Markdown tables for structured data
- **Diagrams:** Mermaid syntax for all visualizations
- **Cross-References:** Relative links between documents

### Terminology
- **Guild:** An organized group of players
- **DKP:** Dragon Kill Points - reward system for tracking contributions
- **Raid:** Group event in game
- **Member:** In-game character
- **User:** Account/login
- **Main/Alt:** Primary and alternate characters
- **Bridge:** Integration with external systems
- **Plugin:** Extension/add-on module

---

## Additional Resources

### Official Links
- **GitHub Repository:** https://github.com/EQdkpPlus/core
- **Official Wiki:** https://eqdkpplus.github.io/wiki/
- **Extensions:** https://eqdkpplus.github.io/

### Related Documentation
- Installation Guide (in repository wiki)
- API Documentation (in TechnicalSpecifications.md)
- Plugin Development Guide (in TechnicalSpecifications.md)

---

## Version History

| Version | Date | Author | Description |
|---------|------|--------|-------------|
| 1.0 | 2025-10-19 | System Analysis | Initial documentation package created from source code analysis |

---

## License

This documentation is provided for educational and informational purposes. The EQdkpPlus software itself is licensed under the **GNU Affero General Public License v3**.

### Documentation License
This documentation is provided as-is for use in understanding, maintaining, or studying the EQdkpPlus system. You are free to:
- Use these documents for learning
- Share with your team
- Modify for your needs
- Reference in your own projects

---

## Contact & Support

**Note:** As EQdkpPlus is no longer actively maintained, official support is limited. However, the community may still provide assistance.

### Community Resources
- GitHub Issues (for historical reference)
- Community Forums (if available)
- User Groups

---

## Acknowledgments

This documentation was created through comprehensive analysis of the EQdkpPlus source code. Special thanks to:
- The EQdkpPlus development team (2006-2021)
- The MMORPG guild management community
- All contributors to the EQdkpPlus project

---

## Document Navigation Tips

### Using These Documents Effectively

1. **Keep Documents Open in Tabs:** Use your markdown viewer's tab feature to keep multiple documents open

2. **Search Across Documents:** Use your editor's workspace search to find specific topics across all files

3. **Follow Cross-References:** Documents contain cross-references to related sections

4. **Use Diagram Export:** Most Mermaid viewers allow exporting diagrams as SVG/PNG for presentations

5. **Customize for Your Needs:** Feel free to annotate or modify these documents for your specific use case

### Recommended Reading Order

**For Comprehensive Understanding:**
1. README (this file)
2. PRD-ProductRequirementsDocument.md
3. SystemArchitecture.md
4. ERD-EntityRelationshipDiagram.md
5. ComponentAndDataFlowDiagrams.md
6. TechnicalSpecifications.md

**For Quick Reference:**
- Jump directly to the relevant document based on your role (see Quick Start Guide above)

---

## Feedback

While this is documentation of a legacy system, improvements to the documentation itself are welcome. If you find errors or have suggestions for improving clarity, please note them for future revisions.

---

**END OF README**

*This documentation package represents a complete system engineering analysis of the EQdkpPlus guild management system, suitable for system engineers, developers, architects, and technical stakeholders.*
