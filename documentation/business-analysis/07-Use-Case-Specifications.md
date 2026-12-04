
# QueueWise – Use Case Specifications

## Document Information

| Field | Details |
|---|---|
| Project Name | QueueWise |
| Document Name | Use Case Specifications |
| Document ID | QW-BA-007 |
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

The purpose of this document is to describe the main use cases of the QueueWise system.

Use cases explain how different actors interact with the system to achieve specific goals. They describe the interactions between users and the system, including preconditions, main flows, alternative flows, and expected outcomes.

This document supports system analysis, design, development, and testing.

### 1.2 Scope

This document covers the main interactions involving:

- Patients
- Receptionists
- Doctors and healthcare staff
- Hospital administrators
- System administrators

The use cases cover account management, appointments, patient check-in, queue management, waiting-time prediction, notifications, and analytics.

### 1.3 Use Case Specification Format

Each use case includes:

| Field | Description |
|---|---|
| Use Case ID | Unique identifier for the use case. |
| Use Case Name | Name of the system functionality. |
| Primary Actor | Main user who initiates the use case. |
| Supporting Actors | Other actors or system components involved. |
| Description | Purpose of the use case. |
| Preconditions | Conditions that must be satisfied before execution. |
| Trigger | Event that starts the use case. |
| Main Flow | Normal sequence of interactions. |
| Alternative Flows | Other possible interaction paths. |
| Postconditions | Expected system state after execution. |
| Related Requirements | Associated functional requirements and user stories. |

---

## 2. Actors Identification

An actor represents a user or external system that interacts with QueueWise.

| Actor ID | Actor | Description |
|---|---|---|
| ACT-01 | Patient | Uses the mobile application to manage appointments and monitor queue information. |
| ACT-02 | Receptionist | Manages appointments, patient check-ins, and queue operations. |
| ACT-03 | Doctor / Healthcare Staff | Views relevant queue information and patient service progress. |
| ACT-04 | Hospital Administrator | Manages services, users, and system analytics. |
| ACT-05 | System Administrator | Manages technical system configurations and access-related administration. |
| ACT-06 | Prediction Service | Processes queue-related information to generate waiting-time estimates. |
| ACT-07 | Notification Service | Supports the delivery of appointment and queue-related notifications. |

---

## 3. Use Case Overview

The following table identifies the major use cases of QueueWise.

| Use Case ID | Use Case Name | Primary Actor |
|---|---|---|
| UC-01 | Register Account | Patient |
| UC-02 | Log In | Patient / Staff |
| UC-03 | Manage Profile | Patient |
| UC-04 | View Healthcare Services | Patient |
| UC-05 | View Available Appointment Slots | Patient |
| UC-06 | Book Appointment | Patient |
| UC-07 | View Appointments | Patient |
| UC-08 | Cancel Appointment | Patient |
| UC-09 | Manage Appointments | Receptionist |
| UC-10 | Check In Patient | Receptionist |
| UC-11 | Create Queue Entry | Receptionist / System |
| UC-12 | View Queue Position | Patient |
| UC-13 | View Active Queue | Receptionist |
| UC-14 | Update Queue Status | Receptionist |
| UC-15 | View Queue Information | Doctor / Healthcare Staff |
| UC-16 | Generate Waiting-Time Estimate | Prediction Service |
| UC-17 | View Waiting-Time Estimate | Patient |
| UC-18 | Receive Notifications | Patient |
| UC-19 | Access Staff Dashboard | Receptionist / Healthcare Staff |
| UC-20 | Manage Healthcare Services | Hospital Administrator |
| UC-21 | Manage User Accounts and Roles | Hospital Administrator |
| UC-22 | View Analytics and Reports | Hospital Administrator |
| UC-23 | Manage System Configuration | System Administrator |

---

## 4. Detailed Use Case Specifications

### UC-01: Register Account

| Field | Details |
|---|---|
| Use Case ID | UC-01 |
| Use Case Name | Register Account |
| Primary Actor | Patient |
| Supporting Actors | Authentication Service |
| Description | Allows a new patient to create a QueueWise account. |
| Preconditions | The patient does not already have an account using the same registered email address. |
| Trigger | The patient selects the registration option. |

**Main Flow**

1. The patient opens the QueueWise application.
2. The patient selects the registration option.
3. The system displays the registration form.
4. The patient enters the required registration details.
5. The system validates the entered information.
6. The system creates the patient account.
7. The system displays a registration confirmation.

**Alternative Flows**

- A1: If required information is missing, the system requests the missing details.
- A2: If the email address is invalid, the system displays a validation message.
- A3: If the email address is already registered, the system informs the patient that an account already exists.

**Postconditions**

- A valid patient account is created.
- The patient can proceed to log in.

**Related Requirements:** FR-01

**Related User Story:** US-01

---

### UC-02: Log In

| Field | Details |
|---|---|
| Use Case ID | UC-02 |
| Use Case Name | Log In |
| Primary Actor | Patient / Staff |
| Supporting Actors | Authentication Service |
| Description | Allows registered users to access QueueWise using valid credentials. |
| Preconditions | The user has an existing account. |
| Trigger | The user selects the login option. |

**Main Flow**

1. The user opens the application or staff dashboard.
2. The user enters login credentials.
3. The system validates the credentials.
4. The system identifies the user's assigned role.
5. The system creates an authenticated session.
6. The system directs the user to the appropriate interface.

**Alternative Flows**

- A1: If the credentials are incorrect, the system displays an error message.
- A2: If required fields are empty, the system requests the missing information.
- A3: If the account is disabled, the system prevents access and displays an appropriate message.

**Postconditions**

- The user is authenticated.
- The user can access features permitted by their role.

**Related Requirements:** FR-02, FR-03, FR-05

**Related User Stories:** US-02, US-22

---

### UC-03: Manage Profile

| Field | Details |
|---|---|
| Use Case ID | UC-03 |
| Use Case Name | Manage Profile |
| Primary Actor | Patient |
| Supporting Actors | Authentication Service |
| Description | Allows a patient to view and update permitted profile information. |
| Preconditions | The patient is logged in. |
| Trigger | The patient opens the profile section. |

**Main Flow**

1. The patient opens the profile section.
2. The system displays the available profile information.
3. The patient selects the edit option.
4. The patient updates permitted information.
5. The system validates the changes.
6. The system saves the updated information.
7. The system displays a confirmation message.

**Alternative Flows**

- A1: If the information is invalid, the system displays a validation message.
- A2: If the patient cancels the update, the system discards unsaved changes.

**Postconditions**

- The profile is updated when valid changes are submitted.
- Otherwise, the existing profile information remains unchanged.

**Related Requirements:** FR-06

**Related User Story:** US-04

---

### UC-04: View Healthcare Services

| Field | Details |
|---|---|
| Use Case ID | UC-04 |
| Use Case Name | View Healthcare Services |
| Primary Actor | Patient |
| Supporting Actors | System |
| Description | Allows patients to view available healthcare services. |
| Preconditions | The application is accessible. |
| Trigger | The patient opens the healthcare services section. |

**Main Flow**

1. The patient opens the services section.
2. The system retrieves available healthcare services.
3. The system displays the service information.
4. The patient selects a service to view more details.

**Alternative Flows**

- A1: If no services are available, the system displays an appropriate message.
- A2: If service information cannot be retrieved, the system displays an error message.

**Postconditions**

- The patient can view the available healthcare services.

**Related Requirements:** FR-07

**Related User Story:** US-05

---

### UC-05: View Available Appointment Slots

| Field | Details |
|---|---|
| Use Case ID | UC-05 |
| Use Case Name | View Available Appointment Slots |
| Primary Actor | Patient |
| Supporting Actors | System |
| Description | Allows patients to view available appointment dates and times. |
| Preconditions | The patient has selected a healthcare service. |
| Trigger | The patient requests available appointment slots. |

**Main Flow**

1. The patient selects a healthcare service.
2. The patient opens the appointment availability section.
3. The system retrieves available dates and time slots.
4. The system displays the available options.
5. The patient selects a suitable slot.

**Alternative Flows**

- A1: If no slots are available, the system displays an appropriate message.
- A2: If the selected slot becomes unavailable, the system requests another selection.

**Postconditions**

- The patient can select an available appointment slot.

**Related Requirements:** FR-08

**Related User Story:** US-06

---

### UC-06: Book Appointment

| Field | Details |
|---|---|
| Use Case ID | UC-06 |
| Use Case Name | Book Appointment |
| Primary Actor | Patient |
| Supporting Actors | System, Notification Service |
| Description | Allows a patient to book an available appointment. |
| Preconditions | The patient is logged in and has selected an available appointment slot. |
| Trigger | The patient confirms the appointment booking. |

**Main Flow**

1. The patient selects a healthcare service.
2. The patient selects an available date and time.
3. The system displays the booking details.
4. The patient confirms the booking.
5. The system checks slot availability again.
6. The system creates the appointment.
7. The system generates a unique appointment reference.
8. The system displays booking confirmation.
9. The system generates appointment confirmation information.

**Alternative Flows**

- A1: If the selected slot is no longer available, the system prevents the booking.
- A2: If required information is missing, the system requests the missing details.
- A3: If booking creation fails, the system displays an error message and does not show a successful confirmation.

**Postconditions**

- A valid appointment is created.
- The appointment is associated with the patient.
- Confirmation information is generated.

**Related Requirements:** FR-09, FR-10, FR-31

**Related User Stories:** US-07, US-19

---

### UC-07: View Appointments

| Field | Details |
|---|---|
| Use Case ID | UC-07 |
| Use Case Name | View Appointments |
| Primary Actor | Patient |
| Supporting Actors | System |
| Description | Allows a patient to view their appointment records. |
| Preconditions | The patient is logged in. |
| Trigger | The patient opens the appointments section. |

**Main Flow**

1. The patient opens the appointments section.
2. The system retrieves appointments associated with the patient.
3. The system displays relevant appointment details.
4. The patient selects an appointment to view additional information.

**Alternative Flows**

- A1: If no appointments exist, the system displays an appropriate message.
- A2: If appointment information cannot be retrieved, the system displays an error message.

**Postconditions**

- The patient's appointment information is displayed.

**Related Requirements:** FR-11, FR-12

**Related User Story:** US-08

---

### UC-08: Cancel Appointment

| Field | Details |
|---|---|
| Use Case ID | UC-08 |
| Use Case Name | Cancel Appointment |
| Primary Actor | Patient |
| Supporting Actors | System |
| Description | Allows a patient to cancel an eligible appointment. |
| Preconditions | The patient is logged in and has an eligible appointment. |
| Trigger | The patient selects the cancellation option. |

**Main Flow**

1. The patient opens their appointments.
2. The patient selects an eligible appointment.
3. The patient selects the cancellation option.
4. The system requests cancellation confirmation.
5. The patient confirms cancellation.
6. The system updates the appointment status.
7. The system displays a cancellation confirmation.

**Alternative Flows**

- A1: If the patient does not confirm, the system keeps the appointment unchanged.
- A2: If the appointment is not eligible for cancellation, the system prevents cancellation.
- A3: If the cancellation operation fails, the system displays an error message.

**Postconditions**

- The appointment status is updated to cancelled when the operation succeeds.

**Related Requirements:** FR-13

**Related User Story:** US-09

---

### UC-09: Manage Appointments

| Field | Details |
|---|---|
| Use Case ID | UC-09 |
| Use Case Name | Manage Appointments |
| Primary Actor | Receptionist |
| Supporting Actors | System |
| Description | Allows authorised receptionists to view and manage appointment records. |
| Preconditions | The receptionist is authenticated and authorised. |
| Trigger | The receptionist opens appointment management. |

**Main Flow**

1. The receptionist opens the staff dashboard.
2. The receptionist selects appointment management.
3. The system displays relevant appointment records.
4. The receptionist selects an appointment.
5. The system displays appointment details.
6. The receptionist performs an authorised management action.
7. The system validates and saves the changes.
8. The system displays the updated appointment information.

**Alternative Flows**

- A1: If no appointments exist, the system displays an appropriate message.
- A2: If the requested action is not permitted, the system prevents the operation.
- A3: If an update fails, the system displays an error message.

**Postconditions**

- The appointment information is updated when an authorised operation succeeds.

**Related Requirements:** FR-14

**Related User Story:** US-10

---

### UC-10: Check In Patient

| Field | Details |
|---|---|
| Use Case ID | UC-10 |
| Use Case Name | Check In Patient |
| Primary Actor | Receptionist |
| Supporting Actors | Patient, System |
| Description | Allows a receptionist to record the arrival of a patient with an eligible appointment. |
| Preconditions | The receptionist is authenticated and the patient has an eligible appointment. |
| Trigger | The patient arrives and requests check-in. |

**Main Flow**

1. The receptionist opens the check-in section.
2. The receptionist searches for the patient's appointment.
3. The system retrieves the appointment information.
4. The receptionist verifies the appointment details.
5. The receptionist confirms the patient's arrival.
6. The system records the check-in.
7. The system displays check-in confirmation.

**Alternative Flows**

- A1: If the appointment cannot be found, the system displays an appropriate message.
- A2: If the appointment is not eligible, the system prevents check-in.
- A3: If the appointment has already been checked in, the system prevents duplicate active check-in.

**Postconditions**

- The patient's arrival is recorded.
- The patient becomes eligible for queue entry creation.

**Related Requirements:** FR-15, FR-16

**Related User Story:** US-11

---

### UC-11: Create Queue Entry

| Field | Details |
|---|---|
| Use Case ID | UC-11 |
| Use Case Name | Create Queue Entry |
| Primary Actor | Receptionist / System |
| Supporting Actors | Patient |
| Description | Creates a queue entry for an eligible checked-in patient. |
| Preconditions | The patient's check-in has been completed successfully. |
| Trigger | Queue entry creation is requested after check-in. |

**Main Flow**

1. The system identifies the checked-in appointment.
2. The system verifies queue entry eligibility.
3. The system creates a queue entry.
4. The system generates a unique queue reference.
5. The system assigns an initial queue status.
6. The system saves the queue entry.
7. The system makes the queue information available to authorised users.

**Alternative Flows**

- A1: If the patient is not eligible, the system does not create a queue entry.
- A2: If an active queue entry already exists for the appointment, the system prevents duplication.
- A3: If queue entry creation fails, the system displays an appropriate error message.

**Postconditions**

- A valid queue entry is created.
- The queue entry is available for queue management.

**Related Requirements:** FR-16, FR-17

**Related User Story:** US-12

---

### UC-12: View Queue Position

| Field | Details |
|---|---|
| Use Case ID | UC-12 |
| Use Case Name | View Queue Position |
| Primary Actor | Patient |
| Supporting Actors | System |
| Description | Allows patients to view their current queue position and status. |
| Preconditions | The patient is logged in and has an active queue entry. |
| Trigger | The patient opens the queue tracking section. |

**Main Flow**

1. The patient opens the queue tracking section.
2. The system retrieves the patient's active queue entry.
3. The system calculates or retrieves the current queue position.
4. The system displays the queue reference and status.
5. The system refreshes the information when relevant queue changes occur.

**Alternative Flows**

- A1: If no active queue entry exists, the system displays an appropriate message.
- A2: If queue information cannot be retrieved, the system displays an error message.

**Postconditions**

- The patient can view their current queue information.

**Related Requirements:** FR-18, FR-22

**Related User Story:** US-13

---

### UC-13: View Active Queue

| Field | Details |
|---|---|
| Use Case ID | UC-13 |
| Use Case Name | View Active Queue |
| Primary Actor | Receptionist |
| Supporting Actors | System |
| Description | Allows receptionists to view active queue entries. |
| Preconditions | The receptionist is authenticated and authorised. |
| Trigger | The receptionist opens queue management. |

**Main Flow**

1. The receptionist opens the queue management section.
2. The system retrieves active queue entries.
3. The system displays queue references, positions, and statuses.
4. The receptionist selects an entry to view additional information.

**Alternative Flows**

- A1: If no active entries exist, the system displays an appropriate message.
- A2: If queue information cannot be retrieved, the system displays an error message.

**Postconditions**

- Active queue information is displayed to the receptionist.

**Related Requirements:** FR-19

**Related User Story:** US-14

---

### UC-14: Update Queue Status

| Field | Details |
|---|---|
| Use Case ID | UC-14 |
| Use Case Name | Update Queue Status |
| Primary Actor | Receptionist |
| Supporting Actors | System, Notification Service |
| Description | Allows authorised receptionists to update the status of queue entries. |
| Preconditions | The receptionist is authenticated and an eligible queue entry exists. |
| Trigger | The receptionist selects a queue entry and requests a status update. |

**Main Flow**

1. The receptionist opens the active queue.
2. The receptionist selects a queue entry.
3. The receptionist selects an appropriate status.
4. The system validates the requested status transition.
5. The system updates the queue entry.
6. The system refreshes the relevant queue information.
7. The system generates a notification event when applicable.

**Alternative Flows**

- A1: If the requested status transition is invalid, the system prevents the update.
- A2: If the queue entry cannot be found, the system displays an error message.
- A3: If the update fails, the system retains the previous valid status.

**Postconditions**

- The queue status is updated when the operation succeeds.
- Relevant system interfaces can reflect the updated status.

**Related Requirements:** FR-20, FR-21, FR-23, FR-32

**Related User Story:** US-15

---

### UC-15: View Queue Information

| Field | Details |
|---|---|
| Use Case ID | UC-15 |
| Use Case Name | View Queue Information |
| Primary Actor | Doctor / Healthcare Staff |
| Supporting Actors | System |
| Description | Allows authorised healthcare staff to view relevant queue information. |
| Preconditions | The healthcare staff member is authenticated and authorised. |
| Trigger | The staff member opens the queue information section. |

**Main Flow**

1. The healthcare staff member opens the staff dashboard.
2. The staff member selects the queue information section.
3. The system retrieves relevant queue entries.
4. The system displays queue information permitted for that role.

**Alternative Flows**

- A1: If no relevant queue entries exist, the system displays an appropriate message.
- A2: If the staff member does not have permission, the system denies access.

**Postconditions**

- Relevant queue information is displayed to authorised healthcare staff.

**Related Requirements:** FR-05, FR-19

**Related User Story:** US-16

---

### UC-16: Generate Waiting-Time Estimate

| Field | Details |
|---|---|
| Use Case ID | UC-16 |
| Use Case Name | Generate Waiting-Time Estimate |
| Primary Actor | Prediction Service |
| Supporting Actors | System |
| Description | Generates an estimated waiting time using available queue-related information. |
| Preconditions | Valid queue information and required prediction inputs are available. |
| Trigger | A new estimate is requested or relevant queue information changes. |

**Main Flow**

1. The system identifies the relevant active queue entry.
2. The system collects available prediction inputs.
3. The system validates the input information.
4. The system sends the required information to the prediction component.
5. The prediction component processes the information.
6. The prediction component returns an estimated waiting time.
7. The system stores or updates the estimate.
8. The system makes the estimate available to the patient.

**Alternative Flows**

- A1: If required input information is missing, the system handles the prediction request without generating an unsupported estimate.
- A2: If the prediction service is unavailable, the system displays an appropriate unavailable message.
- A3: If the prediction result is invalid, the system rejects the result.

**Postconditions**

- A valid waiting-time estimate is generated and made available when sufficient information exists.

**Related Requirements:** FR-24, FR-25, FR-26, FR-27, FR-28, FR-29, FR-30

**Related User Stories:** US-17, US-18

---

### UC-17: View Waiting-Time Estimate

| Field | Details |
|---|---|
| Use Case ID | UC-17 |
| Use Case Name | View Waiting-Time Estimate |
| Primary Actor | Patient |
| Supporting Actors | Prediction Service, System |
| Description | Allows patients to view their estimated waiting time. |
| Preconditions | The patient is logged in and has an active queue entry. |
| Trigger | The patient opens the queue tracking section. |

**Main Flow**

1. The patient opens queue tracking.
2. The system retrieves the latest available waiting-time estimate.
3. The system displays the estimate.
4. The system identifies the displayed value as an estimate.
5. The patient can view updated information when a new estimate becomes available.

**Alternative Flows**

- A1: If no estimate is available, the system displays an appropriate message.
- A2: If the prediction service is unavailable, the system informs the patient that the estimate cannot currently be displayed.

**Postconditions**

- The patient can view the latest available waiting-time estimate or its availability status.

**Related Requirements:** FR-24, FR-28, FR-30

**Related User Stories:** US-17, US-18

---

### UC-18: Receive Notifications

| Field | Details |
|---|---|
| Use Case ID | UC-18 |
| Use Case Name | Receive Notifications |
| Primary Actor | Patient |
| Supporting Actors | Notification Service, System |
| Description | Provides patients with relevant appointment and queue-related notifications. |
| Preconditions | The patient has an account and relevant notification conditions are satisfied. |
| Trigger | An appointment or queue-related notification event occurs. |

**Main Flow**

1. A supported appointment or queue event occurs.
2. The system identifies the relevant patient.
3. The system creates the appropriate notification.
4. The notification service processes the notification request.
5. The system makes the notification available through the supported notification channel.

**Alternative Flows**

- A1: If notification delivery fails, the system handles the failure without incorrectly changing the appointment or queue status.
- A2: If notifications are disabled for a supported notification type, the system follows the applicable notification settings.

**Postconditions**

- A notification is made available or its delivery status is recorded where supported.

**Related Requirements:** FR-31, FR-32, FR-33, FR-34

**Related User Stories:** US-19, US-20, US-21

---

### UC-19: Access Staff Dashboard

| Field | Details |
|---|---|
| Use Case ID | UC-19 |
| Use Case Name | Access Staff Dashboard |
| Primary Actor | Receptionist / Healthcare Staff |
| Supporting Actors | Authentication Service, System |
| Description | Allows authorised staff members to access their dashboard. |
| Preconditions | The staff member has a valid account and is authenticated. |
| Trigger | The staff member opens the staff dashboard. |

**Main Flow**

1. The staff member logs in.
2. The system verifies the staff role.
3. The system checks the staff member's access permissions.
4. The system loads the appropriate dashboard.
5. The system displays features permitted for that role.

**Alternative Flows**

- A1: If the user does not have a staff role, the system denies dashboard access.
- A2: If the session is invalid, the system requests authentication.

**Postconditions**

- An authorised staff member can access the appropriate dashboard.

**Related Requirements:** FR-05, FR-35, FR-36

**Related User Stories:** US-22, US-23

---

### UC-20: Manage Healthcare Services

| Field | Details |
|---|---|
| Use Case ID | UC-20 |
| Use Case Name | Manage Healthcare Services |
| Primary Actor | Hospital Administrator |
| Supporting Actors | System |
| Description | Allows administrators to manage available healthcare services. |
| Preconditions | The administrator is authenticated and authorised. |
| Trigger | The administrator opens service management. |

**Main Flow**

1. The administrator opens the administration dashboard.
2. The administrator selects service management.
3. The system displays existing services.
4. The administrator selects an action to add or update a service.
5. The administrator enters the required information.
6. The system validates the information.
7. The system saves the changes.
8. The system displays confirmation.

**Alternative Flows**

- A1: If required information is missing, the system requests the missing details.
- A2: If the information is invalid, the system displays a validation message.
- A3: If the administrator does not have permission, the system denies the operation.

**Postconditions**

- Healthcare service information is updated when the operation succeeds.

**Related Requirements:** FR-42

**Related User Story:** US-24

---

### UC-21: Manage User Accounts and Roles

| Field | Details |
|---|---|
| Use Case ID | UC-21 |
| Use Case Name | Manage User Accounts and Roles |
| Primary Actor | Hospital Administrator |
| Supporting Actors | Authentication Service, System |
| Description | Allows administrators to manage permitted user accounts and assigned roles. |
| Preconditions | The administrator is authenticated and authorised. |
| Trigger | The administrator opens user management. |

**Main Flow**

1. The administrator opens user management.
2. The system displays permitted user information.
3. The administrator selects a user account.
4. The administrator performs an authorised account or role management action.
5. The system validates the requested change.
6. The system saves the change.
7. The system displays confirmation.

**Alternative Flows**

- A1: If the selected account cannot be found, the system displays an appropriate message.
- A2: If the requested role assignment is invalid, the system prevents the change.
- A3: If the administrator lacks permission, the system denies the operation.

**Postconditions**

- The relevant account or role information is updated when the operation succeeds.

**Related Requirements:** FR-41, FR-43

**Related User Story:** US-25

---

### UC-22: View Analytics and Reports

| Field | Details |
|---|---|
| Use Case ID | UC-22 |
| Use Case Name | View Analytics and Reports |
| Primary Actor | Hospital Administrator |
| Supporting Actors | System |
| Description | Allows administrators to view available appointment and queue analytics. |
| Preconditions | The administrator is authenticated and authorised. |
| Trigger | The administrator opens the analytics section. |

**Main Flow**

1. The administrator opens the administration dashboard.
2. The administrator selects analytics and reports.
3. The system retrieves available records.
4. The system processes the required summary information.
5. The system displays relevant statistics and reports.
6. The administrator reviews the available information.

**Alternative Flows**

- A1: If there is insufficient data, the system displays an appropriate message.
- A2: If the report cannot be generated, the system displays an error message.
- A3: If the administrator is not authorised, the system denies access.

**Postconditions**

- Available analytics and reports are displayed to the authorised administrator.

**Related Requirements:** FR-44, FR-45, FR-46

**Related User Story:** US-26

---

### UC-23: Manage System Configuration

| Field | Details |
|---|---|
| Use Case ID | UC-23 |
| Use Case Name | Manage System Configuration |
| Primary Actor | System Administrator |
| Supporting Actors | System |
| Description | Allows authorised system administrators to manage permitted technical system configurations. |
| Preconditions | The system administrator is authenticated and has the required permissions. |
| Trigger | The administrator opens the system configuration section. |

**Main Flow**

1. The system administrator accesses the administration interface.
2. The system verifies the administrator's permissions.
3. The system displays permitted configuration options.
4. The administrator selects a configuration setting.
5. The administrator enters the required changes.
6. The system validates the changes.
7. The system saves the configuration.
8. The system displays confirmation.

**Alternative Flows**

- A1: If the configuration values are invalid, the system rejects the changes.
- A2: If the administrator lacks permission, the system denies access.
- A3: If the configuration update fails, the system retains the previous valid configuration.

**Postconditions**

- The configuration is updated when a valid authorised operation succeeds.

**Related Requirements:** FR-41, FR-43

**Related User Story:** Not directly mapped to a current user story; subject to further backlog refinement.

---

## 5. Use Case Relationships and Dependencies

The main QueueWise use cases have the following dependencies:

| Use Case | Dependency | Explanation |
|---|---|---|
| UC-06: Book Appointment | UC-04, UC-05 | A patient selects a healthcare service and an available appointment slot before booking. |
| UC-10: Check In Patient | UC-06 | A patient must have an eligible appointment before check-in. |
| UC-11: Create Queue Entry | UC-10 | A successful check-in is required before queue entry creation. |
| UC-12: View Queue Position | UC-11 | An active queue entry is required to view queue position. |
| UC-16: Generate Waiting-Time Estimate | UC-11 | An eligible queue entry and valid prediction inputs are required. |
| UC-17: View Waiting-Time Estimate | UC-16 | A generated estimate must be available for display. |
| UC-14: Update Queue Status | UC-13 | Queue entries must be available for authorised status management. |
| UC-18: Receive Notifications | UC-06, UC-14 | Supported appointment and queue events may generate notifications. |
| UC-22: View Analytics and Reports | System Records | Relevant appointment and queue records are required for analytics. |

---

## 6. Actor and Use Case Summary

| Actor | Main Use Cases |
|---|---|
| Patient | UC-01 to UC-08, UC-12, UC-17, UC-18 |
| Receptionist | UC-02, UC-09 to UC-14, UC-19 |
| Doctor / Healthcare Staff | UC-02, UC-15, UC-19 |
| Hospital Administrator | UC-20, UC-21, UC-22 |
| System Administrator | UC-23 |
| Prediction Service | UC-16 |
| Notification Service | UC-06, UC-14, UC-18 |

---

## 7. Use Case Analysis Limitations

- The use cases are based on the proposed QueueWise system requirements.
- The actor roles and workflows are hypothetical and have not been validated through actual hospital interviews or observations.
- The use cases describe intended system behaviour rather than an already implemented system.
- External healthcare system integrations are not included in the initial project scope.
- The prediction and notification processes will initially be demonstrated using simulated data and available development tools.
- Further refinement may be required during system design and implementation.

---

## 8. Conclusion

This document defines the main use cases and interactions for the QueueWise system.

It provides a structured description of how patients, receptionists, healthcare staff, and administrators are expected to interact with the proposed system.

These specifications will support the next stages of system modelling, database design, interface design, development, and testing.

---

**End of Document**

| Field | Details |
|---|---|
| Document ID | QW-BA-007 |
| Document Version | 1.0 |
| Document Status | Initial Draft |
