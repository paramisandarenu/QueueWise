
# QueueWise – Business Process Analysis

## Document Information

| Field | Details |
|---|---|
| Project Name | QueueWise |
| Document Name | Business Process Analysis |
| Document ID | QW-BA-004 |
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

The purpose of this document is to analyse the proposed business processes of QueueWise and describe how the system is expected to support appointment management, patient check-in, queue operations, and waiting-time estimation.

Business Process Analysis helps identify the activities, responsibilities, inputs, outputs, and potential improvements associated with a business workflow.

This document describes two process models:

- **As-Is Process:** A hypothetical representation of how appointment and queue activities might be managed without QueueWise.
- **To-Be Process:** The proposed workflow using the QueueWise digital system.

### 1.2 Project Background

QueueWise is a proposed AI-powered smart queue and appointment management system for hospitals and clinics.

It consists of:

- A cross-platform patient mobile application.
- A web-based staff dashboard.
- A web-based administrator dashboard.
- Backend and database services.
- A Python-based waiting-time estimation component.

The purpose of the proposed system is to provide digital support for appointment coordination, patient check-in, queue visibility, and operational management.

### 1.3 Analysis Limitations

The As-Is process in this document is hypothetical.

No actual hospital visits, workflow observations, staff interviews, or patient surveys have been conducted. Therefore, the described process should not be interpreted as a verified representation of every hospital or clinic.

The proposed To-Be process is based on the intended functionality of the QueueWise prototype.

## 2. Existing Business Process (As-Is)

### 2.1 Overview of the Existing Process

In a hypothetical traditional healthcare facility workflow, patients may arrange appointments, arrive at the facility, and wait for service through processes that involve direct communication with reception staff.

Appointment information and queue progress may be managed manually or through existing systems.

The following process represents a simplified hypothetical workflow for analysis.

### 2.2 As-Is Process Steps

| Step | Activity | Responsible Party |
|---|---|---|
| 1 | Patient contacts or visits the healthcare facility to request an appointment. | Patient |
| 2 | Appointment information is checked. | Receptionist |
| 3 | Appointment details are recorded or confirmed. | Receptionist |
| 4 | Patient arrives at the healthcare facility. | Patient |
| 5 | Patient reports arrival to reception. | Patient |
| 6 | Reception staff checks appointment details. | Receptionist |
| 7 | Patient is added to the relevant queue. | Receptionist |
| 8 | Patient waits until called for service. | Patient |
| 9 | Staff updates queue progress as service continues. | Healthcare Staff |

### 2.3 As-Is Process Flowchart

The following flowchart illustrates the hypothetical process.

```mermaid
flowchart TD
    A([Start]) --> B[Patient requests appointment]
    B --> C[Reception checks availability]
    C --> D{Appointment available?}
    D -->|No| E[Inform patient]
    E --> F([End])
    D -->|Yes| G[Confirm appointment]
    G --> H[Patient arrives at facility]
    H --> I[Patient reports to reception]
    I --> J[Staff verifies appointment]
    J --> K[Patient added to queue]
    K --> L[Patient waits]
    L --> M[Staff calls patient]
    M --> N[Service is provided]
    N --> O[Queue information updated]
    O --> F
```

### 2.4 Potential Limitations of the As-Is Process

The hypothetical process may involve the following limitations:

| Limitation ID | Potential Limitation | Possible Impact |
|---|---|---|
| AS-01 | Appointment information may be managed through separate or manual processes. | Appointment coordination may require additional staff effort. |
| AS-02 | Patients may need to contact reception to obtain appointment information. | Limited convenience for patients. |
| AS-03 | Patient check-in may depend on direct communication with staff. | Additional reception workload. |
| AS-04 | Queue information may not be easily accessible to patients. | Limited visibility into queue progress. |
| AS-05 | Waiting-time information may not be readily available. | Patients may have difficulty estimating their waiting period. |
| AS-06 | Operational information may be recorded across separate records. | Management reporting may require additional effort. |

These limitations are potential issues used for project analysis. They have not been confirmed through actual hospital research.

## 3. Proposed Business Process (To-Be)

### 3.1 Overview of the Proposed Process

The proposed QueueWise process introduces digital support for appointment management and queue operations.

Patients will use the mobile application to browse healthcare facilities and departments, request appointments, check in, and monitor queue information.

Healthcare staff will use the web dashboard to manage appointments, patient arrivals, queue entries, and service-counter statuses.

Administrators will manage facility information, departments, staff accounts, and operational analytics.

### 3.2 To-Be Process Steps

| Step | Activity | Responsible Party / System |
|---|---|---|
| 1 | Patient registers or logs in to QueueWise. | Patient |
| 2 | Patient browses available healthcare facilities. | Patient / Mobile Application |
| 3 | Patient selects a facility and department. | Patient |
| 4 | Patient views available services and appointment slots. | Patient / System |
| 5 | Patient requests an appointment. | Patient |
| 6 | System validates the appointment request and availability. | Backend System |
| 7 | System records the appointment and provides confirmation. | Backend System |
| 8 | Patient arrives at the healthcare facility. | Patient |
| 9 | Patient completes the supported check-in process. | Patient / Staff |
| 10 | System creates or updates the patient's queue entry and digital ticket. | Backend System |
| 11 | Patient views queue position and ticket status. | Patient / Mobile Application |
| 12 | Staff monitors the active queue through the dashboard. | Receptionist / Healthcare Staff |
| 13 | Staff updates queue status and service-counter information. | Authorised Staff |
| 14 | System updates queue information for relevant users. | Backend System |
| 15 | Prediction component generates an approximate waiting-time estimate when sufficient input data is available. | Prediction Service |
| 16 | Patient views the latest available estimate. | Patient / Mobile Application |
| 17 | Patient receives supported appointment or queue notifications. | Notification Service |
| 18 | Patient receives service and the queue record is updated. | Healthcare Staff / System |

### 3.3 To-Be Process Flowchart

The following flowchart illustrates the proposed QueueWise workflow.

```mermaid
flowchart TD
    A([Start]) --> B[Patient opens QueueWise]
    B --> C{Authenticated?}
    C -->|No| D[Register or log in]
    D --> E[Browse healthcare facilities]
    C -->|Yes| E
    E --> F[Select facility and department]
    F --> G[View services and available slots]
    G --> H{Appointment slot available?}
    H -->|No| I[Display unavailable slots]
    I --> G
    H -->|Yes| J[Submit appointment request]
    J --> K[Validate and confirm appointment]
    K --> L[Patient arrives at facility]
    L --> M[Complete check-in]
    M --> N[Create or update queue entry]
    N --> O[Generate digital queue ticket]
    O --> P[Display queue position and status]
    P --> Q[Staff monitors active queue]
    Q --> R[Staff updates queue status]
    R --> S[Update queue information]
    S --> T[Generate waiting-time estimate if possible]
    T --> U[Display estimate and send relevant notification]
    U --> V{Service completed?}
    V -->|No| Q
    V -->|Yes| W[Update final queue status]
    W --> X([End])
```

The flowchart presents a simplified end-to-end process. Some activities may occur independently or be repeated as the queue changes.

### 3.4 Proposed Process Improvements

| Improvement ID | Proposed Improvement | Expected Benefit |
|---|---|---|
| IMP-01 | Digital patient registration and authentication. | Provides controlled access to patient services. |
| IMP-02 | Online facility and department browsing. | Makes healthcare facility information easier to access. |
| IMP-03 | Digital appointment requests. | Supports more organised appointment management. |
| IMP-04 | Digital patient check-in and queue ticket generation. | Supports structured queue entry management. |
| IMP-05 | Patient queue position and status display. | Improves visibility of queue progress. |
| IMP-06 | Approximate waiting-time estimation. | Provides additional waiting-time awareness. |
| IMP-07 | Centralised staff queue dashboard. | Supports staff monitoring and queue operations. |
| IMP-08 | Administrative facility and department management. | Supports centralised management of system information. |
| IMP-09 | Operational analytics and reports. | Helps authorised users review available operational information. |
| IMP-10 | Appointment and queue notifications. | Supports communication about relevant system events. |

These improvements describe expected prototype capabilities rather than measured improvements in a real hospital.

## 4. Business Process Comparison

The following table compares the hypothetical As-Is process with the proposed To-Be process.

| Business Activity | As-Is Process | To-Be Process |
|---|---|---|
| Patient registration | May involve direct communication or existing manual processes. | Digital registration through the mobile application. |
| Facility information | May require direct enquiries or separate information sources. | Facility browsing through QueueWise. |
| Appointment management | May be handled manually or through existing systems. | Digital appointment requests and management. |
| Patient check-in | May depend on reporting to reception. | Supported digital check-in workflow. |
| Queue entry | May be recorded manually or through existing systems. | Queue entry recorded through QueueWise. |
| Queue ticket | May use manual or existing ticketing methods. | Digital queue ticket generation. |
| Queue monitoring | May depend on direct enquiries or staff communication. | Queue information displayed in the mobile application and staff dashboard. |
| Waiting-time information | May be unavailable or manually estimated. | Approximate estimates generated using queue-related data. |
| Staff queue management | May involve manual coordination. | Centralised staff dashboard. |
| Operational reporting | May require separate records or manual preparation. | Basic analytics and reports through the administrator dashboard. |

## 5. Business Process Roles and Responsibilities

The following table identifies the main responsibilities in the proposed To-Be process.

| Role | Responsibilities |
|---|---|
| Patient | Register, browse facilities and departments, request appointments, check in, view queue information, and submit feedback. |
| Receptionist | Manage appointments, verify patient arrivals, support check-in, and manage queue entries. |
| Doctor / Healthcare Staff | View relevant queue information and update service progress where authorised. |
| Hospital Administrator | Manage facilities, departments, and operational information. |
| System Administrator | Manage accounts, roles, and access permissions. |
| Backend System | Validate requests, store information, manage queue records, and coordinate system operations. |
| Prediction Service | Process available queue-related inputs and generate approximate waiting-time estimates. |
| Notification Service | Deliver supported appointment and queue notifications. |

## 6. Business Process Inputs and Outputs

### 6.1 Inputs

| Input | Description | Source |
|---|---|---|
| Patient account information | Information required for registration and authentication. | Patient |
| Facility information | Available healthcare facility details. | Administrator |
| Department information | Departments associated with facilities. | Administrator |
| Service information | Services available within the prototype. | Administrator |
| Appointment availability | Available appointment slots and schedules. | System / Staff |
| Appointment request | Patient's requested appointment details. | Patient |
| Check-in information | Information required to identify an eligible patient arrival. | Patient / Staff |
| Queue information | Queue entries, statuses, and service-counter activity. | Staff / System |
| Historical queue data | Previous queue records used for estimation. | Synthetic dataset |
| Prediction inputs | Queue size, active counters, service duration, and relevant time information. | Backend / Prediction Service |
| Patient feedback | Feedback submitted through the mobile application. | Patient |

### 6.2 Outputs

| Output | Description | Recipient |
|---|---|---|
| Account confirmation | Confirmation of successful registration or account-related actions. | Patient |
| Appointment confirmation | Confirmation of an accepted appointment request. | Patient |
| Appointment history | Recorded appointment information. | Patient |
| Digital queue ticket | Unique queue ticket information. | Patient |
| Queue position | Current position within the relevant queue. | Patient |
| Queue status | Current status of the patient's queue entry. | Patient |
| Waiting-time estimate | Approximate waiting-time information. | Patient |
| Queue dashboard information | Active queue and service information. | Authorised Staff |
| Notifications | Relevant appointment and queue updates. | Patient |
| Administrative information | Facility, department, and user management information. | Administrator |
| Operational reports | Basic queue and service summaries. | Authorised Administrators |

## 7. Business Process Rules

The following rules govern the proposed business processes.

| Process Rule ID | Business Process Rule |
|---|---|
| PR-01 | A patient must authenticate before accessing protected patient services. |
| PR-02 | Patients must select a valid healthcare facility and department before requesting an appointment. |
| PR-03 | Appointment requests must be validated against the available appointment slots. |
| PR-04 | An appointment slot configured for a single booking must not be assigned to multiple patients. |
| PR-05 | Only eligible appointments or authorised walk-in workflows may proceed to queue entry creation. |
| PR-06 | A queue ticket must have a unique identifier within the relevant queue context. |
| PR-07 | Only authorised staff or permitted system processes may update queue statuses. |
| PR-08 | Queue status transitions must follow the defined system workflow. |
| PR-09 | Patients may only access their own appointment and queue information. |
| PR-10 | Waiting-time estimates must be displayed as approximate values. |
| PR-11 | The system must not prioritise patients based on medical urgency. |
| PR-12 | Administrative information must only be managed by users with appropriate permissions. |
| PR-13 | Feedback submitted by patients must be stored and associated with the relevant system context where applicable. |
| PR-14 | Operational reports must only be available to authorised users. |

## 8. Opportunities for Further Improvement

The following opportunities may be considered for future development:

- QR-code-based check-in.
- Improved appointment reminder options.
- More detailed operational analytics.
- Additional queue monitoring features.
- Improved accessibility and multilingual support.
- Enhanced waiting-time estimation using more representative datasets.
- Integration with external healthcare systems where permission and technical feasibility allow.

These opportunities are not mandatory features of the initial prototype unless they are included in the agreed project requirements.

## 9. Analysis Limitations

The business process analysis has been prepared using hypothetical healthcare workflows and the proposed QueueWise project scope.

The following limitations apply:

- No actual healthcare facility workflow has been observed.
- No receptionist, doctor, administrator, or patient has been interviewed.
- The As-Is process is a simplified example, not a verified industry-wide process.
- The To-Be process represents the intended QueueWise prototype.
- Actual operational procedures may differ between healthcare facilities.
- Waiting-time estimation has not been validated using real hospital data.
- The effectiveness of the proposed improvements has not been measured in a real healthcare environment.

Further stakeholder consultation and operational validation would be required before real-world implementation.

## 10. Conclusion

This Business Process Analysis describes the hypothetical existing appointment and queue workflow and the proposed QueueWise digital workflow.

The analysis identifies potential process limitations and explains how the proposed mobile application, staff dashboard, administrator dashboard, and prediction component may support appointment coordination and queue management.

The documented process models provide a foundation for software requirements, use case specifications, system design, and testing.

---

**End of Document**

| Field | Details |
|---|---|
| Document ID | QW-BA-004 |
| Document Version | 1.0 |
| Document Status | Initial Draft |
