<div align="center">

```
██╗  ██╗ ██████╗ ██╗   ██╗███████╗██╗███╗   ██╗ ██████╗      █████╗ ██╗██████╗
██║  ██║██╔═══██╗██║   ██║██╔════╝██║████╗  ██║██╔════╝     ██╔══██╗██║██╔══██╗
███████║██║   ██║██║   ██║███████╗██║██╔██╗ ██║██║  ███╗    ███████║██║██║  ██║
██╔══██║██║   ██║██║   ██║╚════██║██║██║╚██╗██║██║   ██║    ██╔══██║██║██║  ██║
██║  ██║╚██████╔╝╚██████╔╝███████║██║██║ ╚████║╚██████╔╝    ██║  ██║██║██████╔╝
╚═╝  ╚═╝ ╚═════╝  ╚═════╝ ╚══════╝╚═╝╚═╝  ╚═══╝ ╚═════╝     ╚═╝  ╚═╝╚═╝╚═════╝
```

### **Affordable Shelter Management System**

*A full-stack, microservices-based government housing aid platform*

---

[![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.2.5-6DB33F?style=flat-square&logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![Spring Cloud](https://img.shields.io/badge/Spring_Cloud-2023.0.1-6DB33F?style=flat-square&logo=spring&logoColor=white)](https://spring.io/projects/spring-cloud)
[![Angular](https://img.shields.io/badge/Angular-17-DD0031?style=flat-square&logo=angular&logoColor=white)](https://angular.io)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.2-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Java](https://img.shields.io/badge/Java-17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)](https://openjdk.org)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com)
[![JWT](https://img.shields.io/badge/JWT-Auth-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)](https://jwt.io)
[![Eureka](https://img.shields.io/badge/Eureka-Service_Discovery-6DB33F?style=flat-square&logo=spring&logoColor=white)](https://spring.io/projects/spring-cloud-netflix)

</div>

---

## 📋 Table of Contents

- [Overview](#-overview)
- [System Architecture](#-system-architecture)
- [Tech Stack](#-tech-stack)
- [Backend Microservices](#-backend-microservices)
  - [Discovery Server (Eureka)](#1-discovery-server-eureka)
  - [Config Server](#2-config-server)
  - [API Gateway](#3-api-gateway)
  - [Auth Service](#4-auth-service)
  - [Inventory Service](#5-inventory-service)
  - [Application Service](#6-application-service)
  - [Allocation Service](#7-allocation-service)
  - [Compliance Service](#8-compliance-service)
  - [Notification Service](#9-notification-service)
  - [Admin Server](#10-admin-server)
- [Frontend — Angular 17](#-frontend--angular-17)
  - [Project Structure](#project-structure)
  - [Feature Modules by Role](#feature-modules-by-role)
  - [Core Architecture](#core-architecture)
- [API Reference](#-api-reference)
- [User Roles & Access Control](#-user-roles--access-control)
- [Complete Workflow](#-complete-workflow)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Environment Variables](#-environment-variables)
- [Project Stats](#-project-stats)

---

## 🏠 Overview

**HousingAid** is an enterprise-grade affordable housing management platform built for government use. It manages the complete lifecycle of housing aid — from citizen registration and document verification, through eligibility checks and unit allocation, all the way to compliance auditing and report generation.

The system uses a **microservices architecture** with Spring Cloud on the backend and a **standalone-component Angular 17** frontend, communicating through a single API Gateway with JWT-based security.

### Key Capabilities

| Capability | Description |
|---|---|
| 🔐 **Secure Authentication** | JWT-based login with role-encoded tokens, Spring Security on every service |
| 👥 **6 User Roles** | Citizen, Officer, Manager, Admin, Compliance Officer, Auditor — each with a tailored UI |
| 🏗 **Project & Inventory Management** | Full CRUD for housing projects, individual units, and resource allocation |
| 📄 **Application Pipeline** | End-to-end housing application tracking from submission to allocation |
| ✅ **Eligibility Verification** | Document-linked eligibility checks by officers before allocation |
| 🏠 **Automatic Unit Allocation** | Smart allocation engine finds the first available unit in a project |
| 📋 **Compliance & Auditing** | Compliance records for applications/units/projects + full audit trail |
| 📊 **Report Generation** | Monthly, Quarterly, and Annual reports via the Notification Service |
| 📡 **Service Mesh** | Eureka discovery + Feign clients for inter-service communication |
| 🔧 **Centralized Config** | Git-backed Config Server with environment-variable-based secrets |

---

## 🏛 System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Angular 17 Frontend                          │
│              (Standalone Components · JWT · RxJS · Signals)         │
└───────────────────────────────┬─────────────────────────────────────┘
                                │  HTTP + Bearer Token
                                ▼
┌─────────────────────────────────────────────────────────────────────┐
│                     API Gateway  (port: 8080)                       │
│        Spring Cloud Gateway · JWT Filter · CORS Config              │
└──┬──────────┬───────────┬──────────┬──────────┬──────────┬──────────┘
   │          │           │          │          │          │
   ▼          ▼           ▼          ▼          ▼          ▼
┌──────┐ ┌────────┐ ┌──────────┐ ┌──────┐ ┌────────┐ ┌──────────┐
│ Auth │ │Inventor│ │Application│ │Alloc.│ │Complian│ │Notifictn │
│  Svc │ │  y Svc │ │   Svc    │ │ Svc  │ │  ce Svc│ │   Svc    │
└──┬───┘ └───┬────┘ └────┬─────┘ └──┬───┘ └───┬────┘ └────┬─────┘
   │         │           │           │          │            │
   └─────────┴───────────┴───────────┴──────────┴────────────┘
                                │
                  ┌─────────────┼─────────────┐
                  ▼             ▼             ▼
           ┌──────────┐ ┌──────────┐ ┌──────────┐
           │ Eureka   │ │  Config  │ │  Admin   │
           │Discovery │ │  Server  │ │  Server  │
           └──────────┘ └──────────┘ └──────────┘
                              │
                     ┌────────────────┐
                     │  Git Repo      │
                     │ (Config Store) │
                     └────────────────┘
```

### Inter-Service Communication

Services communicate with each other via **OpenFeign** clients. All Feign calls pass through the API Gateway, carrying the original JWT token via `FeignClientInterceptor` — so downstream services can identify the calling user.

```
Allocation Service ──Feign──▶ Application Service  (check eligibility result)
Allocation Service ──Feign──▶ Inventory Service    (find available unit)
Application Service ──Feign──▶ Auth Service        (fetch citizen details)
Application Service ──Feign──▶ Inventory Service   (fetch project info)
```

---

## 🛠 Tech Stack

### Backend

| Technology | Version | Purpose |
|---|---|---|
| Java | 17 | Core language |
| Spring Boot | 3.2.5 | Application framework |
| Spring Cloud | 2023.0.1 | Microservices infrastructure |
| Spring Security | 6.x | Authentication & authorization |
| Spring Cloud Gateway | 2023.0.1 | API Gateway / reverse proxy |
| Spring Cloud Netflix Eureka | 2023.0.1 | Service discovery & registration |
| Spring Cloud Config | 2023.0.1 | Centralized configuration |
| Spring Cloud OpenFeign | 2023.0.1 | Declarative HTTP inter-service calls |
| Spring Data JPA | 3.x | ORM / database abstraction |
| MySQL | 8.0 | Relational database |
| JJWT | 0.12.6 | JWT creation & validation |
| ModelMapper | 3.2.0 | DTO ↔ Entity mapping |
| Lombok | latest | Boilerplate reduction |
| Spring Boot Actuator | 3.x | Health checks & monitoring |

### Frontend

| Technology | Version | Purpose |
|---|---|---|
| Angular | 17 | Frontend framework |
| TypeScript | 5.2 | Type-safe JavaScript |
| RxJS | 7.8 | Reactive programming (Observables) |
| Angular Signals | 17 | Fine-grained reactive UI state |
| Angular Router | 17 | Client-side routing & lazy loading |
| Angular HttpClient | 17 | HTTP communication |
| Angular Forms | 17 | Template-driven forms (NgModel) |
| IBM Plex Sans / Mono | — | UI typography |
| Syne | — | Display / heading typography |

---

## ⚙ Backend Microservices

### 1. Discovery Server (Eureka)

**Role:** Service registry — every microservice registers here on startup and uses it to discover other services by name rather than hard-coded URLs.

```yaml
# application.yml
server:
  port: ${discovery_port}

spring:
  application:
    name: discovery-server

eureka:
  client:
    register-with-eureka: false   # the registry itself doesn't register
    fetch-registry: false
```

**Endpoints:**
- `GET http://localhost:{discovery_port}` — Eureka dashboard UI
- `GET /eureka/apps` — all registered service instances (JSON/XML)

---

### 2. Config Server

**Role:** Centralized external configuration backed by a **Git repository**. All other services pull their full `application.yml` configs from here on startup, keeping secrets out of service JARs.

```yaml
spring:
  cloud:
    config:
      server:
        git:
          uri: ${config_repo}         # Git repo URL
          username: ${gitUser}
          password: ${gitPass}
          clone-on-start: true
```

Each microservice has a minimal local `application.yml`:
```yaml
# Example: auth-service/src/main/resources/application.yml
spring:
  application:
    name: auth-service
  config:
    import: "optional:configserver:${config_url}"
    # Pulls auth-service.yml from the Git config repo
```

---

### 3. API Gateway

**Role:** Single entry point for all frontend requests. Routes traffic to the correct microservice, validates JWTs, and handles CORS.

| Component | Function |
|---|---|
| `JwtAuthenticationFilter` | Intercepts every request, validates the Bearer token, and rejects `401` if invalid |
| `RouteValidator` | Defines public endpoints that skip JWT validation |
| `CorsConfig` | Allows the Angular frontend origin with all necessary headers |
| `SecurityConfig` | Disables CSRF (stateless API), permits all exchange (JWT filter handles auth) |

**Public endpoints** (no JWT required):
```java
public static final List<String> openApiEndpoints = List.of(
    "/auths/auth/login",
    "/auths/auth/register"
);
```

---

### 4. Auth Service

**Role:** User management, citizen registration, document management, JWT issuance, and audit logging.

**Controllers & Endpoints:**

```
POST   /auths/auth/login                                 → LoginResponse { token }
POST   /auths/auth/register-citizen                      → CitizenRegistrationDTO
POST   /auths/auth/register                              → String (admin creates any role)

GET    /auths/admin/get-all-users                        → UsersCreateDTO[]
POST   /auths/admin/create-user                          → String
PUT    /auths/admin/update-user/{id}                     → String
DELETE /auths/admin/delete-user/{id}                     → String
GET    /auths/admin/search-user/{id}                     → UsersCreateDTO
PUT    /auths/admin/update-user-status/{id}              → String

GET    /auths/citizen/get-all-citizens                   → CitizenDTO[]
GET    /auths/citizen/search-citizen/{id}                → CitizenDTO
PUT    /auths/citizen/update-citizen/{id}                → String

POST   /auths/citizen/{citizenId}/documents/upload-document       → CitizenDocumentDTO
GET    /auths/citizen/{citizenId}/documents/get-all-documents     → CitizenDocumentDTO[]
DELETE /auths/citizen/{citizenId}/documents/delete-document/{id}  → String
PATCH  /auths/citizen/{citizenId}/documents/update-document-staus → void

GET    /auths/audit-log/get-all-audit-logs               → AuditLogDTO[]
POST   /auths/audit-log/create-audit-log                 → String
DELETE /auths/audit-log/delete-audit-log/{id}            → String
GET    /auths/audit-log/search-audit-log/{id}            → AuditLogDTO
GET    /auths/audit-log/search-audit-log-by-user/{userId}→ AuditLogDTO[]

GET    /auths/users/profile                              → UsersProfileDTO
PUT    /auths/users/update                               → String

GET    /auths/document/get-citizenId/{citizenDocumentId} → Long (citizenId lookup)
```

**Key entities:** `Users`, `Citizen`, `CitizenDocument`, `AuditLog`

**Security:** Issues JWTs via `JwtService` using JJWT 0.12.6. Token payload contains:
```json
{
  "sub": "user@email.com",
  "role": "ROLE_OFFICER",
  "userId": 3,
  "iat": 1714000000,
  "exp": 1714086400
}
```

---

### 5. Inventory Service

**Role:** Manages the physical housing asset inventory — projects, individual units, and resource allocations.

```
GET    /inventory/housing-project/get-all-housing-projects        → HousingProjectDTO[]
POST   /inventory/housing-project/create-housing-project          → String
PUT    /inventory/housing-project/update-housing-project/{id}     → String
GET    /inventory/housing-project/search-housing-project          → HousingProjectDTO[]  ?housingProjectId=&housingProjectTitle=
GET    /inventory/housing-project/count                           → Long
GET    /inventory/housing-project/count/{status}                  → Long
GET    /inventory/housing-project/budget/sum                      → Double
GET    /inventory/housing-project/get-housing-project/{id}        → HousingProjectDTO
GET    /inventory/housing-project/check-available                 → Boolean  ?housingProjectId=

GET    /inventory/housing-unit/get-all-housing-units              → HousingUnitDTO[]
POST   /inventory/housing-unit/create-housing-unit                → String
PUT    /inventory/housing-unit/update-housing-unit/{id}           → String
GET    /inventory/housing-unit/search-housing-unit                → HousingUnitDTO[]  ?housingUnitId=&housingUnitLocation=&housingUnitType=
GET    /inventory/housing-unit/get-id                             → Long[]  ?housingProjectId=
GET    /inventory/housing-unit/find-status                        → String  ?housingUnitId=
PUT    /inventory/housing-unit/update                             → void    ?housingStatus=&housingUnitId=
GET    /inventory/housing-unit/get-by-id                          → HousingUnitDTO  ?housingUnitId=

GET    /inventory/resources/get-all-resources                     → ResourcesDTO[]
POST   /inventory/resources/create-resources                      → String
PUT    /inventory/resources/update-resources/{id}                 → String
GET    /inventory/resources/search-resources                      → ResourcesDTO[]  ?resourcesId=&resourcesType=&resourcesStatus=
```

**Enums used:**
- `HousingProjectStatus`: `PLANNED` | `UNDERPROGRESS` | `COMPLETED`
- `HousingUnitType`: `APARTMENT` | `SHELTER`
- `HousingUnitStatus`: `AVAILABLE` | `ALLOCATED` | `MAINTENANCE`
- `ResourcesType`: `FUNDS` | `MATERIALS`
- `ResourcesStatus`: `AVAILABLE` | `INUSE` | `ALLOCATED`

---

### 6. Application Service

**Role:** Manages the citizen housing application pipeline and officer eligibility checks. Uses Feign clients to call Auth Service (citizen data) and Inventory Service (project data).

```
POST   /application/housing-application/create              → String
GET    /application/housing-application/all                 → HousingApplicationDTO[]
GET    /application/housing-application/{id}                → HousingApplicationDTO
GET    /application/housing-application/status/{status}     → HousingApplicationDTO[]
PUT    /application/housing-application/update-status       → String  ?housingApplicationStatus=&housingApplicationId=
GET    /application/housing-application/get-total-count     → Long
GET    /application/housing-application/count/status/{status} → Long
GET    /application/housing-application/applicationId       → Long   ?citizenId=&status=

POST   /application/eligibility-check/submit                → String
GET    /application/eligibility-check/history               → EligibilityCheckDTO[]
GET    /application/eligibility-check/{id}                  → EligibilityCheckDTO
GET    /application/eligibility-check/get-result            → Long   ?housingApplicationId=&status=
```

**Application Status Flow:**
```
PENDING ──▶ UNDER_REVIEW ──▶ APPROVED ──▶ (triggers allocation)
                         └──▶ REJECTED
```

**Eligibility Result:** `ELIGIBLE` | `NOTELIGIBLE`

---

### 7. Allocation Service

**Role:** The allocation engine. When triggered, it validates citizen eligibility, finds the first `AVAILABLE` unit in the target project, links it to the citizen's approved application, and marks the unit as `ALLOCATED`.

```
POST   /allocation/allocations/create              → AllocationResponseDTO
GET    /allocation/allocations/get-all-Allocation  → AllocationResponseDTO[]
GET    /allocation/allocations/total               → Long
GET    /allocation/allocations/count/{status}      → Long
```

**Request body:**
```json
{
  "citizenId": 3,
  "officerId": 7,
  "housingProjectId": 2
}
```

**Response:**
```json
{
  "message": "Allocation successful",
  "allocationId": 12,
  "citizenId": 3,
  "housingunitId": 45,
  "housingProjectId": 2,
  "status": "ACTIVE"
}
```

**Feign calls made internally:**
1. → Application Service: `GET /application/housing-application/applicationId` — find approved application
2. → Application Service: `GET /application/eligibility-check/get-result` — confirm ELIGIBLE
3. → Inventory Service: `GET /inventory/housing-unit/get-id` — get unit IDs in project
4. → Inventory Service: `GET /inventory/housing-unit/find-status` — find first AVAILABLE unit
5. → Inventory Service: `PUT /inventory/housing-unit/update` — mark unit as ALLOCATED
6. → Application Service: `PUT /application/housing-application/update-status` — mark application APPROVED

**Allocation Status:** `ACTIVE` | `COMPLETED` | `CANCELLED`

---

### 8. Compliance Service

**Role:** Tracks compliance of housing entities (applications, units, projects) and manages formal audit records.

```
POST   /compliance/compliance-record/create-compliance-record     → String
GET    /compliance/compliance-record/get-all-compliance-records   → ComplianceRecordDTO[]
GET    /compliance/compliance-record/search-compliance-record     → ComplianceRecordDTO[]  ?entityId=&type=
GET    /compliance/compliance-record/get-compliance-dashboard     → Map<String, Object>    ?selection=

POST   /compliance/audit/create-audit                             → String
PUT    /compliance/audit/update-audit                             → String
GET    /compliance/audit/get-all-audits                           → AuditDTO[]
GET    /compliance/audit/search-audit                             → AuditDTO[]  ?officerId=&scope=
```

**Enums used:**
- `ComplianceEntityType`: `APPLICATION` | `UNIT` | `PROJECT`
- `ComplianceResult`: `COMPLIANT` | `NONCOMPLIANT`
- `AuditStatus`: `PENDING` | `COMPLETED` | `FLAGGED`

---

### 9. Notification Service

**Role:** Generates and stores system-wide housing program reports.

```
GET    /notification/reports/generate/{scope}      → ReportDTO   scope: MONTHLY | QUARTERLY | ANNUAL
GET    /notification/reports/get-reportof-{id}     → ReportDTO
GET    /notification/reports/get-all-reports       → ReportDTO[]
DELETE /notification/reports/Delete-reportof-{id}  → String
```

**Report DTO:**
```json
{
  "reportId": 5,
  "scope": "QUARTERLY",
  "metrics": "...",
  "generatedDate": "2025-04-15T10:30:00"
}
```

---

### 10. Admin Server

**Role:** Spring Boot Admin dashboard for monitoring all microservices — health, metrics, logs, environment properties, and thread dumps in one place.

- Registers all services via Eureka
- Provides a management UI at `http://localhost:{admin_port}`

---

## 🖥 Frontend — Angular 17

### Project Structure

```
housing-aid-frontend/
├── src/
│   ├── app/
│   │   ├── app.component.ts          # Root component (router-outlet + toast)
│   │   ├── app.config.ts             # provideRouter, provideHttpClient, provideAnimations
│   │   ├── app.routes.ts             # Full lazy-loaded route tree
│   │   │
│   │   ├── core/
│   │   │   ├── models/
│   │   │   │   └── models.ts         # All TypeScript interfaces & enum types
│   │   │   ├── services/
│   │   │   │   ├── auth.service.ts   # Login, register, token storage, BehaviorSubject
│   │   │   │   ├── api.services.ts   # 12 @Injectable API service classes
│   │   │   │   └── toast.service.ts  # Global notification system
│   │   │   ├── interceptors/
│   │   │   │   └── auth.interceptor.ts  # Auto-attach Bearer JWT to every request
│   │   │   ├── guards/
│   │   │   │   └── auth.guard.ts     # Protect /dashboard routes
│   │   │   └── utils/
│   │   │       └── jwt-decode.ts     # Parse JWT payload (no external lib)
│   │   │
│   │   ├── shared/
│   │   │   └── components/
│   │   │       ├── status-badge.component.ts    # Colour-coded status pill
│   │   │       └── toast-container.component.ts # Fixed toast notifications
│   │   │
│   │   └── features/
│   │       ├── auth/
│   │       │   └── home.component.ts            # Landing + login + register
│   │       ├── layout/
│   │       │   └── layout.component.ts          # Sidebar + topbar shell
│   │       ├── dashboard/
│   │       │   └── dashboard.component.ts       # Role-adaptive KPI dashboard
│   │       ├── citizen/
│   │       │   ├── citizen-apply.component.ts   # Browse projects & submit application
│   │       │   ├── citizen-docs.component.ts    # Upload & manage documents
│   │       │   └── citizen-track.component.ts   # Track application status (stepper)
│   │       ├── officer/
│   │       │   ├── officer-applications.component.ts  # Review & update applications
│   │       │   ├── officer-eligibility.component.ts   # Submit eligibility checks
│   │       │   └── officer-units.component.ts         # Card-grid unit management
│   │       ├── manager/
│   │       │   ├── manager-projects.component.ts      # Full CRUD for projects
│   │       │   └── manager-resources.component.ts     # Full CRUD for resources
│   │       ├── allocation/
│   │       │   ├── allocation-allocate.component.ts   # Trigger unit allocation
│   │       │   └── allocation-table.component.ts      # All allocations overview
│   │       ├── compliance/
│   │       │   ├── compliance-records.component.ts    # CRUD compliance records
│   │       │   ├── compliance-audits.component.ts     # View & update audits
│   │       │   └── compliance-new-audit.component.ts  # Create new audit with preview
│   │       ├── auditor/
│   │       │   ├── auditor-reports.component.ts       # Generate & manage reports
│   │       │   └── auditor-review.component.ts        # Full program review dashboard
│   │       └── admin/
│   │           ├── admin-users.component.ts       # Full CRUD user management
│   │           ├── admin-logs.component.ts        # Audit log viewer
│   │           └── admin-workflows.component.ts   # API map & workflow documentation
│   │
│   ├── environments/
│   │   └── environment.ts        # { apiUrl: 'http://localhost:8080' }
│   ├── index.html
│   ├── main.ts                   # bootstrapApplication()
│   └── styles.css                # Full design system (CSS variables, components)
│
├── angular.json
├── package.json
└── tsconfig.json
```

---

### Feature Modules by Role

Each role gets a dedicated set of pages. Angular's route guard ensures users only access pages matching their role.

#### 🧑 CITIZEN
| Page | Route | Description |
|---|---|---|
| Dashboard | `/dashboard/home` | Welcome screen with application stats |
| Apply for Housing | `/dashboard/citizen-apply` | Browse projects, select, and submit application |
| Upload Documents | `/dashboard/citizen-docs` | Upload ID proof & income certificate |
| Track Application | `/dashboard/citizen-track` | Status stepper showing pipeline progress |

#### 👮 OFFICER
| Page | Route | Description |
|---|---|---|
| Dashboard | `/dashboard/home` | KPI cards: pending, approved, total applications |
| Applications | `/dashboard/officer-applications` | Full application list with status filter & text search |
| Eligibility Check | `/dashboard/officer-eligibility` | Submit and view eligibility verifications |
| Housing Units | `/dashboard/officer-units` | Card-grid of all units with inline status update |

#### 🏗 MANAGER
| Page | Route | Description |
|---|---|---|
| Dashboard | `/dashboard/home` | Project & budget overview |
| Projects | `/dashboard/manager-projects` | Full CRUD: create, search, edit housing projects |
| Resources | `/dashboard/manager-resources` | Manage funds & materials per project |
| Units Inventory | `/dashboard/manager-units` | Same as officer units view |

#### 🔑 ADMIN
| Page | Route | Description |
|---|---|---|
| Dashboard | `/dashboard/home` | System-wide stats |
| User Management | `/dashboard/admin-users` | Full CRUD for all system users across all roles |
| Audit Logs | `/dashboard/admin-logs` | Complete audit trail with action-colour badges |
| Workflows | `/dashboard/admin-workflows` | API map + end-to-end process documentation |

#### 📋 COMPLIANCE
| Page | Route | Description |
|---|---|---|
| Dashboard | `/dashboard/home` | Compliance summary |
| Compliance Records | `/dashboard/compliance-records` | Create & search compliance records |
| Audits | `/dashboard/compliance-audits` | View all audits, update status inline |
| New Audit | `/dashboard/compliance-new-audit` | Create audit with live preview panel |

#### 🔍 AUDITOR
| Page | Route | Description |
|---|---|---|
| Dashboard | `/dashboard/home` | Overview stats |
| Reports | `/dashboard/auditor-reports` | Generate MONTHLY/QUARTERLY/ANNUAL reports |
| Program Review | `/dashboard/auditor-review` | Cross-service analysis with progress bars |

---

### Core Architecture

#### Authentication Flow
```
User submits login form
        │
        ▼
AuthService.login(req)
        │
        ▼
POST /auths/auth/login  ──▶  Spring Boot returns { token: "eyJ..." }
        │
        ▼
jwtDecode(token)  →  { sub, role, userId }
        │
        ▼
localStorage.setItem('ha_user', JSON.stringify(user))
BehaviorSubject<AppUser>.next(user)
        │
        ▼
Router.navigate(['/dashboard'])
        │
        ▼
Every subsequent HTTP request:
authInterceptor adds  Authorization: Bearer eyJ...
```

#### Component Pattern
Every component in this project follows the same pattern:

```typescript
@Component({
  standalone: true,                          // ← no NgModule needed
  imports: [CommonModule, FormsModule, ...], // ← explicit imports
  template: `...`
})
export class MyComponent implements OnInit {
  // Dependency injection via inject()
  private service = inject(MyService);
  private toast   = inject(ToastService);

  // Reactive state via Signals
  loading = signal(true);
  data    = signal<MyDTO[]>([]);

  ngOnInit(): void { this.load(); }

  load(): void {
    this.service.getAll().subscribe({
      next: d  => { this.data.set(d); this.loading.set(false); },
      error: () => this.loading.set(false)
    });
  }
}
```

#### API Service Pattern
```typescript
@Injectable({ providedIn: 'root' })  // singleton
export class HousingProjectService {
  private base = `${environment.apiUrl}/inventory/housing-project`;
  constructor(private http: HttpClient) {}

  getAll(): Observable<HousingProjectDTO[]> {
    return this.http.get<HousingProjectDTO[]>(`${this.base}/get-all-housing-projects`);
  }

  create(dto: HousingProjectDTO): Observable<string> {
    return this.http.post(`${this.base}/create-housing-project`, dto, { responseType: 'text' });
  }

  search(id?: number, title?: string): Observable<HousingProjectDTO[]> {
    let params = new HttpParams();
    if (id)    params = params.set('housingProjectId', id);
    if (title) params = params.set('housingProjectTitle', title);
    return this.http.get<HousingProjectDTO[]>(`${this.base}/search-housing-project`, { params });
  }
}
```

---

## 📡 API Reference

All requests go through the **API Gateway at `http://localhost:8080`**.

| Method | Endpoint | Auth Required | Role |
|---|---|---|---|
| `POST` | `/auths/auth/login` | ❌ | Public |
| `POST` | `/auths/auth/register-citizen` | ❌ | Public |
| `POST` | `/auths/auth/register` | ✅ | ADMIN |
| `GET` | `/auths/admin/get-all-users` | ✅ | ADMIN |
| `GET` | `/auths/citizen/get-all-citizens` | ✅ | OFFICER, ADMIN |
| `POST` | `/auths/citizen/{id}/documents/upload-document` | ✅ | CITIZEN |
| `GET` | `/inventory/housing-project/get-all-housing-projects` | ✅ | All |
| `POST` | `/inventory/housing-project/create-housing-project` | ✅ | MANAGER |
| `GET` | `/inventory/housing-unit/get-all-housing-units` | ✅ | OFFICER, MANAGER |
| `POST` | `/application/housing-application/create` | ✅ | CITIZEN, OFFICER |
| `GET` | `/application/housing-application/all` | ✅ | OFFICER, MANAGER |
| `PUT` | `/application/housing-application/update-status` | ✅ | OFFICER |
| `POST` | `/application/eligibility-check/submit` | ✅ | OFFICER |
| `POST` | `/allocation/allocations/create` | ✅ | OFFICER, ADMIN |
| `GET` | `/allocation/allocations/get-all-Allocation` | ✅ | MANAGER, ADMIN |
| `POST` | `/compliance/compliance-record/create-compliance-record` | ✅ | COMPLIANCE |
| `POST` | `/compliance/audit/create-audit` | ✅ | COMPLIANCE |
| `GET` | `/notification/reports/generate/{scope}` | ✅ | AUDITOR, MANAGER |

> **Auth header format:** `Authorization: Bearer <JWT_TOKEN>`

---

## 👥 User Roles & Access Control

| Role | Description | Backend Authority | Frontend Pages |
|---|---|---|---|
| `CITIZEN` | Housing applicant | `ROLE_CITIZEN` | Apply, Documents, Track |
| `OFFICER` | Reviews & processes applications | `ROLE_OFFICER` | Applications, Eligibility, Units |
| `MANAGER` | Manages projects & resources | `ROLE_MANAGER` | Projects, Resources, Units, Reports |
| `ADMIN` | Full system administration | `ROLE_ADMIN` | Users, Logs, Workflows, Reports |
| `COMPLIANCE` | Compliance auditing | `ROLE_COMPLIANCE` | Records, Audits, New Audit |
| `AUDITOR` | Program review & reporting | `ROLE_AUDITOR` | Reports, Program Review |

---

## 🔄 Complete Workflow

The end-to-end journey of a citizen receiving housing:

```
Step 1 ── CITIZEN REGISTRATION ────────────────────────────────────────
  POST /auths/auth/register-citizen
  → Creates User + Citizen records in auth-service DB

Step 2 ── DOCUMENT UPLOAD ─────────────────────────────────────────────
  POST /auths/citizen/{id}/documents/upload-document
  → CitizenDocument stored with status PENDING

Step 3 ── HOUSING APPLICATION ─────────────────────────────────────────
  POST /application/housing-application/create
  → Application created with status PENDING, linked to citizenId + projectId

Step 4 ── OFFICER REVIEW ──────────────────────────────────────────────
  PUT /application/housing-application/update-status  (UNDER_REVIEW)
  → Officer begins reviewing documents and application

Step 5 ── ELIGIBILITY CHECK ───────────────────────────────────────────
  POST /application/eligibility-check/submit
  → Officer records result: ELIGIBLE or NOTELIGIBLE
  → Linked to citizenDocumentId + housingApplicationId

Step 6 ── ALLOCATION ──────────────────────────────────────────────────
  POST /allocation/allocations/create  { citizenId, officerId, housingProjectId }
  → Allocation service validates eligibility (Feign → application-service)
  → Finds first AVAILABLE unit (Feign → inventory-service)
  → Marks unit ALLOCATED (Feign → inventory-service)
  → Marks application APPROVED (Feign → application-service)
  → Saves Allocation record

Step 7 ── COMPLIANCE CHECK ────────────────────────────────────────────
  POST /compliance/compliance-record/create-compliance-record
  → Compliance officer records COMPLIANT/NONCOMPLIANT result

Step 8 ── REPORTING ───────────────────────────────────────────────────
  GET /notification/reports/generate/{scope}
  → Auditor generates monthly/quarterly/annual report
```

---

## 🚀 Getting Started

### Prerequisites

| Tool | Version |
|---|---|
| Java JDK | 17+ |
| Maven | 3.9+ |
| MySQL | 8.0+ |
| Node.js | 18+ |
| npm | 9+ |
| Angular CLI | 17+ |
| Git | any |

---

### Backend Setup

#### Step 1 — Clone the repository
```bash
git clone https://github.com/your-org/Housing-Aid-Affordable-Shelter-Management-System.git
cd Housing-Aid-Affordable-Shelter-Management-System
```

#### Step 2 — Create MySQL databases

Each service that uses JPA needs its own database schema. Create them in MySQL:

```sql
CREATE DATABASE auth_db;
CREATE DATABASE inventory_db;
CREATE DATABASE application_db;
CREATE DATABASE allocation_db;
CREATE DATABASE compliance_db;
CREATE DATABASE notification_db;
```

#### Step 3 — Set up the Config Repository

Create a separate Git repository to hold your service configuration files. Add a file for each service (e.g., `auth-service.yml`, `inventory-service.yml`) with DB credentials and ports.

Example `auth-service.yml` in your config repo:
```yaml
server:
  port: 8081

spring:
  datasource:
    url: jdbc:mysql://localhost:3306/auth_db
    username: root
    password: your_password
  jpa:
    hibernate:
      ddl-auto: update
    show-sql: true

jwt:
  secret: your-256-bit-secret-key
  expiration: 86400000
```

#### Step 4 — Set environment variables

All services use environment variables for secrets (no hard-coded credentials):

```bash
# Config Server
export config_port=8888
export config_repo=https://github.com/your-org/housing-aid-config.git
export gitUser=your-github-username
export gitPass=your-github-token
export eureka_url=http://localhost:8761/eureka

# Discovery Server
export discovery_port=8761

# Admin Server
export admin_port=9090

# All other services
export config_url=http://localhost:8888
```

#### Step 5 — Start services in order

Services must start in this exact sequence (each depends on the previous):

```bash
# 1. Eureka Discovery Server (must be first)
cd discovery-server && mvn spring-boot:run

# 2. Config Server (registers with Eureka)
cd config-server && mvn spring-boot:run

# 3. Admin Server (optional — for monitoring)
cd admin-server && mvn spring-boot:run

# 4. All microservices (in any order, they all pull config from Config Server)
cd auth-service        && mvn spring-boot:run &
cd inventory-service   && mvn spring-boot:run &
cd application-service && mvn spring-boot:run &
cd allocation-service  && mvn spring-boot:run &
cd compliance-service  && mvn spring-boot:run &
cd notification-service && mvn spring-boot:run &

# 5. API Gateway (last — needs all services registered)
cd api-gateway && mvn spring-boot:run
```

#### Step 6 — Verify all services are up

Open the **Eureka Dashboard**: `http://localhost:8761`

You should see all 6 microservices registered:
- `AUTH-SERVICE`
- `INVENTORY-SERVICE`
- `APPLICATION-SERVICE`
- `ALLOCATION-SERVICE`
- `COMPLIANCE-SERVICE`
- `NOTIFICATION-SERVICE`

#### Step 7 — Create the first Admin user

With all services running, create the first admin via direct API call:

```bash
curl -X POST http://localhost:8080/auths/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "userName": "System Admin",
    "userEmail": "admin@housingaid.gov",
    "userPassword": "Admin@123",
    "userPhone": "9000000000",
    "userRole": "ADMIN"
  }'
```

> The `/register` endpoint is public only before any users exist, or when called with a valid Admin JWT.

---

### Frontend Setup

#### Step 1 — Navigate to the frontend directory
```bash
cd housing-aid-frontend
```

#### Step 2 — Install dependencies
```bash
npm install
```

#### Step 3 — Configure the API URL

Open `src/environments/environment.ts` and set the API Gateway URL:

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:8080'   // ← update if your gateway runs on a different port
};
```

#### Step 4 — Start the development server
```bash
ng serve
```

The application will be available at **`http://localhost:4200`**

#### Step 5 — Build for production
```bash
ng build --configuration production
```
Output is generated in `dist/housing-aid-frontend/`.

#### Install Angular CLI globally (if not already installed)
```bash
npm install -g @angular/cli@17
```

---

## 🔧 Environment Variables

| Variable | Service | Description | Example |
|---|---|---|---|
| `config_port` | Config Server | Port for Config Server | `8888` |
| `config_repo` | Config Server | Git repository URL for configs | `https://github.com/org/config-repo` |
| `gitUser` | Config Server | Git username | `your-username` |
| `gitPass` | Config Server | Git token/password | `ghp_xxxxxxxxxxxx` |
| `discovery_port` | Discovery Server | Eureka server port | `8761` |
| `eureka_url` | All Services | Eureka registration URL | `http://localhost:8761/eureka` |
| `config_url` | All Services | Config Server URL | `http://localhost:8888` |
| `admin_port` | Admin Server | Spring Boot Admin UI port | `9090` |

> ⚠️ **Never commit real credentials.** Use `.env` files locally (gitignored) or CI/CD secret managers in production.

---

## 📊 Project Stats

| Metric | Count |
|---|---|
| Backend microservices | 10 |
| REST controllers | 16 |
| API endpoints (total) | 50+ |
| Frontend source files | 41 |
| Angular components | 20 |
| API service classes | 12 |
| User roles | 6 |
| TypeScript interfaces | 20+ |
| Java entities | 12+ |
| Database schemas | 6 |

---

## 🗂 Common Issues

**Services not registering with Eureka**
> Ensure the Discovery Server is fully started before launching other services. Check `eureka_url` env var is correct.

**Config Server can't pull from Git**
> Verify `gitUser`, `gitPass`, and `config_repo` env vars. Ensure your Git token has `repo` read permissions.

**Frontend CORS error**
> The API Gateway's `CorsConfig` allows all origins in development. If you see CORS errors, confirm the Angular dev server is on `http://localhost:4200` and the gateway is running.

**JWT token invalid after backend restart**
> JWT secrets are loaded from Config Server on startup. Restarting services doesn't invalidate existing tokens unless the `jwt.secret` changes in the config repo.

**MySQL connection refused**
> Ensure MySQL is running on port 3306 and all 6 databases exist before starting services.

---

<div align="center">

---

**HousingAid — Affordable Shelter Management System**

*Built with Spring Boot 3.2.5 · Angular 17 · Spring Cloud 2023.0.1*

By: Team Pandas
--- Srikaviya  -  Sharmila  -  Sneha  -  Sohaib  -  Logesh  -  Mayank  -  Pawan
Cognizant Technology Solution (PAT Batch 2026 Jan-May)

</div>
