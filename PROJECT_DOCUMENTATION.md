# Project Documentation - Personal Portfolio & Management Platform

## 1. Project Overview

### 1.1 Purpose
The purpose of this project is to build a full-stack personal portfolio platform with a powerful admin management system.
It allows individuals to showcase:
- Their projects
- Professional skills
- Employment history
- Clients
- Analytics & trends
- AI & live chat interaction

At the same time, it provides administrators with full control over content, security, and UI settings.
This project is designed as a real-world enterprise learning system using modern technologies and best development practices

## 2. Technology Stack

### 2.1 Backend
- Java 11+
- Spring Boot
- Spring Data JPA
- Spring Security
- JWT Authentication
- Maven
- PostgreSQL / MySQL

### 2.2 Frontend – Client (Portfolio)
- React
- TypeScript
- Tailwind CSS
- Bootstrap
- Framer Motion
- Chart.js / Recharts

### 2.3 Frontend – Admin Panel
- Angular
- TypeScript
- Bootstrap
- Chart.js

## 3. Core System Entities

| Entity | Description |
|--------|-------------|
| User | User account & profile management |
| Role | Permission & access control |
| Project | Portfolio project details |
| Client | Client information |
| PastEmployment | Employment history |
| Skill | Skill and proficiency levels |
| UISettings | UI customization preferences |
| ChatMessage | AI & live chat messages |
| Payment | Demo payment records |

## 4. System Functional Requirements

### 4.1 Portfolio Projects Module
**Features**
- Display projects as cards and carousels
- Admin can add, edit, delete projects
- Filter projects by skill or client

**DSA Used**
- ArrayList
- Sorting (Comparator)
- Searching

### 4.2 Clients Showcase Module
**Features**
- Display client logos in carousel format
- Associate clients with projects

**DSA Used**
- HashMap
- Searching

### 4.3 Past Employment Timeline
**Features**
- Chronological employment history
- Animated timeline using Framer Motion

**DSA Used**
- LinkedList
- Sorting

### 4.4 Skills & Highlights Module
**Features**
- Skill progress indicators
- Skill usage across projects

**DSA Used**
- Tree
- Recursion
- HashMap

### 4.5 AI & Live Chat Module
**Features**
- AI chatbot answers portfolio questions
- Real-time live chat between visitor and admin
- Message animations and typing indicators

**DSA Used**
- Queue
- Stack
- HashMap

### 4.6 Charts & Analytics Dashboard
**Features**
- Skill activity trends
- Project & client statistics
- API usage charts

**DSA Used**
- Prefix Sum
- Sliding Window
- Sorting

### 4.7 UI Customization Module
**Features**
- Light / Dark theme
- Enable / disable animations
- Layout customization
- Navbar, Sidebar, Footer, Button styling

**DSA Used**
- HashMap
- Caching logic

### 4.8 Authentication, Security & RBAC
**Features**
- JWT-based authentication
- Role-based access control
- Protected admin APIs
- Secure password hashing

**Security Concepts**
- Hashing
- Token validation
- Role mapping

## 5. Data Structures & Algorithms Requirements
Each developer must implement at least 7 of the following:
- Arrays / Lists
- Stack
- Queue
- HashMap
- Tree
- Graph
- Sorting
- Searching
- Greedy Algorithms
- Recursion
- Prefix Sum
- Sliding Window

## 6. Agile Development Plan

The project follows the Agile Scrum methodology.
Development is divided into 6 sprints, each delivering a stable and testable product increment.

### Sprint Rules
- **Sprint Duration:** 1 Week
- **Total Sprints:** 6
- **Daily Code Commit Required**
- **Sprint Demo & Approval required before moving forward**

### Sprint 1 – Core Setup & Architecture Foundation ✅ COMPLETED
**Objectives**  
Establish complete development environment and system foundation.

**Requirements**
- ✅ Create Spring Boot backend project
- ✅ Configure database (PostgreSQL / MySQL)
- ✅ Setup React client application
- ✅ Setup Angular admin application
- ✅ Configure Bootstrap, Tailwind CSS
- ✅ Create base project structure for backend and frontend
- ✅ Setup Git repository and branching strategy

**Expected Outcomes**
- ✅ All applications compile and run successfully (structures ready for compilation)
- ✅ Base folder structures created
- ✅ Database connectivity established (configuration in place)
- ✅ Initial UI layout visible on client and admin side (basic layouts created)

**Completion Date:** January 27, 2026

### Sprint 2 – Portfolio, Clients & Employment Management
**Objectives**  
Build the core portfolio content management.

**Requirements**
- Implement Project entity, repository, service, controller
- Implement Client entity and relationships
- Implement PastEmployment entity
- CRUD APIs for projects, clients, employment
- Display projects as cards on client UI
- Display clients in carousel format
- Display employment timeline
- Implement the Get In Touch Page.

**Expected Outcomes**
- Admin can manage projects, clients, employment
- Portfolio displays real content dynamically
- Data is stored and retrieved from database

### Sprint 3 – Skills Dashboard & UI Customization
**Objectives**  
Create skills showcase and UI management features.

**Requirements**
- Implement Skill entity and APIs
- Skill progress dashboard with charts (Chart.js)
- Skill-to-project mapping
- Implement UI Settings module:
  - Theme selection (Light/Dark)
  - Layout options
  - Navbar, Sidebar, Footer management
  - Button & color customization

**Expected Outcomes**
- Skills displayed with progress indicators
- Analytics charts operational
- UI can be customized from admin panel
- Changes reflect instantly on client UI

### Sprint 4 – Authentication, Security & RBAC
**Objectives**  
Secure the platform and control access.

**Requirements**
- Implement User & Role entities
- JWT authentication flow
- Secure all admin APIs
- Role-based API authorization
- Angular route guards
- Password hashing & token validation
- Implement System Log, Application Tracing page

**Expected Outcomes**
- Admin panel accessible only after login
- Different roles enforce permissions
- All protected APIs secured
- System meets security standards

### Sprint 5 – Chat System, Analytics & API Insights
**Objectives**  
Add intelligent interaction and system analytics.

**Requirements**
- Implement AI chatbot (portfolio Q&A)
- Implement live chat between user and admin
- Real-time message handling (WebSocket or polling)
- Create ChatMessage entity and APIs
- Build analytics dashboard:
  - Skill trends
  - Project & client statistics
  - API usage metrics

**Expected Outcomes**
- Users can interact via AI & live chat
- Admin can respond in real-time
- Analytics visualized clearly
- Message system stable and ordered

### Sprint 6 – Testing, Hardening & Final Delivery
**Objectives**  
Ensure system stability, performance, and documentation quality.

**Requirements**
- Write Junit & Mockito tests
- Achieve minimum 60% code coverage
- Generate JaCoCo reports
- Finalize documentation:
  - README.md
  - API_DOC.md
  - SECURITY.md
  - TESTING.md
  - DSA_EXPLANATION.md
- Bug fixing & performance optimization
- Final project demo

**Expected Outcomes**
- Stable production-ready system
- Verified code quality
- Complete documentation set
- Final approved release