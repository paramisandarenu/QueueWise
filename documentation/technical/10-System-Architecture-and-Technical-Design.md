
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

It explains how the mobile application, staff dashboard, backend services, database, and waiting-time estimation component will work together to provide appointment booking and queue management functionality.

The document also identifies the proposed technologies, system components, database structure, security considerations, and development approach.

### 1.2 Project Overview

QueueWise is a healthcare appointment and queue management system designed to help patients manage appointments and monitor their queue progress through a mobile application.

The system also provides a web-based dashboard for authorised healthcare staff and administrators to manage appointments, patient check-ins, queue activities, and operational information.

The system aims to improve the organisation and visibility of appointment and queue management processes through a centralised digital platform.

### 1.3 System Objectives

The main technical objectives are:

- Develop a cross-platform mobile application for patients.
- Provide secure registration and login functionality.
- Allow patients to browse healthcare facilities and departments.
- Support appointment booking and appointment management.
- Provide digital queue tickets after eligible check-in.
- Display queue positions and ticket statuses.
- Provide approximate waiting-time estimates.
- Develop a web-based dashboard for authorised staff.
- Support queue and appointment management.
- Provide basic operational summaries and reports.
- Maintain a modular and maintainable system architecture.

---

## 2. System Architecture Overview

### 2.1 Architecture Description

QueueWise will use a client-server architecture with a shared backend and centralised database.

The system will contain three main application components:

1. Patient Mobile Application
2. Staff and Administrator Web Dashboard
3. Backend Services and Database

The patient mobile application will allow patients to access appointment and queue-related services.

The staff dashboard will allow authorised staff members to manage appointments, check-ins, queues, and operational information.

The backend will handle application requests, authentication, business rules, data processing, and communication with the database.

### 2.2 High-Level Architecture Diagram

```mermaid
flowchart TB
    P[Patient] --> MA[Patient Mobile Application]
    S[Healthcare Staff] --> SD[Staff Web Dashboard]
    A[Administrator] --> SD

    MA --> API[Backend Services]
    SD --> API

    API --> AUTH[Authentication and Authorisation]
    API --> DB[(PostgreSQL Database)]
    API --> RT[Realtime Communication]
    API --> WT[Python Estimation API - FastAPI]

    WT --> DB
    WT --> ML[Optional ML Model - Later Enhancement]
    RT --> MA
    RT --> SD

    API --> NOT[Notification Services]
```

### 2.3 Main System Components

| Component | Description |
|---|---|
| Patient Mobile Application | Provides patient registration, login, appointment booking, digital queue tickets, and queue tracking. |
| Staff Web Dashboard | Provides appointment management, patient check-in, queue management, and operational information. |
| Backend Services | Processes application requests and implements system business rules. |
| Authentication Services | Handles user authentication and access permissions. |
| Database | Stores user, facility, department, appointment, queue, and related information. |
| Realtime Services | Supports updates to queue and appointment information. |
| Python Waiting-Time Estimation Component | Processes queue-related inputs and calculates approximate waiting times using an initial baseline method. |
| Prediction API | Exposes the Python estimation component through FastAPI so the main backend can request estimates. |
| Machine-Learning Model (Later Enhancement) | Provides an optional advanced estimation method after a baseline has been implemented and evaluated. |
| Notification Services | Supports relevant appointment and queue notifications. |

---

## 3. Client Application Architecture

### 3.1 Patient Mobile Application

The patient application will be developed as a cross-platform mobile application using React Native and Expo with TypeScript.

It will support Android and iOS environments.

The application will provide the following main functionalities:

- User registration and login
- Patient profile management
- Healthcare facility browsing
- Department and service browsing
- Appointment availability viewing
- Appointment booking
- Appointment history and details
- Appointment cancellation requests
- Patient check-in
- Digital queue ticket viewing
- Queue position tracking
- Waiting-time estimate viewing
- Notifications
- Feedback submission

The mobile application will communicate with the backend through secure application requests.

### 3.2 Staff and Administrator Web Dashboard

The staff dashboard will be developed using React and TypeScript.

It will provide role-based access to authorised staff members and administrators.

The main dashboard functionalities will include:

- Staff login
- Operational overview
- Appointment management
- Patient check-in management
- Active queue monitoring
- Queue ticket status updates
- Calling the next eligible patient
- Service and counter information
- Basic operational summaries
- Administrative management functions

The dashboard will use the same backend and database as the patient mobile application.

### 3.3 Client-Side Architecture

The client applications will follow a modular structure.

The main client-side layers will include:

| Layer | Responsibility |
|---|---|
| Presentation Layer | Displays screens, forms, navigation, and user interface components. |
| Application Layer | Manages screen behaviour and application workflows. |
| Service Layer | Handles communication with backend services. |
| Data Layer | Manages application data and responses received from the backend. |
| Validation Layer | Performs appropriate input and form validation. |

---

## 4. Backend Architecture

### 4.1 Backend Overview

The backend will provide shared services for the mobile application and staff dashboard.

Supabase will be used as the proposed backend platform for authentication, PostgreSQL database management, and realtime communication.

A separate Python-based waiting-time estimation component will process queue-related inputs. The component will be exposed through a FastAPI service so the main backend can send estimation requests and receive approximate results. Supabase and the Python prediction service will therefore have separate responsibilities.

### 4.2 Backend Responsibilities

The backend will be responsible for:

- Processing application requests.
- Managing user authentication.
- Enforcing role-based access permissions.
- Managing patient profile information.
- Retrieving healthcare facilities and departments.
- Managing appointment records.
- Validating appointment availability.
- Processing patient check-ins.
- Creating queue entries and digital tickets.
- Managing queue ticket statuses.
- Supporting waiting-time estimation.
- Providing operational information.
- Supporting notification-related operations.

### 4.3 Backend Technology

| Technology | Purpose |
|---|---|
| Supabase | Backend platform |
| PostgreSQL | Relational database |
| Supabase Authentication | User authentication |
| Supabase Realtime | Live data updates |
| Supabase Row Level Security | Database access control |
| TypeScript | Mobile and web client-side application development |
| Python | Waiting-time estimation component |
| FastAPI | API interface for the Python estimation component |
| Pandas | Optional data preparation for estimation experiments |
| Scikit-learn | Later machine-learning model development and evaluation |

The initial Python component will implement a baseline estimation method. Scikit-learn will be used if and when the later machine-learning enhancement is developed. Additional backend functions may be introduced when required by the implemented features.

---

## 5. Database Architecture

### 5.1 Database Overview

QueueWise will use PostgreSQL as its relational database management system.

The database will store the information required by the patient application, staff dashboard, and backend services.

The database structure will be designed to maintain relationships between users, facilities, departments, appointments, and queue records.

### 5.2 Proposed Database Entities

| Entity | Purpose |
|---|---|
| Users | Stores application user information and account details. |
| Patient Profiles | Stores additional patient profile information. |
| Staff Profiles | Stores staff-related information. |
| Facilities | Stores healthcare facility information. |
| Departments | Stores departments associated with facilities. |
| Services | Stores services offered by departments. |
| Appointments | Stores patient appointment records. |
| Appointment Slots | Stores appointment availability information. |
| Queue Entries | Stores patient queue records. |
| Queue Tickets | Stores digital ticket information. |
| Notifications | Stores notification records. |
| Feedback | Stores patient feedback. |
| Service Counters | Stores service counter information. |

### 5.3 Proposed Entity Relationship Diagram

The following diagram represents the proposed logical database structure. The final physical schema, column definitions, constraints, and relationships will be confirmed during implementation.

```mermaid
erDiagram
    USERS ||--o| PATIENT_PROFILES : has
    USERS ||--o| STAFF_PROFILES : has
    FACILITIES ||--o{ DEPARTMENTS : contains
    DEPARTMENTS ||--o{ SERVICES : provides
    FACILITIES ||--o{ APPOINTMENT_SLOTS : offers
    DEPARTMENTS ||--o{ APPOINTMENT_SLOTS : has
    USERS ||--o{ APPOINTMENTS : books
    APPOINTMENT_SLOTS ||--o{ APPOINTMENTS : receives
    APPOINTMENTS ||--o| QUEUE_ENTRIES : generates
    QUEUE_ENTRIES ||--o| QUEUE_TICKETS : has
    FACILITIES ||--o{ SERVICE_COUNTERS : operates
    USERS ||--o{ NOTIFICATIONS : receives
    USERS ||--o{ FEEDBACK : submits

    USERS {
        uuid user_id PK
        string email
        string role
        timestamp created_at
    }

    PATIENT_PROFILES {
        uuid patient_id PK
        uuid user_id FK
        string full_name
        string contact_number
    }

    STAFF_PROFILES {
        uuid staff_id PK
        uuid user_id FK
        uuid facility_id FK
        string staff_name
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

    APPOINTMENT_SLOTS {
        uuid slot_id PK
        uuid facility_id FK
        uuid department_id FK
        date appointment_date
        time start_time
        time end_time
        int capacity
    }

    APPOINTMENTS {
        uuid appointment_id PK
        uuid patient_id FK
        uuid slot_id FK
        string appointment_status
        timestamp created_at
    }

    QUEUE_ENTRIES {
        uuid queue_entry_id PK
        uuid appointment_id FK
        string queue_status
        int queue_number
        timestamp check_in_time
    }

    QUEUE_TICKETS {
        uuid ticket_id PK
        uuid queue_entry_id FK
        string ticket_number
        timestamp issued_at
    }

    SERVICE_COUNTERS {
        uuid counter_id PK
        uuid facility_id FK
        string counter_name
        string counter_status
    }

    NOTIFICATIONS {
        uuid notification_id PK
        uuid user_id FK
        string notification_type
        string message
        timestamp created_at
    }

    FEEDBACK {
        uuid feedback_id PK
        uuid user_id FK
        string feedback_message
        timestamp submitted_at
    }
```

### 5.4 Database Design Considerations

The database design will follow these principles:

- Use unique identifiers for database records.
- Establish appropriate primary key and foreign key relationships.
- Maintain data consistency through database constraints.
- Use appropriate data types for stored information.
- Avoid unnecessary duplication of data.
- Restrict access to sensitive information.
- Use timestamps where record creation and updates need to be tracked.
- Apply suitable indexes to frequently queried fields where necessary.

---

## 6. Authentication and Authorisation Design

### 6.1 Authentication

Supabase Authentication will be used to manage user authentication.

The system will support:

- Patient registration.
- User login.
- Credential validation.
- Session management.
- User logout.

Authentication will be required before users can access protected application functions.

### 6.2 User Roles

The proposed user roles are:

| Role | Main Access |
|---|---|
| Patient | Patient mobile application features. |
| Staff | Appointment, check-in, and queue management functions. |
| Administrator | Administrative and system management functions. |

### 6.3 Authorisation

Role-based access control will be applied to protect system functionality.

Patients will only be able to access their own permitted information.

Staff members will only be able to access functions and records allowed by their assigned permissions.

Administrators will have access to authorised administrative functions.

Supabase Row Level Security (RLS) policies will be used to enforce database-level access restrictions.

---

## 7. Appointment and Queue Management Design

### 7.1 Appointment Management

The appointment management component will allow patients to view available appointment slots and submit appointment requests.

The backend will validate appointment requests before accepting them.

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

Appointment status values may include:

- Pending
- Confirmed
- Cancelled
- Completed

The final status workflow will be implemented according to the appointment business rules.

### 7.2 Patient Check-In

Patients with eligible appointments will be able to complete the check-in process.

The backend will validate the appointment before allowing the patient to enter the queue.

Check-in validation will consider the appointment status and applicable check-in rules.

### 7.3 Digital Queue Ticket

After a successful check-in, the system will create a queue entry and generate a unique digital ticket.

The ticket will contain relevant information such as:

- Ticket number
- Facility
- Department or service
- Queue status
- Queue position, when available
- Approximate waiting time, when available

### 7.4 Queue Management

Authorised staff members will be able to:

- View active queue entries.
- Monitor queue information.
- Update ticket statuses.
- Call the next eligible patient.
- Manage queue progress.

Proposed queue ticket statuses include:

- Waiting
- Called
- In Service
- Completed
- Cancelled
- Skipped

The backend will validate queue status changes to prevent invalid workflow transitions.

---

## 8. Waiting-Time Estimation Architecture

### 8.1 Overview

QueueWise will include a Python-based waiting-time estimation component. It will process available queue-related information and return approximate waiting-time estimates for display in the patient mobile application.

The initial implementation will use a baseline estimation method. This provides a working estimation feature without making the first version dependent on a trained machine-learning model. The Python component will be exposed through a FastAPI service for communication with the main backend.

Advanced machine-learning techniques may be developed and evaluated as an enhancement after the baseline component is working.

### 8.2 Required Information

The estimation component may use available information such as:

- Number of eligible patients ahead in the queue.
- Number of active service counters.
- Average service duration.
- Current queue status and activity.
- Time-related information, where relevant.
- Historical queue records available for estimation experiments.

The component will validate the required inputs before calculating an estimate. If required information is missing or invalid, it will return an appropriate unavailable or error response rather than an unsupported estimate.

### 8.3 Initial Baseline Estimation Approach

The initial Python implementation will establish a simple, explainable baseline calculation. A basic example is:

**Estimated Waiting Time = Number of Eligible Patients Ahead × Average Service Duration**

For example, if four eligible patients are ahead and the assumed average service duration is ten minutes:

Estimated waiting time = 4 × 10 = 40 minutes.

Where multiple service counters or additional queue information are available, the calculation may be refined to account for those inputs. The exact calculation rules will be implemented and tested consistently with the available data.

This is an approximate estimate, not a guaranteed service time. Actual waiting times may differ because of changes in service duration, queue activity, staff availability, or other operational conditions.

### 8.4 Prediction API and Estimation Workflow

The Python estimation component will be exposed through a FastAPI service. The main backend will send the required queue-related inputs to the API. The API will validate the inputs, run the available estimation method, and return the result or an appropriate error response.

The proposed workflow is:

```mermaid
flowchart TD
    A[Backend Retrieves Queue Information] --> B[Send Inputs to FastAPI]
    B --> C[Validate Inputs in Python]
    C --> D{Inputs Valid?}
    D -->|Yes| E[Run Baseline Estimation Method]
    E --> F[Return Approximate Estimate]
    F --> G[Backend Provides Estimate to Patient App]
    D -->|No| H[Return Validation or Unavailable Response]
    H --> I[Backend Provides Fallback Message]
```

The component will support the following processing responsibilities:

1. Receive supported queue-related input information.
2. Validate the received input.
3. Process the input using the available baseline estimation method or, later, a trained model.
4. Return an approximate waiting-time estimate when processing succeeds.
5. Return an appropriate error response when processing is unsuccessful.

### 8.5 Machine-Learning Enhancement

After the baseline Python estimation component and its API integration are working, a machine-learning model may be developed and evaluated as an enhancement. Potential technologies include:

- Python
- Pandas for data preparation
- Scikit-learn for model development and evaluation
- Random Forest Regression or another suitable regression approach, if justified by the available data

Synthetic queue datasets may be used for development and demonstration. The model may be compared with the baseline method using appropriate evaluation measures, such as Mean Absolute Error (MAE) and Root Mean Squared Error (RMSE), and R-squared where appropriate.

Evaluation results will only describe performance on the datasets and test conditions used. Synthetic-data results must not be presented as evidence of real-world hospital prediction accuracy.

The machine-learning model is an enhancement to the initial Python-based estimation component; it does not replace the requirement to implement the baseline estimation method and FastAPI integration.

### 8.6 Estimate Updates and Limitations

When relevant queue information changes, the backend will request or trigger an updated estimate as appropriate. The patient application will display the latest available estimate and identify it as approximate.

If the prediction API is unavailable, an input is invalid, or estimation fails, the system will display an appropriate fallback message. QueueWise will not make medical decisions or prioritise patients based on medical urgency.

---

## 9. Notification Architecture

### 9.1 Overview

The notification component will provide relevant updates to patients.

Notifications may be generated for:

- Appointment confirmation.
- Appointment reminders.
- Queue status changes.
- Relevant queue updates.

### 9.2 Notification Processing

The backend will identify relevant events and create notification records.

The mobile application will retrieve and display notifications to the relevant patient.

A basic in-app notification implementation will be prioritised for the initial version.

Push notifications may be introduced when the core application functionality is working.

---

## 10. Realtime Communication Design

### 10.1 Overview

QueueWise will use realtime communication to keep important queue information updated across the patient application and staff dashboard.

Supabase Realtime is the proposed technology.

### 10.2 Realtime Updates

Potential realtime updates include:

- Queue ticket status changes.
- Queue position changes.
- Patient check-in updates.
- Staff queue management activities.

### 10.3 Realtime Workflow

```mermaid
flowchart LR
    A[Staff Updates Queue] --> B[Backend Processes Update]
    B --> C[(Database)]
    C --> D[Realtime Event]
    D --> E[Patient Mobile Application]
    D --> F[Staff Dashboard]
    E --> G[Updated Queue Information]
```

Realtime updates will be implemented for the most important queue-related information first.

---

## 11. API Communication Design

### 11.1 Overview

The patient application and staff dashboard will communicate with backend services to retrieve and update system information.

Supabase client libraries and supported backend interfaces will be used for communication.

### 11.2 Main Communication Operations

| Operation | Description |
|---|---|
| Authentication | Register, log in, and manage user sessions. |
| Profile Management | Retrieve and update permitted profile information. |
| Facility Retrieval | Retrieve healthcare facility information. |
| Department Retrieval | Retrieve departments and associated services. |
| Appointment Management | Retrieve, create, and manage appointment records. |
| Patient Check-In | Validate and record eligible check-ins. |
| Queue Management | Retrieve and update queue information. |
| Waiting-Time Estimation | The backend sends validated queue-related inputs to the Python FastAPI service and receives an approximate estimate or an appropriate error response. |
| Notification Management | Retrieve relevant notification records. |
| Feedback Management | Submit and retrieve permitted feedback information. |

### 11.3 Communication Considerations

- Validate application inputs before processing.
- Handle unsuccessful requests appropriately.
- Protect authenticated operations.
- Enforce role-based permissions.
- Avoid exposing sensitive information in client-side code.
- Display meaningful error messages to users.

---

## 12. Security Architecture

### 12.1 Overview

Security will be considered throughout the design and implementation of QueueWise.

The system will handle user accounts and appointment-related information, so appropriate access restrictions and data protection measures are required.

### 12.2 Security Measures

The proposed security measures include:

- Secure user authentication.
- Role-based authorisation.
- Supabase Row Level Security policies.
- Protected access to patient information.
- Input validation.
- Secure session handling.
- Restricted access to administrative functions.
- Secure communication using HTTPS.
- Protection of backend secrets and credentials.
- Appropriate error handling without exposing sensitive technical details.

### 12.3 Data Access Protection

Patients must only access their own permitted records.

Staff members must only access information required for their authorised responsibilities.

Administrative functions must be restricted to authorised administrator accounts.

Database policies will be tested to verify that unauthorised users cannot access protected records.

### 12.4 Security Limitations

QueueWise is an individual portfolio project and is not intended for handling real patient information or operating as a production healthcare service.

The implementation will use synthetic demonstration data.

A real-world deployment would require additional security, privacy, regulatory, and operational assessments.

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
| Ineligible check-in | Display an explanation that check-in cannot be completed. |
| Queue information unavailable | Display an appropriate unavailable message. |
| Waiting-time calculation failure | Display that the estimate is temporarily unavailable. |
| Network connection failure | Display a connection-related message. |
| Unauthorised access | Prevent access to the protected operation. |

### 13.3 Reliability Considerations

- Validate important operations on the backend.
- Avoid creating duplicate appointment or queue records.
- Handle database errors appropriately.
- Preserve successfully saved records when later operations fail.
- Display clear status information.
- Provide appropriate fallback behaviour when optional services are unavailable.

---

## 14. Proposed Technology Stack

The following technologies are proposed for implementing QueueWise.

| Area | Proposed Technology | Purpose |
|---|---|---|
| Mobile Application | React Native | Cross-platform mobile development |
| Mobile Framework | Expo | Mobile development and testing workflow |
| Mobile Language | TypeScript | Application programming |
| Staff Dashboard | React | Web-based dashboard |
| Dashboard Language | TypeScript | Application programming |
| Backend Platform | Supabase | Backend services |
| Database | PostgreSQL | Relational data storage |
| Authentication | Supabase Authentication | User authentication |
| Realtime | Supabase Realtime | Live information updates |
| Database Security | Supabase RLS | Data access restrictions |
| Estimation Component | Python | Initial baseline waiting-time estimation |
| Prediction API | FastAPI | Exposes the Python estimation component to the main backend |
| Data Preparation | Pandas | Supports later estimation and machine-learning experiments |
| Machine Learning Enhancement | Scikit-learn | Later model development and evaluation |
| UI/UX Design and Prototyping | Google Stitch | AI-assisted interface design and interactive prototyping |
| Version Control | Git | Source code management |
| Code Hosting | GitHub | Project repository |
| Project Management | Jira | Task and backlog management |
| Diagram Design | Draw.io | System and process diagrams |

The initial implementation will include the Python-based baseline waiting-time estimation component and its FastAPI integration, as described in the project requirements. Advanced machine-learning model development and evaluation will follow after the baseline component is working.

Additional technologies will only be introduced when they are needed by implemented features.

The selected tools and services will be used within their available free or free-tier limits where possible.

---

## 15. Development Architecture and Project Structure

### 15.1 Development Approach

QueueWise is an individual personal portfolio project.

The development approach focuses on delivering a functional Minimum Viable Product (MVP) as efficiently as possible.

Development activities will be prioritised according to essential system functionality, implementation dependencies, and project quality.

Additional features and advanced enhancements may be introduced after the initial working version is completed.

### 15.2 Proposed Development Order

| Stage | Development Activity | Expected Result |
|---|---|---|
| 1 | Mobile application setup and interface | Working mobile application foundation |
| 2 | Patient registration and login | Functional authentication |
| 3 | Patient profile and facility browsing | Basic patient and facility functionality |
| 4 | Appointment management | Working appointment booking workflow |
| 5 | Patient check-in and digital tickets | Functional queue entry |
| 6 | Queue tracking and waiting-time estimation | Patient queue monitoring |
| 7 | Staff dashboard | Basic staff management interface |
| 8 | Queue and appointment management integration | Connected patient and staff workflows |
| 9 | Testing and error correction | More stable working application |
| 10 | Documentation and GitHub presentation | Portfolio-ready project |

This order represents development priorities, not a fixed project schedule. The stages may be adjusted when implementation dependencies or technical issues require it.

### 15.3 Proposed Repository Structure

The existing QueueWise repository will be organised into the following structure:

```text
QueueWise/
│
├── documentation/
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
│   │   └── 10-System-Architecture-and-Technical-Design.md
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
│   └── Application screenshots
│
├── README.md
└── .gitignore
```

The folders will contain the relevant implementation files as development progresses.

The `ai-engine` directory will contain the initial Python-based baseline estimation component and FastAPI service. Advanced machine-learning experiments can be added to this directory later, after the baseline estimation feature is implemented.

### 15.4 Code Organisation

The applications will be organised into reusable modules and components.

The mobile application may contain separate folders for:

- Screens
- Components
- Navigation
- Services
- Hooks
- Types
- Theme
- Utilities

The staff dashboard may contain separate folders for:

- Pages
- Components
- Layouts
- Services
- Types
- Hooks
- Utilities

This structure will help keep the code organised and easier to maintain.

---

## 16. Deployment Considerations

### 16.1 Development Environment

The system will initially be developed and tested in a local development environment.

The mobile application will be tested using suitable Android and iOS development or preview environments.

The staff dashboard will be tested using supported modern web browsers.

### 16.2 Backend Deployment

Supabase will provide the proposed hosted backend services and database.

The project will use the available free-tier resources where possible.

### 16.3 Mobile Application Distribution

The mobile application will initially be demonstrated using development builds or suitable Expo preview workflows.

Publishing to official application stores is not required for completing the initial portfolio version.

### 16.4 Staff Dashboard Hosting

The staff dashboard may be hosted using a suitable free-tier web hosting service after the application is stable.

### 16.5 GitHub Repository

GitHub will be used to maintain the source code and project documentation.

The repository will include:

- Project overview
- Business analysis documents
- Technical documentation
- Application source code
- Setup instructions
- Screenshots
- Testing information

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
- Advanced machine learning functionality is not required before the initial working version.
- Features may be refined during implementation when technical limitations are identified.

### 17.2 Technical Assumptions

- Users will have access to an internet connection when using cloud-based services.
- Patients will access the system through supported mobile devices.
- Staff and administrators will access the dashboard through supported web browsers.
- Supabase will provide the initial authentication, database, and realtime services.
- Appointment and queue workflows will follow the documented business rules.
- Waiting-time estimates will be approximate and depend on the available queue information.
- Synthetic data will be used for development, demonstration, and testing.
- The initial implementation will represent a prototype suitable for portfolio demonstration.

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

The architecture describes how the patient mobile application, staff dashboard, backend services, database, realtime communication, and waiting-time estimation component will work together.

The proposed technology stack provides a practical foundation for developing a cross-platform healthcare appointment and queue management application using accessible development tools.

The implementation will focus on completing a functional MVP first, followed by testing, improvements, and portfolio presentation.

This technical design will serve as a reference during the development of QueueWise and may be refined when implementation requirements become clearer.

---

## Document Control

| Field | Details |
|---|---|
| Document ID | QW-TECH-001 |
| Version | 1.0 |
| Status | Draft |
