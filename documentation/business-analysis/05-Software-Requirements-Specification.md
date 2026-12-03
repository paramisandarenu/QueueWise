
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

This document describes the expected system behaviour, features, user roles, system constraints, and quality requirements.

It provides a reference for system design, development, and testing.

### 1.2 System Overview

QueueWise is a proposed AI-powered smart queue and appointment management system designed for hospitals and clinics.

The system consists of three main components:

- Patient mobile application.
- Web-based staff and administration dashboard.
- Backend services with an AI-based waiting-time prediction component.

The system aims to improve appointment management, queue visibility, and waiting-time estimation.

### 1.3 Intended Audience

This document is intended for:

- Business analysts.
- Software developers.
- Software testers.
- Project managers.
- Academic evaluators.
- Other individuals interested in understanding the system requirements.

### 1.4 Scope

The SRS covers the functional and non-functional requirements of the proposed QueueWise system.

It includes user authentication, appointment management, queue management, waiting-time prediction, notifications, dashboard management, and analytics.

---

## 2. Overall Description

### 2.1 Product Perspective

QueueWise is planned as a connected software solution consisting of a mobile application and a web-based management system.

The mobile application will provide patient-facing features, while the web dashboard will support authorised staff and administrators.

The backend will manage system data and communication between the application components.

The Python-based prediction component will estimate waiting times using available queue information and historical synthetic data during development.

### 2.2 Product Components

| Component | Description | Intended Users |
|---|---|---|
| Patient Mobile Application | Provides registration, appointment booking, queue tracking, and notifications. | Patients |
| Staff Dashboard | Supports appointment, patient check-in, and queue management. | Receptionists and healthcare staff |
| Administrator Dashboard | Supports system management, user administration, and analytics. | Hospital administrators |
| Backend System | Handles application logic, authentication, and database communication. | System components |
| AI Prediction Component | Estimates patient waiting times using a Python-based algorithm. | Patient application and staff dashboard |

### 2.3 User Classes and Characteristics

| User Class | Description | Main Activities |
|---|---|---|
| Patient | A person using the system to manage appointments and monitor queues. | Register, log in, book appointments, check in, view queue status. |
| Receptionist | A staff member responsible for managing patient appointments and queue activities. | Manage appointments, register arrivals, update queue information. |
| Doctor / Healthcare Staff | A healthcare professional who needs relevant queue information. | View assigned queue information and update service progress. |
| Hospital Administrator | A person responsible for overseeing system operations. | Manage users, services, and operational reports. |
| System Administrator | A person responsible for technical system administration. | Manage system configuration and access permissions. |

### 2.4 Operating Environment

The proposed system is expected to operate in the following environments:

| Component | Proposed Environment |
|---|---|
| Patient Application | Android and iOS mobile devices |
| Staff Dashboard | Modern desktop and laptop web browsers |
| Backend | Cloud-hosted backend services |
| Database | PostgreSQL |
| AI Component | Python execution environment |
| Development Environment | Visual Studio Code |

### 2.5 Design and Implementation Constraints

- The mobile application is planned using React Native, Expo, and TypeScript.
- The web dashboard is planned using React and TypeScript.
- Supabase and PostgreSQL are proposed for backend services and database management.
- Python will be used to develop the waiting-time prediction component.
- FastAPI is proposed for exposing prediction functionality through an API.
- The initial project will use synthetic data.
- The project will be developed independently without access to a real hospital environment.
- External services and tools should be selected with consideration for free-tier availability and usage limits.

### 2.6 Assumptions and Dependencies

- Users will have access to a compatible mobile device or computer.
- Internet connectivity will be available for online system operations.
- Users will provide the information required for their respective activities.
- Staff members will have appropriate permissions to access management features.
- Synthetic queue data will be available for initial prediction model development.
- External services may have availability, configuration, and usage limitations.

---

## 3. Functional Requirements

Functional requirements describe the operations and features that the QueueWise system must provide.

### 3.1 User Registration and Authentication

| Requirement ID | Requirement Description | Priority |
|---|---|---|
| FR-01 | The system shall allow patients to create an account using the required registration information. | High |
| FR-02 | The system shall allow registered users to log in using valid credentials. | High |
| FR-03 | The system shall validate user credentials before granting access. | High |
| FR-04 | The system shall allow users to log out securely. | High |
| FR-05 | The system shall support role-based access for authorised system users. | High |
| FR-06 | The system shall allow users to manage permitted profile information. | Medium |

### 3.2 Appointment Management

| Requirement ID | Requirement Description | Priority |
|---|---|---|
| FR-07 | The system shall allow patients to view available healthcare services. | High |
| FR-08 | The system shall allow patients to view available appointment dates and time slots. | High |
| FR-09 | The system shall allow patients to book appointments. | High |
| FR-10 | The system shall generate a unique reference for each confirmed appointment. | High |
| FR-11 | The system shall display appointment details to the relevant patient. | High |
| FR-12 | The system shall allow patients to view their upcoming appointments. | High |
| FR-13 | The system shall allow patients to cancel appointments according to configured rules. | Medium |
| FR-14 | The system shall allow authorised staff to view and manage appointments. | High |

### 3.3 Patient Check-In and Queue Management

| Requirement ID | Requirement Description | Priority |
|---|---|---|
| FR-15 | The system shall allow authorised staff to record patient arrivals and check-ins. | High |
| FR-16 | The system shall create a queue entry for an eligible checked-in patient. | High |
| FR-17 | The system shall assign a unique queue reference to each queue entry. | High |
| FR-18 | The system shall maintain the queue position of active patients according to configured queue rules. | High |
| FR-19 | The system shall allow authorised staff to view active queue entries. | High |
| FR-20 | The system shall allow authorised staff to update queue statuses. | High |
| FR-21 | The system shall support the queue statuses Waiting, Called, In Service, Completed, and Cancelled. | High |
| FR-22 | The system shall update queue information when relevant queue activities occur. | High |
| FR-23 | The system shall allow authorised staff to manage eligible queue entries. | Medium |

### 3.4 AI-Based Waiting-Time Prediction

| Requirement ID | Requirement Description | Priority |
|---|---|---|
| FR-24 | The system shall collect the queue information required for waiting-time estimation. | High |
| FR-25 | The prediction component shall use relevant input features such as the number of patients ahead, active service counters, and estimated service duration. | High |
| FR-26 | The prediction component shall generate an estimated waiting time for an eligible queue entry. | High |
| FR-27 | The system shall display the estimated waiting time to the patient. | High |
| FR-28 | The system shall update waiting-time estimates when relevant queue information changes. | Medium |
| FR-29 | The system shall identify when a prediction cannot be generated and provide an appropriate fallback message. | Medium |
| FR-30 | The system shall treat waiting-time predictions as estimates rather than guaranteed waiting times. | High |

### 3.5 Notifications

| Requirement ID | Requirement Description | Priority |
|---|---|---|
| FR-31 | The system shall provide appointment confirmation information after a successful booking. | High |
| FR-32 | The system shall provide relevant queue status updates to patients. | Medium |
| FR-33 | The system shall notify patients when their queue status changes to Called. | Medium |
| FR-34 | The system shall provide appointment reminders if the notification feature is enabled. | Low |

### 3.6 Staff Dashboard

| Requirement ID | Requirement Description | Priority |
|---|---|---|
| FR-35 | The system shall provide authorised staff with access to the staff dashboard. | High |
| FR-36 | The dashboard shall display relevant appointment information. | High |
| FR-37 | The dashboard shall display active queue information. | High |
| FR-38 | The dashboard shall allow authorised staff to manage patient check-ins. | High |
| FR-39 | The dashboard shall allow authorised staff to update queue progress. | High |
| FR-40 | The dashboard shall display waiting-time estimates for relevant queue entries. | Medium |

### 3.7 Administrator Dashboard and Analytics

| Requirement ID | Requirement Description | Priority |
|---|---|---|
| FR-41 | The system shall provide authorised administrators with access to administration features. | High |
| FR-42 | The system shall allow administrators to manage available healthcare services. | Medium |
| FR-43 | The system shall allow administrators to manage authorised user accounts and roles. | High |
| FR-44 | The system shall display queue-related summary information. | Medium |
| FR-45 | The system shall provide reports based on available appointment and queue records. | Medium |
| FR-46 | The system shall provide analytical information such as appointment totals and queue activity summaries. | Medium |

---

## 4. Non-Functional Requirements

Non-functional requirements describe the quality attributes and operational expectations of the system.

| Requirement ID | Category | Requirement Description |
|---|---|---|
| NFR-01 | Performance | The system should respond to common user actions within an acceptable time under normal operating conditions. |
| NFR-02 | Performance | Queue information should be updated promptly when relevant changes occur. |
| NFR-03 | Security | The system shall require authentication for protected user functions. |
| NFR-04 | Security | Passwords shall not be stored as plain text. |
| NFR-05 | Security | The system shall enforce role-based access permissions. |
| NFR-06 | Privacy | The system shall restrict access to patient information to authorised users. |
| NFR-07 | Reliability | The system should handle unexpected errors without exposing sensitive information. |
| NFR-08 | Availability | Online features should be available when the required backend services are operational. |
| NFR-09 | Usability | The user interface should be clear and easy to navigate. |
| NFR-10 | Accessibility | The interface should use readable text, sufficient contrast, and clear interaction elements. |
| NFR-11 | Compatibility | The mobile application should support its selected target Android and iOS versions. |
| NFR-12 | Compatibility | The web dashboard should support modern web browsers. |
| NFR-13 | Maintainability | The system should use a modular structure to support future changes. |
| NFR-14 | Scalability | The architecture should allow future expansion of users, services, and queue records. |
| NFR-15 | Data Integrity | The system should maintain consistent appointment and queue records. |
| NFR-16 | Auditability | Important administrative and queue-management activities should be recorded where appropriate. |

---

## 5. External Interface Requirements

### 5.1 User Interface Requirements

The system should provide the following interfaces:

- Patient mobile application interface.
- Staff dashboard interface.
- Administrator dashboard interface.
- Login and registration interfaces.
- Appointment booking interface.
- Queue tracking interface.
- Waiting-time prediction display.
- Analytics and reporting interface.

The user interface should follow the QueueWise visual identity and provide consistent navigation across the system.

### 5.2 Software Interface Requirements

| Interface | Purpose |
|---|---|
| Supabase Services | Authentication, backend services, and database connectivity. |
| PostgreSQL Database | Storage and management of system records. |
| FastAPI | Communication with the Python prediction component. |
| Python Prediction Model | Waiting-time estimation. |
| Notification Service | Delivery of supported appointment and queue notifications. |

### 5.3 Communication Interface Requirements

- The mobile application and web dashboard shall communicate with backend services through supported network interfaces.
- API communication should use secure HTTPS connections in deployed environments.
- The system should validate data received through API requests.
- Appropriate error responses should be returned when requests cannot be processed.

---

## 6. Data Requirements

### 6.1 Main Data Entities

| Entity | Description |
|---|---|
| User | Stores user account and authentication-related profile information. |
| Patient | Stores patient-related profile information required by the application. |
| Staff | Stores staff profile and role-related information. |
| Service | Stores available healthcare service information. |
| Appointment | Stores appointment details and booking status. |
| Queue | Stores queue-related information. |
| Queue Entry | Stores individual patient queue records and statuses. |
| Prediction | Stores waiting-time estimates and relevant prediction information. |
| Notification | Stores notification records and delivery-related information. |

The final database structure will be defined during the system design and database modelling phase.

### 6.2 Data Validation

The system should:

- Validate required fields before saving records.
- Reject invalid appointment dates and times.
- Prevent duplicate references where uniqueness is required.
- Validate user input before processing requests.
- Maintain appropriate relationships between related records.
- Prevent unauthorised modification of protected information.

### 6.3 Data Privacy

The system should:

- Collect only information necessary for its intended functions.
- Restrict patient information to authorised users.
- Protect sensitive information during storage and transmission.
- Avoid exposing personal information in error messages or application logs.
- Use synthetic data for portfolio development and demonstration.

---

## 7. Business Rules

The following rules define important system-level conditions.

| Rule ID | Business Rule |
|---|---|
| SR-01 | Only authenticated users shall access protected system functions. |
| SR-02 | Users shall only access functions permitted by their assigned roles. |
| SR-03 | A patient must have an eligible appointment before completing the relevant appointment check-in process. |
| SR-04 | A queue entry shall be created only after the required check-in conditions are satisfied. |
| SR-05 | Each appointment and queue entry shall have a unique reference. |
| SR-06 | Queue status changes shall follow the permitted status transition rules. |
| SR-07 | Completed or cancelled queue entries shall not be treated as active waiting entries. |
| SR-08 | Waiting-time estimates shall be based on available queue information and prediction inputs. |
| SR-09 | The system shall identify unavailable or invalid prediction results appropriately. |
| SR-10 | Administrative operations shall be restricted to authorised roles. |

---

## 8. System Constraints and Limitations

The initial implementation has the following constraints:

1. The system is being developed as an individual portfolio project.
2. No real hospital integration is included in the initial scope.
3. Synthetic data will be used for development, demonstrations, and testing.
4. Waiting-time prediction performance cannot be considered validated for real healthcare operations.
5. Real-time features will depend on the capabilities and limitations of the selected backend services.
6. Third-party services may impose free-tier usage limits.
7. Actual deployment in a healthcare environment would require additional security, privacy, operational, and regulatory assessments.

---

## 9. Requirements Prioritisation

The MoSCoW method is used to classify requirements according to their importance.

| Priority | Meaning |
|---|---|
| Must Have | Essential for the initial usable system. |
| Should Have | Important but not essential for the first implementation. |
| Could Have | Useful additional functionality. |
| Won't Have Now | Outside the current development scope. |

The priority values assigned to individual requirements in this document will guide implementation planning.

Requirements may be reviewed and reprioritised as development progresses.

---

## 10. Acceptance Criteria

The following high-level acceptance conditions will be used to assess the completed system features.

| Area | Acceptance Criteria |
|---|---|
| Authentication | Users can register, log in, and log out using valid information. |
| Appointment Management | Patients can create and view appointment records. |
| Check-In | Eligible appointments can be checked in through authorised staff functions. |
| Queue Management | Queue entries can be created and their statuses updated correctly. |
| Waiting-Time Prediction | The prediction component can generate an estimate using valid input data. |
| Queue Tracking | Patients can view their current queue information. |
| Notifications | Supported notifications can be generated for relevant events. |
| Staff Dashboard | Authorised staff can access relevant appointment and queue functions. |
| Administration | Authorised administrators can access management and reporting features. |
| Security | Protected functions enforce authentication and role-based permissions. |

These criteria will be expanded into detailed test cases during the testing phase.

---

## 11. Future Enhancements

The following features may be considered beyond the initial implementation:

- Multi-hospital and multi-clinic support.
- Advanced machine learning models.
- More detailed queue performance analytics.
- Additional notification channels.
- Advanced appointment scheduling options.
- Integration with external healthcare systems.
- More comprehensive accessibility features.

These features are not guaranteed to be included in the initial release.

---

## 12. Requirements Analysis Limitations

This SRS is prepared as part of an individual portfolio project.

The requirements are based on the project's defined scope, hypothetical user needs, and assumed healthcare workflows.

No requirements have been confirmed through direct consultation with actual hospitals, patients, or healthcare professionals.

The requirements may be refined during design, development, and simulated testing.

A real-world implementation would require stakeholder consultation, operational validation, and appropriate healthcare-related compliance assessments.

---

## 13. Conclusion

This Software Requirements Specification defines the proposed functional and non-functional requirements of QueueWise.

It provides a structured foundation for designing and developing the patient mobile application, staff and administrator dashboard, backend services, and AI-based waiting-time prediction component.

The document will guide the next stages of system design, implementation, and testing.

---

**End of Document**

| Field | Details |
|---|---|
| Project | QueueWise |
| Document | Software Requirements Specification |
| Document ID | QW-BA-005 |
| Version | 1.0 |
| Status | Initial Draft |