
# QueueWise – User Stories and Acceptance Criteria

## Document Information

| Field | Details |
|---|---|
| Project Name | QueueWise |
| Document Name | User Stories and Acceptance Criteria |
| Document ID | QW-BA-006 |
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

The purpose of this document is to define the user stories and acceptance criteria for the QueueWise system.

User stories describe the functionality from the perspective of the people who will interact with the system. Acceptance criteria define the conditions that must be satisfied for each story to be considered complete.

This document translates the functional requirements in the Software Requirements Specification (SRS) into user-focused development items.

### 1.2 User Story Format

Each user story follows this format:

> As a [user role], I want [functionality], so that [expected benefit].

### 1.3 Acceptance Criteria Format

Acceptance criteria use clear, testable conditions. Where appropriate, the Given–When–Then format is used.

- **Given:** The initial condition.
- **When:** The action performed.
- **Then:** The expected result.

### 1.4 Priority Definitions

| Priority | Description |
|---|---|
| Must Have | Essential for the initial functional prototype. |
| Should Have | Important functionality that should be implemented where feasible. |
| Could Have | Useful functionality that may be implemented depending on available time. |

## 2. User Roles

| Role ID | User Role | Description |
|---|---|---|
| ROLE-01 | Patient | Uses the mobile application to access appointments, check in, monitor queue information, and submit feedback. |
| ROLE-02 | Receptionist | Manages appointments, patient check-ins, and queue entries. |
| ROLE-03 | Doctor / Healthcare Staff | Views relevant queue information and updates service progress where authorised. |
| ROLE-04 | Hospital Administrator | Manages healthcare facilities, departments, services, and operational information. |
| ROLE-05 | System Administrator | Manages user accounts, roles, and access permissions. |

## 3. Product Backlog Structure

The QueueWise product backlog is organised into the following epics.

| Epic ID | Epic Name | Description |
|---|---|---|
| EP-01 | User Authentication and Profile Management | Patient registration, login, logout, and profile management. |
| EP-02 | Healthcare Facility and Service Discovery | Browsing healthcare facilities, departments, and services. |
| EP-03 | Appointment Management | Viewing appointment availability, requesting appointments, viewing history, and cancellations. |
| EP-04 | Patient Check-In and Queue Management | Patient check-in, digital queue tickets, queue monitoring, and staff queue operations. |
| EP-05 | Waiting-Time Estimation | Preparing prediction inputs, generating estimates, and handling prediction results. |
| EP-06 | Notifications and Patient Feedback | Appointment notifications, queue notifications, and patient feedback. |
| EP-07 | Staff Dashboard and Operations | Staff dashboard access, appointment summaries, queue summaries, and service-counter information. |
| EP-08 | Administration and Analytics | Facility, department, service, staff, role, and analytics management. |

## 4. User Stories and Acceptance Criteria

### EP-01: User Authentication and Profile Management

#### US-01: Patient Registration

| Field | Details |
|---|---|
| User Story ID | US-01 |
| Epic | EP-01 – User Authentication and Profile Management |
| User Role | Patient |
| Priority | Must Have |
| Related Requirements | FR-01 |

**User Story**

As a patient, I want to create an account so that I can access QueueWise patient services.

**Acceptance Criteria**

1. Given a patient is on the registration screen, when valid required information is submitted, then the system shall create the patient account.
2. Given required registration information is missing, when the patient submits the form, then the system shall display appropriate validation messages.
3. Given an email address or other unique account identifier is already registered, when the patient attempts registration, then the system shall prevent duplicate account creation.
4. Given registration is successful, when the account is created, then the system shall provide an appropriate confirmation.

#### US-02: User Login

| Field | Details |
|---|---|
| User Story ID | US-02 |
| Epic | EP-01 – User Authentication and Profile Management |
| User Role | Registered User |
| Priority | Must Have |
| Related Requirements | FR-02, FR-03 |

**User Story**

As a registered user, I want to log in securely so that I can access the functions permitted for my account.

**Acceptance Criteria**

1. Given a registered user is on the login screen, when valid credentials are submitted, then the system shall authenticate the user.
2. Given valid credentials are submitted, when authentication succeeds, then the system shall display the appropriate interface for the user's role.
3. Given incorrect credentials are submitted, when authentication fails, then the system shall display an appropriate error message.
4. Given required login fields are empty, when the user submits the form, then the system shall display validation messages.

#### US-03: User Logout

| Field | Details |
|---|---|
| User Story ID | US-03 |
| Epic | EP-01 – User Authentication and Profile Management |
| User Role | Authenticated User |
| Priority | Must Have |
| Related Requirements | FR-04 |

**User Story**

As an authenticated user, I want to log out so that my account is no longer accessible through the active session.

**Acceptance Criteria**

1. Given a user has an active session, when the user selects the logout option, then the system shall terminate the active session.
2. Given logout is successful, when the session ends, then the system shall redirect the user to the login screen or appropriate public screen.
3. Given a user has logged out, when the user attempts to access a protected screen using the previous session, then the system shall require authentication.
4. Given the user logs out, then the system shall not continue to display protected account information as an authenticated session.

#### US-04: Patient Profile Management

| Field | Details |
|---|---|
| User Story ID | US-04 |
| Epic | EP-01 – User Authentication and Profile Management |
| User Role | Patient |
| Priority | Should Have |
| Related Requirements | FR-06 |

**User Story**

As a patient, I want to view and update my permitted profile information so that my account details remain accurate.

**Acceptance Criteria**

1. Given a patient is authenticated, when the patient opens the profile section, then the system shall display the permitted profile information.
2. Given a patient edits valid profile information, when the patient saves the changes, then the system shall update the relevant information.
3. Given invalid information is entered, when the patient attempts to save, then the system shall display appropriate validation messages.
4. A patient shall not be able to modify information that is restricted by the system.

### EP-02: Healthcare Facility and Service Discovery

#### US-05: Browse Healthcare Facilities

| Field | Details |
|---|---|
| User Story ID | US-05 |
| Epic | EP-02 – Healthcare Facility and Service Discovery |
| User Role | Patient |
| Priority | Must Have |
| Related Requirements | FR-07 |

**User Story**

As a patient, I want to browse available healthcare facilities so that I can select a suitable facility.

**Acceptance Criteria**

1. Given a patient opens the facility browsing section, when available facility records exist, then the system shall display the available facilities.
2. Given facility information is available, then the system shall display relevant details for each facility.
3. Given no facilities are available, then the system shall display an appropriate empty-state message.
4. The patient shall be able to select a facility to view its associated information.

#### US-06: Browse Departments and Services

| Field | Details |
|---|---|
| User Story ID | US-06 |
| Epic | EP-02 – Healthcare Facility and Service Discovery |
| User Role | Patient |
| Priority | Must Have |
| Related Requirements | FR-08 |

**User Story**

As a patient, I want to view departments and their associated services so that I can identify the appropriate service for my appointment request.

**Acceptance Criteria**

1. Given a patient has selected a healthcare facility, when the patient opens its department section, then the system shall display the departments associated with that facility.
2. Given a department is selected, then the system shall display its available services.
3. Given a facility has no available departments or services, then the system shall display an appropriate message.
4. The system shall not display inactive or unavailable records as bookable services.

### EP-03: Appointment Management

#### US-07: View Available Appointment Slots

| Field | Details |
|---|---|
| User Story ID | US-07 |
| Epic | EP-03 – Appointment Management |
| User Role | Patient |
| Priority | Must Have |
| Related Requirements | FR-09 |

**User Story**

As a patient, I want to view available appointment slots so that I can choose a suitable appointment time.

**Acceptance Criteria**

1. Given a patient has selected a valid facility, department, or service, when appointment availability is requested, then the system shall display the available slots.
2. The system shall display relevant appointment date and time information.
3. Unavailable or fully booked slots shall not be presented as available.
4. Given no appointment slots are available, then the system shall display an appropriate message.

#### US-08: Request an Appointment

| Field | Details |
|---|---|
| User Story ID | US-08 |
| Epic | EP-03 – Appointment Management |
| User Role | Patient |
| Priority | Must Have |
| Related Requirements | FR-10, FR-11, FR-12 |

**User Story**

As a patient, I want to request an appointment using an available slot so that my appointment can be recorded in the system.

**Acceptance Criteria**

1. Given a patient has selected a valid available appointment slot, when the patient submits the appointment request, then the system shall validate the request.
2. Given the selected slot remains available, when validation succeeds, then the system shall record the appointment.
3. Given the appointment is successfully recorded, then the system shall display appointment confirmation information.
4. Given the selected slot is no longer available, when the request is submitted, then the system shall reject the request and inform the patient.
5. The system shall prevent duplicate booking of a single-capacity appointment slot.

#### US-09: View Appointment History

| Field | Details |
|---|---|
| User Story ID | US-09 |
| Epic | EP-03 – Appointment Management |
| User Role | Patient |
| Priority | Must Have |
| Related Requirements | FR-13 |

**User Story**

As a patient, I want to view my appointment details and history so that I can monitor my previous and upcoming appointments.

**Acceptance Criteria**

1. Given a patient is authenticated, when the patient opens the appointment section, then the system shall display the patient's appointment records.
2. The system shall display relevant appointment details, including date, time, facility, department, and status where available.
3. The patient shall only be able to view their own appointment records.
4. Given no appointment records exist, then the system shall display an appropriate empty-state message.

#### US-10: Cancel an Appointment

| Field | Details |
|---|---|
| User Story ID | US-10 |
| Epic | EP-03 – Appointment Management |
| User Role | Patient |
| Priority | Must Have |
| Related Requirements | FR-14 |

**User Story**

As a patient, I want to request cancellation of an eligible appointment so that I can manage appointments I no longer need.

**Acceptance Criteria**

1. Given a patient has an eligible appointment, when the patient selects the cancellation option, then the system shall allow a cancellation request.
2. Given the cancellation request is accepted, then the system shall update the appointment status.
3. Given an appointment is not eligible for cancellation, then the system shall prevent cancellation and display an appropriate message.
4. The system shall not allow a patient to cancel another patient's appointment.

### EP-04: Patient Check-In and Queue Management

#### US-11: Staff Appointment Management

| Field | Details |
|---|---|
| User Story ID | US-11 |
| Epic | EP-04 – Patient Check-In and Queue Management |
| User Role | Receptionist |
| Priority | Must Have |
| Related Requirements | FR-15 |

**User Story**

As a receptionist, I want to view and manage appointment records so that I can support patient arrivals and appointment operations.

**Acceptance Criteria**

1. Given a receptionist is authenticated and authorised, when the appointment management section is opened, then the system shall display relevant appointment records.
2. The receptionist shall be able to view relevant appointment details.
3. The receptionist shall be able to perform permitted appointment management actions.
4. Given a user does not have the required permissions, then the system shall prevent access to restricted appointment management functions.

#### US-12: Verify Patient Check-In

| Field | Details |
|---|---|
| User Story ID | US-12 |
| Epic | EP-04 – Patient Check-In and Queue Management |
| User Role | Receptionist / Patient |
| Priority | Must Have |
| Related Requirements | FR-16, FR-17 |

**User Story**

As a receptionist, I want to verify an eligible patient's arrival and record check-in so that the patient can proceed to the queue workflow.

**Acceptance Criteria**

1. Given a patient has an eligible appointment, when the authorised check-in process is completed, then the system shall record the check-in.
2. Given the appointment is invalid or ineligible, when check-in is attempted, then the system shall reject the request.
3. Given a patient has already checked in for the same appointment, then the system shall prevent an unintended duplicate check-in.
4. The system shall record the relevant appointment and check-in information.

#### US-13: Generate a Digital Queue Ticket

| Field | Details |
|---|---|
| User Story ID | US-13 |
| Epic | EP-04 – Patient Check-In and Queue Management |
| User Role | Patient / System |
| Priority | Must Have |
| Related Requirements | FR-18 |

**User Story**

As a patient, I want to receive a digital queue ticket after an eligible queue entry is created so that I can identify my place in the queue.

**Acceptance Criteria**

1. Given an eligible queue entry is created, when the system processes the entry, then it shall generate a digital queue ticket.
2. Each ticket shall have a unique identifier within the relevant queue context.
3. The ticket shall be associated with the correct patient and queue.
4. Given queue entry creation fails, then the system shall not display a false confirmation of successful ticket generation.

#### US-14: View Queue Position

| Field | Details |
|---|---|
| User Story ID | US-14 |
| Epic | EP-04 – Patient Check-In and Queue Management |
| User Role | Patient |
| Priority | Must Have |
| Related Requirements | FR-19 |

**User Story**

As a patient, I want to view my current queue position so that I can understand my place in the queue.

**Acceptance Criteria**

1. Given a patient has an active queue ticket, when the patient opens the queue section, then the system shall display the relevant queue position.
2. The displayed position shall reflect the latest available queue information.
3. The patient shall only be able to view their own queue information.
4. Given no active queue entry exists, then the system shall display an appropriate message.

#### US-15: View Active Queue

| Field | Details |
|---|---|
| User Story ID | US-15 |
| Epic | EP-04 – Patient Check-In and Queue Management |
| User Role | Receptionist / Doctor / Healthcare Staff |
| Priority | Must Have |
| Related Requirements | FR-20 |

**User Story**

As an authorised staff member, I want to view active queue entries so that I can monitor patients waiting for service.

**Acceptance Criteria**

1. Given an authorised staff member opens the active queue section, then the system shall display relevant active queue entries.
2. The system shall display relevant ticket identifiers and statuses.
3. The displayed information shall correspond to the selected facility, department, or service where applicable.
4. Users without the required permissions shall not be able to access restricted queue information.

#### US-16: Update Queue Status

| Field | Details |
|---|---|
| User Story ID | US-16 |
| Epic | EP-04 – Patient Check-In and Queue Management |
| User Role | Receptionist / Doctor / Healthcare Staff |
| Priority | Must Have |
| Related Requirements | FR-21, FR-22 |

**User Story**

As an authorised staff member, I want to update a queue ticket's status so that queue progress is accurately recorded.

**Acceptance Criteria**

1. Given an authorised staff member selects an eligible queue ticket, when a permitted status change is submitted, then the system shall update the ticket status.
2. Given an invalid status transition is requested, then the system shall reject the change.
3. Given a status update is successful, then the system shall display the updated status.
4. The system shall prevent unauthorised users from changing queue statuses.

#### US-17: Call the Next Patient

| Field | Details |
|---|---|
| User Story ID | US-17 |
| Epic | EP-04 – Patient Check-In and Queue Management |
| User Role | Receptionist / Doctor / Healthcare Staff |
| Priority | Must Have |
| Related Requirements | FR-23 |

**User Story**

As an authorised staff member, I want to call the next eligible patient so that queue service can progress in an organised way.

**Acceptance Criteria**

1. Given an active queue contains an eligible next patient, when an authorised staff member selects the call-next action, then the system shall identify the next eligible queue entry according to the configured queue rules.
2. The system shall update the selected ticket to the appropriate called status.
3. Given no eligible queue entry exists, then the system shall display an appropriate message.
4. The system shall not allow unauthorised users to call patients.

#### US-18: View Digital Queue Ticket Details

| Field | Details |
|---|---|
| User Story ID | US-18 |
| Epic | EP-04 – Patient Check-In and Queue Management |
| User Role | Patient |
| Priority | Must Have |
| Related Requirements | FR-24 |

**User Story**

As a patient, I want to view my digital queue ticket details so that I can understand the current status of my queue entry.

**Acceptance Criteria**

1. Given a patient has a valid queue ticket, when the patient opens the ticket, then the system shall display its relevant details.
2. The displayed information shall include the ticket identifier and current status.
3. The system shall display relevant facility, department, or service information where available.
4. The patient shall not be able to access another patient's ticket details.

### EP-05: Waiting-Time Estimation

#### US-19: Prepare Waiting-Time Prediction Information

| Field | Details |
|---|---|
| User Story ID | US-19 |
| Epic | EP-05 – Waiting-Time Estimation |
| User Role | System |
| Priority | Should Have |
| Related Requirements | FR-25 |

**User Story**

As the system, I want to collect available queue-related information so that a waiting-time estimate can be generated.

**Acceptance Criteria**

1. Given a valid queue record exists, when an estimate is requested, then the system shall retrieve the available required queue information.
2. The available information may include patients ahead, active counters, average service duration, and relevant time information.
3. The system shall associate the prediction inputs with the correct queue context.
4. The system shall not use medical urgency as a prediction or prioritisation input.

#### US-20: Validate Prediction Inputs

| Field | Details |
|---|---|
| User Story ID | US-20 |
| Epic | EP-05 – Waiting-Time Estimation |
| User Role | System |
| Priority | Should Have |
| Related Requirements | FR-26 |

**User Story**

As the system, I want to validate prediction inputs so that invalid or incomplete information is not processed as a reliable estimate.

**Acceptance Criteria**

1. Given prediction inputs are received, when validation is performed, then the system shall check the required input fields.
2. Given required input information is missing or invalid, then the system shall reject or appropriately handle the prediction request.
3. Given all required inputs are valid, then the system shall allow the estimation process to continue.
4. Validation failures shall not be presented as successful predictions.

#### US-21: Generate a Waiting-Time Estimate

| Field | Details |
|---|---|
| User Story ID | US-21 |
| Epic | EP-05 – Waiting-Time Estimation |
| User Role | System / Prediction Service |
| Priority | Should Have |
| Related Requirements | FR-27 |

**User Story**

As the system, I want to calculate an approximate waiting-time estimate so that patients can receive an indication of their expected waiting period.

**Acceptance Criteria**

1. Given valid prediction inputs are available, when the prediction component processes the request, then it shall return an estimated waiting time.
2. The returned estimate shall be associated with the correct queue context.
3. The prediction component shall use the configured estimation method or trained model.
4. The system shall not represent an estimate as a guaranteed service time.

#### US-22: View and Refresh Waiting-Time Estimates

| Field | Details |
|---|---|
| User Story ID | US-22 |
| Epic | EP-05 – Waiting-Time Estimation |
| User Role | Patient |
| Priority | Should Have |
| Related Requirements | FR-28, FR-29, FR-30 |

**User Story**

As a patient, I want to view the available waiting-time estimate so that I can understand the approximate time remaining before service.

**Acceptance Criteria**

1. Given a valid estimate is available, when the patient opens the queue screen, then the system shall display the estimate.
2. The system shall identify the estimate as approximate.
3. Given relevant queue information changes, when an estimate refresh is requested or triggered, then the system shall attempt to retrieve an updated estimate.
4. Given the prediction service is unavailable or returns an error, then the system shall display an appropriate fallback message.
5. The system shall not display an invalid or failed prediction as a valid waiting-time estimate.

### EP-06: Notifications and Patient Feedback

#### US-23: Receive Appointment Notifications

| Field | Details |
|---|---|
| User Story ID | US-23 |
| Epic | EP-06 – Notifications and Patient Feedback |
| User Role | Patient |
| Priority | Should Have |
| Related Requirements | FR-31, FR-33 |

**User Story**

As a patient, I want to receive relevant appointment notifications so that I can stay informed about my appointment.

**Acceptance Criteria**

1. Given an appointment request is accepted, when confirmation is generated, then the system shall create or send the supported appointment confirmation notification.
2. Given an eligible upcoming appointment exists, then the system may generate a reminder according to the configured reminder rules.
3. The notification shall contain relevant appointment information without exposing unnecessary personal details.
4. Given notification delivery fails, then the system shall handle the failure without incorrectly changing the appointment status.

#### US-24: Receive Queue Status Notifications

| Field | Details |
|---|---|
| User Story ID | US-24 |
| Epic | EP-06 – Notifications and Patient Feedback |
| User Role | Patient |
| Priority | Should Have |
| Related Requirements | FR-32 |

**User Story**

As a patient, I want to receive relevant queue status notifications so that I can stay informed about changes to my queue ticket.

**Acceptance Criteria**

1. Given a patient's queue status changes, when the change is successfully recorded, then the system shall create the relevant notification.
2. The notification shall relate to the correct patient's queue ticket.
3. The notification shall communicate the relevant status update.
4. Given notification delivery is unavailable, then the queue status update shall remain correctly recorded.

#### US-25: Submit Patient Feedback

| Field | Details |
|---|---|
| User Story ID | US-25 |
| Epic | EP-06 – Notifications and Patient Feedback |
| User Role | Patient |
| Priority | Should Have |
| Related Requirements | FR-34 |

**User Story**

As a patient, I want to submit feedback so that I can share my experience with the service represented in QueueWise.

**Acceptance Criteria**

1. Given a patient is authenticated and the feedback function is available, when the patient opens the feedback section, then the system shall display the feedback form.
2. Given valid feedback information is submitted, then the system shall record the feedback.
3. Given required feedback information is missing or invalid, then the system shall display appropriate validation messages.
4. Given feedback is successfully submitted, then the system shall display a confirmation.
5. Patients shall not be able to modify or access other patients' feedback records unless explicitly permitted by the system.

### EP-07: Staff Dashboard and Operations

#### US-26: Access Staff Dashboard

| Field | Details |
|---|---|
| User Story ID | US-26 |
| Epic | EP-07 – Staff Dashboard and Operations |
| User Role | Receptionist / Doctor / Healthcare Staff |
| Priority | Must Have |
| Related Requirements | FR-35, FR-39 |

**User Story**

As an authorised staff member, I want to access the staff dashboard so that I can perform the operational activities permitted by my role.

**Acceptance Criteria**

1. Given a staff member has valid credentials and the required role, when authentication succeeds, then the system shall allow access to the staff dashboard.
2. The dashboard shall display functionality permitted for the staff member's role.
3. Given a user is not authorised, then the system shall deny access to restricted dashboard functions.
4. Given the staff member logs out, then protected dashboard access shall require authentication again.

#### US-27: View Staff Dashboard Summaries

| Field | Details |
|---|---|
| User Story ID | US-27 |
| Epic | EP-07 – Staff Dashboard and Operations |
| User Role | Receptionist / Doctor / Healthcare Staff |
| Priority | Should Have |
| Related Requirements | FR-36, FR-37, FR-38, FR-40 |

**User Story**

As an authorised staff member, I want to view appointment, queue, and service-counter summaries so that I can monitor relevant operational information.

**Acceptance Criteria**

1. Given an authorised staff member opens the dashboard, then the system shall display the available operational overview.
2. The dashboard shall display relevant appointment summaries.
3. The dashboard shall display relevant active queue summaries.
4. The dashboard shall display service-counter and service-status information where available.
5. The displayed information shall correspond to the staff member's permitted facility or department access.
6. Given information is unavailable, then the dashboard shall display an appropriate empty or error state.

### EP-08: Administration and Analytics

#### US-28: Manage Healthcare Facilities, Departments, and Services

| Field | Details |
|---|---|
| User Story ID | US-28 |
| Epic | EP-08 – Administration and Analytics |
| User Role | Hospital Administrator |
| Priority | Must Have |
| Related Requirements | FR-42 |

**User Story**

As an authorised administrator, I want to manage healthcare facilities, departments, and associated services so that the information available in QueueWise remains organised.

**Acceptance Criteria**

1. Given an authorised administrator accesses the management section, then the system shall display the relevant facility, department, and service records.
2. The administrator shall be able to create permitted records.
3. The administrator shall be able to view and update existing records.
4. The system shall validate required information before saving changes.
5. The system shall prevent unauthorised users from performing administrative management actions.
6. The system shall maintain valid relationships between facilities, departments, and services.

#### US-29: Manage User Roles and Permissions

| Field | Details |
|---|---|
| User Story ID | US-29 |
| Epic | EP-08 – Administration and Analytics |
| User Role | System Administrator |
| Priority | Must Have |
| Related Requirements | FR-41 |

**User Story**

As an authorised system administrator, I want to manage user roles and permissions so that users can access only the functions allowed for their roles.

**Acceptance Criteria**

1. Given an authorised system administrator opens the role management section, then the system shall display the available roles and permitted management options.
2. The administrator shall be able to assign or update permitted user roles.
3. The system shall validate role assignment actions.
4. Changes shall be applied to the relevant user account.
5. Users without the required administrative permission shall not be able to modify roles or permissions.

#### US-30: Manage Staff Accounts

| Field | Details |
|---|---|
| User Story ID | US-30 |
| Epic | EP-08 – Administration and Analytics |
| User Role | System Administrator |
| Priority | Must Have |
| Related Requirements | FR-43 |

**User Story**

As an authorised system administrator, I want to manage staff accounts so that authorised personnel can access the appropriate system functions.

**Acceptance Criteria**

1. Given an authorised system administrator opens the staff account section, then the system shall display relevant staff account records.
2. The administrator shall be able to create permitted staff accounts.
3. The administrator shall be able to view and update permitted staff account information.
4. The system shall validate required account information.
5. The system shall prevent unauthorised users from managing staff accounts.
6. Account changes shall not grant permissions beyond those assigned to the account.

#### US-31: View Operational Analytics and Reports

| Field | Details |
|---|---|
| User Story ID | US-31 |
| Epic | EP-08 – Administration and Analytics |
| User Role | Hospital Administrator / Authorised User |
| Priority | Should Have |
| Related Requirements | FR-44, FR-45, FR-46 |

**User Story**

As an authorised administrator, I want to view operational analytics and reports so that I can review available appointment and queue information.

**Acceptance Criteria**

1. Given an authorised user opens the analytics section, then the system shall display the available operational summaries.
2. The system shall provide relevant queue-related analytics.
3. The system shall provide relevant appointment-related summaries.
4. The system shall allow authorised users to view available operational reports.
5. The displayed information shall be based on the records available within the system.
6. Given no relevant records exist, then the system shall display an appropriate empty-state message.
7. Users without the required permissions shall not be able to access restricted analytics.

## 5. User Story Summary

The following table provides an overview of all user stories.

| User Story ID | User Story Title | Epic ID | Priority |
|---|---|---|---|
| US-01 | Patient Registration | EP-01 | Must Have |
| US-02 | User Login | EP-01 | Must Have |
| US-03 | User Logout | EP-01 | Must Have |
| US-04 | Patient Profile Management | EP-01 | Should Have |
| US-05 | Browse Healthcare Facilities | EP-02 | Must Have |
| US-06 | Browse Departments and Services | EP-02 | Must Have |
| US-07 | View Available Appointment Slots | EP-03 | Must Have |
| US-08 | Request an Appointment | EP-03 | Must Have |
| US-09 | View Appointment History | EP-03 | Must Have |
| US-10 | Cancel an Appointment | EP-03 | Must Have |
| US-11 | Staff Appointment Management | EP-04 | Must Have |
| US-12 | Verify Patient Check-In | EP-04 | Must Have |
| US-13 | Generate a Digital Queue Ticket | EP-04 | Must Have |
| US-14 | View Queue Position | EP-04 | Must Have |
| US-15 | View Active Queue | EP-04 | Must Have |
| US-16 | Update Queue Status | EP-04 | Must Have |
| US-17 | Call the Next Patient | EP-04 | Must Have |
| US-18 | View Digital Queue Ticket Details | EP-04 | Must Have |
| US-19 | Prepare Waiting-Time Prediction Information | EP-05 | Should Have |
| US-20 | Validate Prediction Inputs | EP-05 | Should Have |
| US-21 | Generate a Waiting-Time Estimate | EP-05 | Should Have |
| US-22 | View and Refresh Waiting-Time Estimates | EP-05 | Should Have |
| US-23 | Receive Appointment Notifications | EP-06 | Should Have |
| US-24 | Receive Queue Status Notifications | EP-06 | Should Have |
| US-25 | Submit Patient Feedback | EP-06 | Should Have |
| US-26 | Access Staff Dashboard | EP-07 | Must Have |
| US-27 | View Staff Dashboard Summaries | EP-07 | Should Have |
| US-28 | Manage Healthcare Facilities, Departments, and Services | EP-08 | Must Have |
| US-29 | Manage User Roles and Permissions | EP-08 | Must Have |
| US-30 | Manage Staff Accounts | EP-08 | Must Have |
| US-31 | View Operational Analytics and Reports | EP-08 | Should Have |

## 6. Definition of Done

A user story may be considered complete when:

1. The required functionality has been implemented.
2. The implementation satisfies the documented acceptance criteria.
3. Relevant input validation has been implemented.
4. Appropriate error handling is included.
5. Access restrictions have been applied where required.
6. The functionality has been tested.
7. Identified defects affecting the story have been resolved or documented.
8. Relevant project documentation has been updated.
9. The completed changes have been committed to the GitHub repository.

A story must not be marked complete merely because its interface has been designed.

## 7. Product Backlog Management Approach

The QueueWise product backlog will be maintained using an Agile-inspired approach.

The following activities will be used:

- Organise stories under the defined epics.
- Prioritise stories according to business importance.
- Identify dependencies between stories.
- Break complex stories into smaller development tasks where necessary.
- Record implementation progress.
- Track defects and incomplete acceptance criteria.
- Review and refine stories when requirements change.

Jira may be used to organise epics, user stories, tasks, priorities, and progress.

## 8. Requirements Traceability

Each user story references one or more functional requirements from Document 05 – Software Requirements Specification.

The Requirements Traceability Matrix in Document 08 will provide the consolidated mapping between:

- Business requirements.
- Functional requirements.
- Non-functional requirements.
- User stories.
- Use cases.
- Test cases.

This approach helps maintain consistency between business needs, system functionality, and testing activities.

## 9. Assumptions and Limitations

The user stories and acceptance criteria have been prepared using the proposed QueueWise scope and hypothetical healthcare workflows.

The following limitations apply:

- No actual patient or healthcare staff interviews have been conducted.
- The stories represent proposed functionality for the prototype.
- Synthetic data will be used during development and testing.
- Actual hospital workflows may differ from the assumptions used.
- Waiting-time estimates will be approximate.
- The system will not provide medical diagnosis, treatment recommendations, or emergency triage.
- Acceptance criteria will be reviewed if the approved project scope changes.

## 10. Conclusion

This document defines 31 user stories organised under eight epics for the QueueWise system.

The stories cover patient authentication, facility and service discovery, appointment management, check-in, queue operations, waiting-time estimation, notifications, feedback, staff dashboard functionality, administration, and analytics.

The acceptance criteria provide testable conditions that will guide implementation and verification.

These user stories will be used in the Use Case Specifications, Requirements Traceability Matrix, and Test Plan and Test Cases.

---

**End of Document**

| Field | Details |
|---|---|
| Document ID | QW-BA-006 |
| Document Version | 1.0 |
| Document Status | Initial Draft |
