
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

This document describes the use cases of the QueueWise – AI-Powered Smart Queue and Appointment Management System.

It explains how different users interact with the system to complete important activities, including account management, appointment requests, patient check-in, queue management, waiting-time estimation, notifications, staff operations, and administrative management.

The document provides a structured description of the system's expected behaviour and supports system design, development, and testing.

### 1.2 Scope

The use cases cover the following system components:

- Patient mobile application for Android and iOS.
- Web-based staff dashboard.
- Web-based administrator dashboard.
- Backend services and database.
- Python-based waiting-time prediction component.
- Notification functionality.
- Basic operational analytics and reporting.

### 1.3 Use Case Specification Format

Each use case includes:

- Use Case ID
- Use Case Name
- Primary Actor
- Supporting Actors
- Preconditions
- Trigger
- Main Success Flow
- Alternative and Exception Flows
- Postconditions
- Related User Stories
- Related Functional Requirements

The descriptions represent the intended behaviour of the proposed system.

---

## 2. Actors

Actors represent users or external systems that interact with QueueWise.

| Actor ID | Actor | Description |
|---|---|---|
| ACT-01 | Patient | A person who uses the mobile application to manage appointments and monitor queue information. |
| ACT-02 | Registered User | An authenticated user who accesses protected system functionality according to assigned permissions. |
| ACT-03 | Receptionist | A staff member responsible for appointment administration, patient check-in, and queue operations. |
| ACT-04 | Doctor / Healthcare Staff | An authorised healthcare staff member who may view relevant operational queue information and update permitted statuses. |
| ACT-05 | Hospital Administrator | An authorised administrator responsible for facility information, staff access, and operational reporting. |
| ACT-06 | System Administrator | A user responsible for managing system-level user roles and permissions. |
| ACT-07 | QueueWise System | The main application responsible for processing requests and maintaining system information. |
| ACT-08 | Prediction Service | The Python-based component responsible for generating approximate waiting-time estimates. |
| ACT-09 | Notification Service | The service responsible for delivering appointment and queue-related notifications. |

**Note:** These actors represent proposed system roles. They do not indicate that actual hospitals or healthcare professionals have participated in the project.

---

## 3. Use Case Overview

The following table identifies the main use cases included in the initial system scope.

| Use Case ID | Use Case Name | Primary Actor |
|---|---|---|
| UC-01 | Register Account | Patient |
| UC-02 | Log In | Registered User |
| UC-03 | Log Out | Registered User |
| UC-04 | Manage Profile | Patient |
| UC-05 | Browse Healthcare Facilities | Patient |
| UC-06 | Browse Departments and Services | Patient |
| UC-07 | View Available Appointment Slots | Patient |
| UC-08 | Request Appointment | Patient |
| UC-09 | View Appointment History | Patient |
| UC-10 | Cancel Appointment | Patient |
| UC-11 | Manage Appointments | Receptionist |
| UC-12 | Verify Patient Check-In | Receptionist |
| UC-13 | Generate Digital Queue Ticket | QueueWise System |
| UC-14 | View Queue Position and Ticket | Patient |
| UC-15 | View Active Queue | Receptionist |
| UC-16 | Update Queue Status | Receptionist |
| UC-17 | Call Next Patient | Receptionist |
| UC-18 | Generate Waiting-Time Estimate | Prediction Service |
| UC-19 | View and Refresh Waiting-Time Estimate | Patient |
| UC-20 | Receive Appointment Notifications | Patient |
| UC-21 | Receive Queue Notifications | Patient |
| UC-22 | Submit Patient Feedback | Patient |
| UC-23 | Access Staff Dashboard | Receptionist |
| UC-24 | View Staff Dashboard Summaries | Receptionist |
| UC-25 | Manage Healthcare Facilities, Departments, and Services | Hospital Administrator |
| UC-26 | Manage User Roles and Permissions | System Administrator |
| UC-27 | Manage Staff Accounts | Hospital Administrator |
| UC-28 | View Operational Analytics and Reports | Hospital Administrator |

---

## 4. Detailed Use Case Specifications

### UC-01 – Register Account

| Field | Description |
|---|---|
| Use Case ID | UC-01 |
| Use Case Name | Register Account |
| Primary Actor | Patient |
| Supporting Actors | QueueWise System |
| Preconditions | The patient has access to the registration interface and does not already have an account using the same registered email address. |
| Trigger | The patient selects the registration option. |

**Main Success Flow**

1. The patient opens the registration screen.
2. The system displays the required registration fields.
3. The patient enters the requested information.
4. The patient submits the registration form.
5. The system validates the submitted information.
6. The system checks whether the account details are acceptable and whether the email address is already registered.
7. The system creates the patient account.
8. The system displays a registration success message.

**Alternative and Exception Flows**

- If required information is missing, the system displays validation messages.
- If the email address is invalid, the system requests a valid email address.
- If the email address is already registered, the system informs the patient and prevents duplicate registration.
- If account creation fails, the system displays an appropriate error message.

**Postconditions**

- A valid patient account is created.
- The patient can proceed to log in.

**Related User Stories:** US-01

**Related Functional Requirements:** FR-01

---

### UC-02 – Log In

| Field | Description |
|---|---|
| Use Case ID | UC-02 |
| Use Case Name | Log In |
| Primary Actor | Registered User |
| Supporting Actors | QueueWise System |
| Preconditions | The user has an existing account. |
| Trigger | The user submits login credentials. |

**Main Success Flow**

1. The user opens the login screen.
2. The system displays the login fields.
3. The user enters the registered credentials.
4. The user submits the login form.
5. The system validates the submitted credentials.
6. The system identifies the user's assigned role.
7. The system creates an authenticated session.
8. The system redirects the user to the appropriate interface.

**Alternative and Exception Flows**

- If required fields are empty, the system displays validation messages.
- If credentials are incorrect, the system displays an appropriate login error.
- If the account cannot be authenticated, access is denied.
- If the account does not have permission to access a requested area, the system prevents access.

**Postconditions**

- A valid user is authenticated.
- The appropriate role-based interface is displayed.

**Related User Stories:** US-02

**Related Functional Requirements:** FR-02, FR-03, FR-05

---

### UC-03 – Log Out

| Field | Description |
|---|---|
| Use Case ID | UC-03 |
| Use Case Name | Log Out |
| Primary Actor | Registered User |
| Supporting Actors | QueueWise System |
| Preconditions | The user has an active authenticated session. |
| Trigger | The user selects the logout option. |

**Main Success Flow**

1. The user selects Log Out.
2. The system processes the logout request.
3. The system terminates the authenticated session.
4. The system redirects the user to the login screen.

**Alternative and Exception Flows**

- If the logout request fails, the system displays an appropriate message.
- If the session has already expired, the system redirects the user to the login screen.

**Postconditions**

- The user's authenticated session is terminated.
- Protected screens are no longer accessible through that session.

**Related User Stories:** US-03

**Related Functional Requirements:** FR-04

---

### UC-04 – Manage Profile

| Field | Description |
|---|---|
| Use Case ID | UC-04 |
| Use Case Name | Manage Profile |
| Primary Actor | Patient |
| Supporting Actors | QueueWise System |
| Preconditions | The patient is logged in. |
| Trigger | The patient opens the profile section. |

**Main Success Flow**

1. The patient opens the profile section.
2. The system retrieves the patient's profile information.
3. The system displays the current information.
4. The patient selects the information to update.
5. The patient enters the revised information.
6. The patient submits the changes.
7. The system validates the submitted information.
8. The system saves the valid changes.
9. The system displays an update confirmation.

**Alternative and Exception Flows**

- If the submitted information is invalid, the system displays validation messages.
- If the update cannot be saved, the system displays an error message.
- If the user is not authenticated, the system requests login.

**Postconditions**

- Valid profile changes are saved.

**Related User Stories:** US-04

**Related Functional Requirements:** FR-06

---

### UC-05 – Browse Healthcare Facilities

| Field | Description |
|---|---|
| Use Case ID | UC-05 |
| Use Case Name | Browse Healthcare Facilities |
| Primary Actor | Patient |
| Supporting Actors | QueueWise System |
| Preconditions | The mobile application is accessible. |
| Trigger | The patient opens the healthcare facilities section. |

**Main Success Flow**

1. The patient opens the facilities section.
2. The system retrieves the available healthcare facility information.
3. The system displays the available facilities.
4. The patient browses the displayed facilities.
5. The patient selects a facility to view further information.

**Alternative and Exception Flows**

- If no facilities are available, the system displays an appropriate empty-state message.
- If facility information cannot be retrieved, the system displays an error message.

**Postconditions**

- The patient can view the available facility information.

**Related User Stories:** US-05

**Related Functional Requirements:** FR-07

---

### UC-06 – Browse Departments and Services

| Field | Description |
|---|---|
| Use Case ID | UC-06 |
| Use Case Name | Browse Departments and Services |
| Primary Actor | Patient |
| Supporting Actors | QueueWise System |
| Preconditions | Healthcare facility information is available. |
| Trigger | The patient selects a healthcare facility. |

**Main Success Flow**

1. The patient selects a healthcare facility.
2. The system retrieves the departments associated with that facility.
3. The system displays the available departments.
4. The patient selects a department.
5. The system displays the services associated with the selected department.

**Alternative and Exception Flows**

- If no departments are available, the system displays an appropriate message.
- If a department has no associated services, the system informs the patient.
- If information cannot be retrieved, the system displays an error message.

**Postconditions**

- The patient can view the available departments and services.

**Related User Stories:** US-06

**Related Functional Requirements:** FR-08

---

### UC-07 – View Available Appointment Slots

| Field | Description |
|---|---|
| Use Case ID | UC-07 |
| Use Case Name | View Available Appointment Slots |
| Primary Actor | Patient |
| Supporting Actors | QueueWise System |
| Preconditions | The patient has selected a facility, department, and relevant service. |
| Trigger | The patient requests available appointment slots. |

**Main Success Flow**

1. The patient selects the required appointment service.
2. The system retrieves the available appointment slots.
3. The system checks the current slot availability information.
4. The system displays the available slots.
5. The patient reviews the available options.

**Alternative and Exception Flows**

- If no appointment slots are available, the system displays an appropriate message.
- If availability information cannot be retrieved, the system displays an error message.

**Postconditions**

- Available appointment options are displayed to the patient.

**Related User Stories:** US-07

**Related Functional Requirements:** FR-09

---

### UC-08 – Request Appointment

| Field | Description |
|---|---|
| Use Case ID | UC-08 |
| Use Case Name | Request Appointment |
| Primary Actor | Patient |
| Supporting Actors | QueueWise System |
| Preconditions | The patient is logged in and has selected a valid facility, department, service, and available appointment slot. |
| Trigger | The patient submits an appointment request. |

**Main Success Flow**

1. The patient selects an available appointment slot.
2. The system displays the appointment details for review.
3. The patient confirms the appointment request.
4. The system validates the submitted information.
5. The system checks whether the selected slot is still available.
6. The system records the accepted appointment request.
7. The system generates an appointment reference.
8. The system displays the appointment confirmation.

**Alternative and Exception Flows**

- If required appointment information is missing, the system displays validation messages.
- If the selected slot is no longer available, the system informs the patient and requests another selection.
- If the request cannot be saved, the system displays an error message.

**Postconditions**

- A valid appointment request is recorded.
- The patient receives confirmation when the request is successfully accepted.

**Related User Stories:** US-08

**Related Functional Requirements:** FR-10, FR-11, FR-12

---

### UC-09 – View Appointment History

| Field | Description |
|---|---|
| Use Case ID | UC-09 |
| Use Case Name | View Appointment History |
| Primary Actor | Patient |
| Supporting Actors | QueueWise System |
| Preconditions | The patient is logged in. |
| Trigger | The patient opens the appointments section. |

**Main Success Flow**

1. The patient opens the appointment section.
2. The system retrieves the patient's appointment records.
3. The system displays the appointment history.
4. The patient selects an appointment.
5. The system displays the selected appointment details.

**Alternative and Exception Flows**

- If no appointments exist, the system displays an appropriate message.
- If appointment information cannot be retrieved, the system displays an error message.

**Postconditions**

- The patient can view their own appointment information.

**Related User Stories:** US-09

**Related Functional Requirements:** FR-13

---

### UC-10 – Cancel Appointment

| Field | Description |
|---|---|
| Use Case ID | UC-10 |
| Use Case Name | Cancel Appointment |
| Primary Actor | Patient |
| Supporting Actors | QueueWise System |
| Preconditions | The patient is logged in and has an appointment eligible for cancellation. |
| Trigger | The patient selects an eligible appointment and requests cancellation. |

**Main Success Flow**

1. The patient opens the appointment history.
2. The system displays the patient's appointments.
3. The patient selects an eligible appointment.
4. The patient selects the cancellation option.
5. The system checks whether the appointment can be cancelled.
6. The patient confirms the cancellation request.
7. The system updates the appointment status.
8. The system displays a cancellation confirmation.

**Alternative and Exception Flows**

- If the appointment is not eligible for cancellation, the system prevents the request and displays an explanation.
- If the cancellation update fails, the system displays an error message.

**Postconditions**

- The eligible appointment is marked as cancelled.
- The appointment record remains available for appropriate history purposes.

**Related User Stories:** US-10

**Related Functional Requirements:** FR-14

---

### UC-11 – Manage Appointments

| Field | Description |
|---|---|
| Use Case ID | UC-11 |
| Use Case Name | Manage Appointments |
| Primary Actor | Receptionist |
| Supporting Actors | QueueWise System |
| Preconditions | The receptionist is authenticated and authorised to manage appointments. |
| Trigger | The receptionist opens the appointment management section. |

**Main Success Flow**

1. The receptionist opens the appointment management section.
2. The system retrieves relevant appointment records.
3. The system displays the appointments.
4. The receptionist selects an appointment.
5. The system displays the appointment details.
6. The receptionist performs an authorised management action.
7. The system validates the requested action.
8. The system saves the valid update.
9. The system displays the updated appointment information.

**Alternative and Exception Flows**

- If the receptionist does not have the required permission, the system denies access.
- If an appointment record cannot be found, the system displays an appropriate message.
- If an update fails, the system displays an error message.

**Postconditions**

- The appointment information is updated when an authorised action succeeds.

**Related User Stories:** US-11

**Related Functional Requirements:** FR-15

---

### UC-12 – Verify Patient Check-In

| Field | Description |
|---|---|
| Use Case ID | UC-12 |
| Use Case Name | Verify Patient Check-In |
| Primary Actor | Receptionist |
| Supporting Actors | Patient, QueueWise System |
| Preconditions | The receptionist is logged in and authorised to process patient check-ins. |
| Trigger | A patient arrives and requests check-in. |

**Main Success Flow**

1. The patient provides the relevant appointment information.
2. The receptionist retrieves the appointment record.
3. The system displays the appointment information.
4. The system checks the appointment's check-in eligibility.
5. The receptionist confirms the patient's arrival.
6. The system records the check-in.
7. The system displays a successful check-in message.

**Alternative and Exception Flows**

- If the appointment cannot be found, the system informs the receptionist.
- If the appointment is not eligible for check-in, the system prevents the check-in.
- If the patient has already checked in, the system prevents duplicate check-in.
- If the check-in update fails, the system displays an error message.

**Postconditions**

- A valid patient check-in is recorded.
- The patient becomes eligible for the defined queue-entry workflow.

**Related User Stories:** US-12

**Related Functional Requirements:** FR-16, FR-17

---

### UC-13 – Generate Digital Queue Ticket

| Field | Description |
|---|---|
| Use Case ID | UC-13 |
| Use Case Name | Generate Digital Queue Ticket |
| Primary Actor | QueueWise System |
| Supporting Actors | Patient, Receptionist |
| Preconditions | A valid and eligible patient check-in has been recorded. |
| Trigger | The system receives a valid request to create a queue entry. |

**Main Success Flow**

1. The system receives the eligible check-in information.
2. The system validates the queue-entry request.
3. The system identifies the relevant facility, department, service, and queue.
4. The system creates a queue entry.
5. The system generates a unique digital ticket identifier.
6. The system assigns the ticket an initial queue status.
7. The system saves the queue entry.
8. The system makes the ticket information available to the patient and authorised staff.

**Alternative and Exception Flows**

- If the check-in is not eligible, the system prevents queue-entry creation.
- If a queue entry already exists for the same eligible check-in, the system prevents an unintended duplicate entry.
- If ticket creation fails, the system displays an appropriate error message.

**Postconditions**

- A queue entry is created successfully.
- A unique digital queue ticket is available.

**Related User Stories:** US-13

**Related Functional Requirements:** FR-18

---

### UC-14 – View Queue Position and Ticket

| Field | Description |
|---|---|
| Use Case ID | UC-14 |
| Use Case Name | View Queue Position and Ticket |
| Primary Actor | Patient |
| Supporting Actors | QueueWise System |
| Preconditions | The patient is logged in and has a valid queue ticket. |
| Trigger | The patient opens the queue information section. |

**Main Success Flow**

1. The patient opens the queue information section.
2. The system retrieves the patient's relevant queue entry.
3. The system retrieves the current queue position and ticket status.
4. The system displays the digital ticket information.
5. The patient reviews the displayed queue details.

**Alternative and Exception Flows**

- If the patient does not have an active queue entry, the system displays an appropriate message.
- If queue information cannot be retrieved, the system displays an error message.
- If the queue status has changed, the system displays the latest available information.

**Postconditions**

- The patient can view their own queue position and ticket details.

**Related User Stories:** US-14, US-18

**Related Functional Requirements:** FR-19, FR-24

---

### UC-15 – View Active Queue

| Field | Description |
|---|---|
| Use Case ID | UC-15 |
| Use Case Name | View Active Queue |
| Primary Actor | Receptionist |
| Supporting Actors | QueueWise System |
| Preconditions | The receptionist is authenticated and authorised to access queue information. |
| Trigger | The receptionist opens the active queue section. |

**Main Success Flow**

1. The receptionist opens the active queue section.
2. The system retrieves the relevant active queue entries.
3. The system organises the entries according to the defined queue information.
4. The system displays the active queue.
5. The receptionist reviews the queue information.

**Alternative and Exception Flows**

- If no active queue entries exist, the system displays an appropriate message.
- If queue information cannot be retrieved, the system displays an error message.
- If the receptionist does not have permission, access is denied.

**Postconditions**

- The authorised receptionist can view the active queue information.

**Related User Stories:** US-15

**Related Functional Requirements:** FR-20

---

### UC-16 – Update Queue Status

| Field | Description |
|---|---|
| Use Case ID | UC-16 |
| Use Case Name | Update Queue Status |
| Primary Actor | Receptionist |
| Supporting Actors | QueueWise System |
| Preconditions | The receptionist is authenticated and authorised, and the selected queue entry exists. |
| Trigger | The receptionist requests a queue ticket status update. |

**Main Success Flow**

1. The receptionist opens the active queue.
2. The receptionist selects a queue ticket.
3. The system displays the current ticket details and status.
4. The receptionist selects an allowed status transition.
5. The system validates the requested transition.
6. The system updates the queue ticket status.
7. The system saves the updated information.
8. The system displays the updated status.

**Alternative and Exception Flows**

- If the selected ticket does not exist, the system displays an error message.
- If the requested status transition is invalid, the system rejects the update.
- If the receptionist lacks permission, the system denies the action.
- If the update fails, the system displays an appropriate error message.

**Postconditions**

- The queue ticket status is updated when the requested transition is valid.

**Related User Stories:** US-16

**Related Functional Requirements:** FR-21, FR-22

---

### UC-17 – Call Next Patient

| Field | Description |
|---|---|
| Use Case ID | UC-17 |
| Use Case Name | Call Next Patient |
| Primary Actor | Receptionist |
| Supporting Actors | QueueWise System, Notification Service |
| Preconditions | The receptionist is authenticated and authorised, and an eligible queue entry is available. |
| Trigger | The receptionist selects the Call Next Patient option. |

**Main Success Flow**

1. The receptionist opens the active queue.
2. The receptionist selects Call Next Patient.
3. The system identifies the next eligible queue entry according to the defined queue rules.
4. The system displays the selected ticket information.
5. The system updates the ticket status according to the queue workflow.
6. The system records the action.
7. The system makes the relevant queue update available to the patient.

**Alternative and Exception Flows**

- If no eligible queue entry exists, the system displays an appropriate message.
- If the selected entry is no longer eligible, the system identifies another eligible entry when available.
- If the status update fails, the system displays an error message.

**Postconditions**

- The next eligible patient is identified.
- The relevant queue status is updated when the operation succeeds.

**Related User Stories:** US-17

**Related Functional Requirements:** FR-23

---

### UC-18 – Generate Waiting-Time Estimate

| Field | Description |
|---|---|
| Use Case ID | UC-18 |
| Use Case Name | Generate Waiting-Time Estimate |
| Primary Actor | Prediction Service |
| Supporting Actors | QueueWise System |
| Preconditions | Relevant queue information is available for estimation. |
| Trigger | The system requests a waiting-time estimate. |

**Main Success Flow**

1. The system retrieves the required queue-related information.
2. The system prepares the prediction input data.
3. The system validates the required input values.
4. The system sends the valid information to the prediction service.
5. The prediction service processes the information using the configured estimation approach.
6. The prediction service generates an approximate waiting-time estimate.
7. The prediction service returns the estimate to the main system.
8. The system makes the estimate available for display.

**Alternative and Exception Flows**

- If required input values are missing or invalid, the prediction process is not performed.
- If the prediction service is unavailable, the system handles the failure and provides an appropriate fallback response.
- If the prediction process fails, the system does not present an invalid result as a successful estimate.

**Postconditions**

- A valid approximate waiting-time estimate is returned when prediction succeeds.
- Prediction failures are handled appropriately.

**Related User Stories:** US-19, US-20, US-21

**Related Functional Requirements:** FR-25, FR-26, FR-27, FR-29

---

### UC-19 – View and Refresh Waiting-Time Estimate

| Field | Description |
|---|---|
| Use Case ID | UC-19 |
| Use Case Name | View and Refresh Waiting-Time Estimate |
| Primary Actor | Patient |
| Supporting Actors | QueueWise System, Prediction Service |
| Preconditions | The patient is logged in and has a relevant queue entry. |
| Trigger | The patient opens the waiting-time information section or the estimate is refreshed following a relevant queue change. |

**Main Success Flow**

1. The patient opens the queue information screen.
2. The system retrieves the latest available estimate.
3. The system displays the estimated waiting time.
4. The system identifies the value as an approximate estimate.
5. When relevant queue information changes, the system refreshes the estimate.
6. The system displays the updated estimate when a valid result is available.

**Alternative and Exception Flows**

- If no estimate is available, the system displays an appropriate message.
- If the prediction service is unavailable, the system displays a fallback message.
- If the estimate cannot be refreshed, the system communicates that the displayed estimate may not be current.
- The system must not present an estimate as a guaranteed waiting time.

**Postconditions**

- The patient can view the latest available approximate waiting-time information.

**Related User Stories:** US-22

**Related Functional Requirements:** FR-28, FR-29, FR-30

---

### UC-20 – Receive Appointment Notifications

| Field | Description |
|---|---|
| Use Case ID | UC-20 |
| Use Case Name | Receive Appointment Notifications |
| Primary Actor | Patient |
| Supporting Actors | QueueWise System, Notification Service |
| Preconditions | The patient has a relevant appointment record and the notification functionality is available. |
| Trigger | An appointment confirmation or reminder notification event occurs. |

**Main Success Flow**

1. The system identifies an appointment-related notification event.
2. The system prepares the relevant notification information.
3. The system sends the notification request to the notification service.
4. The notification service processes the request.
5. The notification is delivered through the configured notification channel when delivery is successful.
6. The patient receives the appointment-related information.

**Alternative and Exception Flows**

- If notification delivery fails, the system handles the failure appropriately.
- If the notification service is unavailable, the system records or handles the unsuccessful notification attempt according to the implemented design.
- If the patient has no relevant appointment event, no appointment notification is generated.

**Postconditions**

- The appointment notification is delivered when the notification process succeeds.

**Related User Stories:** US-23

**Related Functional Requirements:** FR-31, FR-33

---

### UC-21 – Receive Queue Notifications

| Field | Description |
|---|---|
| Use Case ID | UC-21 |
| Use Case Name | Receive Queue Notifications |
| Primary Actor | Patient |
| Supporting Actors | QueueWise System, Notification Service |
| Preconditions | The patient has a relevant queue entry and notification functionality is available. |
| Trigger | A relevant queue status change occurs. |

**Main Success Flow**

1. The system detects a relevant queue status change.
2. The system identifies the patient associated with the queue entry.
3. The system prepares the queue notification.
4. The system sends the notification request to the notification service.
5. The notification service processes the request.
6. The patient receives the notification when delivery succeeds.

**Alternative and Exception Flows**

- If notification delivery fails, the system handles the failure appropriately.
- If the notification service is unavailable, the system handles the unsuccessful attempt.
- If no relevant status change occurs, no queue status notification is generated.

**Postconditions**

- The patient is notified of the relevant queue status change when delivery succeeds.

**Related User Stories:** US-24

**Related Functional Requirements:** FR-32

---

### UC-22 – Submit Patient Feedback

| Field | Description |
|---|---|
| Use Case ID | UC-22 |
| Use Case Name | Submit Patient Feedback |
| Primary Actor | Patient |
| Supporting Actors | QueueWise System |
| Preconditions | The patient is logged in. |
| Trigger | The patient opens the feedback section. |

**Main Success Flow**

1. The patient opens the feedback section.
2. The system displays the feedback form.
3. The patient enters feedback information.
4. The patient submits the feedback.
5. The system validates the submitted information.
6. The system saves the valid feedback.
7. The system displays a submission confirmation.

**Alternative and Exception Flows**

- If required feedback information is missing, the system displays validation messages.
- If the feedback cannot be saved, the system displays an error message.
- If the user is not authenticated, the system requests login.

**Postconditions**

- Valid patient feedback is stored for appropriate review.

**Related User Stories:** US-25

**Related Functional Requirements:** FR-34

---

### UC-23 – Access Staff Dashboard

| Field | Description |
|---|---|
| Use Case ID | UC-23 |
| Use Case Name | Access Staff Dashboard |
| Primary Actor | Receptionist |
| Supporting Actors | QueueWise System |
| Preconditions | The staff member has a valid account and is authenticated. |
| Trigger | The staff member opens the staff dashboard. |

**Main Success Flow**

1. The staff member logs in.
2. The staff member opens the staff dashboard.
3. The system verifies the user's role and permissions.
4. The system retrieves the dashboard access information.
5. The system displays the authorised staff dashboard.

**Alternative and Exception Flows**

- If the user is not authenticated, the system requests login.
- If the user's role does not permit dashboard access, the system denies access.
- If dashboard information cannot be retrieved, the system displays an error message.

**Postconditions**

- An authorised staff member can access the staff dashboard.

**Related User Stories:** US-26

**Related Functional Requirements:** FR-35, FR-39

---

### UC-24 – View Staff Dashboard Summaries

| Field | Description |
|---|---|
| Use Case ID | UC-24 |
| Use Case Name | View Staff Dashboard Summaries |
| Primary Actor | Receptionist |
| Supporting Actors | QueueWise System |
| Preconditions | The staff member is authorised to access the dashboard. |
| Trigger | The staff member opens the dashboard overview. |

**Main Success Flow**

1. The staff member opens the dashboard overview.
2. The system retrieves relevant operational information.
3. The system retrieves appointment summary information.
4. The system retrieves active queue summary information.
5. The system retrieves relevant service-counter and service-status information.
6. The system organises the information into dashboard summaries.
7. The system displays the summaries to the staff member.

**Alternative and Exception Flows**

- If no appointment records are available, the system displays an appropriate empty state.
- If no active queue entries exist, the system displays an appropriate empty state.
- If some dashboard information cannot be retrieved, the system handles the unavailable information without displaying misleading values.
- If the staff member lacks permission, access is denied.

**Postconditions**

- The authorised staff member can view the available operational summaries.

**Related User Stories:** US-27

**Related Functional Requirements:** FR-36, FR-37, FR-38, FR-40

---

### UC-25 – Manage Healthcare Facilities, Departments, and Services

| Field | Description |
|---|---|
| Use Case ID | UC-25 |
| Use Case Name | Manage Healthcare Facilities, Departments, and Services |
| Primary Actor | Hospital Administrator |
| Supporting Actors | QueueWise System |
| Preconditions | The administrator is authenticated and authorised to manage facility information. |
| Trigger | The administrator opens the facility management section. |

**Main Success Flow**

1. The administrator opens the facility management section.
2. The system displays the existing facility information.
3. The administrator selects an authorised management action.
4. The administrator enters or updates the required information.
5. The system validates the submitted information.
6. The system saves the valid changes.
7. The system displays the updated facility, department, or service information.

**Alternative and Exception Flows**

- If required information is missing, the system displays validation messages.
- If submitted information is invalid, the system prevents the update.
- If the administrator does not have permission, the system denies access.
- If the update fails, the system displays an error message.

**Postconditions**

- Valid facility, department, or service information is created or updated.

**Related User Stories:** US-28

**Related Functional Requirements:** FR-42

---

### UC-26 – Manage User Roles and Permissions

| Field | Description |
|---|---|
| Use Case ID | UC-26 |
| Use Case Name | Manage User Roles and Permissions |
| Primary Actor | System Administrator |
| Supporting Actors | QueueWise System |
| Preconditions | The system administrator is authenticated and authorised to manage access permissions. |
| Trigger | The administrator opens the user role and permission management section. |

**Main Success Flow**

1. The administrator opens the role and permission management section.
2. The system displays the existing roles and permission information.
3. The administrator selects a user or role.
4. The administrator selects an authorised role or permission change.
5. The system validates the requested change.
6. The system saves the updated access information.
7. The system displays a confirmation message.

**Alternative and Exception Flows**

- If the requested change is invalid, the system prevents the update.
- If the administrator lacks permission, the system denies the action.
- If the update fails, the system displays an error message.

**Postconditions**

- The user's role or permissions are updated when the change succeeds.

**Related User Stories:** US-29

**Related Functional Requirements:** FR-41

---

### UC-27 – Manage Staff Accounts

| Field | Description |
|---|---|
| Use Case ID | UC-27 |
| Use Case Name | Manage Staff Accounts |
| Primary Actor | Hospital Administrator |
| Supporting Actors | QueueWise System |
| Preconditions | The administrator is authenticated and authorised to manage staff accounts. |
| Trigger | The administrator opens the staff account management section. |

**Main Success Flow**

1. The administrator opens the staff account management section.
2. The system retrieves the existing staff account information.
3. The system displays the available staff accounts.
4. The administrator selects a staff account or requests a new account.
5. The administrator enters or updates the required account information.
6. The system validates the submitted information.
7. The system saves the valid account changes.
8. The system displays a confirmation message.

**Alternative and Exception Flows**

- If required information is missing, the system displays validation messages.
- If the submitted information is invalid, the system prevents the update.
- If the administrator lacks permission, the system denies the action.
- If the account operation fails, the system displays an error message.

**Postconditions**

- A staff account is created or updated when the operation succeeds.

**Related User Stories:** US-30

**Related Functional Requirements:** FR-43

---

### UC-28 – View Operational Analytics and Reports

| Field | Description |
|---|---|
| Use Case ID | UC-28 |
| Use Case Name | View Operational Analytics and Reports |
| Primary Actor | Hospital Administrator |
| Supporting Actors | QueueWise System |
| Preconditions | The administrator is authenticated and authorised to access operational analytics. |
| Trigger | The administrator opens the analytics and reports section. |

**Main Success Flow**

1. The administrator opens the analytics and reports section.
2. The system retrieves available appointment-related information.
3. The system retrieves available queue-related information.
4. The system processes the relevant operational records.
5. The system prepares the configured summaries and reports.
6. The system displays the available analytics and reports.
7. The administrator reviews the displayed information.

**Alternative and Exception Flows**

- If no relevant records are available, the system displays an appropriate empty state.
- If some information cannot be retrieved, the system displays an appropriate message.
- If the administrator lacks permission, access is denied.
- If report generation fails, the system displays an error message.

**Postconditions**

- The authorised administrator can view available operational analytics and reports.

**Related User Stories:** US-31

**Related Functional Requirements:** FR-44, FR-45, FR-46

---

## 5. Use Case Relationships

The use cases are connected through the overall patient appointment and queue workflow.

### 5.1 Patient Appointment and Queue Workflow

The main patient workflow is:

1. Register an account or log in.
2. Browse healthcare facilities.
3. Browse departments and services.
4. View available appointment slots.
5. Request an appointment.
6. View appointment history.
7. Arrive at the selected healthcare facility.
8. Complete the authorised check-in process.
9. Receive a digital queue ticket.
10. Monitor queue position and ticket status.
11. View the approximate waiting-time estimate.
12. Receive relevant notifications.
13. Submit feedback when appropriate.

### 5.2 Staff and Administrative Workflow

The staff and administrative workflow includes:

1. Log in using an authorised account.
2. Access the staff dashboard.
3. Manage appointments.
4. Verify patient check-ins.
5. View active queue entries.
6. Call the next eligible patient.
7. Update queue ticket statuses.
8. Review dashboard summaries.
9. Manage healthcare facilities, departments, and services.
10. Manage staff accounts and user permissions.
11. Review operational analytics and reports.

### 5.3 Relationship Notes

- UC-02 is required before accessing protected functionality.
- UC-03 terminates the authenticated session.
- UC-08 depends on valid facility, department, service, and appointment slot information.
- UC-12 verifies check-in eligibility before UC-13 creates a queue entry.
- UC-14 displays queue information generated through the queue management workflow.
- UC-16 and UC-17 support the operational queue workflow.
- UC-18 generates estimates using queue-related information.
- UC-19 displays the available approximate waiting-time estimate.
- UC-20 and UC-21 depend on relevant appointment and queue events.
- UC-23 provides access to the authorised staff dashboard.
- UC-24 presents operational summaries within the staff dashboard.

These relationships describe logical dependencies. They do not require every use case to be implemented as a separate screen or application module.

---

## 6. User Story and Use Case Traceability

The following table maps the 31 user stories from Document QW-BA-006 to the corresponding use cases in this document.

| User Story ID | Use Case ID |
|---|---|
| US-01 | UC-01 |
| US-02 | UC-02 |
| US-03 | UC-03 |
| US-04 | UC-04 |
| US-05 | UC-05 |
| US-06 | UC-06 |
| US-07 | UC-07 |
| US-08 | UC-08 |
| US-09 | UC-09 |
| US-10 | UC-10 |
| US-11 | UC-11 |
| US-12 | UC-12 |
| US-13 | UC-13 |
| US-14 | UC-14 |
| US-15 | UC-15 |
| US-16 | UC-16 |
| US-17 | UC-17 |
| US-18 | UC-14 |
| US-19 | UC-18 |
| US-20 | UC-18 |
| US-21 | UC-18 |
| US-22 | UC-19 |
| US-23 | UC-20 |
| US-24 | UC-21 |
| US-25 | UC-22 |
| US-26 | UC-23 |
| US-27 | UC-24 |
| US-28 | UC-25 |
| US-29 | UC-26 |
| US-30 | UC-27 |
| US-31 | UC-28 |

All 31 user stories have at least one corresponding use case.

---

## 7. Functional Requirement Coverage

The following table summarises the functional requirements covered by the use cases.

| Functional Requirement | Related Use Case |
|---|---|
| FR-01 | UC-01 |
| FR-02, FR-03 | UC-02 |
| FR-04 | UC-03 |
| FR-05 | UC-02, UC-23, UC-26 |
| FR-06 | UC-04 |
| FR-07 | UC-05 |
| FR-08 | UC-06 |
| FR-09 | UC-07 |
| FR-10, FR-11, FR-12 | UC-08 |
| FR-13 | UC-09 |
| FR-14 | UC-10 |
| FR-15 | UC-11 |
| FR-16, FR-17 | UC-12 |
| FR-18 | UC-13 |
| FR-19, FR-24 | UC-14 |
| FR-20 | UC-15 |
| FR-21, FR-22 | UC-16 |
| FR-23 | UC-17 |
| FR-25, FR-26, FR-27 | UC-18 |
| FR-28, FR-30 | UC-19 |
| FR-29 | UC-18, UC-19 |
| FR-31, FR-33 | UC-20 |
| FR-32 | UC-21 |
| FR-34 | UC-22 |
| FR-35, FR-39 | UC-23 |
| FR-36, FR-37, FR-38, FR-40 | UC-24 |
| FR-41 | UC-26 |
| FR-42 | UC-25 |
| FR-43 | UC-27 |
| FR-44, FR-45, FR-46 | UC-28 |

**Coverage note:** The use cases describe the expected behaviour of the functional requirements. Non-functional requirements are addressed separately through the Software Requirements Specification and the testing documentation.

---

## 8. Business Rules and Constraints

The use cases must follow the system rules defined in Document QW-BA-005.

Important rules include:

1. Users must be authenticated before accessing protected functionality.
2. Access to system functions must be controlled through role-based permissions.
3. Appointment requests must reference valid healthcare facilities, departments, services, and available slots.
4. The system must prevent duplicate bookings for a single-capacity appointment slot.
5. Queue entry creation must follow the defined check-in eligibility workflow.
6. Every queue ticket must have a unique identifier within its relevant queue context.
7. Queue status changes must follow the defined status transition rules.
8. Patients must only access their own appointment and queue information.
9. Waiting-time estimates must be identified as approximate and must not be presented as guaranteed waiting times.
10. QueueWise must not provide medical diagnosis, treatment recommendations, emergency triage, or clinical decision-making.

---

## 9. Assumptions and Limitations

The following assumptions and limitations apply to this document:

- The use cases are based on the proposed QueueWise system scope.
- The actors represent hypothetical system users.
- No actual hospital staff or patients have been interviewed for these specifications.
- The business workflows are proposed examples rather than verified hospital procedures.
- Sample and synthetic data will be used during development and testing.
- Waiting-time estimates will be experimental and dependent on the quality of available input data.
- Notification delivery will depend on the selected implementation and service availability.
- Real-world hospital integration and production deployment are outside the current project scope.
- Final technical implementation may refine some interactions without changing the approved business requirements.

---

## 10. Conclusion

This document defines 28 use cases covering the principal interactions between patients, healthcare staff, administrators, and the QueueWise system.

The use cases provide a behavioural description of the proposed patient mobile application, staff dashboard, administrator dashboard, backend services, notification functionality, and waiting-time prediction component.

Together with the Project Brief, Stakeholder Analysis, Business Requirements Document, Business Process Analysis, Software Requirements Specification, and User Stories and Acceptance Criteria, this document establishes a foundation for the next stages of system analysis, design, implementation, and testing.

---

**End of Document**

| Field | Details |
|---|---|
| Document ID | QW-BA-007 |
| Document Version | 1.0 |
| Document Status | Initial Draft |
