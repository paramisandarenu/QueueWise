
# QueueWise – System Architecture and Technical Design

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

This document describes the proposed system architecture and technical design of QueueWise.

It explains how the patient mobile application, staff dashboard, administrator dashboard, backend services, database, realtime communication, and waiting-time estimation component will work together.

The document also defines the proposed technology stack, application architecture, database structure, API communication, security considerations, development approach, and deployment considerations.

It will serve as a technical reference during the development and implementation of QueueWise.

### 1.2 Project Overview

QueueWise is an AI-powered smart queue and appointment management system designed for hospitals and clinics.

The system will provide a cross-platform mobile application through which patients can browse healthcare facilities, manage appointments, check in, receive digital queue tickets, and monitor their queue progress.

It will also provide separate staff and administrator dashboard interfaces for managing appointments, patient check-ins, queue activities, healthcare facilities, services, staff accounts, and operational information.

A Python-based waiting-time estimation component will calculate approximate waiting times using available queue information.

The system will initially use a baseline estimation algorithm. Advanced machine-learning functionality may be introduced as a later enhancement.

### 1.3 System Objectives

The main technical objectives are:

- Develop a cross-platform patient mobile application for Android and iOS.
- Develop a web-based staff dashboard.
- Develop a web-based administrator dashboard.
- Implement secure user registration and authentication.
- Support patient profile management.
- Allow patients to browse facilities, departments, and services.
- Support appointment booking and management.
- Implement appointment cancellation.
- Support appointment eligibility validation and patient check-in.
- Generate digital queue tickets.
- Display queue positions and ticket statuses.
- Calculate approximate waiting-time estimates.
- Support realtime queue information updates.
- Provide relevant notifications.
- Allow staff to manage appointments and queue activities.
- Allow administrators to manage facilities, departments, services, and staff accounts.
- Provide operational analytics and reports.
- Maintain a modular, secure, and maintainable application architecture.

---

## 2. System Architecture Overview

### 2.1 Architecture Description

QueueWise will use a client-server architecture with shared backend services and a centralised PostgreSQL database.

The system will contain three main client applications:

1. Patient Mobile Application.
2. Staff Web Dashboard.
3. Administrator Web Dashboard.

The applications will communicate with shared backend services.

Supabase will provide the main backend platform, including authentication, PostgreSQL database services, and realtime communication.

A separate Python FastAPI service will provide waiting-time estimation functionality.

The system will use appropriate authentication and authorisation mechanisms to restrict access to protected information and operations.

### 2.2 High-Level Architecture Diagram

```mermaid
flowchart TB
    subgraph CLIENTS["QueueWise Client Applications"]
        PATIENT["Patient Mobile App<br/>React Native + Expo<br/>TypeScript"]
        STAFF["Staff Web Dashboard<br/>React + TypeScript"]
        ADMIN["Admin Web Dashboard<br/>React + TypeScript"]
    end

    subgraph BACKEND["Backend Services"]
        AUTH["Supabase Authentication"]
        API["Supabase Database API<br/>and Backend Operations"]
        RT["Supabase Realtime"]
        STORAGE["Supabase Storage"]
        FASTAPI["Python FastAPI<br/>Waiting-Time API"]
    end

    subgraph DATA["Database Layer"]
        DB[("Supabase PostgreSQL")]
    end

    subgraph AI["Waiting-Time Estimation"]
        BASELINE["Python Baseline<br/>Estimation Algorithm"]
        ML["Advanced ML Model<br/>Later Enhancement"]
    end

    PATIENT --> AUTH
    STAFF --> AUTH
    ADMIN --> AUTH

    PATIENT --> API
    STAFF --> API
    ADMIN --> API

    API <--> DB
    API <--> STORAGE
    API <--> RT

    API --> FASTAPI
    FASTAPI --> BASELINE
    BASELINE -.-> ML

    RT --> PATIENT
    RT --> STAFF
    RT --> ADMIN
```

### 2.3 Main System Components

| Component | Description |
|---|---|
| Patient Mobile Application | Provides registration, login, facility browsing, appointment booking, check-in, digital tickets, queue tracking, notifications, and profile management. |
| Staff Web Dashboard | Provides appointment management, patient check-in, live queue management, ticket management, and staff-related functions. |
| Administrator Web Dashboard | Provides facility, department, service, staff account, role, system settings, and analytics management. |
| Supabase Authentication | Handles user authentication and session management. |
| Supabase Backend Services | Supports database operations and communication between client applications and stored information. |
| PostgreSQL Database | Stores user, facility, appointment, queue, notification, and related information. |
| Supabase Realtime | Supports relevant live updates across connected applications. |
| Supabase Storage | Provides storage for supported application files and uploaded assets when required. |
| Python FastAPI Service | Exposes the waiting-time estimation component through an API. |
| Baseline Estimation Algorithm | Calculates approximate waiting times using available queue-related information. |
| Advanced ML Model | Provides an optional future enhancement for machine-learning-based waiting-time estimation. |

---

## 3. Client Application Architecture

### 3.1 Patient Mobile Application

The patient application will be developed using React Native, Expo, and TypeScript.

It will support Android and iOS platforms.

The application will provide the following functionalities:

- Splash screen.
- Patient registration.
- Patient login and logout.
- Password recovery.
- Patient home screen.
- Patient profile management.
- Healthcare facility browsing.
- Facility details viewing.
- Department and service browsing.
- Appointment slot viewing.
- Appointment booking.
- Appointment confirmation.
- Appointment history.
- Appointment details.
- Appointment cancellation.
- Patient check-in.
- Digital queue ticket viewing.
- Live queue tracking.
- Approximate waiting-time viewing.
- Notifications.
- Feedback submission.
- Application settings.

The mobile application will communicate with backend services through supported Supabase client interfaces and the custom waiting-time API where required.

### 3.2 Staff Web Dashboard

The staff dashboard will be developed using React and TypeScript.

It will provide authorised healthcare staff members with access to operational queue and appointment management functions.

The main functionalities will include:

- Staff login and logout.
- Staff dashboard overview.
- Live queue management.
- Appointment management.
- Patient information viewing according to permissions.
- Patient check-in management.
- Queue ticket management.
- Serving the next eligible patient.
- Department and service information viewing.
- Notifications.
- Staff profile management.
- Staff settings.

Staff members will only be able to perform operations permitted by their assigned roles and facility permissions.

### 3.3 Administrator Web Dashboard

The administrator dashboard will be developed using React and TypeScript.

It will provide authorised administrators with access to administrative and management functions.

The main functionalities will include:

- Administrator login and logout.
- Administrative dashboard overview.
- Hospital and clinic management.
- Facility details management.
- Department management.
- Service management.
- Staff account management.
- User role and permission management.
- Appointment and queue monitoring.
- Analytics and reports.
- System settings.
- Administrator profile management.

Administrative functions will be protected through authentication and role-based authorisation.

### 3.4 Client-Side Architecture

The client applications will follow a modular structure.

The main client-side layers will include:

| Layer | Responsibility |
|---|---|
| Presentation Layer | Displays screens, forms, navigation, and reusable user interface components. |
| Application Layer | Manages screen behaviour, workflows, and application logic. |
| Service Layer | Handles communication with backend services and APIs. |
| Data Layer | Manages application data and responses received from backend services. |
| Validation Layer | Performs appropriate client-side input and form validation. |

Client-side validation will improve the user experience. Important business rules and security validations will also be enforced by trusted backend services.

---

## 4. Backend Architecture

### 4.1 Backend Overview

QueueWise will use Supabase as the main backend platform.

Supabase will provide:

- Authentication services.
- PostgreSQL database.
- Database API access.
- Realtime communication.
- Storage services where required.
- Row Level Security for database access control.

A separate Python FastAPI service will support the waiting-time estimation functionality.

The main backend will retrieve and validate relevant queue information before sending the necessary inputs to the estimation service.

The FastAPI service will process the received information and return an approximate waiting-time estimate or an appropriate error response.

### 4.2 Backend Responsibilities

The backend services will be responsible for:

- Processing application requests.
- Managing authentication and user sessions.
- Enforcing access permissions.
- Managing patient profile information.
- Retrieving healthcare facilities and departments.
- Managing services and appointment availability.
- Validating appointment requests.
- Processing appointment cancellations.
- Managing patient check-ins.
- Creating queue entries and digital tickets.
- Managing queue ticket statuses.
- Supporting waiting-time estimation requests.
- Providing operational information.
- Supporting notification operations.
- Managing administrative operations.
- Enforcing important business rules.
- Handling errors and unsuccessful operations.

### 4.3 Backend Technology

| Technology | Purpose |
|---|---|
| Supabase | Main backend platform. |
| PostgreSQL | Relational database management. |
| Supabase Authentication | User authentication and session management. |
| Supabase Realtime | Live information updates. |
| Supabase Row Level Security | Database-level access restrictions. |
| Python | Waiting-time estimation component. |
| FastAPI | API interface for the Python estimation component. |
| Pandas | Optional data preparation for later estimation experiments. |
| Scikit-learn | Later machine-learning model development and evaluation. |

The initial implementation will include the Python baseline estimation algorithm and its FastAPI integration.

Advanced machine-learning functionality will be considered after the baseline component is implemented and tested.

---

## 5. Database Architecture

### 5.1 Database Overview

QueueWise will use PostgreSQL as its relational database management system.

Supabase will provide the hosted PostgreSQL database and related database services.

The database will store information required by the patient mobile application, staff dashboard, administrator dashboard, and backend services.

The database structure will maintain appropriate relationships between users, facilities, departments, services, appointments, queue tickets, and other system records.

### 5.2 Proposed Database Entities

| Entity | Purpose |
|---|---|
| User Profiles | Stores application user information and account details. |
| Facilities | Stores hospital and clinic information. |
| Departments | Stores departments associated with healthcare facilities. |
| Services | Stores services offered by departments. |
| Staff Assignments | Stores staff roles and facility assignments. |
| Appointments | Stores patient appointment records and selected appointment information. |
| Queue Tickets | Stores digital ticket information and queue status. |
| Notifications | Stores notification records for users. |
| Feedback | Stores patient feedback related to appointments. |

Additional implementation tables, such as appointment availability schedules, service counters, and detailed audit records, may be introduced when required by the final implementation.

### 5.3 Proposed Entity Relationship Diagram

The following diagram represents the proposed logical database structure.

The physical database schema, constraints, indexes, and detailed relationships will be finalised during implementation.

```mermaid
erDiagram
    USER_PROFILES {
        uuid user_id PK
        string full_name
        string email
        string phone
        string user_role
        string account_status
        datetime created_at
    }

    FACILITIES {
        uuid facility_id PK
        string facility_name
        string facility_type
        string address
        string contact_number
        string status
    }

    DEPARTMENTS {
        uuid department_id PK
        uuid facility_id FK
        string department_name
        string description
        string status
    }

    SERVICES {
        uuid service_id PK
        uuid department_id FK
        string service_name
        int average_service_duration
        string status
    }

    STAFF_ASSIGNMENTS {
        uuid assignment_id PK
        uuid user_id FK
        uuid facility_id FK
        string staff_role
        string status
    }

    APPOINTMENTS {
        uuid appointment_id PK
        uuid patient_id FK
        uuid facility_id FK
        uuid service_id FK
        date appointment_date
        time appointment_time
        string appointment_status
        datetime created_at
    }

    QUEUE_TICKETS {
        uuid ticket_id PK
        uuid appointment_id FK
        uuid patient_id FK
        uuid facility_id FK
        uuid served_by FK
        int queue_number
        string queue_status
        int estimated_wait_minutes
        datetime check_in_time
        datetime served_at
    }

    NOTIFICATIONS {
        uuid notification_id PK
        uuid user_id FK
        string title
        string message
        string notification_type
        boolean is_read
        datetime created_at
    }

    FEEDBACK {
        uuid feedback_id PK
        uuid patient_id FK
        uuid appointment_id FK
        int rating
        string comments
        datetime created_at
    }

    USER_PROFILES ||--o{ APPOINTMENTS : books
    USER_PROFILES ||--o{ STAFF_ASSIGNMENTS : assigned
    FACILITIES ||--o{ DEPARTMENTS : contains
    DEPARTMENTS ||--o{ SERVICES : offers
    FACILITIES ||--o{ APPOINTMENTS : receives
    SERVICES ||--o{ APPOINTMENTS : selected_for
    APPOINTMENTS ||--o| QUEUE_TICKETS : generates
    USER_PROFILES ||--o{ QUEUE_TICKETS : owns
    FACILITIES ||--o{ QUEUE_TICKETS : manages
    STAFF_ASSIGNMENTS ||--o{ QUEUE_TICKETS : serves
    USER_PROFILES ||--o{ NOTIFICATIONS : receives
    USER_PROFILES ||--o{ FEEDBACK : submits
    APPOINTMENTS ||--o| FEEDBACK : receives
```

### 5.4 Database Design Considerations

The database design will follow these principles:

- Use unique identifiers for database records.
- Establish appropriate primary key and foreign key relationships.
- Maintain data consistency through database constraints.
- Use suitable data types for stored information.
- Avoid unnecessary duplication of data.
- Restrict access to sensitive information.
- Use timestamps where record creation and updates need to be tracked.
- Apply suitable indexes to frequently queried fields where necessary.
- Validate important data changes through trusted backend operations.
- Use appropriate deletion and update rules to preserve data integrity.

The user profile records will be associated with authenticated Supabase users.

Application roles and staff permissions will be managed through trusted role information and appropriate access policies.

---

## 6. Authentication and Authorisation Design

### 6.1 Authentication

Supabase Authentication will be used to manage user authentication.

The system will support:

- Patient registration.
- Patient login.
- Staff login.
- Administrator login.
- Credential validation.
- Session management.
- User logout.
- Password recovery.

Authenticated sessions will be required before users can access protected application functions.

### 6.2 User Roles

The proposed user roles are:

| Role | Main Access |
|---|---|
| Patient | Patient mobile application functionality and permitted personal information. |
| Staff | Appointment, patient check-in, and queue management functions according to assigned permissions. |
| Administrator | Authorised administrative and system management functions. |

### 6.3 Authorisation

Role-based access control will be applied to protect application functionality and data.

Patients will only be able to access their own permitted records.

Staff members will only be able to access information and operations permitted by their assigned roles and facility assignments.

Administrators will have access to authorised administrative functions.

Role information used for security decisions must be stored and managed in trusted server-controlled locations. Client applications must not be allowed to grant themselves elevated permissions.

Supabase Row Level Security policies will be used to enforce database-level access restrictions.

---

## 7. Appointment and Queue Management Design

### 7.1 Appointment Management

The appointment management component will allow patients to view available appointment times and submit appointment requests.

The backend will validate appointment requests before accepting them.

Validation may include:

- Authenticated patient identity.
- Selected healthcare facility.
- Selected department or service.
- Appointment date and time.
- Appointment availability.
- Existing conflicting appointments.
- Applicable appointment booking rules.

The proposed appointment workflow is:

```mermaid
flowchart TD
    A[Patient Opens Mobile Application] --> B[Select Facility]
    B --> C[Select Department or Service]
    C --> D[View Available Appointment Slots]
    D --> E[Select Appointment Slot]
    E --> F[Submit Appointment Request]
    F --> G{Slot Available?}
    G -->|Yes| H[Save Appointment]
    H --> I[Display Confirmation]
    G -->|No| J[Display Availability Message]
    J --> D
```

Proposed appointment status values include:

- Pending
- Confirmed
- Cancelled
- Completed

The final status workflow will follow the documented business rules.

### 7.2 Patient Check-In

Patients with eligible appointments will be able to complete the check-in process.

The backend will validate the appointment before allowing the patient to enter the queue.

Check-in validation will consider:

- Appointment existence.
- Appointment ownership.
- Appointment status.
- Appointment date.
- Applicable check-in time rules.
- Whether the patient has already checked in.

A successful check-in will create the appropriate queue entry and digital ticket.

### 7.3 Digital Queue Ticket

After successful check-in, the system will generate a unique digital queue ticket.

The ticket will contain relevant information such as:

- Ticket number.
- Healthcare facility.
- Department or service.
- Queue status.
- Queue position, when available.
- Approximate waiting time, when available.

### 7.4 Queue Management

Authorised staff members will be able to:

- View active queue entries.
- Monitor queue information.
- Update permitted ticket statuses.
- Call the next eligible patient.
- Mark a patient as in service.
- Complete a service.
- Manage skipped or cancelled tickets where permitted.

Proposed queue ticket statuses include:

- Waiting
- Called
- In Service
- Completed
- Cancelled
- Skipped

The backend will validate queue status changes to prevent invalid workflow transitions.

Queue operations that affect multiple records will use suitable database transactions or server-side operations to maintain consistency and reduce duplicate processing.

---

## 8. Waiting-Time Estimation Architecture

### 8.1 Overview

QueueWise will include a Python-based waiting-time estimation component.

It will process available queue-related information and return approximate waiting-time estimates for display in the patient mobile application.

The initial implementation will use an explainable baseline estimation method.

The Python component will be exposed through a FastAPI service so the main backend can send estimation requests and receive results.

Advanced machine-learning techniques may be developed and evaluated after the baseline component is implemented and tested.

### 8.2 Required Information

The estimation component may use available information such as:

- Number of eligible patients ahead in the queue.
- Number of active service counters, where supported.
- Average service duration.
- Current queue status.
- Current service activity.
- Relevant historical queue information, where available.

The component will validate required inputs before calculating an estimate.

If required information is missing or invalid, it will return an appropriate unavailable or error response instead of an unsupported estimate.

### 8.3 Initial Baseline Estimation Approach

The initial Python implementation will use a simple and explainable calculation.

**Estimated Waiting Time = Number of Eligible Patients Ahead × Average Service Duration**

Example:

- Eligible patients ahead: 4
- Assumed average service duration: 10 minutes
- Estimated waiting time: 40 minutes

Where multiple service counters or additional queue information are available, the calculation may be refined to account for those inputs.

The exact calculation rules will be implemented and tested consistently with the available data.

The estimate is approximate and is not a guaranteed service time.

Actual waiting times may differ because of changes in service duration, queue activity, staff availability, and other operational conditions.

### 8.4 Prediction API and Estimation Workflow

The Python estimation component will be exposed through a FastAPI service.

The main backend will retrieve and validate relevant queue information before sending the required inputs to the API.

The API will validate the received information, execute the available estimation method, and return the result or an appropriate error response.

The proposed workflow is:

```mermaid
flowchart TD
    A[Backend Retrieves Queue Information] --> B[Prepare Estimation Inputs]
    B --> C[Send Request to FastAPI]
    C --> D[Validate Inputs in Python]
    D --> E{Inputs Valid?}
    E -->|Yes| F[Run Baseline Estimation]
    F --> G[Return Approximate Estimate]
    G --> H[Backend Provides Estimate to Patient App]
    E -->|No| I[Return Validation or Unavailable Response]
    I --> J[Backend Provides Fallback Message]
```

The component will support the following responsibilities:

1. Receive supported queue-related input information.
2. Validate the received input.
3. Process the input using the baseline estimation method.
4. Return an approximate waiting-time estimate when processing succeeds.
5. Return an appropriate error response when processing is unsuccessful.

### 8.5 Machine-Learning Enhancement

After the baseline estimation component and FastAPI integration are working, a machine-learning model may be developed and evaluated as an enhancement.

Potential technologies include:

- Python.
- Pandas for data preparation.
- Scikit-learn for model development and evaluation.
- Random Forest Regression or another suitable regression approach, if justified by the available data.

Synthetic queue datasets may be used for development and demonstration.

The machine-learning model may be compared with the baseline method using suitable evaluation measures, such as:

- Mean Absolute Error (MAE).
- Root Mean Squared Error (RMSE).
- R-squared, where appropriate.

Evaluation results will describe performance only on the datasets and test conditions used.

Synthetic-data results must not be presented as evidence of real-world hospital prediction accuracy.

The machine-learning model is a later enhancement. It does not replace the initial requirement to implement the Python baseline estimation method and FastAPI integration.

### 8.6 Estimate Updates and Limitations

When relevant queue information changes, the backend will request or trigger an updated estimate as appropriate.

The patient application will display the latest available estimate and identify it as approximate.

If the prediction API is unavailable, an input is invalid, or estimation fails, the system will display an appropriate fallback message.

QueueWise will not make medical decisions or prioritise patients based on medical urgency.

---

## 9. Notification Architecture

### 9.1 Overview

The notification component will provide relevant updates to patients.

Notifications may be generated for:

- Appointment confirmation.
- Appointment reminders.
- Appointment status changes.
- Patient check-in confirmation.
- Queue ticket updates.
- Relevant queue status changes.

### 9.2 Notification Processing

The backend will identify relevant application events and create notification records.

The mobile application will retrieve and display notifications to the appropriate patient.

A basic in-app notification implementation will be prioritised for the initial version.

Push notifications may be introduced when the core application functionality is working and the required notification infrastructure is available.

### 9.3 Notification Considerations

- Notifications must be associated with the correct user.
- Protected notification records must not be accessible to other users.
- Notification status should be updated when a notification is read.
- Notification failures must not incorrectly change appointment or queue records.

---

## 10. Realtime Communication Design

### 10.1 Overview

QueueWise will use Supabase Realtime to support updates to important queue and appointment information across connected applications.

Realtime communication will help reduce the need for repeated manual refresh operations.

### 10.2 Realtime Updates

Potential realtime updates include:

- Queue ticket status changes.
- Queue position changes.
- Patient check-in updates.
- Staff queue management activities.
- Relevant appointment status changes.

### 10.3 Realtime Workflow

```mermaid
flowchart LR
    A[Staff Updates Queue] --> B[Backend Validates Update]
    B --> C[(PostgreSQL Database)]
    C --> D[Supabase Realtime Event]
    D --> E[Patient Mobile Application]
    D --> F[Staff Dashboard]
    E --> G[Updated Queue Information]
```

Realtime subscriptions will be restricted according to the relevant authentication and database access policies.

The implementation will prioritise important queue-related updates first.

---

## 11. API Communication Design

### 11.1 Overview

The patient mobile application, staff dashboard, and administrator dashboard will communicate with backend services to retrieve and update system information.

Supabase client libraries and supported database API interfaces will be used for normal application operations.

Database functions or trusted server-side operations will be used for important business processes that require additional validation, controlled execution, or multiple related database changes.

The Python FastAPI service will provide the separate waiting-time estimation interface.

The API operations described in this section are planned interfaces. They will be implemented and tested during development.

### 11.2 API Technologies

| Component | Technology |
|---|---|
| Main Backend Platform | Supabase |
| Database API | Supabase REST API and supported client libraries |
| Authentication | Supabase Authentication |
| Realtime Communication | Supabase Realtime |
| Custom API | Python FastAPI |
| Data Exchange Format | JSON |
| Deployed Communication | HTTPS |
| API Testing | Suitable API testing tools |

### 11.3 Main API Functional Groups

| API Group | Main Operations |
|---|---|
| Authentication | Registration, login, logout, and password recovery. |
| Patient Management | Retrieve and update permitted patient profile information. |
| Facility Management | Browse and manage hospitals and clinics. |
| Department Management | Retrieve and manage departments. |
| Service Management | Browse and manage healthcare services. |
| Appointment Management | View, create, retrieve, and cancel appointments. |
| Check-In Management | Validate appointment eligibility and record patient check-in. |
| Queue Management | Generate tickets, retrieve queue information, and update ticket statuses. |
| Waiting-Time Estimation | Request and retrieve approximate waiting-time estimates. |
| Notification Management | Retrieve notifications and update notification status. |
| Feedback Management | Submit and retrieve permitted feedback information. |
| Staff Management | Manage staff accounts and assignments. |
| Administration | Manage facilities, services, roles, and system settings. |
| Analytics and Reports | Retrieve authorised operational statistics and reports. |

### 11.4 Main API Operations

The following table describes the planned communication operations.

| Operation | Method | Endpoint / Interface |
|---|---|---|
| Register user | Supabase SDK | Supabase Auth Sign Up |
| User login | Supabase SDK | Supabase Auth Sign In |
| User logout | Supabase SDK | Supabase Auth Sign Out |
| Password recovery | Supabase SDK | Supabase Auth Password Recovery |
| Retrieve facilities | GET | `/rest/v1/facilities` |
| Retrieve departments | GET | `/rest/v1/departments` |
| Retrieve services | GET | `/rest/v1/services` |
| Retrieve patient profile | GET | `/rest/v1/user_profiles` |
| Update patient profile | PATCH | `/rest/v1/user_profiles` |
| Retrieve appointments | GET | `/rest/v1/appointments` |
| Create appointment | POST | Trusted appointment creation operation |
| Cancel appointment | POST | Trusted appointment cancellation operation |
| Check in patient | POST | Trusted patient check-in operation |
| Retrieve queue tickets | GET | `/rest/v1/queue_tickets` |
| Update queue ticket | POST | Trusted queue management operation |
| Serve next patient | POST | Trusted queue operation |
| Retrieve notifications | GET | `/rest/v1/notifications` |
| Submit feedback | POST | `/rest/v1/feedback` |

The trusted operations listed above may be implemented using PostgreSQL database functions, Supabase Edge Functions, or another appropriate server-side implementation.

The exact implementation will be selected during development.

Database access will remain subject to authentication and Row Level Security policies.

### 11.5 Waiting-Time Estimation API

The Python FastAPI service will expose the waiting-time estimation component.

**Development Base URL:**

`http://localhost:8000/api/v1`

| Method | Endpoint | Description |
|---|---|---|
| POST | `/estimates` | Calculate an approximate waiting-time estimate. |
| GET | `/health` | Check whether the estimation service is available. |

The estimation request may include:

- Number of eligible patients ahead.
- Average service duration.
- Relevant service or queue information where supported.

Example estimation request:

```json
{
  "patients_ahead": 4,
  "average_service_duration": 10
}
```

Example successful response:

```json
{
  "success": true,
  "estimated_wait_minutes": 40,
  "unit": "minutes",
  "estimate_type": "baseline",
  "message": "This is an approximate waiting-time estimate."
}
```

The API will validate incoming information before processing it.

If required inputs are invalid or unavailable, the API will return an appropriate validation or error response.

The development URL will be replaced with the appropriate deployed service URL when deployment is configured.

### 11.6 API Response Format

API responses will use JSON where applicable.

Example successful response:

```json
{
  "success": true,
  "message": "Appointment created successfully",
  "data": {
    "appointment_id": "example-uuid",
    "status": "confirmed"
  }
}
```

Example error response:

```json
{
  "success": false,
  "message": "Unable to process the request",
  "error": {
    "code": "VALIDATION_ERROR"
  }
}
```

The actual response structure will be implemented consistently for the relevant application operations.

### 11.7 API Communication Considerations

The implementation will consider:

- Input validation.
- Authentication verification.
- Role-based authorisation.
- Appropriate HTTP status codes.
- Error handling.
- Request and response validation.
- Protection of sensitive information.
- Secure handling of API credentials.
- Appropriate handling of unavailable backend services.
- Prevention of unauthorised operations.

### 11.8 API Implementation Status

The endpoints and operations described in this section represent the planned API design.

They have not yet been implemented.

They will be developed and tested during the backend implementation and integration phases.

---

## 12. Security Architecture

### 12.1 Overview

Security will be considered throughout the design and implementation of QueueWise.

The system will handle user accounts and appointment-related information. Therefore, appropriate authentication, authorisation, and data access restrictions are required.

The initial project will use synthetic demonstration data and will not handle real patient records.

### 12.2 Security Measures

The proposed security measures include:

- Secure user authentication.
- Role-based access control.
- Supabase Row Level Security policies.
- Protected access to patient information.
- Input validation.
- Server-side business rule validation.
- Secure session handling.
- Restricted access to administrative functions.
- HTTPS communication in deployed environments.
- Secure storage of backend secrets and credentials.
- Appropriate error handling without exposing sensitive technical details.
- Verification of authentication tokens for protected FastAPI operations.
- Appropriate access restrictions for realtime subscriptions.

### 12.3 Authentication and Authorisation Protection

Authentication will verify the identity of users.

Authorisation will determine which application functions and records authenticated users are permitted to access.

Patients must only access their own permitted records.

Staff members must only access information required for their authorised responsibilities and assigned facilities.

Administrators must have access only to permitted administrative operations.

The backend and database policies will enforce these restrictions. Client-side route protection alone will not be considered sufficient security.

### 12.4 Database Security

Supabase Row Level Security policies will be applied to protected database tables.

The policies will consider:

- Authenticated user identity.
- User role.
- Record ownership.
- Facility assignments.
- Permitted application operations.

The policies will be tested to verify that unauthorised users cannot access protected information.

### 12.5 API Credential Protection

Supabase public client configuration may be included in client applications where appropriate, provided that database access is protected by correctly configured Row Level Security policies.

The Supabase service-role key and other privileged secrets must never be included in mobile application code, web client code, or public GitHub repositories.

Sensitive environment variables will be stored in appropriate local environment files or secure deployment settings.

The FastAPI service will validate authentication and authorisation for protected requests.

### 12.6 Security Testing

Security testing will include:

- Testing unauthenticated access to protected operations.
- Testing patient access restrictions.
- Testing staff role restrictions.
- Testing administrator permissions.
- Testing database Row Level Security policies.
- Testing invalid and unauthorised API requests.
- Checking that privileged credentials are not exposed in client code or the public repository.

### 12.7 Security Limitations

QueueWise is an individual portfolio project and is not intended to operate as a production healthcare service.

A real-world deployment would require additional security, privacy, legal, regulatory, and operational assessments.

---

## 13. Error Handling and Reliability

### 13.1 Overview

QueueWise will include error-handling mechanisms to improve application reliability and user experience.

The system should handle unexpected conditions without displaying confusing technical errors to users.

### 13.2 Error Handling Requirements

| Situation | Expected System Behaviour |
|---|---|
| Invalid login credentials | Display an appropriate authentication message. |
| Invalid form information | Display validation messages. |
| Appointment slot unavailable | Inform the patient and allow another slot to be selected. |
| Failed appointment request | Display an error without showing a false confirmation. |
| Ineligible check-in | Explain that check-in cannot be completed. |
| Duplicate check-in attempt | Prevent duplicate queue entry creation and display an appropriate message. |
| Queue information unavailable | Display an appropriate unavailable message. |
| Waiting-time calculation failure | Display that the estimate is temporarily unavailable. |
| Network connection failure | Display a connection-related message. |
| Unauthorised access | Prevent access to the protected operation. |
| Realtime connection failure | Display or retain the latest available information and handle reconnection appropriately. |

### 13.3 Reliability Considerations

- Validate important operations on the backend.
- Prevent duplicate appointment and queue records.
- Handle database errors appropriately.
- Preserve successfully saved records when later operations fail.
- Display clear application status information.
- Provide appropriate fallback behaviour when optional services are unavailable.
- Avoid treating unsuccessful requests as successful operations.
- Use suitable database transactions for related operations.

---

## 14. Proposed Technology Stack

The following technologies are proposed for implementing QueueWise.

| Area | Proposed Technology | Purpose |
|---|---|---|
| Mobile Application | React Native | Cross-platform mobile development. |
| Mobile Framework | Expo | Mobile development and testing workflow. |
| Mobile Language | TypeScript | Application programming. |
| Staff Dashboard | React | Web-based staff dashboard. |
| Administrator Dashboard | React | Web-based administrator dashboard. |
| Dashboard Language | TypeScript | Web application programming. |
| Styling | CSS | Application interface styling. |
| Backend Platform | Supabase | Backend services. |
| Database | PostgreSQL | Relational data storage. |
| Authentication | Supabase Authentication | User authentication. |
| Realtime | Supabase Realtime | Live information updates. |
| Database Security | Supabase Row Level Security | Data access restrictions. |
| Estimation Component | Python | Baseline waiting-time estimation. |
| Prediction API | FastAPI | Exposes the Python estimation component. |
| Data Preparation | Pandas | Supports later estimation and ML experiments. |
| Machine Learning Enhancement | Scikit-learn | Later model development and evaluation. |
| UI/UX Design and Prototyping | Google Stitch | AI-assisted interface design and interactive prototyping. |
| Version Control | Git | Source code management. |
| Code Hosting | GitHub | Project repository and documentation. |
| Project Management | Jira | Task and backlog management. |
| Diagram Design | Mermaid Live Editor | Technical diagrams and visual documentation. |

The initial implementation will include the Python baseline waiting-time estimation component and FastAPI integration.

Advanced machine-learning model development and evaluation will follow after the baseline component is working.

The selected tools and services will be used within their available free or free-tier limits where possible.

Additional technologies will only be introduced when required by the implemented features.

---

## 15. Development Architecture and Project Structure

### 15.1 Development Approach

QueueWise is an individual personal portfolio project.

The development approach will focus on delivering a functional MVP while maintaining the features defined in the project requirements.

Development activities will be prioritised according to system functionality, technical dependencies, and implementation requirements.

The initial implementation will focus on completing the essential patient, staff, and administrator workflows.

Further refinements and advanced enhancements will be introduced after the core application is functional.

### 15.2 Proposed Development Order

| Stage | Development Activity | Expected Result |
|---|---|---|
| 1 | Development environment and application setup | Working project foundation. |
| 2 | Backend configuration and database setup | Connected backend and database. |
| 3 | Authentication and role management | Functional secure access. |
| 4 | Patient mobile application foundation | Working mobile application interface. |
| 5 | Patient profile and facility browsing | Functional patient and facility features. |
| 6 | Appointment management | Working appointment workflow. |
| 7 | Check-in and digital ticket generation | Functional queue entry. |
| 8 | Queue tracking and waiting-time estimation | Patient queue monitoring and baseline estimation. |
| 9 | Staff dashboard implementation | Functional staff interface. |
| 10 | Administrator dashboard implementation | Functional administrative interface. |
| 11 | Backend and application integration | Connected application workflows. |
| 12 | Testing and error correction | More stable working application. |
| 13 | Final documentation and GitHub presentation | Portfolio-ready project. |

This order represents the proposed development priorities, not a fixed project schedule.

Stages may be adjusted when implementation dependencies or technical issues require it.

### 15.3 Proposed Repository Structure

The existing QueueWise repository will be organised into the following structure:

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
│   ├── technical/
│   │   ├── 10-System-Architecture-and-Technical-Design.md
│   │   ├── QueueWise-System-Architecture.png
│   │   ├── QueueWise-System-Architecture.mmd
│   │   ├── QueueWise-Database-ERD.png
│   │   └── QueueWise-Database-ERD.mmd
│   │
│   └── testing/
│       └── 09-Test-Plan-and-Test-Cases.md
│
├── mobile/
│   └── Patient mobile application
│
├── staff-dashboard/
│   └── Staff and administrator web application
│
├── backend/
│   └── Backend configuration and supporting files
│
├── ai-engine/
│   ├── Python waiting-time estimation component
│   ├── FastAPI service
│   └── Later machine-learning experiments
│
├── screenshots/
│   ├── patient-mobile-app/
│   ├── staff-dashboard/
│   └── admin-dashboard/
│
├── README.md
└── .gitignore
```

The folders will contain the relevant implementation files as development progresses.

The staff-dashboard directory may contain separate staff and administrator modules and role-protected routes while maintaining a shared React and TypeScript codebase.

The `ai-engine` directory will contain the initial Python baseline estimation component and FastAPI service. Advanced machine-learning experiments may be added later.

### 15.4 Code Organisation

The applications will be organised into reusable modules and components.

The mobile application may contain separate folders for:

- Screens.
- Components.
- Navigation.
- Services.
- Hooks.
- Types.
- Theme.
- Utilities.

The web dashboard may contain separate folders for:

- Pages.
- Components.
- Layouts.
- Services.
- Types.
- Hooks.
- Utilities.
- Role-based routes.

This structure will help maintain code organisation and make the applications easier to develop and maintain.

---

## 16. Deployment Considerations

### 16.1 Development Environment

The system will initially be developed and tested in a local development environment.

The mobile application will be tested using suitable Expo development and preview workflows.

The web dashboards will be tested using supported modern web browsers.

The Python FastAPI service will initially run in a local development environment.

### 16.2 Backend Deployment

Supabase will provide the proposed hosted authentication, database, and realtime services.

The project will use available free-tier resources where possible.

The deployed FastAPI service will be configured with the required environment variables and protected API access.

### 16.3 Mobile Application Distribution

The mobile application will initially be demonstrated using suitable development builds or Expo preview workflows.

Publishing to official application stores is not required for completing the initial portfolio version.

### 16.4 Staff and Administrator Dashboard Hosting

The staff and administrator dashboards may be hosted using a suitable free-tier web hosting service after the applications are stable.

### 16.5 GitHub Repository

GitHub will be used to maintain the source code and project documentation.

The repository will include:

- Project overview.
- Business analysis documents.
- Technical documentation.
- Application source code.
- Setup instructions.
- Screenshots.
- Testing information.
- Demonstration information.

Sensitive credentials, API keys, and environment configuration secrets must not be committed to the public repository.

---

## 17. Technical Constraints and Assumptions

### 17.1 Project Constraints

- QueueWise is an individual personal portfolio project.
- Development will prioritise a functional MVP and efficient completion.
- The project will use free or free-tier tools and services where possible.
- The system will be developed and tested using synthetic demonstration data.
- Access to actual hospital systems and patient records is not available.
- Actual healthcare stakeholder validation is outside the current project scope.
- Advanced machine-learning functionality is not required before the initial baseline implementation.
- Features may be refined during implementation when technical limitations are identified.

### 17.2 Technical Assumptions

- Users will have access to an internet connection when using cloud-based services.
- Patients will access the system through supported mobile devices.
- Staff and administrators will access their dashboards through supported web browsers.
- Supabase will provide the initial authentication, database, and realtime services.
- Appointment and queue workflows will follow the documented business rules.
- Waiting-time estimates will be approximate and depend on available queue information.
- Synthetic data will be used for development, demonstration, and testing.
- The initial implementation will represent a portfolio demonstration system.

### 17.3 Scope Limitations

QueueWise will not provide:

- Medical diagnosis or treatment recommendations.
- Clinical decision support.
- Emergency triage or medical urgency prioritisation.
- Guaranteed appointment availability in real healthcare facilities.
- Guaranteed waiting-time accuracy.
- Integration with actual hospital information systems.

These limitations will be maintained throughout the initial project implementation.

---

## 18. Conclusion

This document presents the proposed system architecture and technical design for QueueWise.

It describes how the patient mobile application, staff dashboard, administrator dashboard, backend services, database, realtime communication, and Python waiting-time estimation component will work together.

The proposed technology stack provides a practical foundation for developing a cross-platform healthcare appointment and queue management system using accessible development tools.

The implementation will prioritise the essential application workflows and the initial baseline waiting-time estimation component.

Advanced machine-learning functionality will be considered after the baseline implementation is completed and evaluated.

This technical design will serve as a reference during development and may be refined when implementation requirements become clearer.

---

## Document Control

| Field | Details |
|---|---|
| Document ID | QW-TECH-001 |
| Version | 1.0 |
| Status | Draft |
