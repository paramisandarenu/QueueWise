
# QueueWise – Business Process Analysis

| Document Information | Details |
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

The purpose of this document is to analyse the existing and proposed business processes related to patient appointments and queue management in hospitals and clinics.

This analysis identifies potential limitations in traditional queue management approaches and explains how the proposed QueueWise system could improve these processes through digital appointment management, queue tracking, and AI-based waiting-time prediction.

### 1.2 Scope of the Analysis

This document focuses on the following business processes:

- Patient appointment booking.
- Patient arrival and queue registration.
- Queue management.
- Waiting-time estimation.
- Patient notification and queue updates.
- Service completion.

### 1.3 Analysis Approach

Since this is an individual portfolio project, the analysis is based on hypothetical hospital and clinic workflows rather than direct observations or interviews.

The existing processes and proposed improvements are therefore assumptions for the purpose of system analysis and design. They have not been validated with actual healthcare facilities.

---

## 2. Existing Business Process (As-Is)

### 2.1 Overview

In a hypothetical traditional hospital or clinic environment, patients may need to visit the facility, register at the reception desk, and wait until healthcare staff are available.

Appointment arrangements and queue information may be managed manually or through separate systems.

The following process represents an assumed traditional workflow for analysis purposes.

### 2.2 Existing Process Steps

| Step | Activity | Description |
|---|---|---|
| 1 | Patient Arrival | The patient visits the hospital or clinic. |
| 2 | Reception Registration | The patient provides the required information to reception staff. |
| 3 | Queue Assignment | Reception staff assign a queue number or position. |
| 4 | Waiting | The patient waits until their turn. |
| 5 | Queue Monitoring | The patient checks queue progress through available information or by asking staff. |
| 6 | Medical Service | The patient receives the required consultation or service. |
| 7 | Process Completion | The patient's visit is completed. |

### 2.3 Existing Process Flowchart

The following diagram illustrates the assumed traditional process.

```mermaid
flowchart TD
    A["Patient Arrives"] --> B["Reception Registration"]
    B --> C["Queue Number Assignment"]
    C --> D["Patient Waits"]
    D --> E["Queue Progress"]
    E --> F["Medical Consultation"]
    F --> G["Visit Completed"]
```

### 2.4 Potential Limitations of the Existing Process

The following limitations are potential challenges identified from the hypothetical workflow.

| ID | Potential Limitation | Description |
|---|---|---|
| AS-01 | Manual Registration | Registration may require additional staff involvement and paperwork. |
| AS-02 | Limited Queue Visibility | Patients may not have convenient access to queue progress information. |
| AS-03 | Uncertain Waiting Time | Patients may find it difficult to estimate how long they need to wait. |
| AS-04 | Reception Workload | Staff may need to handle repeated questions about queue status. |
| AS-05 | Limited Notifications | Patients may not receive timely updates about changes in queue status. |
| AS-06 | Limited Analytics | Management may have difficulty accessing consolidated queue performance information. |

These are potential limitations, not confirmed problems at any particular hospital or clinic.

---

## 3. Proposed Business Process (To-Be)

### 3.1 Overview

QueueWise proposes a digital queue and appointment management process through a patient mobile application and a web-based management dashboard.

The system aims to provide patients with convenient appointment booking, queue tracking, and estimated waiting-time information.

Reception staff and administrators can use the management dashboard to manage appointments, patients, and queue activities.

### 3.2 Proposed Process Steps

| Step | Activity | Description |
|---|---|---|
| 1 | Patient Registration | The patient creates an account or logs into the mobile application. |
| 2 | Appointment Booking | The patient selects an available service, date, and appointment time. |
| 3 | Appointment Confirmation | The system records the appointment and provides confirmation details. |
| 4 | Patient Arrival | The patient arrives at the facility and checks in through the proposed system process. |
| 5 | Queue Assignment | The system assigns the patient a queue position based on configured queue rules. |
| 6 | Waiting-Time Prediction | The prediction component estimates the patient's waiting time using available queue information and historical synthetic data. |
| 7 | Queue Monitoring | The patient views queue progress and estimated waiting time through the mobile application. |
| 8 | Queue Updates | The system updates queue information when relevant queue activities occur. |
| 9 | Medical Consultation | The patient receives the required consultation or service. |
| 10 | Process Completion | The queue record is updated to indicate that the service is completed. |

### 3.3 Proposed Process Flowchart

The following diagram illustrates the proposed QueueWise workflow.

```mermaid
flowchart TD
    A["Patient Opens Mobile App"] --> B["Login or Register"]
    B --> C["Book Appointment"]
    C --> D["Appointment Confirmation"]
    D --> E["Patient Arrives"]
    E --> F["Check In"]
    F --> G["Queue Position Assigned"]
    G --> H["Waiting Time Prediction"]
    H --> I["View Queue Updates"]
    I --> J["Medical Consultation"]
    J --> K["Service Completed"]
```

### 3.4 Proposed Business Process Improvements

| ID | Improvement | Description |
|---|---|---|
| IMP-01 | Digital Appointment Booking | Patients can book appointments through the mobile application. |
| IMP-02 | Digital Queue Management | Queue positions can be managed through the system. |
| IMP-03 | Waiting-Time Prediction | The system estimates waiting times using a Python-based prediction component. |
| IMP-04 | Queue Visibility | Patients can view their queue status through the mobile application. |
| IMP-05 | Queue Notifications | The system can provide relevant queue updates and notifications. |
| IMP-06 | Centralised Management | Staff can manage queue-related activities through a web dashboard. |
| IMP-07 | Analytics and Reporting | Administrators can view queue-related summaries and reports. |

These improvements represent the intended capabilities of the proposed system. They are not claims of an existing hospital implementation.

---

## 4. Business Process Comparison

The following table compares the assumed existing process with the proposed QueueWise process.

| Area | Existing Process (As-Is) | Proposed Process (To-Be) |
|---|---|---|
| Appointment Booking | May involve manual or separate booking methods. | Digital appointment booking through the mobile application. |
| Patient Registration | May require manual registration. | Digital account registration and system-based check-in. |
| Queue Assignment | May be handled manually. | Queue positions managed through the system. |
| Waiting-Time Information | May be difficult to estimate. | Estimated waiting time provided by the prediction component. |
| Queue Monitoring | May require asking staff or checking available displays. | Queue status accessible through the mobile application. |
| Queue Updates | May depend on direct communication. | System-based queue updates and notifications. |
| Management | May involve separate records or manual processes. | Centralised web-based management dashboard. |
| Reporting | May require manual preparation. | System-generated analytics and reports. |

---

## 5. Business Process Roles and Responsibilities

The proposed QueueWise process involves several user roles.

| Role | Responsibilities |
|---|---|
| Patient | Register, book appointments, check in, and monitor queue progress. |
| Receptionist | Manage patient registrations, appointments, check-ins, and queue activities. |
| Doctor / Healthcare Staff | View relevant queue information and update service progress. |
| Hospital Administrator | Manage system information, monitor operations, and review reports. |
| System Administrator | Manage system configurations and user access. |

The roles describe the intended responsibilities within the proposed system. Actual responsibilities may differ between healthcare facilities.

---

## 6. Business Process Inputs and Outputs

### 6.1 Process Inputs

| Input | Description |
|---|---|
| Patient Details | Information provided during registration. |
| Appointment Details | Selected service, appointment date, and time. |
| Check-In Information | Information confirming the patient's arrival. |
| Queue Information | Queue position, number of patients ahead, and current queue status. |
| Service Information | Information about the selected healthcare service. |
| Historical Queue Data | Synthetic historical queue records used during model development. |

### 6.2 Process Outputs

| Output | Description |
|---|---|
| Appointment Confirmation | Confirmation of a successfully recorded appointment. |
| Queue Number | Assigned queue identification number. |
| Queue Status | Current status of the patient's queue record. |
| Estimated Waiting Time | Predicted waiting time based on available system information. |
| Queue Notifications | Relevant updates about queue progress. |
| Management Reports | Summaries and analytics related to queue activities. |

---

## 7. Business Rules

The following proposed business rules describe how the QueueWise processes should operate.

| Rule ID | Business Rule |
|---|---|
| PR-01 | A patient must provide the required information before an appointment can be booked. |
| PR-02 | Each confirmed appointment must have a unique appointment reference. |
| PR-03 | A patient must complete the required check-in process before joining the active queue. |
| PR-04 | Each active queue entry must have a unique queue reference within the relevant queue context. |
| PR-05 | Queue positions must follow the configured queue management rules. |
| PR-06 | Waiting-time predictions must be treated as estimates rather than guaranteed waiting times. |
| PR-07 | Only authorised staff members should access management functions according to their assigned permissions. |
| PR-08 | Completed or cancelled queue entries must have their status updated in the system. |

---

## 8. Opportunities for Further Improvement

The following opportunities may be considered in future development phases:

- Automated appointment reminders.
- Improved queue notification mechanisms.
- More advanced waiting-time prediction models.
- Additional analytics for queue performance.
- Support for multiple hospitals and clinics.
- Improved accessibility features.
- Additional security and privacy controls.

These opportunities may be prioritised according to project scope, technical feasibility, and development progress.

---

## 9. Analysis Limitations

This business process analysis has the following limitations:

1. The existing process is hypothetical and has not been confirmed through hospital visits or direct observations.
2. No interviews or surveys have been conducted with patients, receptionists, doctors, or hospital administrators.
3. The proposed workflow is a conceptual design for an individual portfolio project.
4. Synthetic data will be used during the initial development and testing of the waiting-time prediction component.
5. The effectiveness of the proposed process has not been validated in a real healthcare environment.
6. Actual hospital procedures may differ depending on the facility and its operational requirements.

Further stakeholder consultation and process validation would be required before implementing QueueWise in a real healthcare facility.

---

## 10. Conclusion

This document analysed a hypothetical traditional hospital and clinic queue management process and proposed an improved digital workflow using QueueWise.

The proposed system aims to simplify appointment booking, improve queue visibility, provide estimated waiting-time information, and support staff through a centralised management dashboard.

The analysis provides a foundation for the next stages of requirements specification, system design, and development.

---

**End of Document**

| Field | Details |
|---|---|
| Project | QueueWise |
| Document | Business Process Analysis |
| Document ID | QW-BA-004 |
| Version | 1.0 |
| Status | Initial Draft |