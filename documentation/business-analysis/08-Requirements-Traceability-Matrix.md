
# QueueWise – Requirements Traceability Matrix

## Document Information

| Field | Details |
|---|---|
| Project Name | QueueWise |
| Document Name | Requirements Traceability Matrix |
| Document ID | QW-BA-008 |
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

The purpose of this document is to establish traceability between the business requirements, functional requirements, user stories, use cases, and planned test cases of the QueueWise system.

The Requirements Traceability Matrix (RTM) helps ensure that identified requirements are addressed throughout the software development lifecycle.

It also supports requirements coverage analysis, change management, testing, and verification.

### 1.2 Scope

This document covers the requirements associated with the following QueueWise modules:

- User authentication and profile management.
- Healthcare service management.
- Appointment management.
- Patient check-in.
- Queue management.
- AI-based waiting-time prediction.
- Notifications.
- Staff dashboard.
- Administration and analytics.
- System configuration.

### 1.3 Objectives

The main objectives of this RTM are to:

1. Establish relationships between business and system requirements.
2. Connect functional requirements with relevant user stories and use cases.
3. Identify planned testing coverage.
4. Support requirement completeness checks.
5. Identify requirements that may need further refinement.
6. Help manage changes during development.

---

## 2. Traceability Approach

QueueWise uses a forward and backward requirements traceability approach.

### 2.1 Forward Traceability

Forward traceability ensures that each identified requirement is connected to its planned implementation and verification activities.

Example:

Business Requirement → Functional Requirement → User Story → Use Case → Test Case

### 2.2 Backward Traceability

Backward traceability ensures that each planned system feature and test case can be linked to an identified requirement.

This helps identify unnecessary functionality and test cases that are not supported by documented requirements.

### 2.3 Traceability Identifiers

The following identifiers are used throughout the QueueWise project documentation.

| Requirement / Artifact | Identifier Format | Example |
|---|---|---|
| Business Requirement | BR | BR-01 |
| Functional Requirement | FR | FR-01 |
| Non-Functional Requirement | NFR | NFR-01 |
| User Story | US | US-01 |
| Epic | EP | EP-01 |
| Use Case | UC | UC-01 |
| Test Case | TC | TC-01 |
| Business Objective | BO | BO-01 |

---

## 3. Business Objective to Business Requirement Traceability

This section connects the business objectives defined in the Business Requirements Document with the relevant business requirements.

| Business Objective | Related Business Requirements | Description |
|---|---|---|
| BO-01 | BR-01, BR-02 | Improve appointment management through digital appointment services. |
| BO-02 | BR-03 | Support patient check-in and queue registration. |
| BO-03 | BR-04, BR-05 | Provide queue monitoring and queue status management. |
| BO-04 | BR-06 | Provide estimated waiting-time information using a prediction component. |
| BO-05 | BR-07 | Support appointment and queue-related notifications. |
| BO-06 | BR-08 | Provide staff and administrative management capabilities. |
| BO-07 | BR-09 | Provide analytics and reporting functionality. |
| BO-08 | BR-10 | Support secure, reliable, and accessible system operation. |

---

## 4. Business Requirement to Functional Requirement Traceability

The following matrix connects the business requirements with their supporting functional requirements.

| Business Requirement | Related Functional Requirements | Description |
|---|---|---|
| BR-01 | FR-01, FR-02, FR-03, FR-04, FR-05, FR-06 | Support user registration, authentication, role-based access, logout, and profile management. |
| BR-02 | FR-07, FR-08, FR-09, FR-10, FR-11, FR-12, FR-13, FR-14 | Support healthcare service browsing and appointment management. |
| BR-03 | FR-15, FR-16, FR-17 | Support patient check-in and queue entry creation. |
| BR-04 | FR-18, FR-19, FR-20, FR-21, FR-22, FR-23 | Support queue tracking, monitoring, and status management. |
| BR-05 | FR-19, FR-20, FR-21, FR-23 | Support operational queue management by authorised staff. |
| BR-06 | FR-24, FR-25, FR-26, FR-27, FR-28, FR-29, FR-30 | Support estimated waiting-time generation and updates. |
| BR-07 | FR-31, FR-32, FR-33, FR-34 | Support appointment and queue-related notifications. |
| BR-08 | FR-35, FR-36, FR-37, FR-38, FR-39, FR-40, FR-41, FR-42, FR-43 | Support staff dashboards, administration, and access management. |
| BR-09 | FR-44, FR-45, FR-46 | Support analytics and reporting. |
| BR-10 | NFR-01 to NFR-16 | Support the non-functional quality requirements of the system. |

---

## 5. Functional Requirement Traceability Matrix

This section provides detailed relationships between functional requirements, user stories, and use cases.

### 5.1 Authentication and Profile Management

| FR ID | Functional Requirement | User Story | Use Case |
|---|---|---|---|
| FR-01 | Patient registration | US-01 | UC-01 |
| FR-02 | User login | US-02 | UC-02 |
| FR-03 | Authentication validation | US-02 | UC-02 |
| FR-04 | User logout | US-03 | UC-02 |
| FR-05 | Role-based access control | US-02, US-16, US-22, US-25 | UC-02, UC-15, UC-19, UC-21 |
| FR-06 | Patient profile management | US-04 | UC-03 |

### 5.2 Appointment Management

| FR ID | Functional Requirement | User Story | Use Case |
|---|---|---|---|
| FR-07 | View healthcare services | US-05 | UC-04 |
| FR-08 | View available appointment slots | US-06 | UC-05 |
| FR-09 | Book appointments | US-07 | UC-06 |
| FR-10 | Generate appointment reference and confirmation | US-07, US-19 | UC-06, UC-18 |
| FR-11 | View patient appointments | US-08 | UC-07 |
| FR-12 | Display appointment details and statuses | US-08 | UC-07 |
| FR-13 | Cancel eligible appointments | US-09 | UC-08 |
| FR-14 | Staff appointment management | US-10 | UC-09 |

### 5.3 Patient Check-In and Queue Management

| FR ID | Functional Requirement | User Story | Use Case |
|---|---|---|---|
| FR-15 | Patient appointment check-in | US-11 | UC-10 |
| FR-16 | Validate check-in and queue eligibility | US-11, US-12 | UC-10, UC-11 |
| FR-17 | Create queue entries | US-12 | UC-11 |
| FR-18 | Display patient queue position | US-13 | UC-12 |
| FR-19 | Display active queue entries | US-14, US-16 | UC-13, UC-15 |
| FR-20 | Update queue status | US-15 | UC-14 |
| FR-21 | Validate queue status transitions | US-15 | UC-14 |
| FR-22 | Refresh patient queue information | US-13 | UC-12 |
| FR-23 | Manage queue entry completion and cancellation | US-15 | UC-14 |

### 5.4 Waiting-Time Prediction

| FR ID | Functional Requirement | User Story | Use Case |
|---|---|---|---|
| FR-24 | Generate waiting-time estimates | US-17 | UC-16 |
| FR-25 | Use queue-related prediction inputs | US-17 | UC-16 |
| FR-26 | Process prediction information | US-17 | UC-16 |
| FR-27 | Display waiting-time estimates | US-17 | UC-17 |
| FR-28 | Update waiting-time estimates | US-18 | UC-16, UC-17 |
| FR-29 | Handle unavailable prediction results | US-18 | UC-16, UC-17 |
| FR-30 | Identify estimates as approximate values | US-17 | UC-17 |

### 5.5 Notifications

| FR ID | Functional Requirement | User Story | Use Case |
|---|---|---|---|
| FR-31 | Appointment confirmation notification | US-19 | UC-06, UC-18 |
| FR-32 | Queue status notification | US-20 | UC-14, UC-18 |
| FR-33 | Queue-related notification updates | US-20 | UC-18 |
| FR-34 | Appointment reminders | US-21 | UC-18 |

### 5.6 Staff Dashboard and Administration

| FR ID | Functional Requirement | User Story | Use Case |
|---|---|---|---|
| FR-35 | Staff dashboard access | US-22 | UC-19 |
| FR-36 | Display dashboard information | US-23 | UC-19 |
| FR-37 | Display appointment summaries | US-23 | UC-19 |
| FR-38 | Display queue summaries | US-23 | UC-19 |
| FR-39 | Provide role-specific dashboard information | US-22, US-23 | UC-19 |
| FR-40 | Support dashboard information updates | US-23 | UC-19 |
| FR-41 | Manage user accounts | US-25 | UC-21, UC-23 |
| FR-42 | Manage healthcare services | US-24 | UC-20 |
| FR-43 | Manage user roles and permissions | US-25 | UC-21, UC-23 |

### 5.7 Analytics and Reports

| FR ID | Functional Requirement | User Story | Use Case |
|---|---|---|---|
| FR-44 | Generate appointment analytics | US-26 | UC-22 |
| FR-45 | Generate queue analytics | US-26 | UC-22 |
| FR-46 | Display reports and summary information | US-26 | UC-22 |

---

## 6. Non-Functional Requirement Traceability

Non-functional requirements describe the quality attributes and operational expectations of QueueWise.

| NFR ID | Requirement Area | Related System Components | Planned Verification |
|---|---|---|---|
| NFR-01 | Performance | Mobile application and dashboard | Performance testing |
| NFR-02 | Security | Authentication and access control | Security testing |
| NFR-03 | Usability | Mobile application and dashboard | Usability evaluation |
| NFR-04 | Reliability | Backend and database | Reliability testing |
| NFR-05 | Availability | Backend services | Availability checks |
| NFR-06 | Scalability | Backend and database | Scalability analysis |
| NFR-07 | Maintainability | Application components | Code and design review |
| NFR-08 | Compatibility | Mobile application and web dashboard | Compatibility testing |
| NFR-09 | Data Integrity | Database | Data validation testing |
| NFR-10 | Privacy | Patient information handling | Privacy review |
| NFR-11 | Accessibility | User interfaces | Accessibility evaluation |
| NFR-12 | Responsiveness | Mobile and web interfaces | Responsive layout testing |
| NFR-13 | Error Handling | Application and backend | Error handling tests |
| NFR-14 | Backup and Recovery | Database | Backup and recovery checks |
| NFR-15 | Prediction Processing | AI prediction component | Model evaluation |
| NFR-16 | Data Consistency | Backend and database | Data consistency testing |

---

## 7. User Story to Use Case Traceability

This section connects the Agile user stories with their corresponding use case specifications.

| User Story ID | User Story Name | Use Case ID |
|---|---|---|
| US-01 | Patient Registration | UC-01 |
| US-02 | User Login | UC-02 |
| US-03 | User Logout | UC-02 |
| US-04 | Profile Management | UC-03 |
| US-05 | View Healthcare Services | UC-04 |
| US-06 | View Available Appointment Slots | UC-05 |
| US-07 | Book an Appointment | UC-06 |
| US-08 | View Appointments | UC-07 |
| US-09 | Cancel an Appointment | UC-08 |
| US-10 | Staff Appointment Management | UC-09 |
| US-11 | Patient Check-In | UC-10 |
| US-12 | Queue Entry Creation | UC-11 |
| US-13 | View Queue Position | UC-12 |
| US-14 | View Active Queue | UC-13 |
| US-15 | Update Queue Status | UC-14 |
| US-16 | View Queue Information as Healthcare Staff | UC-15 |
| US-17 | Generate Waiting-Time Estimate | UC-16, UC-17 |
| US-18 | Update Waiting-Time Estimate | UC-16, UC-17 |
| US-19 | Appointment Confirmation Notification | UC-06, UC-18 |
| US-20 | Queue Status Notification | UC-14, UC-18 |
| US-21 | Appointment Reminder | UC-18 |
| US-22 | Access Staff Dashboard | UC-19 |
| US-23 | View Dashboard Information | UC-19 |
| US-24 | Manage Healthcare Services | UC-20 |
| US-25 | Manage User Accounts and Roles | UC-21 |
| US-26 | View Analytics and Reports | UC-22 |

---

## 8. Test Case Traceability Approach

Test cases will be created during the testing preparation and implementation stages.

Each test case will be linked to one or more functional or non-functional requirements.

The following identifiers are proposed for the test case register:

| Test Case ID | Test Area | Related Requirements |
|---|---|---|
| TC-01 | Patient registration | FR-01 |
| TC-02 | User login validation | FR-02, FR-03 |
| TC-03 | User logout | FR-04 |
| TC-04 | Role-based access | FR-05 |
| TC-05 | Profile management | FR-06 |
| TC-06 | View healthcare services | FR-07 |
| TC-07 | Appointment slot availability | FR-08 |
| TC-08 | Appointment booking | FR-09, FR-10 |
| TC-09 | View appointments | FR-11, FR-12 |
| TC-10 | Appointment cancellation | FR-13 |
| TC-11 | Staff appointment management | FR-14 |
| TC-12 | Patient check-in | FR-15, FR-16 |
| TC-13 | Queue entry creation | FR-17 |
| TC-14 | Patient queue tracking | FR-18, FR-22 |
| TC-15 | Active queue display | FR-19 |
| TC-16 | Queue status management | FR-20, FR-21, FR-23 |
| TC-17 | Waiting-time prediction | FR-24, FR-25, FR-26 |
| TC-18 | Waiting-time estimate display | FR-27, FR-30 |
| TC-19 | Waiting-time estimate updates | FR-28, FR-29 |
| TC-20 | Appointment notifications | FR-31, FR-34 |
| TC-21 | Queue notifications | FR-32, FR-33 |
| TC-22 | Staff dashboard access | FR-35, FR-39 |
| TC-23 | Dashboard summaries | FR-36, FR-37, FR-38, FR-40 |
| TC-24 | Healthcare service management | FR-42 |
| TC-25 | User account and role management | FR-41, FR-43 |
| TC-26 | Analytics and reports | FR-44, FR-45, FR-46 |
| TC-27 | System configuration | FR-41, FR-43 |
| TC-28 | Security and access checks | NFR-02 |
| TC-29 | Data integrity checks | NFR-09, NFR-16 |
| TC-30 | Responsive interface checks | NFR-08, NFR-11, NFR-12 |
| TC-31 | Prediction model evaluation | NFR-15 |
| TC-32 | Error handling checks | NFR-13 |

**Note:** These are planned test case identifiers and test areas. Detailed test steps, test data, expected results, and actual execution outcomes will be documented in the Test Plan and Test Cases document.

Testing will initially use synthetic data and simulated scenarios. No real hospital acceptance or user validation is claimed.

---

## 9. Requirements Coverage Analysis

The following table summarises the planned traceability coverage.

| Requirement Category | Total Identified | Traceability Target |
|---|---:|---|
| Business Requirements | 10 | Linked to business objectives and functional requirements |
| Functional Requirements | 46 | Linked to user stories, use cases, and planned tests |
| Non-Functional Requirements | 16 | Linked to verification activities |
| User Stories | 26 | Linked to use cases |
| Use Cases | 23 | Linked to requirements and actors |
| Planned Test Cases | 32 | Linked to requirements |

### 9.1 Coverage Status

The current document establishes an initial planned traceability structure.

The following status values will be used during development:

| Status | Meaning |
|---|---|
| Not Started | The requirement has not entered implementation or verification. |
| In Progress | The requirement is currently being implemented or reviewed. |
| Implemented | The planned functionality has been developed. |
| Tested | The requirement has passed its applicable planned tests. |
| Blocked | Progress is prevented by an unresolved issue or dependency. |
| Deferred | The requirement has been postponed to a later development stage. |

**Current Status:** Initial traceability mapping prepared. Implementation and test execution have not yet been completed.

---

## 10. Requirements Change Management

Changes to documented requirements may occur during system design and implementation.

The following approach will be used to manage requirement changes:

1. Identify the requirement that needs modification.
2. Record the reason for the proposed change.
3. Review the impact on related business requirements.
4. Identify affected functional requirements and user stories.
5. Identify affected use cases and test cases.
6. Update the relevant project documents.
7. Record the revised requirement information.
8. Verify that the updated traceability links remain consistent.

A change should not be treated as completed until the affected documentation and related implementation or testing activities have been reviewed.

---

## 11. Assumptions and Limitations

- This RTM is based on the current QueueWise project documentation.
- The requirements are proposed for an individual portfolio project.
- Business requirements and workflows have not been validated through actual hospital stakeholder consultation.
- User stories and use cases represent the intended system behaviour.
- Test cases are planned and have not yet been executed.
- Test results will be updated during implementation and testing.
- Synthetic data will be used for development and demonstration.
- Traceability relationships may be refined when detailed system design is completed.
- Requirements with indirect or incomplete mappings will be reviewed during subsequent development stages.

---

## 12. Conclusion

This Requirements Traceability Matrix establishes the relationships between QueueWise business objectives, business requirements, functional requirements, non-functional requirements, user stories, use cases, and planned test cases.

It provides a structured method for monitoring requirement coverage and supporting verification throughout the development lifecycle.

The RTM will be maintained and updated as requirements are refined, features are implemented, and testing activities are completed.

---

**End of Document**

| Field | Details |
|---|---|
| Document ID | QW-BA-008 |
| Document Version | 1.0 |
| Document Status | Initial Draft |
