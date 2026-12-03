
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

User stories describe the expected system functionality from the perspective of different users. Acceptance criteria define the conditions that must be satisfied for each user story to be considered complete.

This document provides a foundation for Agile development planning, backlog management, implementation, and testing.

### 1.2 User Story Format

QueueWise user stories follow this standard format:

**As a [user role], I want [functionality], so that [benefit].**

Each user story includes:

- A unique user story ID.
- A user role.
- A user story description.
- Acceptance criteria.
- Priority.
- Related functional requirements.

### 1.3 Priority Classification

| Priority | Description |
|---|---|
| High | Essential functionality for the initial system. |
| Medium | Important functionality that can be implemented after essential features. |
| Low | Additional functionality that may be considered later. |

---

## 2. Epic Overview

An epic represents a larger area of system functionality containing multiple related user stories.

| Epic ID | Epic Name | Description |
|---|---|---|
| EP-01 | User Authentication | Registration, login, logout, and profile management. |
| EP-02 | Appointment Management | Appointment browsing, booking, viewing, and cancellation. |
| EP-03 | Patient Check-In | Patient arrival confirmation and check-in management. |
| EP-04 | Queue Management | Queue assignment, tracking, and status management. |
| EP-05 | Waiting-Time Prediction | AI-based estimated waiting-time functionality. |
| EP-06 | Notifications | Appointment and queue-related notifications. |
| EP-07 | Staff Dashboard | Staff access to appointment and queue management features. |
| EP-08 | Administration and Analytics | User administration, service management, and reporting. |

---

## 3. User Stories and Acceptance Criteria

### 3.1 Epic EP-01: User Authentication

#### US-01: Patient Registration

**User Story**

As a patient, I want to create an account so that I can use the QueueWise application.

**Acceptance Criteria**

- Given that I am a new user, when I provide all required valid registration details, then the system should create my account.
- Given that I enter an invalid email address, when I submit the registration form, then the system should display an appropriate validation message.
- Given that I leave a required field empty, when I submit the form, then the system should request the missing information.
- Given that the registration is successful, then the system should provide confirmation and allow me to access my account.

**Priority:** High

**Related Requirements:** FR-01

#### US-02: User Login

**User Story**

As a registered user, I want to log in so that I can access the features permitted for my account.

**Acceptance Criteria**

- Given that I have a registered account, when I enter valid credentials, then the system should allow me to log in.
- Given that I enter incorrect credentials, then the system should display an appropriate error message.
- Given that I successfully log in, then the system should direct me to the appropriate interface based on my role.
- Given that I am not authenticated, then the system should prevent access to protected features.

**Priority:** High

**Related Requirements:** FR-02, FR-03, FR-05

#### US-03: User Logout

**User Story**

As an authenticated user, I want to log out so that my account is no longer accessible through my active session.

**Acceptance Criteria**

- Given that I am logged in, when I select the logout option, then the system should end my authenticated session.
- Given that I have logged out, when I attempt to access a protected page, then the system should require authentication.

**Priority:** High

**Related Requirements:** FR-04

#### US-04: Profile Management

**User Story**

As a registered patient, I want to view and update permitted profile information so that my account details remain accurate.

**Acceptance Criteria**

- Given that I am logged in, when I open my profile, then the system should display my available profile information.
- Given that I update valid editable information, when I save the changes, then the system should update my profile.
- Given that I provide invalid information, then the system should display an appropriate validation message.

**Priority:** Medium

**Related Requirements:** FR-06

---

### 3.2 Epic EP-02: Appointment Management

#### US-05: View Healthcare Services

**User Story**

As a patient, I want to view available healthcare services so that I can select the service I need.

**Acceptance Criteria**

- Given that I open the appointment section, when available services exist, then the system should display them.
- Given that no services are available, then the system should display an appropriate message.
- The system should display relevant service information.

**Priority:** High

**Related Requirements:** FR-07

#### US-06: View Available Appointment Slots

**User Story**

As a patient, I want to view available appointment dates and time slots so that I can choose a suitable appointment.

**Acceptance Criteria**

- Given that I select a healthcare service, when available appointment slots exist, then the system should display them.
- Given that a time slot is unavailable, then the system should not allow me to select it.
- Given that no appointment slots are available, then the system should display an appropriate message.

**Priority:** High

**Related Requirements:** FR-08

#### US-07: Book an Appointment

**User Story**

As a patient, I want to book an appointment so that I can reserve a suitable time for a healthcare service.

**Acceptance Criteria**

- Given that I select an available service, date, and time slot, when I confirm the booking, then the system should create an appointment.
- Given that the selected slot becomes unavailable before confirmation, then the system should prevent the booking and request another selection.
- Given that the booking is successful, then the system should generate a unique appointment reference.
- The system should display the appointment confirmation.

**Priority:** High

**Related Requirements:** FR-09, FR-10

#### US-08: View Appointments

**User Story**

As a patient, I want to view my appointments so that I can keep track of my scheduled visits.

**Acceptance Criteria**

- Given that I am logged in, when I open my appointments, then the system should display my relevant appointment records.
- The system should display appointment dates, times, services, and statuses where available.
- Given that I have no appointments, then the system should display an appropriate message.

**Priority:** High

**Related Requirements:** FR-11, FR-12

#### US-09: Cancel an Appointment

**User Story**

As a patient, I want to cancel an eligible appointment so that I can manage changes to my schedule.

**Acceptance Criteria**

- Given that I have an eligible appointment, when I select the cancellation option, then the system should request confirmation.
- Given that I confirm cancellation, then the system should update the appointment status.
- Given that an appointment is not eligible for cancellation, then the system should prevent the operation and display an explanation.

**Priority:** Medium

**Related Requirements:** FR-13

#### US-10: Staff Appointment Management

**User Story**

As a receptionist, I want to view and manage patient appointments so that I can support appointment-related operations.

**Acceptance Criteria**

- Given that I am an authorised receptionist, when I open the appointment management section, then the system should display relevant appointments.
- I should be able to view appointment details.
- I should be able to perform permitted appointment management actions.
- Unauthorised users should not be allowed to access these functions.

**Priority:** High

**Related Requirements:** FR-14

---

### 3.3 Epic EP-03: Patient Check-In

#### US-11: Patient Check-In

**User Story**

As a receptionist, I want to check in patients who arrive for eligible appointments so that they can enter the queue management process.

**Acceptance Criteria**

- Given that a patient has an eligible appointment, when the receptionist confirms the patient's arrival, then the system should record the check-in.
- Given that the appointment is invalid or ineligible, then the system should prevent the check-in.
- Given that the check-in is successful, then the system should make the patient eligible for queue entry creation.
- The system should prevent duplicate active check-ins for the same appointment.

**Priority:** High

**Related Requirements:** FR-15, FR-16

---

### 3.4 Epic EP-04: Queue Management

#### US-12: Queue Entry Creation

**User Story**

As a receptionist, I want the system to create a queue entry for an eligible checked-in patient so that the patient's service position can be managed.

**Acceptance Criteria**

- Given that a patient has completed the required check-in, when queue entry creation is processed, then the system should create a queue entry.
- The queue entry should have a unique reference.
- The new queue entry should have an appropriate initial status.
- The system should not create duplicate active queue entries for the same appointment.

**Priority:** High

**Related Requirements:** FR-16, FR-17

#### US-13: View Queue Position

**User Story**

As a patient, I want to view my queue position so that I can understand my current place in the queue.

**Acceptance Criteria**

- Given that I have an active queue entry, when I open the queue tracking section, then the system should display my queue information.
- The system should display the queue reference and current status.
- The system should update the displayed position when relevant queue changes occur.
- Given that I do not have an active queue entry, then the system should display an appropriate message.

**Priority:** High

**Related Requirements:** FR-18, FR-22

#### US-14: View Active Queue

**User Story**

As a receptionist, I want to view active queue entries so that I can monitor and manage patient flow.

**Acceptance Criteria**

- Given that I am an authorised receptionist, when I open the queue management section, then the system should display active queue entries.
- The system should display relevant queue information.
- The system should allow authorised staff to identify the current status of each entry.

**Priority:** High

**Related Requirements:** FR-19

#### US-15: Update Queue Status

**User Story**

As a receptionist, I want to update queue statuses so that the system reflects the progress of patient service.

**Acceptance Criteria**

- Given that I am authorised to manage the queue, when I select a permitted status transition, then the system should update the queue entry.
- The system should prevent invalid status transitions.
- The updated status should be reflected in relevant system interfaces.
- Completed and cancelled entries should no longer be treated as active waiting entries.

**Priority:** High

**Related Requirements:** FR-20, FR-21, FR-23

#### US-16: View Queue Information as Healthcare Staff

**User Story**

As a doctor or healthcare staff member, I want to view relevant queue information so that I can understand the patients waiting for service.

**Acceptance Criteria**

- Given that I am an authorised healthcare staff member, when I access my queue view, then the system should display relevant queue entries.
- The system should show appropriate queue statuses.
- I should only be able to access information permitted by my assigned role.

**Priority:** Medium

**Related Requirements:** FR-05, FR-19

---

### 3.5 Epic EP-05: Waiting-Time Prediction

#### US-17: Generate Waiting-Time Estimate

**User Story**

As a patient, I want to receive an estimated waiting time so that I can plan my time while waiting for service.

**Acceptance Criteria**

- Given that I have an eligible active queue entry, when valid queue information is available, then the prediction component should generate a waiting-time estimate.
- The prediction should use relevant available information, such as patients ahead and estimated service duration.
- The system should display the estimate in an understandable format.
- The system should identify the result as an estimate rather than a guaranteed waiting time.

**Priority:** High

**Related Requirements:** FR-24, FR-25, FR-26, FR-27, FR-30

#### US-18: Update Waiting-Time Estimate

**User Story**

As a patient, I want my estimated waiting time to be updated when relevant queue information changes so that I can view a more current estimate.

**Acceptance Criteria**

- Given that relevant queue information changes, when a new estimate can be generated, then the system should update the displayed estimate.
- The system should use the latest available valid prediction inputs.
- Given that a new prediction cannot be generated, then the system should handle the situation appropriately.

**Priority:** Medium

**Related Requirements:** FR-28, FR-29

---

### 3.6 Epic EP-06: Notifications

#### US-19: Appointment Confirmation Notification

**User Story**

As a patient, I want to receive appointment confirmation information so that I know my booking has been recorded.

**Acceptance Criteria**

- Given that an appointment is successfully booked, when the booking is confirmed, then the system should generate confirmation information.
- The confirmation should include relevant appointment details.
- The system should not generate a successful booking confirmation for an unsuccessful booking.

**Priority:** High

**Related Requirements:** FR-31

#### US-20: Queue Status Notification

**User Story**

As a patient, I want to receive relevant queue updates so that I can stay informed about my queue progress.

**Acceptance Criteria**

- Given that my queue status changes, when a supported notification event occurs, then the system should generate the relevant update.
- The notification should contain appropriate queue-related information.
- The system should respect the user's notification settings where applicable.

**Priority:** Medium

**Related Requirements:** FR-32, FR-33

#### US-21: Appointment Reminder

**User Story**

As a patient, I want to receive an appointment reminder so that I can remember my scheduled visit.

**Acceptance Criteria**

- Given that appointment reminders are enabled, when the configured reminder condition is met, then the system should generate a reminder.
- The reminder should include relevant appointment information.
- The system should not generate reminders for cancelled appointments.

**Priority:** Low

**Related Requirements:** FR-34

---

### 3.7 Epic EP-07: Staff Dashboard

#### US-22: Access Staff Dashboard

**User Story**

As an authorised staff member, I want to access the staff dashboard so that I can manage my assigned operational activities.

**Acceptance Criteria**

- Given that I have valid staff credentials, when I log in, then the system should provide access to the staff dashboard.
- The dashboard should display functions permitted by my assigned role.
- Unauthorised users should not be allowed to access staff management features.

**Priority:** High

**Related Requirements:** FR-35

#### US-23: View Dashboard Information

**User Story**

As a receptionist, I want to view appointment and queue summaries so that I can monitor current operational activities.

**Acceptance Criteria**

- Given that I am an authorised receptionist, when I open the dashboard, then the system should display relevant appointment and queue information.
- The dashboard should reflect available system records.
- The system should display an appropriate message when no relevant records exist.

**Priority:** High

**Related Requirements:** FR-36, FR-37, FR-40

---

### 3.8 Epic EP-08: Administration and Analytics

#### US-24: Manage Healthcare Services

**User Story**

As a hospital administrator, I want to manage available healthcare services so that the appointment system displays the correct service options.

**Acceptance Criteria**

- Given that I am an authorised administrator, when I access service management, then the system should display existing services.
- I should be able to add or update services according to my permissions.
- The system should validate required service information.
- Unauthorised users should not be able to modify service information.

**Priority:** Medium

**Related Requirements:** FR-42

#### US-25: Manage User Accounts and Roles

**User Story**

As a hospital administrator, I want to manage authorised user accounts and roles so that access to the system is controlled.

**Acceptance Criteria**

- Given that I am an authorised administrator, when I open user management, then the system should display permitted user information.
- I should be able to perform authorised account and role management actions.
- The system should prevent unauthorised changes to user permissions.
- Changes should be reflected in the relevant access controls.

**Priority:** High

**Related Requirements:** FR-41, FR-43

#### US-26: View Analytics and Reports

**User Story**

As a hospital administrator, I want to view queue and appointment analytics so that I can understand system activity.

**Acceptance Criteria**

- Given that I am an authorised administrator, when I open the analytics section, then the system should display available summary information.
- The system should provide relevant appointment and queue statistics.
- Reports should be based on available system records.
- The system should display an appropriate message when there is insufficient data for a report.

**Priority:** Medium

**Related Requirements:** FR-44, FR-45, FR-46

---

## 4. User Story Summary

| User Story ID | User Story | Epic | Priority |
|---|---|---|---|
| US-01 | Patient Registration | EP-01 | High |
| US-02 | User Login | EP-01 | High |
| US-03 | User Logout | EP-01 | High |
| US-04 | Profile Management | EP-01 | Medium |
| US-05 | View Healthcare Services | EP-02 | High |
| US-06 | View Available Appointment Slots | EP-02 | High |
| US-07 | Book an Appointment | EP-02 | High |
| US-08 | View Appointments | EP-02 | High |
| US-09 | Cancel an Appointment | EP-02 | Medium |
| US-10 | Staff Appointment Management | EP-02 | High |
| US-11 | Patient Check-In | EP-03 | High |
| US-12 | Queue Entry Creation | EP-04 | High |
| US-13 | View Queue Position | EP-04 | High |
| US-14 | View Active Queue | EP-04 | High |
| US-15 | Update Queue Status | EP-04 | High |
| US-16 | View Queue Information as Healthcare Staff | EP-04 | Medium |
| US-17 | Generate Waiting-Time Estimate | EP-05 | High |
| US-18 | Update Waiting-Time Estimate | EP-05 | Medium |
| US-19 | Appointment Confirmation Notification | EP-06 | High |
| US-20 | Queue Status Notification | EP-06 | Medium |
| US-21 | Appointment Reminder | EP-06 | Low |
| US-22 | Access Staff Dashboard | EP-07 | High |
| US-23 | View Dashboard Information | EP-07 | High |
| US-24 | Manage Healthcare Services | EP-08 | Medium |
| US-25 | Manage User Accounts and Roles | EP-08 | High |
| US-26 | View Analytics and Reports | EP-08 | Medium |

---

## 5. Definition of Done

A user story may be considered complete when:

1. The required functionality has been implemented.
2. The acceptance criteria have been checked.
3. Relevant validation has been implemented.
4. Appropriate error handling has been included.
5. The feature has passed its planned tests.
6. No unresolved critical defects remain for the feature.
7. Relevant documentation has been updated.
8. The completed feature has been committed to the project repository.

For this individual portfolio project, completion will be assessed through implementation and simulated testing rather than real hospital acceptance.

---

## 6. Backlog Management Approach

The user stories will be managed as an Agile-inspired product backlog.

The backlog may be organised into development iterations according to priority and technical dependencies.

Proposed backlog management activities include:

- Reviewing and refining user stories.
- Prioritising development tasks.
- Identifying dependencies.
- Defining tasks for each user story.
- Tracking implementation progress.
- Reviewing completed functionality.
- Updating acceptance criteria when requirements change.

Jira may be used to organise epics, user stories, tasks, priorities, and development progress.

---

## 7. Assumptions and Limitations

- User stories are based on hypothetical user needs and the proposed QueueWise system scope.
- No actual patient or healthcare staff interviews have been conducted.
- Acceptance criteria are proposed conditions for system verification.
- All initial development and demonstration data will be synthetic.
- Real-world stakeholder validation would be required before actual healthcare deployment.
- User stories may be refined as the system design and implementation progress.

---

## 8. Conclusion

This document defines the main epics, user stories, and acceptance criteria for the QueueWise system.

It provides a structured approach for translating system requirements into manageable development items.

The user stories will support Agile-inspired backlog management, implementation planning, and software testing.

---

**End of Document**

| Field | Details |
|---|---|
| Document ID | QW-BA-006 |
| Document Version | 1.0 |
| Document Status | Initial Draft |
