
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
| Document Status | Initial Draft |
| Date Prepared | 03 December 2026 |

---

## 1. Introduction

### 1.1 Purpose

The purpose of this document is to define the testing strategy, test scope, test scenarios, test cases, and expected results for the QueueWise system.

It provides a structured approach to verifying that the implemented functionality satisfies the documented functional and non-functional requirements.

This document will support software testing throughout the development lifecycle.

### 1.2 Testing Objectives

The main objectives of QueueWise testing are to:

1. Verify that implemented features behave according to their requirements.
2. Identify functional defects and unexpected behaviour.
3. Verify that users can complete their intended activities.
4. Check role-based access and system security controls.
5. Verify appointment and queue management operations.
6. Evaluate the waiting-time prediction component using synthetic data.
7. Check application usability and responsiveness.
8. Maintain traceability between requirements and test cases.

### 1.3 Testing Approach

QueueWise will use an Agile-inspired iterative testing approach.

Testing will be performed progressively as individual features are implemented.

The planned approach includes:

- Testing individual functions and components.
- Testing interactions between connected modules.
- Testing complete user workflows.
- Evaluating interface usability and responsiveness.
- Testing error handling and validation.
- Evaluating the prediction component using synthetic datasets.
- Performing simulated user acceptance testing.

All testing will be conducted as part of an individual portfolio project. No real hospital deployment or external stakeholder acceptance is claimed.

---

## 2. Test Scope

### 2.1 In-Scope Testing

The following areas are included in the initial testing scope.

| Area | Testing Coverage |
|---|---|
| User Authentication | Registration, login, logout, and authentication validation. |
| User Profile | Viewing and updating permitted profile information. |
| Appointment Management | Service browsing, slot availability, booking, viewing, and cancellation. |
| Patient Check-In | Appointment verification and arrival recording. |
| Queue Management | Queue entry creation, queue position, and status updates. |
| Waiting-Time Prediction | Prediction input validation, estimate generation, and model evaluation. |
| Notifications | Appointment confirmations, reminders, and queue updates. |
| Staff Dashboard | Dashboard access and operational information. |
| Administration | Healthcare service and user account management. |
| Analytics | Appointment and queue summaries and reports. |
| Security | Authentication, authorisation, and access restrictions. |
| Usability | Interface consistency, navigation, and responsiveness. |

### 2.2 Out-of-Scope Testing

The following activities are excluded from the initial project testing scope:

- Testing against real hospital systems.
- Testing using actual patient medical records.
- Clinical validation of medical processes.
- Testing with real hospital staff or patients.
- Integration with production hospital management systems.
- Real-world operational performance validation.
- Formal regulatory or healthcare certification testing.

---

## 3. Testing Types

### 3.1 Functional Testing

Functional testing verifies whether the system features operate according to the documented functional requirements.

Examples:

- Registering a new patient account.
- Logging into the application.
- Booking an appointment.
- Checking in a patient.
- Creating a queue entry.
- Updating queue status.
- Generating a waiting-time estimate.

### 3.2 Integration Testing

Integration testing verifies whether connected components communicate and exchange information correctly.

Examples:

- Mobile application and backend communication.
- Backend and database interaction.
- Appointment management and queue management.
- Queue management and prediction component.
- Backend and notification service.

### 3.3 System Testing

System testing evaluates the complete QueueWise system against its documented requirements.

It includes testing complete workflows across the patient application and staff dashboard.

### 3.4 Usability Testing

Usability testing evaluates whether users can understand and navigate the application interfaces.

Areas include:

- Navigation clarity.
- Form usability.
- Information readability.
- Consistency of interface elements.
- Error message clarity.
- Responsive layout behaviour.

### 3.5 Security Testing

Security testing evaluates important security controls.

Examples:

- Authentication validation.
- Role-based access restrictions.
- Protection of restricted pages.
- Input validation.
- Secure handling of account information.
- Prevention of unauthorised operations.

### 3.6 Performance Testing

Performance testing evaluates the responsiveness of selected application operations under defined test conditions.

Examples:

- Loading dashboard information.
- Retrieving appointment records.
- Loading queue information.
- Generating waiting-time estimates.

Any performance results will be reported with the test environment and conditions.

### 3.7 Prediction Model Testing

The waiting-time prediction component will be evaluated using synthetic queue datasets.

Evaluation activities include:

- Checking prediction input validity.
- Testing the prediction process.
- Comparing predicted and synthetic target waiting times.
- Calculating suitable evaluation metrics.
- Identifying prediction errors and limitations.

Possible evaluation metrics include:

| Metric | Purpose |
|---|---|
| MAE | Measures the average absolute difference between predicted and actual synthetic target values. |
| RMSE | Measures prediction error while giving greater weight to larger errors. |
| R² | Indicates how much variation in the target values is explained by the model, when appropriate for the dataset. |

The evaluation results will not be presented as evidence of real hospital prediction accuracy.

### 3.8 Regression Testing

Regression testing checks whether previously working features continue to function correctly after code changes or new features are introduced.

---

## 4. Test Environment

The following environment is proposed for QueueWise testing.

| Component | Proposed Environment |
|---|---|
| Operating System | Windows |
| Code Editor | Visual Studio Code |
| Mobile Development | React Native with Expo |
| Web Development | React with TypeScript |
| Backend | Supabase |
| Database | PostgreSQL |
| Prediction Component | Python |
| Prediction API | FastAPI |
| Testing Data | Synthetic and simulated data |
| Version Control | Git and GitHub |
| Project Management | Jira |

The actual test environment and tool versions will be recorded as implementation progresses.

---

## 5. Test Data Management

### 5.1 Test Data Approach

QueueWise will use synthetic data created specifically for development and testing.

Synthetic data will represent hypothetical patients, appointments, healthcare services, and queue entries.

No real patient records or confidential hospital information will be used.

### 5.2 Example Test Data

| Test Data ID | Data Description | Example |
|---|---|---|
| TD-01 | Valid patient account | patient01@example.com |
| TD-02 | Invalid email address | patient01example.com |
| TD-03 | Valid healthcare service | General Consultation |
| TD-04 | Appointment date | 2027-01-15 |
| TD-05 | Appointment time | 09:30 AM |
| TD-06 | Queue reference | QW-1001 |
| TD-07 | Queue status | Waiting |
| TD-08 | Number of patients ahead | 5 |
| TD-09 | Active service counters | 2 |
| TD-10 | Average service duration | 10 minutes |

These values are illustrative test data, not actual hospital records.

### 5.3 Test Data Considerations

- Test data should be clearly identified as synthetic.
- Invalid inputs should be included to test validation.
- Duplicate records should be considered.
- Different queue states should be represented.
- Test data should not contain real patient information.

---

## 6. Test Case Structure

Each test case will include the following information:

| Field | Description |
|---|---|
| Test Case ID | Unique test case identifier. |
| Test Scenario | Feature or functionality being tested. |
| Preconditions | Conditions required before testing. |
| Test Steps | Actions performed during testing. |
| Test Data | Data used during execution. |
| Expected Result | Expected system behaviour. |
| Actual Result | Observed behaviour during execution. |
| Status | Current execution status. |

### 6.1 Test Execution Status

| Status | Meaning |
|---|---|
| Not Executed | The test has not yet been performed. |
| Pass | The actual result matches the expected result. |
| Fail | The actual result does not match the expected result. |
| Blocked | The test cannot be performed because of an unresolved dependency or issue. |
| Not Applicable | The test is not applicable to the current implementation or test scope. |

All test cases in this initial document are planned test cases. Their actual results and execution statuses will be updated after implementation and testing.

---

## 7. Detailed Test Cases

### 7.1 User Authentication Testing

#### TC-01: Successful Patient Registration

| Field | Details |
|---|---|
| Test Case ID | TC-01 |
| Test Scenario | Verify patient registration with valid information. |
| Related Requirement | FR-01 |
| Preconditions | Registration functionality is available. |
| Test Data | Valid name, email, and required registration details. |

**Test Steps**

1. Open the QueueWise application.
2. Select the registration option.
3. Enter valid registration information.
4. Submit the registration form.

**Expected Result**

The system should validate the information, create the patient account, and display a registration confirmation.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-02: Registration with Invalid Email

| Field | Details |
|---|---|
| Test Case ID | TC-02 |
| Test Scenario | Verify registration validation for an invalid email address. |
| Related Requirement | FR-01 |
| Preconditions | Registration functionality is available. |
| Test Data | patient01example.com |

**Test Steps**

1. Open the registration form.
2. Enter the required information.
3. Enter an invalid email address.
4. Submit the form.

**Expected Result**

The system should reject the invalid email address and display an appropriate validation message.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-03: Successful User Login

| Field | Details |
|---|---|
| Test Case ID | TC-03 |
| Test Scenario | Verify login using valid credentials. |
| Related Requirement | FR-02, FR-03 |
| Preconditions | A valid user account exists. |
| Test Data | Valid test account credentials. |

**Test Steps**

1. Open the login screen.
2. Enter valid credentials.
3. Submit the login form.

**Expected Result**

The system should authenticate the user and display the appropriate interface based on the user's role.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-04: Login with Incorrect Credentials

| Field | Details |
|---|---|
| Test Case ID | TC-04 |
| Test Scenario | Verify login validation for incorrect credentials. |
| Related Requirement | FR-02, FR-03 |
| Preconditions | Login functionality is available. |
| Test Data | Incorrect password. |

**Test Steps**

1. Open the login screen.
2. Enter a registered email address.
3. Enter an incorrect password.
4. Submit the login form.

**Expected Result**

The system should reject the login attempt and display an appropriate error message.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-05: User Logout

| Field | Details |
|---|---|
| Test Case ID | TC-05 |
| Test Scenario | Verify user logout functionality. |
| Related Requirement | FR-04 |
| Preconditions | The user is logged in. |
| Test Data | Valid authenticated session. |

**Test Steps**

1. Log in to QueueWise.
2. Open the user menu.
3. Select the logout option.
4. Attempt to access a protected page.

**Expected Result**

The system should end the authenticated session and require the user to log in again before accessing protected pages.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-06: Role-Based Access Control

| Field | Details |
|---|---|
| Test Case ID | TC-06 |
| Test Scenario | Verify access restrictions based on user roles. |
| Related Requirement | FR-05 |
| Preconditions | Different test user roles are configured. |
| Test Data | Patient account and staff account. |

**Test Steps**

1. Log in using a patient account.
2. Attempt to access a restricted staff management page.
3. Log out.
4. Log in using an authorised staff account.
5. Access the permitted staff management page.

**Expected Result**

The patient should be denied access to restricted staff functions, while authorised staff should be able to access permitted functions.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

---

### 7.2 Appointment Management Testing

#### TC-07: View Healthcare Services

| Field | Details |
|---|---|
| Test Case ID | TC-07 |
| Test Scenario | Verify healthcare service listing. |
| Related Requirement | FR-07 |
| Preconditions | Healthcare services are available in the system. |
| Test Data | General Consultation and other sample services. |

**Test Steps**

1. Log in as a patient.
2. Open the healthcare services section.
3. Review the displayed services.

**Expected Result**

The system should display available healthcare services and relevant information.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-08: View Available Appointment Slots

| Field | Details |
|---|---|
| Test Case ID | TC-08 |
| Test Scenario | Verify available appointment slot display. |
| Related Requirement | FR-08 |
| Preconditions | A healthcare service and appointment schedule exist. |
| Test Data | Available and unavailable sample slots. |

**Test Steps**

1. Open the appointment section.
2. Select a healthcare service.
3. View available dates and time slots.

**Expected Result**

The system should display available slots and prevent selection of unavailable slots.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-09: Successful Appointment Booking

| Field | Details |
|---|---|
| Test Case ID | TC-09 |
| Test Scenario | Verify appointment booking using an available slot. |
| Related Requirement | FR-09, FR-10 |
| Preconditions | The patient is logged in and an appointment slot is available. |
| Test Data | General Consultation, 2027-01-15, 09:30 AM. |

**Test Steps**

1. Open the appointment booking section.
2. Select a healthcare service.
3. Select the available date and time.
4. Review the appointment details.
5. Confirm the booking.

**Expected Result**

The system should create the appointment, generate a unique appointment reference, and display confirmation.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-10: Prevent Duplicate Appointment Slot Booking

| Field | Details |
|---|---|
| Test Case ID | TC-10 |
| Test Scenario | Verify that an unavailable appointment slot cannot be booked again. |
| Related Requirement | FR-08, FR-09 |
| Preconditions | The selected slot has already been booked or reserved. |
| Test Data | Previously booked appointment slot. |

**Test Steps**

1. Open the appointment booking section.
2. Select a slot that is no longer available.
3. Attempt to confirm the booking.

**Expected Result**

The system should prevent the duplicate booking and request another available slot.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-11: View Patient Appointments

| Field | Details |
|---|---|
| Test Case ID | TC-11 |
| Test Scenario | Verify patient appointment history display. |
| Related Requirement | FR-11, FR-12 |
| Preconditions | The patient has appointment records. |
| Test Data | Existing synthetic appointment records. |

**Test Steps**

1. Log in as a patient.
2. Open the appointments section.
3. Review the displayed appointment information.

**Expected Result**

The system should display appointments associated with the logged-in patient.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-12: Cancel Eligible Appointment

| Field | Details |
|---|---|
| Test Case ID | TC-12 |
| Test Scenario | Verify cancellation of an eligible appointment. |
| Related Requirement | FR-13 |
| Preconditions | The patient has an eligible appointment. |
| Test Data | Existing synthetic appointment. |

**Test Steps**

1. Log in as a patient.
2. Open the appointments section.
3. Select an eligible appointment.
4. Select the cancellation option.
5. Confirm cancellation.

**Expected Result**

The system should update the appointment status to cancelled and display confirmation.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

---

### 7.3 Patient Check-In and Queue Management Testing

#### TC-13: Successful Patient Check-In

| Field | Details |
|---|---|
| Test Case ID | TC-13 |
| Test Scenario | Verify patient check-in for an eligible appointment. |
| Related Requirement | FR-15, FR-16 |
| Preconditions | An eligible appointment exists and the receptionist is logged in. |
| Test Data | Synthetic appointment reference. |

**Test Steps**

1. Log in as a receptionist.
2. Open the patient check-in section.
3. Search for the appointment.
4. Verify the appointment details.
5. Confirm patient arrival.

**Expected Result**

The system should record the patient's arrival and display check-in confirmation.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-14: Prevent Duplicate Check-In

| Field | Details |
|---|---|
| Test Case ID | TC-14 |
| Test Scenario | Verify that duplicate active check-ins are prevented. |
| Related Requirement | FR-15, FR-16 |
| Preconditions | The appointment has already been checked in. |
| Test Data | Previously checked-in appointment. |

**Test Steps**

1. Open the check-in section.
2. Search for the previously checked-in appointment.
3. Attempt another check-in.

**Expected Result**

The system should prevent duplicate active check-in and display an appropriate message.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-15: Queue Entry Creation

| Field | Details |
|---|---|
| Test Case ID | TC-15 |
| Test Scenario | Verify queue entry creation after successful check-in. |
| Related Requirement | FR-16, FR-17 |
| Preconditions | A valid patient check-in exists. |
| Test Data | Synthetic checked-in appointment. |

**Test Steps**

1. Complete patient check-in.
2. Request queue entry creation.
3. Review the generated queue information.

**Expected Result**

The system should create a unique queue entry with an appropriate initial status.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-16: View Patient Queue Position

| Field | Details |
|---|---|
| Test Case ID | TC-16 |
| Test Scenario | Verify patient queue position display. |
| Related Requirement | FR-18, FR-22 |
| Preconditions | The patient has an active queue entry. |
| Test Data | Queue reference QW-1001. |

**Test Steps**

1. Log in as the patient.
2. Open queue tracking.
3. Review the displayed queue reference, position, and status.

**Expected Result**

The system should display the patient's current queue information.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-17: View Active Queue

| Field | Details |
|---|---|
| Test Case ID | TC-17 |
| Test Scenario | Verify active queue display for authorised staff. |
| Related Requirement | FR-19 |
| Preconditions | Active queue entries exist. |
| Test Data | Multiple synthetic queue entries. |

**Test Steps**

1. Log in as a receptionist.
2. Open queue management.
3. Review the active queue entries.

**Expected Result**

The system should display relevant active queue entries and their statuses.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-18: Update Queue Status

| Field | Details |
|---|---|
| Test Case ID | TC-18 |
| Test Scenario | Verify queue status update. |
| Related Requirement | FR-20, FR-21, FR-23 |
| Preconditions | An eligible queue entry exists. |
| Test Data | Queue reference QW-1001, status Waiting. |

**Test Steps**

1. Log in as a receptionist.
2. Open the active queue.
3. Select a queue entry.
4. Choose a permitted next status.
5. Confirm the update.

**Expected Result**

The system should validate the requested transition and update the queue entry when the transition is permitted.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-19: Prevent Invalid Queue Status Transition

| Field | Details |
|---|---|
| Test Case ID | TC-19 |
| Test Scenario | Verify prevention of invalid queue status transitions. |
| Related Requirement | FR-21 |
| Preconditions | A queue entry exists with a status that does not permit the requested transition. |
| Test Data | Synthetic queue entry with an invalid requested transition. |

**Test Steps**

1. Log in as a receptionist.
2. Open queue management.
3. Select a queue entry.
4. Request an invalid status transition.

**Expected Result**

The system should reject the invalid transition and retain the previous valid status.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

---

### 7.4 Waiting-Time Prediction Testing

#### TC-20: Generate Waiting-Time Estimate

| Field | Details |
|---|---|
| Test Case ID | TC-20 |
| Test Scenario | Verify waiting-time estimate generation. |
| Related Requirement | FR-24, FR-25, FR-26 |
| Preconditions | The prediction component is available and valid synthetic inputs exist. |
| Test Data | Patients ahead: 5; active counters: 2; average service duration: 10 minutes. |

**Test Steps**

1. Prepare valid synthetic queue information.
2. Submit the prediction request.
3. Allow the prediction component to process the inputs.
4. Review the generated result.

**Expected Result**

The prediction component should return a valid non-negative waiting-time estimate.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-21: Handle Missing Prediction Inputs

| Field | Details |
|---|---|
| Test Case ID | TC-21 |
| Test Scenario | Verify prediction input validation. |
| Related Requirement | FR-25, FR-26 |
| Preconditions | The prediction component is available. |
| Test Data | Missing patients-ahead or service-duration value. |

**Test Steps**

1. Prepare a prediction request with missing required input.
2. Submit the request.
3. Review the system response.

**Expected Result**

The system should reject or appropriately handle incomplete input without generating an unsupported estimate.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-22: Display Waiting-Time Estimate

| Field | Details |
|---|---|
| Test Case ID | TC-22 |
| Test Scenario | Verify display of waiting-time estimate to a patient. |
| Related Requirement | FR-27, FR-30 |
| Preconditions | A valid estimate exists for the patient's active queue entry. |
| Test Data | Synthetic waiting-time estimate. |

**Test Steps**

1. Log in as a patient.
2. Open queue tracking.
3. Review the waiting-time information.

**Expected Result**

The system should display the available estimate and identify it as an approximate value.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-23: Handle Prediction Service Unavailability

| Field | Details |
|---|---|
| Test Case ID | TC-23 |
| Test Scenario | Verify system behaviour when the prediction service is unavailable. |
| Related Requirement | FR-28, FR-29 |
| Preconditions | The prediction service is unavailable or simulated as unavailable. |
| Test Data | Active synthetic queue entry. |

**Test Steps**

1. Simulate prediction service unavailability.
2. Open queue tracking.
3. Request or refresh the waiting-time estimate.

**Expected Result**

The system should display an appropriate unavailable message and should not present an invalid prediction as a valid estimate.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

---

### 7.5 Notification Testing

#### TC-24: Appointment Confirmation Notification

| Field | Details |
|---|---|
| Test Case ID | TC-24 |
| Test Scenario | Verify appointment confirmation notification generation. |
| Related Requirement | FR-31 |
| Preconditions | Appointment booking is successful. |
| Test Data | Synthetic appointment details. |

**Test Steps**

1. Log in as a patient.
2. Book an available appointment.
3. Review the supported notification area or delivery result.

**Expected Result**

The system should generate appropriate appointment confirmation information.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-25: Queue Status Notification

| Field | Details |
|---|---|
| Test Case ID | TC-25 |
| Test Scenario | Verify queue-related notification generation. |
| Related Requirement | FR-32, FR-33 |
| Preconditions | An active queue entry exists and a supported status update occurs. |
| Test Data | Synthetic queue entry. |

**Test Steps**

1. Create a synthetic queue entry.
2. Update its status using an authorised account.
3. Review the notification result.

**Expected Result**

The system should generate the appropriate queue update notification where supported.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

---

### 7.6 Staff Dashboard and Administration Testing

#### TC-26: Access Staff Dashboard

| Field | Details |
|---|---|
| Test Case ID | TC-26 |
| Test Scenario | Verify authorised staff dashboard access. |
| Related Requirement | FR-35, FR-39 |
| Preconditions | An authorised staff account exists. |
| Test Data | Synthetic receptionist account. |

**Test Steps**

1. Open the staff dashboard.
2. Enter valid staff credentials.
3. Log in.
4. Review the displayed dashboard.

**Expected Result**

The system should allow access and display functions permitted for the staff role.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-27: View Dashboard Summaries

| Field | Details |
|---|---|
| Test Case ID | TC-27 |
| Test Scenario | Verify dashboard summary information. |
| Related Requirement | FR-36, FR-37, FR-38, FR-40 |
| Preconditions | Synthetic appointment and queue records exist. |
| Test Data | Sample appointment and queue records. |

**Test Steps**

1. Log in as an authorised staff member.
2. Open the dashboard.
3. Review appointment and queue summaries.
4. Compare displayed information with the synthetic test records.

**Expected Result**

The dashboard should display summary information consistent with the available test records.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-28: Manage Healthcare Services

| Field | Details |
|---|---|
| Test Case ID | TC-28 |
| Test Scenario | Verify authorised healthcare service management. |
| Related Requirement | FR-42 |
| Preconditions | An authorised administrator account exists. |
| Test Data | Synthetic healthcare service information. |

**Test Steps**

1. Log in as an administrator.
2. Open healthcare service management.
3. Add or update a sample service.
4. Save the changes.

**Expected Result**

The system should validate and save the permitted service changes.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-29: Manage User Accounts and Roles

| Field | Details |
|---|---|
| Test Case ID | TC-29 |
| Test Scenario | Verify authorised user and role management. |
| Related Requirement | FR-41, FR-43 |
| Preconditions | An authorised administrator account exists. |
| Test Data | Synthetic user account. |

**Test Steps**

1. Log in as an administrator.
2. Open user management.
3. Select a test user account.
4. Perform an authorised account or role update.
5. Save the changes.

**Expected Result**

The system should validate the operation and update permitted account or role information.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-30: View Analytics and Reports

| Field | Details |
|---|---|
| Test Case ID | TC-30 |
| Test Scenario | Verify analytics and report display. |
| Related Requirement | FR-44, FR-45, FR-46 |
| Preconditions | Sufficient synthetic appointment and queue records exist. |
| Test Data | Synthetic appointment and queue dataset. |

**Test Steps**

1. Log in as an administrator.
2. Open the analytics section.
3. Review available reports and summary statistics.
4. Compare selected values with the synthetic source records.

**Expected Result**

The system should display relevant analytics and reports based on the available records.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

---

### 7.7 Non-Functional Testing

#### TC-31: Responsive Interface Testing

| Field | Details |
|---|---|
| Test Case ID | TC-31 |
| Test Scenario | Verify interface behaviour across supported screen sizes. |
| Related Requirement | NFR-08, NFR-11, NFR-12 |
| Preconditions | The relevant interfaces are implemented. |
| Test Data | Supported mobile and desktop viewport sizes. |

**Test Steps**

1. Open the application using a supported mobile viewport.
2. Review layout, navigation, and content.
3. Open the staff dashboard using a desktop viewport.
4. Review layout and usability.
5. Check for overlapping, clipped, or inaccessible elements.

**Expected Result**

The interfaces should remain usable and display content appropriately across supported screen sizes.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

#### TC-32: Error Handling Testing

| Field | Details |
|---|---|
| Test Case ID | TC-32 |
| Test Scenario | Verify system handling of unexpected errors. |
| Related Requirement | NFR-13 |
| Preconditions | Relevant application features are implemented. |
| Test Data | Invalid input and simulated service failure conditions. |

**Test Steps**

1. Perform an operation using invalid input.
2. Simulate an unavailable service where appropriate.
3. Observe the system response.
4. Review whether the system displays an understandable message.

**Expected Result**

The system should handle errors gracefully, provide appropriate feedback, and avoid exposing unnecessary technical details.

**Actual Result:** To be recorded during testing.

**Status:** Not Executed

---

## 8. Test Summary and Execution Tracking

The following table will be maintained during the testing process.

| Test Category | Planned Test Cases | Execution Status |
|---|---:|---|
| Authentication | 6 | Not Started |
| Appointment Management | 6 | Not Started |
| Check-In and Queue Management | 7 | Not Started |
| Waiting-Time Prediction | 4 | Not Started |
| Notifications | 2 | Not Started |
| Dashboard and Administration | 5 | Not Started |
| Non-Functional Testing | 2 | Not Started |
| **Total** | **32** | **Not Started** |

The execution status will be updated when the corresponding test cases are performed.

---

## 9. Defect Management

Defects identified during testing will be recorded and prioritised.

### 9.1 Defect Severity

| Severity | Description |
|---|---|
| Critical | A major failure that prevents essential system operation or creates a serious security issue. |
| High | A significant feature failure that prevents an important user activity. |
| Medium | A feature issue with an available workaround or limited impact. |
| Low | A minor visual, usability, or non-critical issue. |

### 9.2 Defect Tracking Information

Each identified defect should include:

- Defect ID.
- Defect title.
- Related test case.
- Description.
- Steps to reproduce.
- Expected result.
- Actual result.
- Severity.
- Current status.
- Resolution details.

### 9.3 Defect Lifecycle

A defect may follow this lifecycle:

1. New
2. Assigned
3. In Progress
4. Fixed
5. Retested
6. Closed

If the issue remains unresolved after retesting, it may be reopened.

---

## 10. Simulated User Acceptance Testing

### 10.1 Purpose

Simulated User Acceptance Testing (UAT) will be used to evaluate whether the implemented QueueWise features support the intended user workflows.

As this is an individual portfolio project, UAT scenarios will be performed by the developer using hypothetical user roles and synthetic data.

These activities will not be presented as actual acceptance testing by hospital staff or patients.

### 10.2 Proposed UAT Scenarios

| UAT ID | User Role | Scenario | Expected Outcome |
|---|---|---|---|
| UAT-01 | Patient | Register and log in to QueueWise. | Patient can create an account and access permitted features. |
| UAT-02 | Patient | Browse services and book an appointment. | Appointment is successfully created and confirmation is displayed. |
| UAT-03 | Receptionist | Check in a patient with an eligible appointment. | Patient arrival is recorded. |
| UAT-04 | Receptionist | Create and update a queue entry. | Queue information and status are updated correctly. |
| UAT-05 | Patient | View queue position and waiting-time estimate. | Current queue information and available estimate are displayed. |
| UAT-06 | Administrator | Manage services and review analytics. | Permitted administrative operations are available. |

### 10.3 UAT Evaluation Criteria

Each simulated UAT scenario will be evaluated against:

- Completion of the intended user task.
- Correctness of displayed information.
- Compliance with relevant acceptance criteria.
- Appropriate system feedback.
- Handling of invalid or unavailable conditions.

The results will be documented after implementation.

---

## 11. Entry and Exit Criteria

### 11.1 Test Entry Criteria

Testing of a feature may begin when:

1. The feature has been implemented.
2. The relevant development environment is available.
3. Required test data is prepared.
4. Related requirements and acceptance criteria are available.
5. The feature can be accessed for testing.

### 11.2 Test Exit Criteria

Testing of a feature may be considered complete when:

1. Planned test cases have been executed.
2. Actual results have been recorded.
3. Critical and high-severity defects have been addressed or documented.
4. Failed test cases have been reviewed and retested where appropriate.
5. Relevant requirements have been checked for coverage.
6. Testing evidence has been recorded where practical.

---

## 12. Risks and Mitigation

| Risk ID | Testing Risk | Potential Impact | Mitigation |
|---|---|---|---|
| TR-01 | Limited access to real healthcare workflows | Some assumptions may not reflect actual operational practices. | Clearly document assumptions and use hypothetical scenarios. |
| TR-02 | Limited availability of realistic data | Prediction evaluation may not represent real hospital conditions. | Use varied synthetic datasets and explain their limitations. |
| TR-03 | Integration issues | Connected modules may not exchange information correctly. | Perform integration testing progressively. |
| TR-04 | Limited development time | Some test activities may be postponed. | Prioritise essential features and high-risk test cases. |
| TR-05 | External service limitations | Some notification or backend functions may not be available. | Use supported free-tier capabilities and simulated service responses where necessary. |
| TR-06 | Changes in requirements | Existing test cases may become outdated. | Maintain the RTM and update affected test cases. |

---

## 13. Test Deliverables

The following deliverables are planned for the QueueWise testing process:

| Deliverable | Description |
|---|---|
| Test Plan | Defines testing scope, strategy, environment, and approach. |
| Test Cases | Defines test steps, test data, and expected results. |
| Test Execution Records | Records actual results and execution status. |
| Defect Records | Documents identified software issues. |
| Prediction Evaluation Results | Records evaluation metrics for the synthetic prediction dataset. |
| UAT Records | Documents simulated user acceptance testing outcomes. |
| Test Summary Report | Summarises testing coverage, results, and outstanding issues. |

---

## 14. Assumptions and Limitations

- Testing will be performed as part of an individual portfolio project.
- Synthetic data will be used throughout development and testing.
- The test cases describe planned verification activities.
- Actual test results will only be recorded after execution.
- Simulated UAT does not represent acceptance by real healthcare stakeholders.
- Prediction evaluation will use synthetic data and will not establish real-world hospital accuracy.
- External integrations may be simulated if the required services are unavailable.
- Testing scope may be refined as development progresses.

---

## 15. Conclusion

This document establishes the initial testing strategy and test case structure for QueueWise.

It provides a systematic approach to verifying the system's functional behaviour, non-functional characteristics, and intended user workflows.

The test cases will be executed progressively during implementation, and actual results will be recorded to support software quality evaluation and project documentation.

---

**End of Document**

| Field | Details |
|---|---|
| Document ID | QW-TEST-001 |
| Document Version | 1.0 |
| Document Status | Initial Draft |
