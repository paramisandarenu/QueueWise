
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

### 1.1 Purpose

The purpose of this Business Requirements Document (BRD) is to define the business needs, objectives, scope, requirements, and rules for the proposed QueueWise system.

This document establishes what the proposed system should achieve from a business perspective and provides a foundation for detailed software requirements, user stories, use cases, system design, and testing.

### 1.2 Project Background

QueueWise is proposed as an AI-powered smart queue and appointment management system for hospitals and clinics.

The system will consist of a patient mobile application, a staff web dashboard, an administrator dashboard, backend services, and a Python-based waiting-time estimation component.

The project aims to explore how digital appointment management, queue monitoring, and waiting-time estimation can support more organised patient service workflows.

### 1.3 Business Context

Potential operational challenges in healthcare facilities include appointment coordination difficulties, limited visibility into patient queue progress, manual queue management activities, and limited access to waiting-time estimates.

QueueWise proposes a centralised digital solution to address these potential challenges.

The business context described in this document is based on hypothetical healthcare workflows. It has not been validated through actual hospital observations or stakeholder consultations.

## 2. Business Problem Statement

Hospitals and clinics may face operational difficulties when appointment information, patient arrivals, and queue activities are managed through separate or manual processes.

Potential problems include:

- Patients having limited access to their current queue information.
- Difficulty monitoring appointment and check-in activities.
- Manual management of patient queues.
- Limited visibility into service-counter activity.
- Difficulty estimating patient waiting times.
- Limited access to consolidated operational information.

These potential challenges may affect communication, queue visibility, and administrative coordination.

QueueWise proposes a digital system that combines appointment management, queue operations, waiting-time estimation, and basic operational analytics.

## 3. Business Objectives

The following business objectives define the intended outcomes of QueueWise.

| Objective ID | Business Objective | Expected Outcome |
|---|---|---|
| BO-01 | Digitalise appointment-related activities. | Patients can request and manage appointments through the mobile application. |
| BO-02 | Improve patient access to healthcare facility information. | Patients can browse available facilities, departments, and services. |
| BO-03 | Support digital patient check-in and queue ticket generation. | Eligible patients can receive digital queue information. |
| BO-04 | Improve queue visibility. | Patients and authorised staff can view relevant queue information. |
| BO-05 | Provide estimated waiting-time information. | Patients can view approximate waiting-time estimates. |
| BO-06 | Support staff queue operations. | Authorised staff can manage queue entries, service counters, and queue statuses. |
| BO-07 | Support administrative management and monitoring. | Administrators can manage relevant system information and review operational analytics. |
| BO-08 | Explore data-driven waiting-time estimation. | A Python-based prediction component can be developed and evaluated using synthetic data. |

## 4. Proposed Business Solution

QueueWise proposes an integrated digital platform with the following components.

### 4.1 Patient Mobile Application

The mobile application will provide patient-facing functionality.

Proposed business capabilities:

- Patient registration and authentication.
- Profile management.
- Healthcare facility browsing.
- Department and service browsing.
- Appointment availability viewing.
- Appointment requests and cancellations.
- Appointment history.
- Patient check-in.
- Digital queue ticket generation.
- Queue position and status tracking.
- Waiting-time estimates.
- Notifications.
- Patient feedback submission.

### 4.2 Staff Web Dashboard

The staff dashboard will support operational activities.

Proposed business capabilities:

- Staff authentication.
- Appointment management.
- Patient arrival management.
- Check-in management.
- Queue entry management.
- Queue status updates.
- Service-counter management.
- Queue monitoring.

### 4.3 Administrator Dashboard

The administrator dashboard will support system administration.

Proposed business capabilities:

- User account management.
- Staff access and role management.
- Healthcare facility management.
- Department management.
- Healthcare service management.
- Operational analytics and reports.

### 4.4 Waiting-Time Estimation Component

The system will include a Python-based component to estimate patient waiting times.

The component will use relevant queue-related information and generate approximate estimates.

A baseline estimation approach will be established before experimenting with machine learning models.

The component will be evaluated using synthetic data. Its results will not be treated as evidence of actual hospital performance.

## 5. Business Scope

### 5.1 In-Scope Business Activities

The following activities are included in the proposed project:

1. Patient registration and authentication.
2. Healthcare facility browsing.
3. Department and service browsing.
4. Appointment availability viewing.
5. Appointment requests and cancellations.
6. Patient check-in.
7. Digital queue ticket generation.
8. Queue position and status monitoring.
9. Waiting-time estimation.
10. Patient notifications.
11. Appointment history management.
12. Patient feedback submission.
13. Staff appointment and queue management.
14. Service-counter status management.
15. Administrative facility and department management.
16. Staff account and role management.
17. Basic operational analytics.
18. Backend and database development.
19. Python-based waiting-time estimation and API integration.
20. Software testing and documentation.

### 5.2 Out-of-Scope Business Activities

The following activities are excluded from the initial project:

- Medical diagnosis and treatment recommendations.
- Clinical decision-making.
- Emergency triage or prioritisation based on medical urgency.
- Prescription management.
- Payment processing.
- National health record integration.
- Production hospital information system integration.
- Real-world hospital deployment without appropriate permission and validation.
- Guaranteed waiting-time accuracy.
- Advanced hospital resource optimisation.

## 6. Business Requirements

Business requirements describe the capabilities that the proposed system must provide to support its objectives.

The following requirements use the priority levels Must Have, Should Have, and Could Have.

| Requirement ID | Business Requirement | Priority |
|---|---|---|
| BR-01 | The system must support patient registration and secure authentication. | Must Have |
| BR-02 | The system must allow patients to browse healthcare facilities, departments, and available services. | Must Have |
| BR-03 | The system must support appointment availability viewing and appointment requests. | Must Have |
| BR-04 | The system must support appointment viewing, history, and cancellation. | Must Have |
| BR-05 | The system must support patient check-in and digital queue ticket generation. | Must Have |
| BR-06 | The system must provide queue position and status information to patients. | Must Have |
| BR-07 | The system should provide approximate waiting-time estimates. | Should Have |
| BR-08 | The system must allow authorised staff to manage appointments, queue entries, and service-counter statuses. | Must Have |
| BR-09 | The system must support administrative management of facilities, departments, staff accounts, and access roles. | Must Have |
| BR-10 | The system should support patient notifications and feedback submission. | Should Have |
| BR-11 | The system should provide basic operational analytics and reports. | Should Have |
| BR-12 | The system should support a Python-based waiting-time estimation experiment and API integration. | Should Have |

## 7. Business Rules

Business rules define the conditions and restrictions that govern the proposed business processes.

| Rule ID | Business Rule |
|---|---|
| RULE-01 | A patient must have a registered account before accessing authenticated patient services. |
| RULE-02 | Users must authenticate before accessing protected system functionality. |
| RULE-03 | Users must only access functionality permitted by their assigned roles. |
| RULE-04 | Appointment requests must be associated with a valid healthcare facility, department, service, and available appointment slot. |
| RULE-05 | An appointment slot must not be assigned to multiple patients where the system is configured for single-patient booking. |
| RULE-06 | Appointment cancellation must follow the cancellation conditions defined by the system. |
| RULE-07 | Only eligible appointments or authorised walk-in workflows may be used to create a patient queue entry. |
| RULE-08 | Each generated queue ticket must have a unique identifier within the relevant queue context. |
| RULE-09 | Queue status changes must be performed by authorised users or permitted system processes. |
| RULE-10 | Queue status transitions must follow the workflow rules defined by the system. |
| RULE-11 | Patients must only be able to view their own appointment and queue information. |
| RULE-12 | Waiting-time estimates must be presented as approximate values rather than guaranteed service times. |
| RULE-13 | The waiting-time estimation component must not make medical decisions or prioritise patients based on medical urgency. |
| RULE-14 | Administrative functions must be restricted to authorised users. |
| RULE-15 | Patient feedback must be associated with an appropriate system interaction or service record where applicable. |
| RULE-16 | Operational analytics must only be accessible to authorised users. |

## 8. Stakeholder Requirements Summary

The following stakeholder requirements support the business requirements.

| Stakeholder | Main Business Need |
|---|---|
| Patients | Convenient appointment management and access to queue information. |
| Receptionists | Efficient appointment, check-in, and queue management. |
| Doctors / Healthcare Staff | Access to relevant queue information according to permissions. |
| Hospital Administrators | Management of facilities, departments, and operational information. |
| System Administrators | Secure user account and role management. |
| IT Support Personnel | Maintainable system architecture and understandable technical information. |
| Healthcare Facility Management | Access to basic operational analytics. |
| Project Owner / Developer | Clear, traceable, and testable project requirements. |

## 9. Expected Business Benefits

The proposed system is expected to provide the following potential benefits:

### 9.1 Improved Appointment Coordination

Digital appointment requests and appointment information may support more organised appointment management.

### 9.2 Better Queue Visibility

Patients may be able to monitor queue position and status without relying entirely on manual enquiries.

### 9.3 Improved Staff Queue Management

A centralised dashboard may support staff in managing patient arrivals, queue entries, and service-counter activity.

### 9.4 Better Waiting-Time Awareness

Approximate waiting-time estimates may help patients understand expected queue delays.

### 9.5 Centralised Administrative Information

The administrator dashboard may provide a central location for managing facilities, departments, staff accounts, and roles.

### 9.6 Operational Insights

Basic analytics may help authorised users review queue activity and other available operational information.

These are expected benefits of the proposed solution. They have not been measured in an actual healthcare facility.

## 10. Business Constraints

The project is subject to the following constraints:

- It is an individual portfolio project.
- Development resources and time are limited.
- Free or free-tier development tools are preferred.
- Real hospital operational data is unavailable.
- Synthetic data must be used for development and testing.
- Actual stakeholder consultation is not currently available.
- External service capabilities may be limited by free-tier restrictions.
- Prediction performance will depend on the available dataset.
- Real-world deployment requires appropriate institutional cooperation and validation.

## 11. Business Assumptions

The following assumptions are used for initial business analysis:

1. Patients will use the mobile application.
2. Healthcare staff will use the staff web dashboard.
3. Administrators will use the administrator dashboard.
4. Sample healthcare facilities and departments will be available within the prototype.
5. Appointment availability will be managed through the proposed system.
6. Eligible patients will be able to check in and receive queue tickets.
7. Authorised staff will manage queue operations.
8. Queue-related data will be available for waiting-time estimation.
9. Notifications will be delivered through supported notification services.
10. Synthetic data will represent hypothetical patient and queue activities.
11. Real-world implementation will require further stakeholder validation.

## 12. Business Success Criteria

The proposed business success criteria are:

| Success ID | Success Criterion |
|---|---|
| SC-01 | Patients can complete the documented registration and authentication workflows. |
| SC-02 | Patients can browse facilities, departments, and available services. |
| SC-03 | Patients can request appointments and view appointment information. |
| SC-04 | Eligible patients can complete check-in and receive queue ticket information. |
| SC-05 | Patients can view queue position and ticket status. |
| SC-06 | The system can generate and display approximate waiting-time estimates. |
| SC-07 | Authorised staff can manage queue entries and update permitted statuses. |
| SC-08 | Administrators can manage relevant facilities, departments, staff accounts, and roles. |
| SC-09 | Patients can submit feedback and receive supported notifications. |
| SC-10 | Authorised users can access basic operational analytics. |
| SC-11 | The project includes documented testing and evaluation results. |

These criteria will be assessed after implementation. They are not claims of completed functionality.

## 13. Risks and Considerations

| Risk ID | Risk | Business Impact | Proposed Mitigation |
|---|---|---|---|
| BRISK-01 | Lack of real healthcare workflow information | Business requirements may not represent actual hospital operations. | Clearly document assumptions and seek validation if future access becomes available. |
| BRISK-02 | Limited historical queue data | Waiting-time estimates may be unreliable. | Use varied synthetic datasets and compare models against a baseline. |
| BRISK-03 | Incorrect queue information | Patients and staff may receive misleading information. | Implement validation and consistent queue status management. |
| BRISK-04 | Unauthorised access | Patient and operational information may be exposed. | Apply role-based access control and security testing. |
| BRISK-05 | Scope expansion | Development may exceed the available project time. | Maintain a prioritised backlog and separate future enhancements. |
| BRISK-06 | External service limitations | Some features may be affected by free-tier restrictions. | Review service limits and prepare alternatives. |

## 14. Requirements Approval and Validation Approach

The business requirements in this document are preliminary requirements prepared for an individual portfolio project.

The following approach will be used to review and validate them:

1. Review the requirements against the approved project scope and proposal.
2. Check that each requirement is clear, relevant, and achievable.
3. Ensure that business requirements are reflected in the Software Requirements Specification.
4. Connect requirements to user stories and use cases.
5. Maintain traceability through the Requirements Traceability Matrix.
6. Define suitable test cases for implemented requirements.
7. Review the documentation for consistency during development.
8. Present the project proposal and relevant documentation to the academic instructor for review where required.

Instructor review or approval will only be recorded if it actually occurs.

Actual hospital stakeholder approval is not claimed.

## 15. Conclusion

This Business Requirements Document defines the proposed business objectives, scope, requirements, rules, assumptions, constraints, and expected benefits of QueueWise.

It provides a structured foundation for translating the business needs into detailed software requirements and implementation activities.

The requirements will guide the design and development of the patient mobile application, staff and administrator dashboards, backend services, and waiting-time estimation component.

All requirements remain subject to review and refinement as the project progresses.

---

**End of Document**

| Field | Details |
|---|---|
| Document ID | QW-BA-003 |
| Document Version | 1.0 |
| Document Status | Initial Draft |
