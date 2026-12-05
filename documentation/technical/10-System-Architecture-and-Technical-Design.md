
# QueueWise – AI-Powered Smart Queue & Appointment Management System

## System Architecture and Technical Design

| Document Information | Details |
|---|---|
| Project Name | QueueWise – AI-Powered Smart Queue & Appointment Management System |
| Document ID | QW-TECH-001 |
| Document Type | System Architecture and Technical Design |
| Project Type | Cross-Platform Mobile Application and Web-Based Management System |
| Domain | Healthcare – Hospitals and Clinics |
| Category | Individual Portfolio Project |
| Prepared By | Parami Sandarenu Perera |
| Role | Business Analyst and Software Developer |
| Version | 1.0 |
| Status | Draft |
| Date Prepared | 05 December 2026 |

---

## 1. Introduction

### 1.1 Purpose

This document defines the proposed system architecture and technical design for QueueWise, an AI-powered smart queue and appointment management system designed for hospitals and clinics.

It describes the system's architecture, technology stack, application components, database structure, communication approach, security considerations, and proposed development structure.

The document serves as a technical reference during the development and integration of the QueueWise mobile application, web dashboards, backend services, and waiting-time estimation component.

### 1.2 System Overview

QueueWise is planned as a cross-platform healthcare queue and appointment management solution consisting of three primary user interfaces:

- **Patient Mobile Application:** Allows patients to register, explore healthcare facilities, book appointments, check in, receive digital queue tickets, track queue progress, and manage their appointments.
- **Staff Web Dashboard:** Allows healthcare staff to manage appointments, check in patients, monitor active queues, update queue statuses, and serve patients.
- **Admin Web Dashboard:** Allows administrators to manage facilities, departments, services, staff accounts, roles, appointments, queue activities, and system analytics.

The system will use Supabase for authentication, database management, access control, and real-time data capabilities.

A separate Python-based service will initially provide rule-based waiting-time estimation. Machine learning may be introduced as a future enhancement.

### 1.3 Architecture Design Principles

The proposed architecture follows these principles:

- Modular application design.
- Separation of frontend and backend responsibilities.
- Reusable components and services.
- Secure authentication and role-based authorization.
- Database-level access control.
- Reliable appointment and queue operations.
- Real-time updates where supported.
- Maintainable and scalable code structure.
- Use of free or free-tier development tools where practical.
- Clear separation between the initial implementation and future enhancements.

---

## 2. Proposed Technology Stack

The following technologies are proposed for implementation. Final versions and compatibility will be confirmed during the development setup.

| Layer | Technology | Purpose |
|---|---|---|
| Patient Mobile Application | React Native | Cross-platform mobile application |
| Mobile Development Framework | Expo | Mobile development and testing |
| Programming Language | TypeScript | Mobile application development |
| Staff Web Dashboard | React.js | Staff interface |
| Admin Web Dashboard | React.js | Administrator interface |
| Web Programming Language | TypeScript | Web application development |
| UI Styling | CSS / Tailwind CSS | Responsive interface styling |
| Backend Platform | Supabase | Backend services and database platform |
| Authentication | Supabase Auth | User authentication |
| Database | PostgreSQL | Relational data storage |
| Database Security | Supabase Row Level Security | Data access restrictions |
| Real-Time Communication | Supabase Realtime | Live queue and appointment updates |
| Estimation Service | Python | Waiting-time calculation |
| API Framework | FastAPI | Python estimation API |
| Future Machine Learning | Scikit-learn | Optional advanced prediction |
| API Testing | Postman | API testing |
| Code Editor | Visual Studio Code | Development environment |
| Version Control | Git | Source code version management |
| Source Code Hosting | GitHub | Repository hosting |
| UI/UX Design and Prototyping | Google Stitch | Interface design and prototyping |
| Project Management | Jira | Task and backlog management |
| Diagramming | Mermaid / Draw.io | Architecture and database diagrams |

**Technology selection note:** Supabase provides several backend capabilities, but application-specific business rules and privileged operations must still be implemented securely using appropriate database functions or trusted server-side logic.

---

## 3. System Architecture

### 3.1 High-Level Architecture

QueueWise will follow a modular client-server architecture.

The patient mobile application and the staff/admin web application will communicate with the Supabase platform using supported client SDKs and APIs.

The main backend operations will handle authorization-sensitive business processes, such as appointment booking, check-in validation, queue operations, and retrieval of the information required for waiting-time estimation.

The Python estimation service will operate separately from the main application backend.

### 3.2 Architecture Diagram

```mermaid
flowchart TB
    subgraph CLIENT["Client Applications"]
        PATIENT["Patient Mobile Application<br/>React Native + Expo"]
        STAFF["Staff Web Dashboard<br/>React + TypeScript"]
        ADMIN["Admin Web Dashboard<br/>React + TypeScript"]
    end

    subgraph BACKEND["Supabase Platform"]
        AUTH["Supabase Authentication"]
        DB[("PostgreSQL Database")]
        RLS["Row Level Security"]
        RT["Supabase Realtime"]
        OPS["Trusted Backend Operations<br/>Database Functions / Server-side Logic"]
    end

    subgraph ESTIMATION["Waiting-Time Estimation Service"]
        API["Python FastAPI"]
        BASELINE["Rule-Based Baseline Estimator"]
        ML["Future ML Enhancement<br/>Scikit-learn"]
    end

    PATIENT --> AUTH
    STAFF --> AUTH
    ADMIN --> AUTH

    PATIENT --> OPS
    STAFF --> OPS
    ADMIN --> OPS

    PATIENT -->|"Authorized data access"| DB
    STAFF -->|"Authorized data access"| DB
    ADMIN -->|"Authorized data access"| DB

    DB --- RLS
    OPS <--> DB
    DB <--> RT

    RT --> PATIENT
    RT --> STAFF
    RT --> ADMIN

    OPS -->|"Validated queue inputs"| API
    API --> BASELINE
    BASELINE -.->|"Future enhancement"| ML
    API -->|"Estimated waiting time"| OPS
```

**Architecture explanation:**

1. Patients use the mobile application to access appointment and queue services.
2. Staff use the staff dashboard to manage appointments and queue activities.
3. Administrators use the admin dashboard to manage system information and monitor operations.
4. Supabase Auth handles user authentication.
5. PostgreSQL stores application data.
6. Row Level Security restricts direct database access according to authenticated users and their authorized roles.
7. Supabase Realtime supports updates to subscribed application interfaces.
8. Trusted backend operations validate sensitive business processes.
9. The backend retrieves the required queue information and sends the minimum validated inputs to the FastAPI estimation service.
10. FastAPI calculates an approximate waiting-time estimate using the baseline algorithm.
11. The estimation service returns the result to the trusted backend, which provides the authorized result to the relevant application.

The estimation service will not receive unrestricted access to the application database.

### 3.3 Application Structure

The system will contain three user-facing application areas.

| Application | Primary Users | Main Responsibilities |
|---|---|---|
| Patient Mobile Application | Patients | Registration, appointments, check-in, queue tracking, notifications, profile management |
| Staff Web Dashboard | Healthcare Staff | Appointment handling, patient check-in, queue management, patient service |
| Admin Web Dashboard | Administrators | Facility management, department management, staff management, monitoring, analytics |

The Staff Web Dashboard and Admin Web Dashboard may be implemented as separate role-based sections within one React and TypeScript web application.

This approach allows shared components, authentication logic, and styling while keeping staff and administrator permissions separate.

---

## 4. Application Architecture

### 4.1 Patient Mobile Application

The patient application will follow a modular component-based structure.

Proposed modules include:

| Module | Responsibilities |
|---|---|
| Authentication | Registration, login, password recovery, logout |
| Home | Main dashboard and quick navigation |
| Facility Browsing | View healthcare facilities and details |
| Department and Service Browsing | Explore available departments and services |
| Appointment Management | View availability, book, view, and cancel appointments |
| Check-in | Validate appointment eligibility and check in |
| Digital Queue Ticket | Display the patient's queue ticket |
| Queue Tracking | Show queue status, position, and estimated waiting time |
| Notifications | Display appointment and queue notifications |
| Patient Profile | View and update profile information |
| Feedback | Submit feedback about the service |
| Settings | Manage application preferences |

### 4.2 Web Dashboard Architecture

The web application will contain separate role-based sections.

**Staff Dashboard modules**

- Staff authentication.
- Dashboard overview.
- Live queue management.
- Appointment management.
- Patient details.
- Patient check-in.
- Queue ticket management.
- Serve next patient.
- Department and service information.
- Notifications.
- Staff profile and settings.

**Admin Dashboard modules**

- Administrator authentication.
- Dashboard overview.
- Hospital and clinic management.
- Facility details.
- Department management.
- Service management.
- Staff account management.
- User roles and permissions.
- Appointment and queue monitoring.
- Analytics and reports.
- System settings.
- Administrator profile.

Access to each dashboard area will be controlled by authenticated user roles and assigned permissions.

### 4.3 Component-Based Design

The applications will use reusable components to improve consistency and maintainability.

Examples include:

- Navigation components.
- Header components.
- Sidebar components.
- Dashboard cards.
- Data tables.
- Search and filter controls.
- Forms and input fields.
- Confirmation dialogs.
- Status indicators.
- Notification components.
- Loading indicators.
- Error messages.

Shared interface components will follow the QueueWise design system.

---

## 5. Backend Architecture

### 5.1 Supabase Platform

Supabase will provide the primary backend infrastructure.

The proposed services include:

**Supabase Authentication**

- Patient registration and login.
- Staff authentication.
- Administrator authentication.
- Session management.
- Password recovery.

**PostgreSQL Database**

- Stores user profiles.
- Stores facility information.
- Stores departments and services.
- Stores appointment information.
- Stores queue tickets.
- Stores notifications and feedback.
- Stores staff assignments and counter information.

**Row Level Security**

RLS policies will restrict direct database access based on the authenticated user's identity, role, and authorized facility assignments.

Sensitive operations will additionally be validated through trusted backend operations.

**Supabase Realtime**

Realtime subscriptions will support updates to relevant application screens when queue or appointment records change.

### 5.2 Trusted Backend Operations

Certain operations require additional validation and must not rely exclusively on frontend logic.

Examples include:

- Confirming appointment availability.
- Preventing duplicate bookings.
- Validating appointment check-in.
- Creating queue tickets.
- Updating queue status.
- Calling the next eligible patient.
- Checking staff facility assignments.
- Managing administrator-only operations.
- Retrieving authorized queue information for waiting-time estimation.

These operations will be implemented using appropriate trusted server-side logic, such as secure database functions or server-side API operations.

The client applications must not be allowed to bypass these validations.

---

## 6. Waiting-Time Estimation Architecture

### 6.1 Overview

QueueWise will include a Python-based waiting-time estimation component.

The initial implementation will use a transparent rule-based calculation. Advanced machine learning will be considered as a later enhancement.

The purpose is to provide patients with an approximate indication of their expected waiting time.

### 6.2 Initial Estimation Method

The initial estimation approach will use:

- Number of eligible patients ahead in the queue.
- Average service duration.

The basic calculation will be:

**Estimated Waiting Time = Eligible Patients Ahead × Average Service Duration**

Example:

If there are four eligible patients ahead and the average service duration is ten minutes:

Estimated Waiting Time = 4 × 10 = 40 minutes.

This is a simplified baseline calculation. Actual waiting times may vary because of service delays, staff availability, queue changes, and other operational factors.

### 6.3 Estimation Service Architecture

The proposed architecture is:

1. The application requests waiting-time information through the main backend.
2. The main backend verifies the user's authentication and authorization.
3. The backend retrieves the necessary queue information from the database.
4. The backend sends the minimum validated inputs to the FastAPI service.
5. FastAPI calculates an approximate waiting-time estimate using the baseline algorithm.
6. FastAPI returns the estimate to the main backend.
7. The main backend returns the authorized result to the application.

The estimation service will process only the inputs required for calculation. It will not have unrestricted direct database access.

### 6.4 Proposed FastAPI Operations

The following API operations are proposed:

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/v1/estimates` | Calculate an approximate waiting-time estimate |
| GET | `/health` | Check estimation service availability |

These are proposed endpoints and will be finalized during implementation.

The estimation API should validate incoming data and return an appropriate response when required information is missing or invalid.

### 6.5 Future Machine Learning Enhancement

Machine learning may be introduced after the baseline estimator is implemented and tested.

Potential technologies:

- Python.
- Scikit-learn.
- Pandas.
- NumPy.

Potential input features may include:

- Number of patients waiting.
- Average service duration.
- Queue activity.
- Service type.
- Time-related operational patterns.

Synthetic demonstration data may be used to explore and evaluate the model.

Any machine learning results will be presented as experimental estimates. They must not be described as clinically validated or guaranteed to predict actual hospital waiting times.

---

## 7. Database Architecture

### 7.1 Database Management System

QueueWise will use PostgreSQL through Supabase.

The database will follow a relational structure with primary keys, foreign keys, appropriate constraints, and access policies.

### 7.2 Proposed Database Entities

| Entity | Purpose |
|---|---|
| USER_PROFILES | Stores common user profile information and roles |
| FACILITIES | Stores hospital and clinic information |
| DEPARTMENTS | Stores departments belonging to facilities |
| SERVICES | Stores services offered by departments |
| STAFF_ASSIGNMENTS | Stores staff roles and facility assignments |
| APPOINTMENT_SLOTS | Stores appointment availability and capacity |
| APPOINTMENTS | Stores patient appointment records |
| QUEUE_TICKETS | Stores digital queue ticket information |
| SERVICE_COUNTERS | Stores service counter information |
| NOTIFICATIONS | Stores in-app notifications |
| FEEDBACK | Stores patient feedback |

### 7.3 Proposed Entity Relationship Diagram

The following diagram represents the proposed logical database structure. The final physical database schema, column types, constraints, and policies will be confirmed during implementation.

```mermaid
erDiagram
    USER_PROFILES {
        uuid user_id PK
        string full_name
        string email
        string phone
        string user_role
        string account_status
        timestamp created_at
    }

    FACILITIES {
        uuid facility_id PK
        string facility_name
        string address
        string contact_number
    }

    DEPARTMENTS {
        uuid department_id PK
        uuid facility_id FK
        string department_name
    }

    SERVICES {
        uuid service_id PK
        uuid department_id FK
        string service_name
    }

    STAFF_ASSIGNMENTS {
        uuid assignment_id PK
        uuid user_id FK
        uuid facility_id FK
        uuid department_id FK
        string staff_role
        string assignment_status
    }

    APPOINTMENT_SLOTS {
        uuid slot_id PK
        uuid facility_id FK
        uuid department_id FK
        uuid service_id FK
        date appointment_date
        time start_time
        time end_time
        int capacity
        string slot_status
    }

    APPOINTMENTS {
        uuid appointment_id PK
        uuid patient_id FK
        uuid slot_id FK
        string appointment_status
        timestamp created_at
    }

    QUEUE_TICKETS {
        uuid ticket_id PK
        uuid appointment_id FK
        string queue_number
        string ticket_status
        timestamp check_in_time
        timestamp called_at
        timestamp completed_at
        uuid served_by FK
    }

    SERVICE_COUNTERS {
        uuid counter_id PK
        uuid facility_id FK
        uuid department_id FK
        string counter_name
        string counter_status
    }

    NOTIFICATIONS {
        uuid notification_id PK
        uuid user_id FK
        string notification_type
        string message
        boolean is_read
        timestamp created_at
    }

    FEEDBACK {
        uuid feedback_id PK
        uuid user_id FK
        uuid appointment_id FK
        string feedback_message
        int rating
        timestamp submitted_at
    }

    USER_PROFILES ||--o{ STAFF_ASSIGNMENTS : has
    FACILITIES ||--o{ DEPARTMENTS : contains
    FACILITIES ||--o{ STAFF_ASSIGNMENTS : assigns
    DEPARTMENTS o|--o{ STAFF_ASSIGNMENTS : includes
    DEPARTMENTS ||--o{ SERVICES : offers
    FACILITIES ||--o{ APPOINTMENT_SLOTS : provides
    DEPARTMENTS ||--o{ APPOINTMENT_SLOTS : schedules
    SERVICES ||--o{ APPOINTMENT_SLOTS : supports
    USER_PROFILES ||--o{ APPOINTMENTS : books
    APPOINTMENT_SLOTS ||--o{ APPOINTMENTS : receives
    APPOINTMENTS ||--o| QUEUE_TICKETS : generates
    STAFF_ASSIGNMENTS o|--o{ QUEUE_TICKETS : serves
    FACILITIES ||--o{ SERVICE_COUNTERS : operates
    DEPARTMENTS o|--o{ SERVICE_COUNTERS : contains
    USER_PROFILES ||--o{ NOTIFICATIONS : receives
    USER_PROFILES ||--o{ FEEDBACK : submits
    APPOINTMENTS o|--o{ FEEDBACK : receives
```

### 7.4 Database Design Considerations

The following rules will be considered during implementation:

- Each user profile will be associated with an authenticated Supabase user.
- A facility may contain multiple departments.
- A department may offer multiple services.
- Staff members may have assignments to authorized facilities and departments.
- Appointment slots will define the available booking capacity.
- Appointments will be associated with patients and appointment slots.
- A valid appointment may generate one queue ticket after successful check-in.
- Queue tickets will be associated with the relevant appointment.
- Notifications will be associated with their intended users.
- Feedback may be associated with a completed appointment.

### 7.5 Data Integrity

Database constraints and trusted operations will be used to maintain data integrity.

Examples:

- Primary key constraints.
- Foreign key constraints.
- Unique constraints where appropriate.
- Required field validation.
- Appointment capacity validation.
- Prevention of duplicate queue tickets.
- Valid queue status transitions.
- Appropriate transaction handling for appointment booking.

Appointment availability must be checked and reserved through an atomic database operation or trusted backend process. Client-side validation alone is insufficient to prevent two users from booking the same remaining slot.

The final constraints will depend on the appointment capacity and booking rules.

---

## 8. Appointment and Queue Management Design

### 8.1 Appointment Workflow

The proposed appointment workflow is:

```mermaid
flowchart TD
    A["Patient Opens Application"] --> B["Select Facility"]
    B --> C["Select Department and Service"]
    C --> D["View Available Appointment Slots"]
    D --> E["Select Appointment Slot"]
    E --> F["Submit Booking Request"]
    F --> G{"Slot Available?"}
    G -->|Yes| H["Confirm Appointment"]
    G -->|No| I["Display Availability Message"]
    I --> D
    H --> J["Display Appointment Confirmation"]
    J --> K["Patient Visits Facility"]
    K --> L["Validate Appointment"]
    L --> M{"Eligible for Check-in?"}
    M -->|Yes| N["Create Queue Ticket"]
    M -->|No| O["Display Check-in Restriction"]
    N --> P["Display Digital Queue Ticket"]
```

### 8.2 Appointment Statuses

Proposed appointment statuses:

| Status | Description |
|---|---|
| Pending | Appointment request is awaiting confirmation |
| Confirmed | Appointment has been confirmed |
| Cancelled | Appointment has been cancelled |
| Completed | Appointment service has been completed |

The final status transitions will be implemented according to the approved business rules.

### 8.3 Queue Management Workflow

```mermaid
flowchart TD
    A["Patient Checks In"] --> B["Validate Appointment"]
    B --> C{"Valid Check-in?"}
    C -->|No| D["Reject Check-in"]
    C -->|Yes| E["Generate Queue Ticket"]
    E --> F["Add Patient to Active Queue"]
    F --> G["Display Queue Status"]
    G --> H["Staff Calls Next Eligible Patient"]
    H --> I["Update Ticket to Called"]
    I --> J["Patient Moves to Service"]
    J --> K["Update Ticket to In Service"]
    K --> L["Complete Service"]
    L --> M["Update Ticket to Completed"]
    M --> N["Refresh Queue Information"]
```

### 8.4 Queue Ticket Statuses

Proposed queue ticket statuses:

| Status | Description |
|---|---|
| Waiting | Patient is waiting in the queue |
| Called | Patient has been called by staff |
| In Service | Patient is currently receiving the service |
| Completed | Service has been completed |
| Cancelled | Queue ticket has been cancelled |
| Skipped | Patient was skipped according to queue rules |

Queue status transitions will be validated by trusted backend operations.

### 8.5 Queue Position and Waiting-Time Updates

The system will display relevant queue information, such as:

- Queue number.
- Current queue status.
- Number of eligible patients ahead.
- Approximate waiting time.
- Relevant queue updates.

Queue position and waiting-time estimates will be recalculated using the latest available queue information.

The displayed estimate is approximate and may change when the queue changes.

---

## 9. Authentication and Authorization Design

### 9.1 Authentication

Supabase Auth will be used to manage user authentication.

The system will support separate access experiences for:

- Patients.
- Healthcare staff.
- Administrators.

Authenticated users will be associated with their corresponding user profiles.

### 9.2 Role-Based Access Control

The proposed user roles are:

| Role | Access |
|---|---|
| Patient | Own profile, appointments, queue tickets, notifications, and feedback |
| Staff | Authorized facility and department operations |
| Administrator | Authorized administrative and management operations |

### 9.3 Authorization Rules

- Patients must only access their own personal records.
- Staff members must only access records permitted by their facility and department assignments.
- Administrators must have access only to the administrative operations assigned to their role.
- Users must not be able to change their own role or grant themselves additional permissions.
- Privileged role changes must be performed through trusted administrator-controlled operations.
- Authorization must be enforced on the backend and through database security policies, not only by hiding frontend screens.

---

## 10. Security Design

Security will be considered throughout development.

### 10.1 Authentication Security

- Use Supabase Auth for authentication.
- Protect authenticated application routes.
- Manage sessions securely.
- Provide password recovery.
- Prevent unauthorized access to protected features.

### 10.2 Database Security

- Enable Row Level Security on tables containing user or operational data.
- Define policies according to user roles and assignments.
- Restrict patient access to their own records.
- Restrict staff access to authorized facilities and departments.
- Restrict administrative operations to authorized administrators.

### 10.3 API and Secret Management

- Use HTTPS for deployed communication.
- Keep private credentials in environment variables or an appropriate secrets-management facility.
- Never expose Supabase service-role credentials in mobile or browser applications.
- Never expose private FastAPI credentials or other server secrets in frontend code.
- A Supabase publishable/anonymous client key may be used in the client application when database access is correctly protected by RLS.
- Validate and authorize sensitive requests on the trusted backend.

### 10.4 Data Privacy

- Use synthetic demonstration data during development and testing.
- Do not collect or store real patient information for this portfolio project.
- Avoid exposing unnecessary personal information in application responses.
- Apply appropriate access restrictions to all user-related records.

### 10.5 Security Limitations

QueueWise is a portfolio development project. Its security design is intended to demonstrate appropriate application development practices.

It must not be represented as a certified or production-ready healthcare information system.

---

## 11. Notification Architecture

### 11.1 Notification Types

The initial notification functionality will prioritize in-app notifications.

Proposed notification events include:

- Appointment confirmation.
- Appointment cancellation.
- Check-in confirmation.
- Queue status changes.
- Patient called for service.
- Relevant appointment reminders.

### 11.2 Notification Processing

Notifications will be associated with the relevant user and stored in the PostgreSQL database.

The application will retrieve and display notifications for the authenticated user.

Supabase Realtime may be used to update notification interfaces when new notification records are created.

### 11.3 Future Enhancement

Push notifications may be considered as a future enhancement, depending on implementation requirements and available services.

---

## 12. User Interface and Design Architecture

### 12.1 Design Approach

The QueueWise interface will follow the approved **Arctic Intelligence Design System**.

The design direction combines a premium dark interface with a modern data-dashboard appearance.

The interface will prioritize:

- Clear navigation.
- Consistent spacing.
- Readable typography.
- Accessible contrast.
- Reusable components.
- Responsive layouts.
- Clear status indicators.
- Consistent interaction patterns.

### 12.2 Color Palette

| Color | Hex Code | Usage |
|---|---|---|
| Obsidian | `#080B16` | Main background |
| Midnight Indigo | `#11182B` | Secondary background |
| Royal Indigo | `#263B78` | Selected elements and emphasis |
| Arctic Cyan | `#42D9E8` | Primary highlights |
| Sapphire | `#477BFA` | Primary actions |
| Ice Platinum | `#E9F0FA` | Main text |
| Mint | `#40D6A0` | Success indicators |
| Soft Violet | `#A99AFF` | Secondary highlights |

### 12.3 Typography

| Font | Usage |
|---|---|
| Plus Jakarta Sans | Headings |
| Inter | Body text and interface elements |

### 12.4 UI/UX Design Tool

Google Stitch will be used as the primary UI/UX design and prototyping tool.

The design exports will serve as visual references during implementation.

Exported HTML, CSS, and JavaScript prototype files will be treated as design references, not automatically as the production source code of the React Native mobile application or React web dashboard.

---

## 13. Real-Time Communication Design

Supabase Realtime will be considered for features that require timely updates.

Potential real-time features include:

- Queue status updates.
- Queue position changes.
- Appointment status changes.
- Staff queue monitoring.
- In-app notification updates.

The applications will subscribe only to the relevant data and events permitted for the authenticated user.

Realtime subscriptions will complement, rather than replace, backend authorization and database validation.

The system will also handle temporary connection failures and refresh relevant data when a connection is restored.

---

## 14. Error Handling and Validation

The applications will include validation and error-handling mechanisms.

### 14.1 Frontend Validation

Examples:

- Required field validation.
- Email format validation.
- Password input validation.
- Invalid form submission handling.
- Appointment selection validation.
- Clear error messages.

### 14.2 Backend Validation

Examples:

- Authentication checks.
- User authorization checks.
- Appointment availability validation.
- Appointment capacity validation.
- Duplicate booking prevention.
- Check-in eligibility validation.
- Queue status transition validation.
- Input validation for waiting-time estimation.

### 14.3 Error Handling

The system should provide clear messages for:

- Invalid login details.
- Network failures.
- Unavailable appointment slots.
- Unauthorized operations.
- Invalid check-in attempts.
- Failed queue operations.
- Estimation service unavailability.

If waiting-time estimation is unavailable, the application should communicate that the estimate cannot currently be provided rather than displaying an invented value.

---

## 15. Testing Strategy

Testing will be carried out throughout development.

| Testing Type | Purpose |
|---|---|
| Unit Testing | Test individual functions and components |
| Integration Testing | Verify interactions between application modules and services |
| API Testing | Validate API requests and responses |
| Database Testing | Check relationships, constraints, and data integrity |
| Authentication Testing | Verify login and access restrictions |
| Authorization Testing | Verify role-based permissions |
| Functional Testing | Verify required system features |
| UI Testing | Check interface consistency and responsiveness |
| Cross-Platform Testing | Check mobile application behaviour on supported platforms |
| User Acceptance-Style Testing | Evaluate workflows against documented acceptance criteria |

Testing will use synthetic demonstration data.

Test cases and results will be recorded in the project's test documentation.

---

## 16. Deployment and Hosting Considerations

The following services and approaches may be considered:

| Component | Proposed Approach |
|---|---|
| Mobile Application | Expo development and testing; later build for supported mobile platforms |
| Web Dashboards | Suitable static or web application hosting |
| Database and Authentication | Supabase |
| Estimation API | Suitable Python API hosting |
| Source Code | GitHub |

Free tiers may be used where available.

However, free-tier quotas, service availability, storage limits, and deployment restrictions may change. The final hosting choices will depend on the project's requirements and available free-tier resources.

---

## 17. Proposed Repository Structure

The following structure represents the intended organization of the QueueWise project.

```text
QueueWise/
│
├── documentation/
│   │
│   ├── business-analysis/
│   │   ├── 01-Project-Brief.md
│   │   ├── 02-Stakeholder-Analysis.md
│   │   ├── 03-Business-Requirements-Document.md
│   │   ├── 04-Business-Process-Analysis.md
│   │   ├── 05-Software-Requirements-Specification.md
│   │   ├── 06-User-Stories-and-Acceptance-Criteria.md
│   │   ├── 07-Use-Case-Specifications.md
│   │   └── 08-Requirements-Traceability-Matrix.md
│   │
│   ├── testing/
│   │   └── 09-Test-Plan-and-Test-Cases.md
│   │
│   └── technical/
│       ├── 10-System-Architecture-and-Technical-Design.md
│       └── 11-UI-UX-Design-and-Prototyping-Specification.md
│
├── mobile/
│   └── Patient mobile application source code
│
├── staff-dashboard/
│   └── Staff and admin web application source code
│
├── backend/
│   └── Trusted backend operations and integrations
│
├── ai-engine/
│   └── Python waiting-time estimation service
│
├── design-exports/
│   ├── patient-mobile/
│   ├── staff-dashboard/
│   └── admin-dashboard/
│
├── screenshots/
│   ├── mobile-app/
│   ├── staff-dashboard/
│   ├── admin-dashboard/
│   └── diagrams/
│
├── README.md
└── .gitignore
```

**Repository structure notes:**

- The `mobile/` directory will contain the patient mobile application source code.
- The `staff-dashboard/` directory may contain both staff and administrator role-based web interfaces.
- The `backend/` directory will contain trusted backend operations and integrations.
- The `ai-engine/` directory will contain the Python waiting-time estimation service.
- The `design-exports/` directory will store Google Stitch exports for reference.
- The `screenshots/` directory will store project interface and diagram images.
- Documentation will remain separate from application source code.

The repository structure may be adjusted during implementation when the final application setup is established.

---

## 18. Development and Implementation Approach

Development will follow an iterative approach.

The proposed implementation sequence is:

| Phase | Main Activities |
|---|---|
| 1. Project Setup | Prepare development environments, repository, and project configuration |
| 2. Database and Backend Foundation | Configure Supabase, database tables, authentication, and security policies |
| 3. Patient Application Core | Implement registration, login, facility browsing, and appointment workflows |
| 4. Staff Dashboard | Implement appointment handling, check-in, and queue management |
| 5. Queue Management Integration | Connect patient and staff workflows through shared backend data |
| 6. Waiting-Time Estimation | Implement the Python FastAPI baseline estimation service |
| 7. Admin Dashboard | Implement facility, department, service, staff, role, and monitoring features |
| 8. Real-Time and Notifications | Integrate relevant real-time updates and in-app notifications |
| 9. Testing and Refinement | Test application workflows, permissions, integrations, and responsive interfaces |
| 10. Deployment and Documentation | Prepare deployment, screenshots, GitHub documentation, and project presentation |

The sequence may be refined as implementation progresses, while preserving the agreed functional requirements.

---

## 19. Technical Constraints and Limitations

The following constraints and limitations are recognized:

- The project is developed as an individual portfolio project.
- Development will prioritize free tools and available free-tier services.
- Synthetic data will be used instead of real hospital or patient records.
- The system will not initially integrate with existing hospital information systems.
- Waiting-time estimates are approximate and cannot guarantee actual waiting times.
- The initial estimation component will use a rule-based calculation.
- Advanced machine learning is a future enhancement.
- Push notifications may be considered after the initial in-app notification functionality.
- Free hosting and backend services may impose usage restrictions.
- The project is not intended for clinical decision-making, diagnosis, treatment, or emergency triage.
- The system is a portfolio project and is not represented as a production-ready healthcare platform.

---

## 20. Future Enhancements

Potential future improvements include:

- Advanced machine-learning-based waiting-time estimation.
- More detailed queue analytics.
- Push notification support.
- Additional reporting and dashboard visualizations.
- Enhanced facility-level configuration.
- Improved accessibility.
- Additional languages.
- Integration with external healthcare systems, subject to appropriate authorization and requirements.

These enhancements will be considered separately from the initial implementation scope.

---

## 21. Conclusion

This document defines the proposed system architecture and technical design for QueueWise.

The architecture separates the patient mobile application, staff and administrator web interfaces, backend operations, database services, and waiting-time estimation component.

Supabase will provide the primary authentication, database, access-control, and real-time capabilities, while Python FastAPI will support the initial rule-based waiting-time estimation functionality.

The proposed design provides a structured foundation for implementing the documented business and functional requirements while allowing future improvements.

---

## Document Control

| Field | Details |
|---|---|
| Document ID | QW-TECH-001 |
| Version | 1.0 |
| Status | Draft |
