
# QueueWise – Software Requirements Specification (SRS)

## Document Information

| Field | Details |
|---|---|
| Project Name | QueueWise |
| Document Name | Software Requirements Specification |
| Document ID | QW-BA-005 |
| Project Type | Cross-Platform Mobile Application and Web-Based Management System |
| Project Domain | Healthcare – Hospitals and Clinics |
| Project Category | Individual Portfolio Project |
| Project Role | Business Analyst and Software Developer |
| Project Status | Planning and Requirements Analysis |
| Development Approach | Agile-Inspired Iterative Development |
| Prepared By | Parami Sandarenu Perera |
| Document Version | 1.0 |
| Document Status | Initial Draft |
| Date Prepared | 03 December 2026 |

---

## 1. Introduction

### 1.1 Purpose

The purpose of this Software Requirements Specification (SRS) is to define the functional and non-functional requirements of the QueueWise system.

This document describes the expected system behaviour, features, interfaces, data requirements, business rules, and quality expectations.

It provides a foundation for system design, development, user stories, use case specifications, requirements traceability, and software testing.

### 1.2 Project Scope

QueueWise is a proposed AI-powered smart queue and appointment management system for hospitals and clinics.

The system consists of:

1. A cross-platform mobile application for patients.
2. A web-based dashboard for healthcare staff.
3. A web-based dashboard for administrators.
4. Backend and database services.
5. A Python-based waiting-time estimation component.

The system will support patient registration, healthcare facility and department browsing, appointment management, check-in, queue ticket generation, queue monitoring, waiting-time estimation, notifications, feedback, administration, and basic operational analytics.

The project will be implemented as an individual portfolio prototype using synthetic data and hypothetical healthcare workflows.

### 1.3 Intended Audience

This document is intended for:

- The project owner and developer.
- Academic instructors reviewing the project.
- Software developers.
- Business analysts.
- Testers.
- Other individuals reviewing the proposed system requirements.

### 1.4 Definitions and Abbreviations

| Term | Definition |
|---|---|
| SRS | Software Requirements Specification |
| FR | Functional Requirement |
| NFR | Non-Functional Requirement |
| UI | User Interface |
| API | Application Programming Interface |
| AI | Artificial Intelligence |
| ML | Machine Learning |
| Queue Ticket | A digital identifier representing a patient's position or entry in a queue. |
| Waiting-Time Estimate | An approximate prediction of the time a patient may wait before service. |
| Patient | A user who accesses patient-facing mobile application features. |
| Staff | An authorised user who manages appointments or queue operations. |
| Administrator | An authorised user who manages system information and user access. |

### 1.5 Requirement Priority Definitions

The following priority levels are used:

| Priority | Meaning |
|---|---|
| Must Have | Essential for the initial functional prototype. |
| Should Have | Important functionality that should be implemented where feasible. |
| Could Have | Useful functionality that may be included depending on available time and resources. |

## 2. Overall Description

### 2.1 Product Perspective

QueueWise will operate as an integrated system with separate interfaces for patients, healthcare staff, and administrators.

The patient mobile application will communicate with backend services to manage patient accounts, appointments, check-ins, queue information, notifications, and feedback.

The staff and administrator dashboards will use the backend to manage operational and administrative information.

The waiting-time estimation component will process queue-related information and return approximate estimates through an API.

### 2.2 Product Components

| Component | Description |
|---|---|
| Patient Mobile Application | Allows patients to access appointments, check in, view queue information, and submit feedback. |
| Staff Web Dashboard | Allows authorised staff to manage appointments, patient arrivals, queues, and service counters. |
| Administrator Dashboard | Allows authorised administrators to manage facilities, departments, services, staff accounts, and analytics. |
| Backend Services | Handle authentication, business logic, data management, and communication between system components. |
| Database | Stores application information, including users, facilities, appointments, queue records, and feedback. |
| Prediction Component | Generates approximate waiting-time estimates using queue-related information. |
| Notification Service | Supports relevant appointment and queue notifications. |

### 2.3 User Classes and Roles

| User Role | Description |
|---|---|
| Patient | Uses the mobile application to request appointments, check in, and monitor queue information. |
| Receptionist | Manages appointment information, patient arrivals, and queue entries. |
| Doctor / Healthcare Staff | Views relevant queue information and updates service progress where authorised. |
| Hospital Administrator | Manages facilities, departments, and operational information. |
| System Administrator | Manages user accounts, roles, and access permissions. |

Access to protected functions must depend on the user's assigned role and permissions.

### 2.4 Operating Environment

The proposed operating environment includes:

- Android mobile devices.
- iOS mobile devices, subject to available development and testing facilities.
- Modern desktop and laptop web browsers.
- Internet connectivity.
- Backend services and database hosting.
- A Python runtime environment for the prediction component.

## 3. Functional Requirements

Functional requirements describe the specific operations and capabilities that the QueueWise system must provide.

### 3.1 User Authentication and Profile Management

| Requirement ID | Functional Requirement | Priority |
|---|---|---|
| FR-01 | The system shall allow patients to create an account by providing the required registration information. | Must Have |
| FR-02 | The system shall allow registered users to log in using valid authentication credentials. | Must Have |
| FR-03 | The system shall validate authentication credentials and display an appropriate message when authentication fails. | Must Have |
| FR-04 | The system shall allow authenticated users to log out and terminate their active application session. | Must Have |
| FR-05 | The system shall restrict protected functions according to the authenticated user's assigned role and permissions. | Must Have |
| FR-06 | The system shall allow patients to view and update permitted profile information. | Should Have |

### 3.2 Healthcare Facilities, Departments, and Services

| Requirement ID | Functional Requirement | Priority |
|---|---|---|
| FR-07 | The system shall display the healthcare facilities available in the prototype. | Must Have |
| FR-08 | The system shall display departments and associated services for a selected healthcare facility. | Must Have |

### 3.3 Appointment Management

| Requirement ID | Functional Requirement | Priority |
|---|---|---|
| FR-09 | The system shall display available appointment slots for the selected facility, department, or service. | Must Have |
| FR-10 | The system shall allow patients to submit appointment requests for available slots. | Must Have |
| FR-11 | The system shall validate appointment requests against the selected slot's availability. | Must Have |
| FR-12 | The system shall record accepted appointment requests and provide appointment confirmation information. | Must Have |
| FR-13 | The system shall allow patients to view their appointment details and appointment history. | Must Have |
| FR-14 | The system shall allow patients to request cancellation of eligible appointments according to system rules. | Must Have |

### 3.4 Staff Appointment Management and Patient Check-In

| Requirement ID | Functional Requirement | Priority |
|---|---|---|
| FR-15 | The system shall allow authorised staff to view and manage appointment records. | Must Have |
| FR-16 | The system shall allow authorised staff to verify and record eligible patient check-ins. | Must Have |
| FR-17 | The system shall validate check-in eligibility before creating a queue entry. | Must Have |

### 3.5 Queue Ticket and Queue Management

| Requirement ID | Functional Requirement | Priority |
|---|---|---|
| FR-18 | The system shall create a queue entry and generate a unique digital queue ticket for an eligible patient. | Must Have |
| FR-19 | The system shall allow patients to view their current queue position. | Must Have |
| FR-20 | The system shall allow authorised staff to view active queue entries. | Must Have |
| FR-21 | The system shall allow authorised staff to update queue ticket statuses. | Must Have |
| FR-22 | The system shall validate queue status changes according to the defined queue workflow. | Must Have |
| FR-23 | The system shall allow authorised staff to call the next eligible patient in the queue. | Must Have |
| FR-24 | The system shall display relevant queue ticket details and current status to patients. | Must Have |

### 3.6 Waiting-Time Estimation

| Requirement ID | Functional Requirement | Priority |
|---|---|---|
| FR-25 | The system shall collect or retrieve available queue-related information required for waiting-time estimation. | Should Have |
| FR-26 | The system shall validate the required prediction inputs before processing an estimate. | Should Have |
| FR-27 | The prediction component shall calculate an approximate waiting-time estimate using the available input information. | Should Have |
| FR-28 | The system shall display the available waiting-time estimate to the relevant patient. | Should Have |
| FR-29 | The system shall handle unavailable or failed prediction requests and provide an appropriate fallback message. | Should Have |
| FR-30 | The system shall allow waiting-time estimates to be refreshed when relevant queue information changes and shall identify estimates as approximate. | Should Have |

### 3.7 Notifications and Patient Feedback

| Requirement ID | Functional Requirement | Priority |
|---|---|---|
| FR-31 | The system shall provide an appointment confirmation notification after an appointment request is accepted. | Should Have |
| FR-32 | The system shall provide relevant notifications when a patient's queue status changes. | Should Have |
| FR-33 | The system shall support appointment reminder notifications for eligible appointments. | Could Have |
| FR-34 | The system shall allow patients to submit feedback through the mobile application. | Should Have |

### 3.8 Staff Dashboard

| Requirement ID | Functional Requirement | Priority |
|---|---|---|
| FR-35 | The system shall allow authorised staff to access the staff dashboard after successful authentication. | Must Have |
| FR-36 | The staff dashboard shall display an overview of relevant appointment and queue information. | Should Have |
| FR-37 | The staff dashboard shall display relevant appointment summaries. | Should Have |
| FR-38 | The staff dashboard shall display active queue summaries. | Should Have |
| FR-39 | The system shall restrict staff dashboard information and actions according to assigned permissions. | Must Have |
| FR-40 | The staff dashboard shall display relevant service-counter and service-status information. | Should Have |

### 3.9 Administration and Analytics

| Requirement ID | Functional Requirement | Priority |
|---|---|---|
| FR-41 | The system shall allow authorised administrators to manage user access roles and permissions. | Must Have |
| FR-42 | The system shall allow authorised administrators to create, view, update, and manage healthcare facilities, departments, and associated services. | Must Have |
| FR-43 | The system shall allow authorised administrators to manage staff user accounts. | Must Have |
| FR-44 | The system shall provide authorised users with basic queue-related operational analytics. | Should Have |
| FR-45 | The system shall provide authorised users with basic appointment-related summaries and analytics. | Should Have |
| FR-46 | The system shall allow authorised users to view basic operational reports through the administrator dashboard. | Should Have |

## 4. Non-Functional Requirements

Non-functional requirements describe the quality attributes and operational expectations of the QueueWise system.

### 4.1 Usability

| Requirement ID | Non-Functional Requirement |
|---|---|
| NFR-01 | The system shall provide a clear and consistent user interface across its mobile and web components. |
| NFR-02 | The system shall provide understandable navigation and labels appropriate to each user role. |
| NFR-03 | The system shall display meaningful validation messages and instructions when users provide invalid or incomplete information. |

### 4.2 Performance

| Requirement ID | Non-Functional Requirement |
|---|---|
| NFR-04 | The system should respond to normal user interactions within an acceptable time under the defined prototype test conditions. |
| NFR-05 | The system should retrieve and display appointment and queue information efficiently under the expected prototype workload. |

### 4.3 Reliability and Availability

| Requirement ID | Non-Functional Requirement |
|---|---|
| NFR-06 | The system shall handle application errors without intentionally losing previously saved valid records. |
| NFR-07 | The system shall provide appropriate error handling when backend, notification, or prediction services are unavailable. |

### 4.4 Compatibility and Responsiveness

| Requirement ID | Non-Functional Requirement |
|---|---|
| NFR-08 | The patient application shall be designed for supported Android and iOS environments. |
| NFR-09 | The web dashboards shall support modern web browsers selected for prototype testing. |
| NFR-10 | The mobile and web interfaces shall adapt to supported screen sizes and orientations where applicable. |

### 4.5 Accessibility

| Requirement ID | Non-Functional Requirement |
|---|---|
| NFR-11 | The system shall use readable text, clear visual hierarchy, and distinguishable interface elements. |
| NFR-12 | Important information shall not rely on colour alone to communicate status or meaning. |

### 4.6 Security and Privacy

| Requirement ID | Non-Functional Requirement |
|---|---|
| NFR-13 | The system shall protect authenticated functions using appropriate authentication and authorisation controls. |
| NFR-14 | The system shall restrict access to patient, appointment, and queue information according to user permissions. |

### 4.7 Maintainability and Scalability

| Requirement ID | Non-Functional Requirement |
|---|---|
| NFR-15 | The system shall use a modular structure that supports maintenance, testing, and future enhancement. |
| NFR-16 | The system should be designed so that additional facilities, departments, users, and queue records can be supported without requiring a complete redesign. |

## 5. External Interface Requirements

### 5.1 Patient Mobile Application Interface

The patient mobile application shall provide interfaces for:

- Registration and login.
- Profile management.
- Facility and department browsing.
- Service and appointment browsing.
- Appointment requests and history.
- Patient check-in.
- Digital queue ticket viewing.
- Queue position and status.
- Waiting-time estimates.
- Notifications.
- Feedback submission.

### 5.2 Staff Web Dashboard Interface

The staff dashboard shall provide interfaces for:

- Staff login.
- Appointment management.
- Patient arrival and check-in management.
- Active queue monitoring.
- Queue status updates.
- Calling the next eligible patient.
- Service-counter information.
- Operational summaries.

### 5.3 Administrator Dashboard Interface

The administrator dashboard shall provide interfaces for:

- Administrator authentication.
- Facility management.
- Department and service management.
- Staff account management.
- Role and permission management.
- Operational analytics.
- Basic reports.

### 5.4 Backend Interface

The backend shall provide the necessary services and APIs for:

- Authentication and authorisation.
- Patient and staff account information.
- Facility and department information.
- Appointment operations.
- Check-in and queue operations.
- Waiting-time prediction requests.
- Notifications.
- Feedback records.
- Analytics information.

### 5.5 Prediction API Interface

The prediction API shall:

1. Receive supported queue-related input information.
2. Validate the received input.
3. Process the input using the available estimation method or model.
4. Return an approximate waiting-time estimate when successful.
5. Return an appropriate error response when processing is unsuccessful.

## 6. Data Requirements

### 6.1 Main Data Entities

The proposed system may include the following main data entities:

| Entity | Description |
|---|---|
| User | Stores account and authentication-related information. |
| Role | Defines the user's assigned access role. |
| Patient Profile | Stores permitted patient profile information. |
| Healthcare Facility | Stores facility information. |
| Department | Stores departments associated with healthcare facilities. |
| Healthcare Service | Stores services offered by departments. |
| Appointment Slot | Stores appointment availability information. |
| Appointment | Stores patient appointment requests and records. |
| Check-In | Records eligible patient arrival and check-in information. |
| Queue Ticket | Stores digital queue ticket information. |
| Queue Record | Stores queue position, status, and related operational information. |
| Service Counter | Stores service-counter information and status. |
| Waiting-Time Estimate | Stores or returns generated waiting-time estimates. |
| Notification | Stores relevant notification information. |
| Feedback | Stores patient-submitted feedback. |
| Analytics Record | Supports the preparation of operational summaries and reports where required. |

### 6.2 Data Handling Requirements

- The system shall store only information required for the documented functionality.
- User access to records shall be controlled according to assigned permissions.
- Patients shall only access their own appointment and queue information.
- Synthetic patient information shall be used during development and testing.
- Test data shall not be represented as genuine hospital or patient data.
- Sensitive credentials shall not be stored in plain text.
- Data retention and deletion behaviour shall be considered during implementation.

## 7. System Business Rules

The following system rules supplement the business rules defined in the Business Requirements Document.

| Rule ID | System Rule |
|---|---|
| SR-01 | A user must authenticate before accessing protected system functionality. |
| SR-02 | The system must enforce role-based access permissions. |
| SR-03 | Appointment requests must reference valid facility, department, service, and appointment availability information. |
| SR-04 | The system must prevent duplicate booking of a single-capacity appointment slot. |
| SR-05 | A queue entry must be created only for an eligible appointment or an authorised queue-entry workflow. |
| SR-06 | Each queue ticket must have a unique identifier within its relevant queue context. |
| SR-07 | Queue status updates must follow the defined status transition rules. |
| SR-08 | Patients must only access their own appointment and queue information. |
| SR-09 | Waiting-time estimates must be identified as approximate and must not be treated as guaranteed service times. |
| SR-10 | The system must not provide diagnosis, treatment recommendations, or emergency medical prioritisation. |

## 8. Requirements Prioritisation

The MoSCoW prioritisation method is used to organise requirements according to their importance.

| Priority | Description | Examples |
|---|---|---|
| Must Have | Essential functionality required for the core prototype. | Authentication, appointments, check-in, queue management, and role-based access. |
| Should Have | Important functionality that improves the prototype. | Waiting-time estimates, notifications, dashboards, and analytics. |
| Could Have | Useful additional functionality that may be implemented if time permits. | Appointment reminders and additional interface enhancements. |
| Won't Have in Initial Scope | Functionality excluded from the current prototype. | Medical diagnosis, emergency triage, payment gateways, and national health record integration. |

## 9. Requirements Acceptance Criteria

The SRS requirements will be considered implemented only when the corresponding functionality has been developed and tested against suitable acceptance criteria.

The general acceptance conditions include:

- Users can complete the documented authentication workflows.
- Patients can browse the available facilities, departments, and services.
- Appointment requests are validated and recorded correctly.
- Eligible patients can check in and receive queue ticket information.
- Queue information is displayed to the correct users.
- Authorised staff can perform permitted queue operations.
- Waiting-time estimates are generated and displayed when the required inputs and services are available.
- The system handles prediction failures appropriately.
- Notifications are generated for supported events.
- Patients can submit feedback.
- Administrators can manage facilities, departments, services, and staff accounts.
- Authorised users can access the relevant analytics and reports.
- Non-functional requirements are evaluated using suitable testing methods.

Detailed, requirement-specific acceptance criteria will be documented in the User Stories and Acceptance Criteria document.

## 10. System Constraints and Limitations

The following constraints and limitations apply:

- The system is an individual portfolio prototype.
- Synthetic data will be used for development and testing.
- Real hospital operational data is not available.
- Actual healthcare workflows have not been independently verified.
- Prediction performance will depend on the available synthetic dataset.
- The prediction component will not make medical decisions.
- Backend and notification capabilities may depend on external service limitations.
- Mobile platform testing may depend on available devices and development environments.
- Real-world deployment requires appropriate institutional permission, security assessment, and operational validation.

## 11. Future Enhancements

Potential future enhancements include:

- QR-code-based check-in.
- Additional notification preferences.
- More advanced queue analytics.
- Improved prediction models using more representative authorised datasets.
- Additional accessibility and language options.
- Integration with external healthcare systems where permitted.
- Additional operational reporting features.

These enhancements are not mandatory requirements for the initial prototype unless formally added to the project scope.

## 12. Requirements Analysis Limitations

This SRS has been prepared using the approved project proposal scope, hypothetical workflows, and the intended QueueWise prototype functionality.

The following limitations apply:

- Requirements have not been validated through actual hospital stakeholder interviews.
- The requirements represent proposed system behaviour rather than an existing deployed system.
- The availability of real operational data is not assumed.
- Performance targets will need to be established and measured during implementation and testing.
- Detailed technical design decisions may refine the implementation approach without changing the intended business functionality.

Requirements will be reviewed and updated when necessary as the project progresses.

## 13. Conclusion

This Software Requirements Specification defines the functional and non-functional requirements of QueueWise.

It establishes the expected behaviour of the patient mobile application, staff dashboard, administrator dashboard, backend services, and waiting-time estimation component.

The functional requirement IDs from FR-01 to FR-46 and non-functional requirement IDs from NFR-01 to NFR-16 will provide a consistent reference for the remaining project documentation.

These requirements will guide user story preparation, use case specifications, traceability analysis, system development, and testing.

---

**End of Document**

| Field | Details |
|---|---|
| Document ID | QW-BA-005 |
| Document Version | 1.0 |
| Document Status | Initial Draft |
