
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

The purpose of this document is to analyze the proposed appointment and queue management processes of QueueWise.

It identifies potential limitations in a hypothetical manual queue management process and describes how QueueWise aims to improve the process through a digital solution.

This document provides a foundation for identifying system requirements and designing the application workflows.

### 1.2 Scope of Analysis

The analysis focuses on the following business processes:

- Patient appointment booking.
- Patient arrival and queue registration.
- Queue management by staff.
- Patient queue monitoring.
- Waiting-time estimation.
- Completion of patient service.

### 1.3 Analysis Approach

The document uses two process perspectives:

**As-Is Process:** A hypothetical description of how appointment and queue management might operate through manual or partially digital methods.

**To-Be Process:** The proposed future process supported by QueueWise.

The processes are based on project assumptions and have not been confirmed through real hospital observations or stakeholder interviews.

---

## 2. Existing Business Process (As-Is)

### 2.1 Process Overview

In the hypothetical existing process, patients may contact or visit a hospital or clinic to obtain appointment information and receive queue details.

Staff members may manage appointment records and patient queues using manual methods or separate systems.

Patients may need to ask staff for information about their queue positions or expected waiting times.

### 2.2 As-Is Process Steps

1. The patient contacts or visits the hospital.
2. The patient requests information about available services and appointments.
3. Reception staff check appointment availability.
4. The patient provides the required information.
5. Staff record or confirm the appointment.
6. The patient arrives at the facility.
7. Reception staff register the patient's arrival and queue entry.
8. Staff manage the queue and update patient status.
9. The patient waits until their turn.
10. The healthcare professional provides the service.
11. Staff update the queue or appointment record.

### 2.3 As-Is Process Flow

```mermaid
flowchart TD
    A([Start]) --> B[Patient contacts or visits hospital]
    B --> C[Request appointment information]
    C --> D[Staff check availability]
    D --> E{Appointment available?}
    E -->|No| F[Provide alternative information]
    F --> C
    E -->|Yes| G[Record and confirm appointment]
    G --> H[Patient arrives at hospital]
    H --> I[Staff register patient]
    I --> J[Add patient to queue]
    J --> K[Patient waits]
    K --> L[Staff manage queue]
    L --> M{Patient's turn?}
    M -->|No| K
    M -->|Yes| N[Healthcare service provided]
    N --> O[Update queue status]
    O --> P([End])
```

### 2.4 Potential Limitations of the As-Is Process

| Limitation ID | Potential Limitation | Possible Impact |
|---|---|---|
| AS-01 | Limited visibility of queue position | Patients may be uncertain about their position. |
| AS-02 | Manual appointment handling | Staff may spend additional time managing records. |
| AS-03 | Limited waiting-time information | Patients may find it difficult to plan their time. |
| AS-04 | Disconnected information sources | Information may be difficult to monitor centrally. |
| AS-05 | Limited analytical reporting | Administrators may have difficulty identifying queue trends. |
| AS-06 | Manual queue updates | Queue information may not always be updated promptly. |

These are potential limitations of the hypothetical process, not confirmed findings from an actual healthcare organization.

---

## 3. Proposed Business Process (To-Be)

### 3.1 Process Overview

QueueWise proposes a centralized digital system to support appointment booking and queue management.

Patients will use the mobile application to manage appointments and monitor queue information.

Authorized staff will use the web dashboard to manage appointments, patient arrivals, and queue activities.

The system will calculate estimated waiting times using queue information and the Python-based prediction component.

### 3.2 To-Be Process Steps

#### A. Appointment Booking

1. The patient opens the QueueWise mobile application.
2. The patient registers or logs in.
3. The patient views available facilities and services.
4. The patient selects a service and available appointment slot.
5. The system checks appointment availability.
6. The patient confirms the booking.
7. The system saves the appointment.
8. The patient receives an appointment confirmation.

#### B. Patient Arrival and Queue Registration

1. The patient arrives at the facility.
2. Authorized staff access the staff dashboard.
3. Staff locate the patient's appointment.
4. Staff confirm the patient's arrival.
5. The system creates or activates the applicable queue entry.
6. The patient can view the queue information through the mobile application.

#### C. Queue Management

1. Staff view the active queue.
2. Staff manage queue entries and service counters.
3. When a patient is called, staff update the queue status.
4. The system updates the relevant queue information.
5. The patient can monitor the updated queue position.

#### D. Waiting-Time Prediction

1. The system collects relevant queue information.
2. The prediction component processes the available inputs.
3. The system calculates an estimated waiting time.
4. The estimated time is displayed to the patient.
5. The estimate is recalculated when relevant queue information changes.

#### E. Service Completion

1. The healthcare professional provides the service.
2. Authorized staff update the patient's queue status.
3. The system marks the queue entry as completed.
4. The updated information becomes available to authorized users.

### 3.3 To-Be Process Flow

```mermaid
flowchart TD
    A([Start]) --> B[Patient opens QueueWise]
    B --> C[Register or log in]
    C --> D[View available services]
    D --> E[Select appointment slot]
    E --> F{Slot available?}
    F -->|No| G[Select another slot]
    G --> E
    F -->|Yes| H[Confirm appointment]
    H --> I[System saves appointment]
    I --> J[Patient arrives at facility]
    J --> K[Staff confirm arrival]
    K --> L[System activates queue entry]
    L --> M[System calculates estimated waiting time]
    M --> N[Patient monitors queue]
    N --> O[Staff manage queue]
    O --> P{Patient's turn?}
    P -->|No| Q[Update queue information]
    Q --> M
    P -->|Yes| R[Healthcare service provided]
    R --> S[Staff update queue status]
    S --> T[System marks service completed]
    T --> U([End])
```

### 3.4 Proposed Improvements

| Improvement ID | Proposed Improvement | Expected Benefit |
|---|---|---|
| IMP-01 | Digital appointment booking | More convenient appointment management. |
| IMP-02 | Centralized queue information | Better visibility of queue activities. |
| IMP-03 | Mobile queue monitoring | Patients can access queue information conveniently. |
| IMP-04 | Waiting-time prediction | Patients receive estimated waiting-time information. |
| IMP-05 | Staff management dashboard | More organized queue administration. |
| IMP-06 | Analytical reporting | Better access to summarized operational information. |
| IMP-07 | Role-based access | Appropriate access to system functions. |

---

## 4. Business Process Comparison

The following table compares the hypothetical existing process with the proposed QueueWise process.

| Activity | As-Is Process | To-Be Process |
|---|---|---|
| Appointment booking | Manual or partially digital handling | Mobile application |
| Appointment information | Obtained through staff or available records | Accessible through the application |
| Patient arrival | Staff manually confirm arrival | Staff confirm arrival through the dashboard |
| Queue management | Manual or separate systems | Centralized staff dashboard |
| Queue monitoring | Patients may need to ask staff | Mobile queue monitoring |
| Waiting-time information | May be unavailable or manually estimated | System-generated estimate |
| Queue status updates | Manual updates | Dashboard-based updates |
| Operational reporting | May require manual preparation | Dashboard analytics |

---

## 5. Business Process Roles and Responsibilities

| Role | Main Responsibilities |
|---|---|
| Patient | Book appointments, arrive for services, and monitor queue information. |
| Receptionist | Confirm appointments, register arrivals, and manage queue information. |
| Doctor/Healthcare Staff | Provide healthcare services and coordinate service completion. |
| Hospital Administrator | Monitor operations and review reports. |
| System Administrator | Manage user accounts and permissions. |
| QueueWise System | Store appointment information, update queue information, and generate waiting-time estimates. |

---

## 6. Business Process Inputs and Outputs

### 6.1 Inputs

| Input | Description |
|---|---|
| Patient Information | Basic information required for account and appointment management. |
| Appointment Details | Selected service, date, and appointment slot. |
| Queue Information | Queue entries, patient positions, and queue statuses. |
| Counter Information | Active service counters and their availability. |
| Service Duration Data | Historical or assumed service duration information. |

### 6.2 Outputs

| Output | Description |
|---|---|
| Appointment Confirmation | Confirmation of a successful appointment booking. |
| Queue Position | The patient's current position in the applicable queue. |
| Estimated Waiting Time | Approximate time before the patient is expected to receive service. |
| Queue Status | Current status of the patient's queue entry. |
| Operational Reports | Summaries of appointment and queue activities. |

---

## 7. Business Process Rules

| Rule ID | Process Rule |
|---|---|
| PR-01 | Patients must select an available appointment slot before confirming a booking. |
| PR-02 | Appointment information must be stored after successful confirmation. |
| PR-03 | Staff must verify a patient's arrival before activating the applicable queue entry. |
| PR-04 | Only authorized staff may update queue status. |
| PR-05 | Queue position must follow the configured queue management rules. |
| PR-06 | Waiting-time estimates must use available queue information. |
| PR-07 | Completed queue entries must be marked as completed. |
| PR-08 | Waiting-time estimates must be presented as estimates rather than guarantees. |

These are initial proposed rules and may be refined during detailed system requirements analysis.

---

## 8. Opportunities for Further Improvement

Future versions of QueueWise may consider:

- More advanced waiting-time prediction.
- Additional notification options.
- Support for multiple facilities.
- Enhanced queue analytics.
- Accessibility improvements.
- Integration with external healthcare systems, subject to suitable authorization and requirements.

These opportunities are not included in the initial implementation unless they are added to the approved project scope.

---

## 9. Analysis Limitations

This Business Process Analysis is based on hypothetical healthcare workflows.

The following limitations apply:

- No real hospital process observations have been conducted.
- No hospital staff or patient interviews have been conducted.
- The As-Is process is an assumed example, not a verified current-state process.
- The To-Be process represents the proposed QueueWise workflow.
- Process improvements have not been measured in a real healthcare environment.
- The workflows may require modification if real organizational requirements become available.

---

## 10. Conclusion

This document analyzes the hypothetical appointment and queue management process and proposes an improved digital workflow through QueueWise.

The As-Is analysis identifies potential limitations in manual or partially digital processes, while the To-Be analysis explains how the proposed mobile application and web-based dashboard can support appointment booking, queue management, and waiting-time estimation.

The findings provide a foundation for developing detailed functional requirements, use cases, and system workflows.

---

**End of Document**

Project: QueueWise  
Document: Business Process Analysis  
Document ID: QW-BA-004  
Version: 1.0  
Status: Initial Draft
