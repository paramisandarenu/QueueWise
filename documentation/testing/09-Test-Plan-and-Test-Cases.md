
# QueueWise – Test Plan and Test Cases

## Document Information

| Field | Details |
|---|---|
| Project Name | QueueWise |
| Document Name | Test Plan and Test Cases |
| Document ID | QW-TEST-001 |
| Project Type | Cross-Platform Mobile Application and Web-Based Management System |
| Project Domain | Healthcare – Hospitals and Clinics |
| Project Category | Individual Portfolio Project |
| Project Role | Business Analyst and Software Developer |
| Project Status | Planning and Requirements Analysis |
| Development Approach | Agile-Inspired Iterative Development |
| Prepared By | Parami Sandarenu Perera |
| Document Version | 1.0 |
| Document Status | Draft |
| Date Prepared | 03 December 2026 |

---

## 1. Introduction

### 1.1 Purpose

The purpose of this Test Plan and Test Cases document is to define the testing approach for the QueueWise – AI-Powered Smart Queue and Appointment Management System.

It identifies the testing scope, objectives, test environment, test data, testing activities, and planned test cases.

The document provides a structured approach to verifying that the implemented system meets its documented functional and non-functional requirements.

### 1.2 Testing Objectives

The main testing objectives are:

1. Verify that patient registration and authentication work correctly.
2. Verify that patients can browse healthcare facilities, departments, and services.
3. Verify that appointment requests and cancellations follow the defined business rules.
4. Verify that patient check-in and digital queue ticket creation work correctly.
5. Verify that queue positions and ticket statuses are displayed accurately.
6. Verify that authorised staff can manage appointments and queue operations.
7. Verify that waiting-time estimates are generated and displayed appropriately.
8. Verify that appointment and queue notifications are handled correctly.
9. Verify that staff and administrators can access authorised dashboard functionality.
10. Verify that the system handles invalid inputs and service failures appropriately.
11. Evaluate the usability, responsiveness, compatibility, security, and maintainability of the prototype.

### 1.3 Testing Principles

The following principles will guide testing:

- Test cases will be based on documented requirements.
- Both valid and invalid scenarios will be considered.
- Synthetic and sample data will be used.
- Test results will be recorded only after actual test execution.
- Failed test cases will be documented and investigated.
- Changes to requirements will be reflected in the relevant test cases.
- Waiting-time prediction results will be evaluated as estimates, not guaranteed waiting times.

---

## 2. Testing Scope

### 2.1 In-Scope Testing

The following areas are included in the planned testing activities.

| Testing Area | Description |
|---|---|
| Authentication | Registration, login, logout, and role-based access |
| Patient Profile | Viewing and updating patient profile information |
| Facility Discovery | Browsing healthcare facilities, departments, and services |
| Appointment Management | Viewing slots, requesting appointments, viewing history, and cancellation |
| Patient Check-In | Verifying appointment eligibility and recording check-in |
| Queue Management | Ticket creation, queue position, status updates, and calling the next patient |
| Waiting-Time Estimation | Input validation, estimate generation, display, and failure handling |
| Notifications | Appointment confirmations, reminders, and queue status notifications |
| Patient Feedback | Submitting feedback |
| Staff Dashboard | Dashboard access, appointment summaries, queue summaries, and service information |
| Administration | Managing facilities, departments, services, staff accounts, and permissions |
| Analytics | Queue and appointment summaries and operational reports |
| Quality Attributes | Usability, performance, reliability, compatibility, security, and maintainability |

### 2.2 Out-of-Scope Testing

The following activities are outside the current project scope:

- Testing against a live hospital information system.
- Testing with real patient records.
- Testing real hospital operational workflows.
- Clinical diagnosis or treatment validation.
- Emergency triage or medical urgency prioritisation.
- Payment gateway integration testing.
- Production deployment testing in an actual healthcare facility.
- Testing integrations with national healthcare databases.
- Production-level security certification.

---

## 3. Testing Types and Approach

### 3.1 Functional Testing

Functional testing verifies whether the implemented features behave according to the functional requirements.

Examples include:

- Registering a patient account.
- Submitting an appointment request.
- Creating a digital queue ticket.
- Updating a queue ticket status.
- Generating a waiting-time estimate.

### 3.2 Integration Testing

Integration testing verifies whether connected system components exchange information correctly.

Examples include:

- Mobile application and backend communication.
- Backend and database communication.
- Backend and Python prediction API communication.
- Backend and notification service communication.
- Staff dashboard and backend communication.

### 3.3 User Interface and Usability Testing

Usability testing evaluates whether users can understand and operate the system interfaces.

The evaluation will consider:

- Navigation clarity.
- Consistent layouts.
- Readable text.
- Meaningful labels.
- Clear validation messages.
- Appropriate empty states and error messages.
- Responsive layouts.

### 3.4 Performance Testing

Performance testing evaluates response times and information retrieval under defined prototype test conditions.

Testing will focus on:

- Appointment information retrieval.
- Queue information retrieval.
- Dashboard loading.
- Prediction response time.

Performance results will be reported using the actual test environment and conditions.

### 3.5 Security Testing

Security testing will focus on:

- Authentication validation.
- Role-based access restrictions.
- Protection of patient-specific information.
- Prevention of unauthorised dashboard access.
- Appropriate handling of invalid or unauthorised requests.

### 3.6 Compatibility Testing

Compatibility testing will evaluate the supported application environments.

Planned environments include:

- Selected Android devices or emulators.
- Selected iOS devices or simulators where available.
- Selected modern desktop web browsers.
- Different screen sizes and resolutions.

Actual compatibility coverage will depend on available devices and testing facilities.

### 3.7 Prediction Component Testing

The waiting-time prediction component will be tested using synthetic queue data.

Testing will consider:

- Required input validation.
- Prediction generation.
- Handling missing values.
- Handling invalid values.
- Prediction service failures.
- Comparison with a baseline estimation approach.
- Evaluation using appropriate regression metrics such as MAE and RMSE.

R² may also be reported where appropriate for the available dataset.

Prediction results will be treated as experimental results based on synthetic data, not evidence of real hospital performance.

---

## 4. Test Environment

### 4.1 Planned Development and Testing Environment

| Component | Planned Technology or Environment |
|---|---|
| Patient Mobile Application | React Native, Expo, and TypeScript |
| Staff Dashboard | React and TypeScript |
| Backend Services | Supabase |
| Database | PostgreSQL |
| Prediction Component | Python and scikit-learn |
| Prediction API | FastAPI |
| UI/UX Design and Prototyping | Google Stitch |
| Code Editor | Visual Studio Code |
| Version Control | Git and GitHub |
| Testing Devices | Available Android/iOS devices or emulators |
| Browser Testing | Selected modern web browsers |

The final test environment may be adjusted according to the implemented architecture and available free development tools.

### 4.2 Test Environment Requirements

Before executing tests, the following should be available where relevant:

- The required application build.
- A working backend environment.
- A configured database.
- Required test accounts.
- Synthetic patient and appointment records.
- Sample healthcare facility information.
- Sample queue records.
- A working prediction service for prediction-related tests.
- A configured notification mechanism for notification tests.

---

## 5. Test Data Management

### 5.1 Test Data Approach

QueueWise will use synthetic and sample data during development and testing.

No real patient records or confidential hospital information will be used.

### 5.2 Planned Test Data

| Data Category | Example Test Data |
|---|---|
| Patient Accounts | Synthetic patient names and email addresses |
| Staff Accounts | Synthetic receptionist and staff accounts |
| Administrator Accounts | Synthetic administrator accounts |
| Healthcare Facilities | Sample hospital and clinic records |
| Departments | Sample department records |
| Services | Sample healthcare service records |
| Appointment Slots | Sample dates and available time slots |
| Appointments | Synthetic appointment records |
| Queue Entries | Synthetic queue tickets and statuses |
| Prediction Inputs | Synthetic queue length and service duration information |
| Feedback | Sample patient feedback messages |

### 5.3 Test Data Protection

- Do not use real patient names or medical records.
- Use fictional email addresses and sample account information.
- Do not store actual passwords in the test documentation.
- Keep test accounts separate from any real personal accounts.
- Remove unnecessary test records when they are no longer required.

---

## 6. Test Case Format

Each test case will include:

| Field | Description |
|---|---|
| Test Case ID | Unique test case identifier |
| Test Case Name | Name of the test |
| Related Requirements | Associated functional or non-functional requirements |
| Related User Story | Related user story, where applicable |
| Preconditions | Conditions required before testing |
| Test Steps | Actions performed during testing |
| Expected Result | Expected system behaviour |
| Actual Result | Observed result after execution |
| Status | Current execution status |

### 6.1 Test Execution Status Values

| Status | Description |
|---|---|
| Not Executed | The test has not yet been performed. |
| Passed | The actual result matches the expected result. |
| Failed | The actual result does not match the expected result. |
| Blocked | The test cannot be performed because of an unresolved dependency or issue. |
| Not Applicable | The test is not applicable to the current implementation or environment. |

**Current status:** All test cases in this document are initially marked Not Executed.

---

# 7. Functional Test Cases

## 7.1 Authentication and Profile Testing

### TC-01 – Successful Patient Registration

| Field | Details |
|---|---|
| Test Case ID | TC-01 |
| Test Case Name | Successful Patient Registration |
| Related Requirements | FR-01 |
| Related User Story | US-01 |
| Related Use Case | UC-01 |
| Preconditions | The patient is not already registered. |
| Test Steps | 1. Open the registration screen. 2. Enter valid synthetic registration information. 3. Submit the form. |
| Expected Result | The system validates the information, creates the account, and displays a registration success message. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-02 – Registration with Invalid Information

| Field | Details |
|---|---|
| Test Case ID | TC-02 |
| Test Case Name | Registration with Invalid Information |
| Related Requirements | FR-01 |
| Related User Story | US-01 |
| Related Use Case | UC-01 |
| Preconditions | The registration screen is accessible. |
| Test Steps | 1. Open the registration screen. 2. Enter an invalid email address or leave a required field empty. 3. Submit the form. |
| Expected Result | The system displays appropriate validation messages and does not create an invalid account. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-03 – Successful User Login

| Field | Details |
|---|---|
| Test Case ID | TC-03 |
| Test Case Name | Successful User Login |
| Related Requirements | FR-02, FR-03 |
| Related User Story | US-02 |
| Related Use Case | UC-02 |
| Preconditions | A valid synthetic user account exists. |
| Test Steps | 1. Open the login screen. 2. Enter valid credentials. 3. Submit the login form. |
| Expected Result | The system authenticates the user and displays the appropriate interface based on the assigned role. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-04 – Login with Incorrect Credentials

| Field | Details |
|---|---|
| Test Case ID | TC-04 |
| Test Case Name | Login with Incorrect Credentials |
| Related Requirements | FR-02, FR-03 |
| Related User Story | US-02 |
| Related Use Case | UC-02 |
| Preconditions | The login screen is accessible. |
| Test Steps | 1. Open the login screen. 2. Enter an incorrect password or invalid credentials. 3. Submit the login form. |
| Expected Result | The system rejects the login request and displays an appropriate error message. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-05 – Successful User Logout

| Field | Details |
|---|---|
| Test Case ID | TC-05 |
| Test Case Name | Successful User Logout |
| Related Requirements | FR-04 |
| Related User Story | US-03 |
| Related Use Case | UC-03 |
| Preconditions | The user has an active authenticated session. |
| Test Steps | 1. Log in. 2. Select Log Out. 3. Attempt to access a protected screen using the terminated session. |
| Expected Result | The system terminates the session and prevents further access to protected functionality through that session. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-06 – Role-Based Access Control

| Field | Details |
|---|---|
| Test Case ID | TC-06 |
| Test Case Name | Role-Based Access Control |
| Related Requirements | FR-05 |
| Related User Stories | US-02, US-26, US-29 |
| Related Use Cases | UC-02, UC-23, UC-26 |
| Preconditions | Synthetic patient, receptionist, and administrator accounts are available with different roles. |
| Test Steps | 1. Log in using a patient account. 2. Attempt to access staff-only functionality. 3. Log in using an authorised staff account. 4. Attempt to access an administrator-only function. |
| Expected Result | The system permits access only to functionality allowed by each user's assigned role and permissions. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-07 – View and Update Patient Profile

| Field | Details |
|---|---|
| Test Case ID | TC-07 |
| Test Case Name | View and Update Patient Profile |
| Related Requirements | FR-06 |
| Related User Story | US-04 |
| Related Use Case | UC-04 |
| Preconditions | A patient account exists and the patient is logged in. |
| Test Steps | 1. Open the profile section. 2. View the existing profile information. 3. Update an editable field with valid information. 4. Save the changes. |
| Expected Result | The system displays the existing profile and saves valid changes successfully. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

---

## 7.2 Facility and Appointment Testing

### TC-08 – Browse Healthcare Facilities

| Field | Details |
|---|---|
| Test Case ID | TC-08 |
| Test Case Name | Browse Healthcare Facilities |
| Related Requirements | FR-07 |
| Related User Story | US-05 |
| Related Use Case | UC-05 |
| Preconditions | Sample healthcare facility records exist. |
| Test Steps | 1. Open the healthcare facilities section. 2. Browse the displayed facility records. |
| Expected Result | The system displays the available sample healthcare facilities correctly. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-09 – Browse Departments and Services

| Field | Details |
|---|---|
| Test Case ID | TC-09 |
| Test Case Name | Browse Departments and Services |
| Related Requirements | FR-08 |
| Related User Story | US-06 |
| Related Use Case | UC-06 |
| Preconditions | Sample facilities, departments, and services exist. |
| Test Steps | 1. Open a healthcare facility. 2. Select a department. 3. View the associated services. |
| Expected Result | The system displays the departments and services associated with the selected facility. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-10 – View Available Appointment Slots

| Field | Details |
|---|---|
| Test Case ID | TC-10 |
| Test Case Name | View Available Appointment Slots |
| Related Requirements | FR-09 |
| Related User Story | US-07 |
| Related Use Case | UC-07 |
| Preconditions | Sample appointment slots are available. |
| Test Steps | 1. Select a facility. 2. Select a department and service. 3. Open the appointment availability section. |
| Expected Result | The system displays the available appointment slots for the selected service. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-11 – Submit a Valid Appointment Request

| Field | Details |
|---|---|
| Test Case ID | TC-11 |
| Test Case Name | Submit a Valid Appointment Request |
| Related Requirements | FR-10, FR-11, FR-12 |
| Related User Story | US-08 |
| Related Use Case | UC-08 |
| Preconditions | The patient is logged in and a valid appointment slot is available. |
| Test Steps | 1. Select an available appointment slot. 2. Review the appointment details. 3. Confirm the appointment request. |
| Expected Result | The system validates the request, records the accepted appointment, and displays confirmation. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-12 – Prevent Duplicate Appointment Booking

| Field | Details |
|---|---|
| Test Case ID | TC-12 |
| Test Case Name | Prevent Duplicate Appointment Booking |
| Related Requirements | FR-11 |
| Related User Story | US-08 |
| Related Use Case | UC-08 |
| Preconditions | A single-capacity appointment slot exists and has already been successfully booked. |
| Test Steps | 1. Attempt to submit another appointment request for the same slot. 2. Submit the request. |
| Expected Result | The system detects that the slot is no longer available and prevents a second accepted booking. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-13 – View Appointment History

| Field | Details |
|---|---|
| Test Case ID | TC-13 |
| Test Case Name | View Appointment History |
| Related Requirements | FR-13 |
| Related User Story | US-09 |
| Related Use Case | UC-09 |
| Preconditions | The patient is logged in and has appointment records. |
| Test Steps | 1. Open the appointment history section. 2. View the listed appointments. 3. Select an appointment. |
| Expected Result | The system displays the patient's appointment history and relevant appointment details. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-14 – Cancel an Eligible Appointment

| Field | Details |
|---|---|
| Test Case ID | TC-14 |
| Test Case Name | Cancel an Eligible Appointment |
| Related Requirements | FR-14 |
| Related User Story | US-10 |
| Related Use Case | UC-10 |
| Preconditions | The patient has an appointment eligible for cancellation. |
| Test Steps | 1. Open appointment history. 2. Select an eligible appointment. 3. Request cancellation. 4. Confirm the cancellation. |
| Expected Result | The system updates the appointment status to cancelled and displays confirmation. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

---

## 7.3 Staff Appointment and Queue Testing

### TC-15 – Staff Appointment Management

| Field | Details |
|---|---|
| Test Case ID | TC-15 |
| Test Case Name | Staff Appointment Management |
| Related Requirements | FR-15 |
| Related User Story | US-11 |
| Related Use Case | UC-11 |
| Preconditions | An authorised receptionist account and sample appointment records are available. |
| Test Steps | 1. Log in as a receptionist. 2. Open appointment management. 3. Select an appointment. 4. Perform an authorised management action. |
| Expected Result | The system displays the relevant appointment information and saves valid authorised changes. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-16 – Verify and Record Patient Check-In

| Field | Details |
|---|---|
| Test Case ID | TC-16 |
| Test Case Name | Verify and Record Patient Check-In |
| Related Requirements | FR-16, FR-17 |
| Related User Story | US-12 |
| Related Use Case | UC-12 |
| Preconditions | An eligible appointment exists and the receptionist is authorised. |
| Test Steps | 1. Log in as a receptionist. 2. Retrieve an eligible appointment. 3. Verify the appointment details. 4. Confirm patient arrival. |
| Expected Result | The system verifies eligibility and records the successful check-in. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-17 – Prevent Ineligible Patient Check-In

| Field | Details |
|---|---|
| Test Case ID | TC-17 |
| Test Case Name | Prevent Ineligible Patient Check-In |
| Related Requirements | FR-17 |
| Related User Story | US-12 |
| Related Use Case | UC-12 |
| Preconditions | A sample appointment that is not eligible for check-in is available. |
| Test Steps | 1. Log in as a receptionist. 2. Retrieve the ineligible appointment. 3. Attempt to record check-in. |
| Expected Result | The system rejects the check-in and displays an appropriate explanation. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-18 – Generate a Digital Queue Ticket

| Field | Details |
|---|---|
| Test Case ID | TC-18 |
| Test Case Name | Generate a Digital Queue Ticket |
| Related Requirements | FR-18 |
| Related User Story | US-13 |
| Related Use Case | UC-13 |
| Preconditions | A valid eligible patient check-in has been recorded. |
| Test Steps | 1. Complete the eligible check-in workflow. 2. Request queue-entry creation. 3. View the generated ticket. |
| Expected Result | The system creates a queue entry and generates a unique digital ticket identifier. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-19 – View Queue Position and Ticket Details

| Field | Details |
|---|---|
| Test Case ID | TC-19 |
| Test Case Name | View Queue Position and Ticket Details |
| Related Requirements | FR-19, FR-24 |
| Related User Stories | US-14, US-18 |
| Related Use Case | UC-14 |
| Preconditions | The patient has an active queue ticket. |
| Test Steps | 1. Log in as the patient. 2. Open the queue information screen. 3. View the ticket and queue position. |
| Expected Result | The system displays the patient's own queue position, ticket details, and current available status. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-20 – Staff View Active Queue

| Field | Details |
|---|---|
| Test Case ID | TC-20 |
| Test Case Name | Staff View Active Queue |
| Related Requirements | FR-20 |
| Related User Story | US-15 |
| Related Use Case | UC-15 |
| Preconditions | An authorised receptionist account and active queue records are available. |
| Test Steps | 1. Log in as a receptionist. 2. Open the active queue section. 3. Review the displayed queue entries. |
| Expected Result | The system displays the active queue entries relevant to the receptionist's authorised scope. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-21 – Update Queue Ticket Status

| Field | Details |
|---|---|
| Test Case ID | TC-21 |
| Test Case Name | Update Queue Ticket Status |
| Related Requirements | FR-21, FR-22 |
| Related User Story | US-16 |
| Related Use Case | UC-16 |
| Preconditions | An authorised receptionist and an existing queue ticket are available. |
| Test Steps | 1. Open the active queue. 2. Select a queue ticket. 3. Select a permitted status transition. 4. Confirm the update. |
| Expected Result | The system validates the transition and updates the queue ticket status successfully. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-22 – Reject Invalid Queue Status Transition

| Field | Details |
|---|---|
| Test Case ID | TC-22 |
| Test Case Name | Reject Invalid Queue Status Transition |
| Related Requirements | FR-22 |
| Related User Story | US-16 |
| Related Use Case | UC-16 |
| Preconditions | A queue ticket exists with a status that does not permit the requested transition. |
| Test Steps | 1. Open the active queue. 2. Select the queue ticket. 3. Attempt an invalid status transition. |
| Expected Result | The system rejects the invalid transition and preserves the existing valid ticket status. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-23 – Call Next Eligible Patient

| Field | Details |
|---|---|
| Test Case ID | TC-23 |
| Test Case Name | Call Next Eligible Patient |
| Related Requirements | FR-23 |
| Related User Story | US-17 |
| Related Use Case | UC-17 |
| Preconditions | An authorised receptionist and at least one eligible queue entry are available. |
| Test Steps | 1. Open the active queue. 2. Select Call Next Patient. 3. Review the selected ticket information. |
| Expected Result | The system identifies the next eligible queue entry according to the defined queue rules and performs the permitted workflow update. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

---

## 7.4 Waiting-Time Estimation Testing

### TC-24 – Generate Waiting-Time Estimate

| Field | Details |
|---|---|
| Test Case ID | TC-24 |
| Test Case Name | Generate Waiting-Time Estimate |
| Related Requirements | FR-25, FR-27 |
| Related User Stories | US-19, US-21 |
| Related Use Case | UC-18 |
| Preconditions | Valid synthetic queue information and a working prediction service are available. |
| Test Steps | 1. Prepare valid synthetic queue information. 2. Submit the required prediction inputs. 3. Request an estimate. |
| Expected Result | The prediction component processes the valid input and returns an approximate waiting-time estimate. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-25 – Validate Prediction Inputs

| Field | Details |
|---|---|
| Test Case ID | TC-25 |
| Test Case Name | Validate Prediction Inputs |
| Related Requirements | FR-26 |
| Related User Story | US-20 |
| Related Use Case | UC-18 |
| Preconditions | The prediction service or input validation component is available. |
| Test Steps | 1. Prepare prediction input data. 2. Remove a required input or provide an invalid value. 3. Submit the prediction request. |
| Expected Result | The system identifies invalid or missing inputs and prevents an invalid prediction from being presented as successful. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-26 – Display and Refresh Waiting-Time Estimate

| Field | Details |
|---|---|
| Test Case ID | TC-26 |
| Test Case Name | Display and Refresh Waiting-Time Estimate |
| Related Requirements | FR-28, FR-30 |
| Related User Story | US-22 |
| Related Use Case | UC-19 |
| Preconditions | A patient has a valid queue entry and a waiting-time estimate is available. |
| Test Steps | 1. Open the patient queue screen. 2. View the waiting-time estimate. 3. Change relevant synthetic queue information. 4. Trigger or wait for the implemented refresh process. |
| Expected Result | The system displays the available estimate as approximate and refreshes it when the relevant queue information changes and a valid updated estimate is available. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-27 – Handle Prediction Service Failure

| Field | Details |
|---|---|
| Test Case ID | TC-27 |
| Test Case Name | Handle Prediction Service Failure |
| Related Requirements | FR-29 |
| Related User Story | US-22 |
| Related Use Cases | UC-18, UC-19 |
| Preconditions | The prediction service can be made unavailable in a controlled test environment. |
| Test Steps | 1. Make the prediction service unavailable. 2. Request a waiting-time estimate. 3. Observe the system response. |
| Expected Result | The system handles the failure and displays an appropriate fallback message instead of presenting a failed prediction as a valid estimate. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-28 – Handle Estimate Refresh Failure

| Field | Details |
|---|---|
| Test Case ID | TC-28 |
| Test Case Name | Handle Estimate Refresh Failure |
| Related Requirements | FR-30 |
| Related User Story | US-22 |
| Related Use Case | UC-19 |
| Preconditions | A previous estimate exists and a controlled refresh failure can be simulated. |
| Test Steps | 1. Display an existing estimate. 2. Change relevant queue information. 3. Make the refresh operation fail. 4. Observe the displayed information. |
| Expected Result | The system communicates that the estimate could not be refreshed and does not misleadingly present an outdated estimate as current. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

---

## 7.5 Notification and Feedback Testing

### TC-29 – Appointment Confirmation Notification

| Field | Details |
|---|---|
| Test Case ID | TC-29 |
| Test Case Name | Appointment Confirmation Notification |
| Related Requirements | FR-31 |
| Related User Story | US-23 |
| Related Use Case | UC-20 |
| Preconditions | The notification functionality is configured and a valid appointment request can be accepted. |
| Test Steps | 1. Submit a valid appointment request. 2. Allow the system to process the confirmation event. 3. Check the configured notification channel. |
| Expected Result | The system generates the relevant appointment confirmation notification and delivers it when the configured notification service succeeds. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-30 – Queue Status Notification

| Field | Details |
|---|---|
| Test Case ID | TC-30 |
| Test Case Name | Queue Status Notification |
| Related Requirements | FR-32 |
| Related User Story | US-24 |
| Related Use Case | UC-21 |
| Preconditions | A patient has an active queue ticket and notification functionality is configured. |
| Test Steps | 1. Update the patient's queue ticket status through an authorised workflow. 2. Allow the notification process to run. 3. Check the configured notification channel. |
| Expected Result | The system generates a notification for the relevant queue status change and delivers it when the notification service succeeds. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-31 – Appointment Reminder Notification

| Field | Details |
|---|---|
| Test Case ID | TC-31 |
| Test Case Name | Appointment Reminder Notification |
| Related Requirements | FR-33 |
| Related User Story | US-23 |
| Related Use Case | UC-20 |
| Preconditions | A suitable synthetic appointment record exists and the reminder mechanism is configured. |
| Test Steps | 1. Prepare an appointment record that meets the configured reminder conditions. 2. Trigger or wait for the reminder process. 3. Check the configured notification channel. |
| Expected Result | The system generates the appointment reminder according to the configured reminder rules and delivers it when the notification service succeeds. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-32 – Submit Patient Feedback

| Field | Details |
|---|---|
| Test Case ID | TC-32 |
| Test Case Name | Submit Patient Feedback |
| Related Requirements | FR-34 |
| Related User Story | US-25 |
| Related Use Case | UC-22 |
| Preconditions | A patient account exists and the patient is logged in. |
| Test Steps | 1. Open the feedback section. 2. Enter valid synthetic feedback. 3. Submit the feedback. |
| Expected Result | The system validates and stores the feedback and displays a submission confirmation. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

---

## 7.6 Staff Dashboard and Administration Testing

### TC-33 – Staff Dashboard Access and Permission Restriction

| Field | Details |
|---|---|
| Test Case ID | TC-33 |
| Test Case Name | Staff Dashboard Access and Permission Restriction |
| Related Requirements | FR-35, FR-39 |
| Related User Story | US-26 |
| Related Use Case | UC-23 |
| Preconditions | Synthetic patient and authorised staff accounts are available. |
| Test Steps | 1. Log in as an authorised receptionist. 2. Open the staff dashboard. 3. Log out. 4. Log in as a patient. 5. Attempt to access the staff dashboard. |
| Expected Result | The authorised receptionist can access the dashboard, while the patient is prevented from accessing staff-only functionality. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-34 – Staff Dashboard Operational Summaries

| Field | Details |
|---|---|
| Test Case ID | TC-34 |
| Test Case Name | Staff Dashboard Operational Summaries |
| Related Requirements | FR-36, FR-37, FR-38, FR-40 |
| Related User Story | US-27 |
| Related Use Case | UC-24 |
| Preconditions | An authorised staff account and sample appointment, queue, and service information are available. |
| Test Steps | 1. Log in as an authorised staff member. 2. Open the dashboard overview. 3. Review appointment summaries. 4. Review active queue summaries. 5. Review service-counter and service-status information. |
| Expected Result | The dashboard displays the relevant operational summaries based on the available sample records and the user's permissions. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-35 – Manage User Roles and Permissions

| Field | Details |
|---|---|
| Test Case ID | TC-35 |
| Test Case Name | Manage User Roles and Permissions |
| Related Requirements | FR-41 |
| Related User Story | US-29 |
| Related Use Case | UC-26 |
| Preconditions | An authorised administrator account and synthetic user accounts are available. |
| Test Steps | 1. Log in as an authorised system administrator. 2. Open role and permission management. 3. Select a test user. 4. Assign or update an allowed role or permission. 5. Save the change. |
| Expected Result | The system validates and saves the permitted role or permission change. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-36 – Manage Healthcare Facilities, Departments, and Services

| Field | Details |
|---|---|
| Test Case ID | TC-36 |
| Test Case Name | Manage Healthcare Facilities, Departments, and Services |
| Related Requirements | FR-42 |
| Related User Story | US-28 |
| Related Use Case | UC-25 |
| Preconditions | An authorised hospital administrator account is available. |
| Test Steps | 1. Log in as an authorised administrator. 2. Open facility management. 3. Create or update a sample facility, department, or service. 4. Save the changes. 5. Review the updated information. |
| Expected Result | The system validates and saves the authorised changes to facility, department, or service information. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-37 – Manage Staff Accounts

| Field | Details |
|---|---|
| Test Case ID | TC-37 |
| Test Case Name | Manage Staff Accounts |
| Related Requirements | FR-43 |
| Related User Story | US-30 |
| Related Use Case | UC-27 |
| Preconditions | An authorised hospital administrator account is available. |
| Test Steps | 1. Log in as an authorised administrator. 2. Open staff account management. 3. Create or update a synthetic staff account. 4. Save the changes. 5. Review the account information. |
| Expected Result | The system validates and saves the permitted staff account operation. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-38 – View Operational Analytics and Reports

| Field | Details |
|---|---|
| Test Case ID | TC-38 |
| Test Case Name | View Operational Analytics and Reports |
| Related Requirements | FR-44, FR-45, FR-46 |
| Related User Story | US-31 |
| Related Use Case | UC-28 |
| Preconditions | An authorised administrator account and sample appointment and queue records are available. |
| Test Steps | 1. Log in as an authorised administrator. 2. Open analytics and reports. 3. Review queue-related analytics. 4. Review appointment-related summaries. 5. Review the available operational reports. |
| Expected Result | The system displays the available operational analytics and reports based on the sample records. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

---

# 8. Non-Functional Test Cases

## 8.1 Usability and Interface Testing

### TC-39 – Consistent User Interface

| Field | Details |
|---|---|
| Test Case ID | TC-39 |
| Test Case Name | Consistent User Interface |
| Related Requirement | NFR-01 |
| Test Type | Usability Testing |
| Preconditions | The implemented patient application and dashboards are available. |
| Test Steps | 1. Open the main application screens. 2. Review typography, spacing, buttons, colours, and layouts. 3. Compare common interface elements across related screens. |
| Expected Result | The system provides a clear and consistent interface across the relevant screens. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-40 – Role-Based Navigation and Labels

| Field | Details |
|---|---|
| Test Case ID | TC-40 |
| Test Case Name | Role-Based Navigation and Labels |
| Related Requirement | NFR-02 |
| Test Type | Usability Testing |
| Preconditions | Patient and staff interfaces are available. |
| Test Steps | 1. Log in as a patient. 2. Review available navigation options. 3. Log in as a staff member. 4. Review staff navigation options. |
| Expected Result | Navigation options and labels are appropriate for the user's role and provide access to relevant functionality. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-41 – Meaningful Validation Messages

| Field | Details |
|---|---|
| Test Case ID | TC-41 |
| Test Case Name | Meaningful Validation Messages |
| Related Requirement | NFR-03 |
| Test Type | Usability and Functional Testing |
| Preconditions | Forms containing required fields are available. |
| Test Steps | 1. Open a registration or appointment form. 2. Submit incomplete information. 3. Submit invalid information. 4. Review the displayed messages. |
| Expected Result | The system displays clear and meaningful messages that help users identify and correct input errors. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

---

## 8.2 Performance Testing

### TC-42 – Normal Interaction Response Time

| Field | Details |
|---|---|
| Test Case ID | TC-42 |
| Test Case Name | Normal Interaction Response Time |
| Related Requirement | NFR-04 |
| Test Type | Performance Testing |
| Preconditions | The application and backend are running in the defined test environment. |
| Test Steps | 1. Perform selected normal user interactions. 2. Record response times. 3. Repeat under consistent test conditions. 4. Compare results with the performance target defined for the prototype. |
| Expected Result | Normal interactions meet the documented prototype response-time target under the defined test conditions. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-43 – Appointment and Queue Information Retrieval

| Field | Details |
|---|---|
| Test Case ID | TC-43 |
| Test Case Name | Appointment and Queue Information Retrieval |
| Related Requirement | NFR-05 |
| Test Type | Performance Testing |
| Preconditions | Synthetic appointment and queue records are available in the database. |
| Test Steps | 1. Retrieve appointment information. 2. Record retrieval time. 3. Retrieve queue information. 4. Record retrieval time. 5. Compare the results with the defined prototype targets. |
| Expected Result | Appointment and queue information is retrieved and displayed within the documented prototype performance targets. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

---

## 8.3 Reliability and Error Handling Testing

### TC-44 – Preserve Valid Records During Error Handling

| Field | Details |
|---|---|
| Test Case ID | TC-44 |
| Test Case Name | Preserve Valid Records During Error Handling |
| Related Requirement | NFR-06 |
| Test Type | Reliability Testing |
| Preconditions | Valid synthetic records have been saved. |
| Test Steps | 1. Create and save valid test records. 2. Perform a controlled operation that produces an application or service error. 3. Recover the application. 4. Check the previously saved records. |
| Expected Result | The system handles the error appropriately and does not intentionally lose previously saved valid records. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-45 – Backend, Notification, and Prediction Service Failure Handling

| Field | Details |
|---|---|
| Test Case ID | TC-45 |
| Test Case Name | Backend, Notification, and Prediction Service Failure Handling |
| Related Requirement | NFR-07 |
| Test Type | Integration and Error-Handling Testing |
| Preconditions | The relevant services are configured and controlled failure scenarios can be simulated. |
| Test Steps | 1. Simulate a backend communication failure. 2. Observe the application response. 3. Simulate notification service unavailability. 4. Simulate prediction service unavailability. 5. Review the resulting error handling. |
| Expected Result | The system handles service failures appropriately, displays meaningful messages where applicable, and avoids presenting failed operations as successful. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

---

## 8.4 Compatibility and Responsive Interface Testing

### TC-46 – Android and iOS Compatibility

| Field | Details |
|---|---|
| Test Case ID | TC-46 |
| Test Case Name | Android and iOS Compatibility |
| Related Requirement | NFR-08 |
| Test Type | Compatibility Testing |
| Preconditions | A test build and available supported Android/iOS devices or simulators are available. |
| Test Steps | 1. Run the application in the selected Android environment. 2. Review major screens and interactions. 3. Run the application in the selected iOS environment where available. 4. Review major screens and interactions. |
| Expected Result | The application operates correctly in the selected supported environments that are available for testing. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-47 – Web Browser Compatibility

| Field | Details |
|---|---|
| Test Case ID | TC-47 |
| Test Case Name | Web Browser Compatibility |
| Related Requirement | NFR-09 |
| Test Type | Compatibility Testing |
| Preconditions | The staff and administrator dashboards are accessible. |
| Test Steps | 1. Open the dashboard in the first selected modern browser. 2. Review the interface and major functionality. 3. Repeat in other selected browsers. |
| Expected Result | The dashboards operate correctly in the selected supported modern browsers. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-48 – Responsive Interface Layout

| Field | Details |
|---|---|
| Test Case ID | TC-48 |
| Test Case Name | Responsive Interface Layout |
| Related Requirement | NFR-10 |
| Test Type | Responsive UI Testing |
| Preconditions | The application and web dashboards are available. |
| Test Steps | 1. Open the interfaces at different supported screen sizes. 2. Review navigation, content, forms, and dashboard sections. 3. Identify overlapping or inaccessible elements. |
| Expected Result | The interfaces adjust appropriately to the supported screen sizes without significant layout problems or inaccessible controls. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

---

## 8.5 Accessibility and Readability Testing

### TC-49 – Text Readability and Visual Hierarchy

| Field | Details |
|---|---|
| Test Case ID | TC-49 |
| Test Case Name | Text Readability and Visual Hierarchy |
| Related Requirement | NFR-11 |
| Test Type | Usability and Accessibility Inspection |
| Preconditions | Main application screens are available. |
| Test Steps | 1. Review headings and body text. 2. Inspect text sizes and spacing. 3. Review the visual hierarchy of important information. 4. Check readability on selected screen sizes. |
| Expected Result | Text is readable and information is presented using a clear visual hierarchy. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-50 – Do Not Rely on Colour Alone

| Field | Details |
|---|---|
| Test Case ID | TC-50 |
| Test Case Name | Do Not Rely on Colour Alone |
| Related Requirement | NFR-12 |
| Test Type | Accessibility Inspection |
| Preconditions | Screens containing status indicators, alerts, and queue information are available. |
| Test Steps | 1. Review the status indicators. 2. Inspect alerts and queue ticket statuses. 3. Check whether labels, text, icons, or other indicators communicate the information in addition to colour. |
| Expected Result | Important information is not communicated through colour alone. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

---

## 8.6 Security Testing

### TC-51 – Authentication and Authorisation Protection

| Field | Details |
|---|---|
| Test Case ID | TC-51 |
| Test Case Name | Authentication and Authorisation Protection |
| Related Requirement | NFR-13 |
| Test Type | Security Testing |
| Preconditions | The application and protected backend functions are available. |
| Test Steps | 1. Attempt to access protected functionality without authentication. 2. Attempt to access protected functionality using an invalid or expired session. 3. Log in using an authorised account. 4. Review access behaviour. |
| Expected Result | Protected functionality is accessible only through valid authenticated sessions with appropriate permissions. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

### TC-52 – Patient Data Access Restriction

| Field | Details |
|---|---|
| Test Case ID | TC-52 |
| Test Case Name | Patient Data Access Restriction |
| Related Requirement | NFR-14 |
| Test Type | Security and Access-Control Testing |
| Preconditions | At least two synthetic patient accounts with separate appointment and queue records are available. |
| Test Steps | 1. Log in using the first patient account. 2. View that patient's appointment and queue information. 3. Attempt to access the second patient's records through an unauthorised request or navigation path. |
| Expected Result | The system permits access only to the authenticated patient's own authorised information and prevents access to another patient's protected records. |
| Actual Result | To be recorded during testing. |
| Status | Not Executed |

---

## 8.7 Maintainability and Scalability Review

### TC-53 – Modular and Maintainable Structure

| Field | Details |
|---|---|
| Test Case ID | TC-53 |
| Test Case Name | Modular and Maintainable Structure |
| Related Requirement | NFR-15 |
| Test Type | Code and Architecture Review |
| Preconditions | Relevant source code and technical documentation are available. |
| Test Steps | 1. Review the project folder structure. 2. Inspect the separation of application components. 3. Review code organisation and naming conventions. 4. Identify unnecessary duplication and tightly coupled components. |
| Expected Result | The implementation follows a reasonably modular and maintainable structure suitable for the project scope. |
| Actual Result | To be recorded during review. |
| Status | Not Executed |

### TC-54 – Architecture Support for Future Growth

| Field | Details |
|---|---|
| Test Case ID | TC-54 |
| Test Case Name | Architecture Support for Future Growth |
| Related Requirement | NFR-16 |
| Test Type | Architecture and Scalability Review |
| Preconditions | The system architecture and relevant technical documentation are available. |
| Test Steps | 1. Review the database design. 2. Review the application architecture. 3. Examine how facilities, departments, users, and queue records are organised. 4. Identify whether additional records and facilities could be supported without a complete redesign. |
| Expected Result | The architecture is reasonably structured to support the planned future expansion of facilities, departments, users, and queue records. |
| Actual Result | To be recorded during review. |
| Status | Not Executed |

---

## 9. Test Case Summary

The following table summarises the planned test cases.

| Testing Category | Test Case Range | Number of Test Cases |
|---|---|---:|
| Authentication and Profile | TC-01 to TC-07 | 7 |
| Facility and Appointment | TC-08 to TC-14 | 7 |
| Staff Appointment and Queue | TC-15 to TC-23 | 9 |
| Waiting-Time Estimation | TC-24 to TC-28 | 5 |
| Notifications and Feedback | TC-29 to TC-32 | 4 |
| Staff Dashboard and Administration | TC-33 to TC-38 | 6 |
| Usability and Interface | TC-39 to TC-41 | 3 |
| Performance | TC-42 to TC-43 | 2 |
| Reliability and Error Handling | TC-44 to TC-45 | 2 |
| Compatibility and Responsive Layout | TC-46 to TC-48 | 3 |
| Accessibility | TC-49 to TC-50 | 2 |
| Security | TC-51 to TC-52 | 2 |
| Maintainability and Architecture | TC-53 to TC-54 | 2 |
| **Total** | **TC-01 to TC-54** | **54** |

### 9.1 Test Execution Summary

| Status | Number of Test Cases |
|---|---:|
| Not Executed | 54 |
| Passed | 0 |
| Failed | 0 |
| Blocked | 0 |
| Not Applicable | 0 |
| **Total** | **54** |

**Note:** This is the initial planned testing status. The counts must be updated after actual test execution.

---

## 10. Defect Management

Defects identified during testing will be recorded and tracked until resolution.

### 10.1 Defect Information

Each defect record should include:

- Defect ID.
- Defect title.
- Related test case ID.
- Description of the issue.
- Steps to reproduce.
- Expected result.
- Actual result.
- Severity.
- Priority.
- Current status.
- Resolution details.

### 10.2 Defect Severity

| Severity | Description |
|---|---|
| Critical | A major system failure or serious security issue that prevents essential functionality. |
| High | An important feature is unavailable or behaves incorrectly. |
| Medium | A feature has a problem but other major functionality remains usable. |
| Low | A minor interface, wording, or non-critical behaviour issue. |

### 10.3 Defect Status

| Status | Description |
|---|---|
| Open | The defect has been identified and recorded. |
| In Progress | Work to resolve the defect has started. |
| Fixed | A correction has been implemented. |
| Retest | The corrected functionality is being tested again. |
| Closed | The defect has been verified as resolved. |

---

## 11. User Acceptance and Simulated Evaluation

### 11.1 Evaluation Approach

The project will use simulated evaluation scenarios based on the documented user roles and workflows.

The evaluation may include:

- Patient registration and login scenarios.
- Appointment request scenarios.
- Patient check-in and queue monitoring scenarios.
- Staff queue management scenarios.
- Administrator management scenarios.

### 11.2 Limitations

Because this is an individual academic project and access to actual healthcare facilities and stakeholders is unavailable:

- No real hospital user acceptance testing is claimed.
- No real patient usability study is claimed.
- No actual hospital workflow approval is claimed.
- Synthetic accounts and sample records will be used.
- Evaluation findings will be described as simulated or developer-performed testing.

If consenting external participants become available later, any additional evaluation will be documented separately and conducted with appropriate permission and safeguards.

---

## 12. Entry and Exit Criteria

### 12.1 Entry Criteria

Testing can begin when:

1. The relevant feature has been implemented.
2. The required test environment is available.
3. The necessary synthetic test data has been prepared.
4. Required user accounts have been configured.
5. The expected results have been defined.
6. Relevant dependencies are available.

### 12.2 Exit Criteria

A testing activity may be considered complete when:

1. Its planned test cases have been executed or formally marked as not applicable.
2. Actual results have been recorded.
3. Identified defects have been documented.
4. Critical issues have been addressed or clearly reported.
5. Relevant failed tests have been retested after correction.
6. Testing limitations have been documented.
7. The results have been summarised.

A feature must not be described as successfully tested merely because its test case has been documented.

---

## 13. Testing Risks and Mitigation

| Risk | Potential Impact | Mitigation |
|---|---|---|
| Limited access to real healthcare data | Prediction evaluation may not reflect actual hospital conditions. | Use clearly labelled synthetic datasets and report limitations. |
| Limited device availability | Some compatibility tests may not be possible. | Use available devices and emulators and document coverage. |
| Backend or service unavailability | Integration testing may be delayed. | Prepare controlled test configurations and document dependencies. |
| Prediction errors | Waiting-time estimates may be inaccurate. | Compare against baseline approaches and evaluate using appropriate metrics. |
| Limited testing time | Some tests may remain incomplete. | Prioritise essential functional and security tests. |
| Requirements changes | Existing test cases may become outdated. | Maintain the RTM and review affected test cases after changes. |
| Notification service limitations | Real notification delivery may not be available in every environment. | Use an available test configuration and document any simulation. |

---

## 14. Test Deliverables

The planned testing deliverables include:

1. Test Plan and Test Cases document.
2. Test execution records.
3. Test results summary.
4. Defect records.
5. Retest results.
6. Prediction evaluation results.
7. Screenshots or other appropriate testing evidence.
8. Final testing summary.

These deliverables will be prepared as the relevant implementation and testing activities are completed.

---

## 15. Assumptions and Limitations

The following assumptions and limitations apply:

- The test plan is based on the current project scope and documented requirements.
- All planned test cases will initially remain Not Executed.
- Synthetic data will be used for functional and prediction testing.
- The availability of real devices and external services may affect testing coverage.
- Actual test outcomes will depend on the implemented system.
- Performance targets will be defined according to the prototype environment.
- Prediction evaluation will use experimental data and will not establish real hospital accuracy.
- Production deployment and real-world healthcare validation are outside the current project scope.
- The test plan may be updated when requirements or technical implementation decisions change.

---

## 16. Conclusion

This document establishes the planned testing approach for the QueueWise system.

It identifies the functional and non-functional testing activities required to evaluate the patient mobile application, staff dashboard, administrator dashboard, backend services, notification functionality, and waiting-time prediction component.

The 54 planned test cases provide a foundation for systematic verification and validation as the project progresses from requirements analysis into design, development, and testing.

All test cases will be updated with actual results only after the corresponding tests have been performed.

---

**End of Document**

| Field | Details |
|---|---|
| Document ID | QW-TEST-001 |
| Document Version | 1.0 |
| Document Status | Draft |
