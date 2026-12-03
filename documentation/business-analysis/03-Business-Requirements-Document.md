
# QueueWise – Business Requirements Document (BRD)

## Document Information

| Field | Details |
|---|---|
| Project Name | QueueWise |
| Document Name | Business Requirements Document |
| Document ID | QW-BA-003 |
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

### 1.1 Purpose of the Document

The purpose of this Business Requirements Document (BRD) is to define the business needs, objectives, scope, and high-level requirements of QueueWise.

This document provides an initial understanding of the proposed system and establishes a foundation for detailed requirements analysis, system design, and software development.

It describes what the proposed system aims to achieve from a business perspective rather than specifying detailed technical implementation.

### 1.2 Project Background

QueueWise is a proposed AI-powered smart queue and appointment management system designed for hospitals and clinics.

Traditional or manually managed queue processes may create challenges for patients and healthcare staff, including limited visibility into queue progress, uncertainty about waiting times, and difficulties monitoring appointments.

QueueWise aims to address these potential challenges through a centralized digital solution that combines patient appointment management, queue monitoring, waiting-time estimation, and operational analytics.

These challenges are identified as potential business problems for the project. They have not been validated through real hospital research or stakeholder interviews.

### 1.3 Business Context

The proposed system will support three main user groups:

- Patients who need to book appointments and monitor queue information.
- Hospital staff who manage appointments and patient queues.
- Administrators who monitor system activities and operational information.

The system will use a mobile application for patients and a web-based dashboard for authorized staff and administrators.

## 2. Business Problem Statement

Patients may experience uncertainty about appointment schedules, queue positions, and expected waiting times when using hospital or clinic services.

Healthcare staff may also face difficulties managing appointments and monitoring queue activities through manual or disconnected processes.

Administrators may need better access to summarized information to understand queue activities and service performance.

QueueWise proposes a centralized digital solution to support these activities through appointment management, queue monitoring, estimated waiting-time prediction, and analytics.

The identified problems represent hypothetical business scenarios rather than confirmed problems reported by a real healthcare organization.

## 3. Business Objectives

The main business objectives of QueueWise are:

| Objective ID | Business Objective |
|---|---|
| BO-01 | Improve patient access to appointment information. |
| BO-02 | Provide patients with visibility into their queue positions. |
| BO-03 | Provide estimated waiting-time information to support patient planning. |
| BO-04 | Support healthcare staff in managing appointments and queues. |
| BO-05 | Provide administrators with centralized operational information. |
| BO-06 | Use data-driven prediction to estimate patient waiting times. |
| BO-07 | Provide analytical reports to support operational monitoring. |
| BO-08 | Improve the accessibility and organization of queue-related information. |

## 4. Proposed Business Solution

QueueWise will provide a digital platform with the following main capabilities.

### 4.1 Patient Mobile Application

The patient mobile application will allow users to:

- Create an account and log in.
- View available healthcare facilities and services.
- View appointment availability.
- Book appointments.
- View upcoming and previous appointments.
- Monitor queue positions.
- View estimated waiting times.
- Receive relevant appointment and queue notifications where supported.

### 4.2 Staff Management Dashboard

The staff dashboard will allow authorized staff to:

- View scheduled appointments.
- Manage appointment information.
- Add eligible patients to queues.
- Update queue status.
- Manage service counters.
- Monitor waiting patients.
- View relevant waiting-time estimates.

### 4.3 Administrator Dashboard

The administrator dashboard will allow authorized administrators to:

- View system activity summaries.
- Monitor appointments and queue information.
- Manage user roles and permissions.
- Manage services and counters.
- Access analytical charts and reports.
- Review queue-related performance information.

### 4.4 AI-Based Waiting-Time Prediction

QueueWise will include a Python-based component to estimate patient waiting times.

The initial solution will use a self-developed prediction algorithm and synthetic queue data.

Potential prediction inputs include:

- Number of patients ahead in the queue.
- Number of active service counters.
- Average service duration.
- Historical queue information.
- Day of the week.
- Time of day.

The prediction component may be enhanced using machine learning techniques during development.

The estimates will be presented as approximate waiting times and will not guarantee actual service times.

## 5. Business Scope

### 5.1 In Scope

The initial project scope includes:

1. Patient account registration and authentication.
2. Appointment booking and management.
3. Queue position monitoring.
4. Estimated waiting-time prediction.
5. Staff appointment and queue management.
6. Service counter management.
7. Administrator dashboard.
8. User and role management.
9. Queue analytics and reporting.
10. Backend and database development.
11. Appropriate security and access control.
12. Testing and project documentation.

### 5.2 Out of Scope

The following items are excluded from the initial project:

- Medical diagnosis and treatment recommendations.
- Electronic medical record management.
- Prescription management.
- Online payment processing.
- Integration with real hospital information systems.
- Real hospital deployment.
- Processing real patient medical records.
- Direct communication with external healthcare databases.

These features may be considered in future versions if the project scope and available resources permit.

## 6. Business Requirements

The following high-level business requirements describe what QueueWise should achieve.

| Requirement ID | Business Requirement | Priority |
|---|---|---|
| BR-01 | The system shall provide patients with access to a digital platform for appointment management. | High |
| BR-02 | The system shall allow patients to view their appointment information. | High |
| BR-03 | The system shall provide patients with information about their queue positions. | High |
| BR-04 | The system shall provide estimated waiting-time information. | High |
| BR-05 | The system shall support authorized staff in managing patient queues. | High |
| BR-06 | The system shall support appointment and service counter management. | High |
| BR-07 | The system shall provide administrators with an overview of appointment and queue activities. | High |
| BR-08 | The system shall support role-based access to system functions. | High |
| BR-09 | The system shall provide analytical information about queue activities. | Medium |
| BR-10 | The system shall support notifications for relevant appointment and queue updates. | Medium |

## 7. Business Rules

The following preliminary business rules will guide the proposed system.

| Rule ID | Business Rule |
|---|---|
| RULE-01 | A patient must have an account to access account-based appointment services. |
| RULE-02 | A patient must select an available service and appointment slot when booking an appointment. |
| RULE-03 | Appointment availability must be checked before confirming a booking. |
| RULE-04 | Queue positions must be determined using the applicable queue management rules. |
| RULE-05 | Only authorized staff members may update queue information. |
| RULE-06 | Only authorized administrators may manage user roles and system configurations. |
| RULE-07 | Waiting-time predictions must be presented as estimates rather than guaranteed service times. |
| RULE-08 | Users must only access functions permitted by their assigned roles. |
| RULE-09 | Queue information should be updated when relevant queue activities occur. |
| RULE-10 | Synthetic data must be clearly identified when used for development, demonstration, or evaluation. |

These rules are initial assumptions and may be refined during detailed requirements analysis.

## 8. Stakeholder Requirements

The main stakeholder needs identified in the Stakeholder Analysis are summarized below.

| Stakeholder | Business Need |
|---|---|
| Patients | Convenient appointment booking and queue monitoring. |
| Receptionists | Efficient appointment and queue management. |
| Doctors and Healthcare Staff | Access to relevant queue information. |
| Hospital Administrators | Centralized monitoring and reporting. |
| System Administrators | User and permission management. |
| IT Support Personnel | Technical maintenance and troubleshooting support. |
| Healthcare Facility Management | Access to summarized operational information. |

## 9. Expected Business Benefits

The proposed QueueWise system aims to provide the following potential benefits.

### 9.1 Benefits for Patients

- Better access to appointment information.
- Improved visibility into queue positions.
- More awareness of estimated waiting times.
- Convenient access through a mobile application.

### 9.2 Benefits for Healthcare Staff

- Centralized appointment information.
- Easier monitoring of patient queues.
- More organized queue status management.
- Reduced reliance on disconnected information sources within the proposed workflow.

### 9.3 Benefits for Administrators

- Centralized operational information.
- Access to queue and appointment statistics.
- Better visibility into service activities.
- Analytical information to support operational review.

These are expected benefits of the proposed solution, not measured improvements from a real hospital implementation.

## 10. Business Constraints

The project has the following constraints:

- The system is being developed by one individual.
- Real hospital access is unavailable.
- No real stakeholder interviews or surveys will be conducted.
- Synthetic datasets will be used for development and testing.
- Free or accessible development technologies will be prioritized.
- The project will be developed within available time and computing resources.
- Real-world business benefits cannot be measured through the portfolio implementation alone.

## 11. Business Assumptions

The following assumptions are used for the initial business analysis:

- Patients can access the mobile application using smartphones.
- Staff members can access the web dashboard through internet-connected devices.
- Hospitals and clinics have services that can be represented in the proposed system.
- Queue information can be updated by authorized staff.
- Appointment availability can be maintained in the system.
- Synthetic data can represent hypothetical appointment and queue scenarios for development.
- Different user groups require different levels of system access.

These assumptions will be reviewed as the project develops.

## 12. Business Success Criteria

The proposed business objectives will be considered addressed within the portfolio project when:

| Success ID | Success Criterion |
|---|---|
| SC-01 | Patients can complete the main appointment booking workflow in the application. |
| SC-02 | Patients can view their appointment and queue information. |
| SC-03 | The system can generate estimated waiting times using the prediction component. |
| SC-04 | Authorized staff can manage queue information through the dashboard. |
| SC-05 | Administrators can view relevant operational summaries and reports. |
| SC-06 | User roles and permissions are applied to appropriate system functions. |
| SC-07 | The defined core business requirements are mapped to system features and test cases. |
| SC-08 | The system demonstrates the intended workflows using synthetic data and simulated scenarios. |

These criteria will be evaluated through software implementation and simulated testing. They do not establish real-world operational effectiveness.

## 13. Risks and Considerations

| Risk ID | Risk | Proposed Mitigation |
|---|---|---|
| R-01 | Limited access to real hospital information. | Use synthetic data and clearly documented assumptions. |
| R-02 | Prediction estimates may be inaccurate. | Evaluate model performance using appropriate metrics. |
| R-03 | Changes to requirements may increase project scope. | Maintain a prioritized requirements backlog. |
| R-04 | Security weaknesses may expose user information. | Apply authentication, authorization, and secure data handling. |
| R-05 | Technical integration issues may delay development. | Develop and test components incrementally. |
| R-06 | Limited resources may affect advanced functionality. | Prioritize core requirements before optional features. |

## 14. Requirements Approval and Validation Approach

In a real organizational project, business requirements would normally be reviewed and validated with relevant stakeholders before formal approval.

For this individual portfolio project:

- Requirements will be developed using hypothetical stakeholder needs.
- Requirements will be reviewed for clarity, consistency, feasibility, and completeness.
- Requirements will be checked against the project scope and objectives.
- Requirements will be refined during design and development.
- Simulated scenarios will be used to evaluate whether implemented features satisfy the documented requirements.

No real stakeholder approval or organizational validation is claimed.

## 15. Conclusion

This Business Requirements Document defines the initial business needs and high-level requirements of QueueWise.

It establishes the proposed system scope, business objectives, stakeholder needs, business rules, expected benefits, constraints, and success criteria.

The document will guide the next stages of Business Analysis and Software Development, particularly business process analysis and detailed software requirements specification.

---

**End of Document**

| Field | Details |
|---|---|
| Project | QueueWise |
| Document | Business Requirements Document |
| Document ID | QW-BA-003 |
| Version | 1.0 |
| Status | Initial Draft |