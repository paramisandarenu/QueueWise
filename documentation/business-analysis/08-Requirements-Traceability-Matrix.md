
# QueueWise – Requirements Traceability Matrix (RTM)

## Document Information

| Field | Details |
|---|---|
| Project Name | QueueWise |
| Document Name | Requirements Traceability Matrix |
| Document ID | QW-BA-008 |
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

The purpose of this Requirements Traceability Matrix (RTM) is to establish and maintain relationships between the requirements and related project deliverables of QueueWise.

The matrix helps ensure that each identified requirement is considered during system design, implementation, and testing.

It also supports requirements coverage analysis, change management, and verification planning.

### 1.2 Scope

This RTM covers:

- Business objectives.
- Business requirements.
- Functional requirements.
- Non-functional requirements.
- User stories.
- Use cases.
- Planned test cases.

### 1.3 Traceability Objectives

The main objectives are:

1. Establish links between business needs and system requirements.
2. Connect functional requirements to user stories and use cases.
3. Identify test cases that will verify requirements.
4. Identify requirements that do not yet have corresponding tests.
5. Support change impact analysis.
6. Reduce the possibility of missing requirements during development and testing.

---

## 2. Traceability Approach

QueueWise uses forward and backward requirements traceability.

### 2.1 Forward Traceability

Forward traceability checks whether each requirement is connected to the relevant design, development, and testing activities.

Example:

Business Requirement → Functional Requirement → User Story → Use Case → Test Case

### 2.2 Backward Traceability

Backward traceability checks whether each implemented feature or planned test is supported by an identified requirement.

This helps prevent unnecessary functionality from being introduced without a defined project need.

### 2.3 Traceability Status

The following status values are used:

| Status | Description |
|---|---|
| Planned | The requirement has been identified and documented. |
| In Progress | The related design or implementation activity has started. |
| Implemented | The requirement has been implemented. |
| Tested | The requirement has been verified through testing. |
| Not Applicable | The requirement does not apply to the relevant activity. |

**Current status:** The requirements and traceability relationships are documented during the planning and requirements analysis stage. Implementation and testing statuses will be updated as the project progresses.

---

## 3. Business Objective to Business Requirement Traceability

The following matrix connects the business objectives from Document QW-BA-003 to the corresponding business requirements.

| Business Objective | Related Business Requirements |
|---|---|
| BO-01 – Provide a digital patient access channel | BR-01, BR-02 |
| BO-02 – Support appointment management | BR-03 |
| BO-03 – Support digital patient check-in and queue management | BR-04, BR-05 |
| BO-04 – Provide approximate waiting-time information | BR-06 |
| BO-05 – Improve patient communication | BR-07 |
| BO-06 – Support staff operational management | BR-08 |
| BO-07 – Support administrative management and operational visibility | BR-09, BR-10 |
| BO-08 – Develop a maintainable and testable solution | BR-01 to BR-10 |

**Note:** These relationships represent the intended business alignment. They do not indicate that the expected business benefits have been validated in a real healthcare facility.

---

## 4. Business Requirement to Functional Requirement Traceability

The following matrix links the business requirements to the functional requirements defined in Document QW-BA-005.

| Business Requirement | Related Functional Requirements |
|---|---|
| BR-01 – Patient registration and account access | FR-01, FR-02, FR-03, FR-04, FR-05, FR-06 |
| BR-02 – Healthcare facility and service discovery | FR-07, FR-08 |
| BR-03 – Appointment management | FR-09, FR-10, FR-11, FR-12, FR-13, FR-14, FR-15 |
| BR-04 – Patient check-in and digital queue ticket creation | FR-16, FR-17, FR-18 |
| BR-05 – Queue monitoring and management | FR-19, FR-20, FR-21, FR-22, FR-23, FR-24 |
| BR-06 – Waiting-time estimation | FR-25, FR-26, FR-27, FR-28, FR-29, FR-30 |
| BR-07 – Patient notifications and feedback | FR-31, FR-32, FR-33, FR-34 |
| BR-08 – Staff dashboard and operational information | FR-35, FR-36, FR-37, FR-38, FR-39, FR-40 |
| BR-09 – Administrative management | FR-41, FR-42, FR-43 |
| BR-10 – Operational analytics and reporting | FR-44, FR-45, FR-46 |

---

## 5. Functional Requirement Traceability Matrix

This section connects all 46 functional requirements to their related user stories, use cases, and planned test cases.

| FR ID | Requirement Summary | User Story | Use Case | Planned Test Case |
|---|---|---|---|---|
| FR-01 | Patient registration | US-01 | UC-01 | TC-01, TC-02 |
| FR-02 | User login | US-02 | UC-02 | TC-03, TC-04 |
| FR-03 | Authentication credential validation | US-02 | UC-02 | TC-03, TC-04 |
| FR-04 | User logout | US-03 | UC-03 | TC-05 |
| FR-05 | Role-based access | US-02, US-26, US-29 | UC-02, UC-23, UC-26 | TC-06 |
| FR-06 | Patient profile management | US-04 | UC-04 | TC-07 |
| FR-07 | Display healthcare facilities | US-05 | UC-05 | TC-08 |
| FR-08 | Display departments and services | US-06 | UC-06 | TC-09 |
| FR-09 | Display available appointment slots | US-07 | UC-07 | TC-10 |
| FR-10 | Submit appointment requests | US-08 | UC-08 | TC-11 |
| FR-11 | Validate appointment requests against slot availability | US-08 | UC-08 | TC-11, TC-12 |
| FR-12 | Record accepted requests and provide confirmation | US-08 | UC-08 | TC-11 |
| FR-13 | View appointment details and history | US-09 | UC-09 | TC-13 |
| FR-14 | Request cancellation of eligible appointments | US-10 | UC-10 | TC-14 |
| FR-15 | Staff view and manage appointments | US-11 | UC-11 | TC-15 |
| FR-16 | Verify and record eligible patient check-ins | US-12 | UC-12 | TC-16 |
| FR-17 | Validate check-in eligibility | US-12 | UC-12 | TC-16, TC-17 |
| FR-18 | Create queue entry and generate digital ticket | US-13 | UC-13 | TC-18 |
| FR-19 | Patient view current queue position | US-14 | UC-14 | TC-19 |
| FR-20 | Staff view active queue entries | US-15 | UC-15 | TC-20 |
| FR-21 | Staff update queue ticket statuses | US-16 | UC-16 | TC-21 |
| FR-22 | Validate queue status transitions | US-16 | UC-16 | TC-21, TC-22 |
| FR-23 | Staff call next eligible patient | US-17 | UC-17 | TC-23 |
| FR-24 | Display queue ticket details and status | US-18 | UC-14 | TC-19 |
| FR-25 | Retrieve queue information for waiting-time estimation | US-19 | UC-18 | TC-24 |
| FR-26 | Validate prediction inputs | US-20 | UC-18 | TC-25 |
| FR-27 | Calculate approximate waiting-time estimate | US-21 | UC-18 | TC-24 |
| FR-28 | Display waiting-time estimate | US-22 | UC-19 | TC-26 |
| FR-29 | Handle unavailable or failed prediction | US-22 | UC-18, UC-19 | TC-27 |
| FR-30 | Refresh estimates when queue changes | US-22 | UC-19 | TC-26, TC-28 |
| FR-31 | Appointment confirmation notification | US-23 | UC-20 | TC-29 |
| FR-32 | Queue status change notifications | US-24 | UC-21 | TC-30 |
| FR-33 | Appointment reminder notifications | US-23 | UC-20 | TC-31 |
| FR-34 | Patient feedback submission | US-25 | UC-22 | TC-32 |
| FR-35 | Staff dashboard access | US-26 | UC-23 | TC-33 |
| FR-36 | Staff dashboard operational overview | US-27 | UC-24 | TC-34 |
| FR-37 | Appointment summaries on staff dashboard | US-27 | UC-24 | TC-34 |
| FR-38 | Active queue summaries on staff dashboard | US-27 | UC-24 | TC-34 |
| FR-39 | Restrict staff dashboard by permissions | US-26 | UC-23 | TC-33 |
| FR-40 | Service-counter and service-status information | US-27 | UC-24 | TC-34 |
| FR-41 | Manage user roles and permissions | US-29 | UC-26 | TC-35 |
| FR-42 | Manage healthcare facilities, departments, and services | US-28 | UC-25 | TC-36 |
| FR-43 | Manage staff accounts | US-30 | UC-27 | TC-37 |
| FR-44 | Basic queue-related operational analytics | US-31 | UC-28 | TC-38 |
| FR-45 | Appointment-related summaries and analytics | US-31 | UC-28 | TC-38 |
| FR-46 | Basic operational reports | US-31 | UC-28 | TC-38 |

**Important:** The test case identifiers in this matrix are planned identifiers for the revised test suite. They must match the final test cases in Document QW-TEST-001.

---

## 6. Non-Functional Requirement Traceability

Non-functional requirements describe quality attributes and constraints that apply across multiple system features.

The following matrix identifies the planned verification approach for each non-functional requirement.

| NFR ID | Requirement Summary | Verification Approach | Planned Test Reference |
|---|---|---|---|
| NFR-01 | Clear and consistent user interface | Usability and interface inspection | TC-39 |
| NFR-02 | Role-based navigation and labels | Interface and role testing | TC-40 |
| NFR-03 | Meaningful validation messages | Functional and validation testing | TC-41 |
| NFR-04 | Acceptable response time under defined prototype conditions | Performance testing | TC-42 |
| NFR-05 | Efficient appointment and queue information retrieval | Performance testing | TC-43 |
| NFR-06 | Handle errors without intentionally losing saved valid records | Reliability and recovery testing | TC-44 |
| NFR-07 | Handle backend, notification, and prediction service failures | Integration and error-handling testing | TC-45 |
| NFR-08 | Support selected Android and iOS environments | Compatibility testing | TC-46 |
| NFR-09 | Support selected modern web browsers | Browser compatibility testing | TC-47 |
| NFR-10 | Responsive user interfaces | Responsive layout testing | TC-48 |
| NFR-11 | Readable text and visual hierarchy | Usability and accessibility inspection | TC-49 |
| NFR-12 | Do not rely on colour alone to communicate information | Accessibility inspection | TC-50 |
| NFR-13 | Authentication and authorisation protection | Security testing | TC-51 |
| NFR-14 | Restrict patient, appointment, and queue information by permissions | Access-control testing | TC-52 |
| NFR-15 | Modular and maintainable system structure | Code and architecture review | TC-53 |
| NFR-16 | Support future growth without complete redesign | Architecture and scalability review | TC-54 |

**Verification note:** Performance, compatibility, accessibility, and scalability criteria will be defined and evaluated under documented prototype test conditions. No production-level performance or scalability claim is made at the planning stage.

---

## 7. User Story to Use Case Traceability

This section confirms that all 31 user stories in Document QW-BA-006 have corresponding use cases in Document QW-BA-007.

| User Story ID | Related Use Case ID |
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

---

## 8. Test Case Traceability Approach

### 8.1 Purpose

Test case traceability connects requirements with the tests intended to verify them.

Each functional and non-functional requirement should have an appropriate verification method.

### 8.2 Test Case Identification

The revised test suite uses the following planned identifier ranges:

| Test Case Range | Testing Area |
|---|---|
| TC-01 to TC-05 | Registration, authentication, and logout |
| TC-06 to TC-14 | Profile, facility discovery, appointments, and cancellation |
| TC-15 to TC-23 | Staff appointments, check-in, queue management, and calling patients |
| TC-24 to TC-28 | Waiting-time estimation |
| TC-29 to TC-32 | Notifications and patient feedback |
| TC-33 to TC-38 | Staff dashboard, administration, and analytics |
| TC-39 to TC-54 | Non-functional requirements |

### 8.3 Test Execution Status

At the current planning stage:

- All test cases are planned.
- No test execution results are claimed.
- Test cases will be updated when the relevant features are implemented.
- Actual outcomes, defects, and retest results will be recorded during testing.

---

## 9. Requirements Coverage Analysis

The following table summarises the planned documentation coverage.

| Requirement Category | Total Identified | Traceability Status |
|---|---:|---|
| Business Objectives | 8 | Mapped to business requirements |
| Business Requirements | 10 | Mapped to functional requirements |
| Functional Requirements | 46 | Mapped to stories, use cases, and planned tests |
| Non-Functional Requirements | 16 | Mapped to verification approaches and planned tests |
| User Stories | 31 | Mapped to use cases |
| Use Cases | 28 | Mapped to user stories and functional requirements |

### 9.1 Coverage Expectations

The project aims to achieve the following:

1. Every functional requirement has a corresponding user story.
2. Every functional requirement is covered by at least one use case.
3. Every user story is linked to at least one use case.
4. Every functional requirement has at least one planned test reference.
5. Every non-functional requirement has a defined verification approach.
6. Changes to requirements are reviewed for their impact on related project documents.

### 9.2 Coverage Limitations

The traceability relationships show planned documentation coverage only.

They do not confirm that the requirements have been implemented, tested, or accepted.

Coverage will be reviewed and updated as the project progresses.

---

## 10. Requirements Change Management

Requirements may change during the design and development stages.

Any proposed change should be reviewed before being incorporated into the project.

### 10.1 Change Management Process

1. Identify the requirement that needs to change.
2. Record the reason for the proposed change.
3. Identify related business requirements, functional requirements, and non-functional requirements.
4. Review affected user stories and use cases.
5. Identify affected test cases and technical components.
6. Assess the impact on project scope, time, and implementation.
7. Approve or reject the proposed change according to the project's review process.
8. Update the relevant documentation and traceability links.
9. Maintain consistent requirement identifiers wherever possible.

### 10.2 Change Impact Areas

| Change Area | Documents to Review |
|---|---|
| Business objectives or business scope | Project Brief, BRD |
| Business processes | Business Process Analysis |
| Functional or non-functional requirements | SRS |
| User needs and acceptance criteria | User Stories and Acceptance Criteria |
| System interactions | Use Case Specifications |
| Requirement relationships | Requirements Traceability Matrix |
| Verification activities | Test Plan and Test Cases |
| Technical implementation | Architecture and technical documentation |

---

## 11. Assumptions and Limitations

The following assumptions and limitations apply to this RTM:

- The matrix is based on the current documented project scope.
- Business requirements and objectives are proposed for the academic project.
- The functional and non-functional requirements are defined in the current SRS.
- The user stories and use cases are planned system descriptions.
- Test case identifiers are planned references and must remain consistent with the final test documentation.
- Synthetic and sample data will be used for development and testing.
- No actual hospital workflow validation has been completed.
- No real patient information is used for the planned prototype.
- Implementation and test execution statuses will be updated only when supported by actual project work.

---

## 12. Conclusion

This Requirements Traceability Matrix establishes the relationships between QueueWise business objectives, business requirements, functional requirements, non-functional requirements, user stories, use cases, and planned test cases.

It provides a structured approach for maintaining requirements coverage throughout the project lifecycle.

The RTM will be updated when requirements change and as design, development, and testing activities progress.

---

**End of Document**

| Field | Details |
|---|---|
| Document ID | QW-BA-008 |
| Document Version | 1.0 |
| Document Status | Initial Draft |
