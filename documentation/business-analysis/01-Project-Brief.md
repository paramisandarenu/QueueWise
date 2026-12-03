
# QueueWise – Project Brief

## Document Information

| Field | Details |
|---|---|
| Project Name | QueueWise |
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

## 1. Project Overview

QueueWise is an AI-powered smart queue and appointment management system proposed for hospitals and clinics.

The system aims to improve the management of patient appointments and queues through a centralized digital platform. It will provide patients with a mobile application to manage appointments, obtain digital queue tickets, monitor their queue positions, and view estimated waiting times.

Healthcare staff will have access to a web-based management dashboard to organize appointments, manage patient queues, update service statuses, and monitor queue activities. Administrators will be able to manage system information and access operational analytics.

An AI-based waiting-time prediction component will be developed using Python and machine-learning techniques to estimate patient waiting times based on relevant queue information.

QueueWise will consist of a cross-platform mobile application and a web-based management system supported by a backend service and database.

The project will be independently planned, designed, and developed as a portfolio project using documented assumptions, simulated scenarios, and synthetic datasets. It is not intended to represent an existing hospital deployment.

## 2. Background and Business Problem

Managing patient appointments and queues is an important operational activity in hospitals and clinics.

Depending on the processes and systems used by a healthcare facility, patients and healthcare staff may experience challenges such as:

- Limited visibility into current queue positions.
- Uncertainty about expected waiting times.
- Difficulties coordinating appointments and walk-in queues.
- Additional administrative effort when managing queues manually.
- Limited access to consolidated information about queue activities and performance.

These potential challenges provide the business context for the proposed QueueWise solution.

The project aims to explore how digital appointment management, queue monitoring, waiting-time estimation, and operational analytics could support a more organized patient queue management process.

**Problem Context:** The challenges described above are initial project assumptions based on the proposed healthcare domain. They have not been validated through interviews, surveys, or direct observations at actual healthcare facilities.

## 3. Project Purpose

The purpose of QueueWise is to design and develop a smart digital solution that demonstrates how mobile technology, centralized queue management, and machine-learning-based waiting-time estimation can support appointment and queue management in healthcare environments.

The project also aims to demonstrate the application of Business Analysis and Software Development practices throughout the system development lifecycle.

## 4. Project Objectives

The main objectives of QueueWise are:

1. To provide a digital platform for managing patient appointments.
2. To enable patients to obtain digital queue tickets.
3. To allow patients to monitor their queue positions and queue status.
4. To develop a Python-based algorithm for estimating patient waiting times.
5. To provide healthcare staff with tools to manage appointments and patient queues.
6. To provide administrators with system management and operational analytics features.
7. To support timely queue information updates through the application.
8. To demonstrate the use of Business Analysis techniques in identifying, documenting, and managing system requirements.
9. To develop a functional, maintainable, and user-friendly software solution using modern development technologies.

## 5. Proposed Solution

QueueWise will consist of three main functional areas.

### 5.1 Patient Mobile Application

The patient application will be developed using React Native and Expo, with support for Android and iOS.

Proposed features include:

- Patient registration and login.
- Secure user authentication.
- Viewing available healthcare facilities.
- Browsing departments and available appointment options.
- Booking and managing appointments.
- Viewing appointment details.
- Receiving digital queue tickets.
- Monitoring current queue positions.
- Viewing estimated waiting times.
- Receiving relevant appointment and queue notifications.
- Managing personal account information.

### 5.2 Staff Management Dashboard

The staff dashboard will be a web-based application designed to support appointment and queue management activities.

Proposed features include:

- Secure staff authentication.
- Viewing daily appointments.
- Accessing relevant patient appointment information.
- Managing patient queues.
- Updating queue and appointment statuses.
- Managing service counters.
- Monitoring current queue activities.
- Viewing waiting-time estimates.
- Accessing relevant operational information.

### 5.3 Administrator Dashboard

The administrator dashboard will provide management and monitoring capabilities.

Proposed features include:

- Managing healthcare facility information.
- Managing departments.
- Managing staff accounts and roles.
- Monitoring system activities.
- Viewing appointment and queue statistics.
- Accessing operational analytics.
- Generating relevant reports.

The administrator and staff functions will be implemented as role-based areas of the web management system.

## 6. AI-Based Waiting-Time Prediction

One of the main features of QueueWise will be an intelligent waiting-time estimation component developed using Python.

The initial version will use a self-developed prediction algorithm and synthetic queue data.

Potential input variables include:

- Number of patients ahead in the queue.
- Number of active service counters.
- Average patient service duration.
- Time of day.
- Day of the week.
- Historical queue information.

The development process will begin with a baseline prediction approach. Machine-learning models, including Random Forest Regression, may be explored as the project progresses.

The prediction component will be evaluated using appropriate regression metrics, such as:

- Mean Absolute Error (MAE).
- Root Mean Squared Error (RMSE).
- R-squared (R²), where appropriate.

The purpose of the prediction feature is to provide estimated waiting times rather than guaranteed waiting periods.

All initial datasets will be synthetically generated for development, demonstration, and testing. Prediction results will not be presented as evidence of accuracy in real hospitals.

## 7. Project Scope

### 7.1 In Scope

The following activities and functionalities are included in the initial project scope:

- Business analysis and requirements documentation.
- Stakeholder identification and analysis.
- Business process analysis and workflow design.
- UI/UX design and prototyping.
- Cross-platform patient mobile application development.
- User registration and authentication.
- Appointment booking and management.
- Digital queue ticket generation.
- Queue position and status monitoring.
- Waiting-time estimation.
- Staff web dashboard development.
- Administrator management features.
- Backend API and database development.
- Python-based waiting-time prediction.
- Operational analytics and reporting.
- Functional and non-functional software testing.
- Technical documentation and GitHub portfolio preparation.

### 7.2 Out of Scope

The following items are excluded from the initial project scope:

- Actual deployment in hospitals or clinics.
- Integration with existing hospital information management systems.
- Collection or processing of real patient medical records.
- Medical diagnosis or treatment recommendations.
- Clinical decision-making functionalities.
- Payment gateway integration.
- Direct integration with real hospital equipment.
- Claims of verified real-world prediction accuracy.
- Commercial production deployment and regulatory certification.

These exclusions may be reconsidered in future versions if the project scope and available resources change.

## 8. Target Stakeholders

The following stakeholder groups have been identified for the proposed system.

| Stakeholder | Proposed Interest / Responsibility |
|---|---|
| Patients | Book appointments and monitor queue information. |
| Receptionists | Manage appointments and patient queues. |
| Doctors and Healthcare Staff | Access relevant queue information and patient schedules. |
| Hospital Administrators | Manage departments, staff, and operational information. |
| System Administrators | Manage system access, configuration, and maintenance. |

These stakeholder groups are hypothetical and have been identified for the purpose of requirements analysis. No actual stakeholder participation or interviews have taken place.

## 9. Proposed Technology Stack

The following technologies are proposed for the development of QueueWise.

| Component | Proposed Technology |
|---|---|
| Mobile Application | React Native, Expo, TypeScript |
| Web Management Dashboard | React, TypeScript |
| Backend and Authentication | Supabase |
| Database | PostgreSQL |
| AI and Machine Learning | Python, Scikit-learn |
| Prediction API | FastAPI |
| UI/UX Design | Figma |
| Version Control | Git and GitHub |
| Project Management | Jira |
| System and Process Diagrams | Draw.io |

The technology choices may be refined during the architecture and implementation phases based on technical requirements and project constraints.

## 10. Project Constraints

The project will be developed under the following constraints:

- The project is undertaken independently by one student.
- No direct access to hospitals, clinics, or healthcare professionals is available for this project.
- No real patient data will be collected.
- Synthetic datasets will be used for initial development and testing.
- Development will prioritize free and accessible tools and services.
- Development time and available computing resources may limit the initial implementation scope.
- The project will be developed as a portfolio demonstration rather than a production healthcare system.

## 11. Project Assumptions

The following assumptions will guide the initial requirements and design activities:

- Patients are able to access the mobile application using a compatible smartphone.
- Internet connectivity is available for online system features.
- Healthcare facilities have staff members responsible for appointment and queue management.
- Staff members have access to the web-based management dashboard.
- Queue information can be updated by authorized staff.
- Historical queue information can be represented using synthetic datasets during development.
- The proposed workflows are reasonable starting points for designing a demonstration system.

These assumptions will be documented and reviewed as the project progresses. They should not be interpreted as verified facts about all hospitals or clinics.

## 12. Expected Project Deliverables

The expected deliverables are:

### Business Analysis Deliverables

- Project Brief.
- Stakeholder Analysis.
- Business Requirements Document (BRD).
- Business Process Models.
- Software Requirements Specification (SRS).
- Functional and Non-Functional Requirements.
- User Stories and Acceptance Criteria.
- Use Case Diagram and Descriptions.
- Agile Product Backlog.
- Requirements Traceability Matrix (RTM).

### Design and Technical Deliverables

- UI/UX wireframes and prototype.
- System Architecture Diagram.
- Database Design and Entity Relationship Diagram (ERD).
- Patient Mobile Application.
- Staff and Administrator Web Dashboard.
- Backend Services and Database.
- Python-Based Waiting-Time Prediction Component.
- API Documentation.

### Testing and Portfolio Deliverables

- Test Plan and Test Cases.
- Simulated User Acceptance Testing (UAT) Scenarios.
- Test Results and Defect Records.
- Project README and User Guide.
- Screenshots and Demonstration Materials.
- Source Code Repository on GitHub.

The deliverables will be prepared progressively according to the project development phases.

## 13. Project Success Criteria

The project will be considered successful when the following proposed acceptance goals are achieved:

1. Patients can register, log in, and manage their accounts.
2. Patients can view available appointment options and book appointments.
3. The system can generate unique digital queue tickets.
4. Patients can view their queue positions and current statuses.
5. The system can generate waiting-time estimates using the prediction component.
6. Authorized staff can manage appointments and queue activities.
7. Administrators can manage relevant system information.
8. The system can display meaningful queue and appointment analytics.
9. Core functional requirements pass their defined test cases.
10. Relevant non-functional requirements are evaluated through appropriate testing.
11. Business Analysis and technical documentation are maintained.
12. The completed project is presented through a well-organized GitHub repository.

These criteria define the intended project outcomes. They do not represent verified improvements in actual healthcare operations.

## 14. Project Development Approach

QueueWise will follow an Agile-inspired iterative development approach.

The project will be divided into the following development phases:

| Phase | Main Activities |
|---|---|
| Phase 1 – Project Setup | Development environment, project structure, and GitHub setup. |
| Phase 2 – Business Analysis | Project planning, stakeholder analysis, requirements, and process modelling. |
| Phase 3 – UI/UX Design | Wireframes, prototypes, and interface design. |
| Phase 4 – System Design | System architecture, database design, and API planning. |
| Phase 5 – Mobile Development | Patient application development. |
| Phase 6 – Backend Development | Authentication, database operations, and application services. |
| Phase 7 – Web Development | Staff and administrator dashboard development. |
| Phase 8 – AI Development | Synthetic dataset preparation and waiting-time prediction. |
| Phase 9 – Integration and Testing | Component integration, functional testing, and simulated UAT. |
| Phase 10 – Finalization | Documentation, screenshots, and portfolio presentation. |

Each phase will be completed incrementally, with requirements and implementation details reviewed as necessary.

## 15. Project Risks and Mitigation

| Potential Risk | Proposed Mitigation |
|---|---|
| Limited access to real healthcare data | Use clearly labelled synthetic datasets. |
| Prediction model limitations | Establish a baseline and evaluate models using suitable metrics. |
| Changes in project requirements | Maintain documented requirements and an organized backlog. |
| Technical integration difficulties | Develop and test system components incrementally. |
| Limited development resources | Prioritize essential features and use suitable free development tools. |
| Security and privacy concerns | Apply appropriate authentication, authorization, and data protection practices. |
| Unrealistic assumptions about healthcare workflows | Clearly document assumptions and avoid claims of real-world validation. |

## 16. Conclusion

QueueWise is an individual portfolio project that aims to demonstrate the application of Business Analysis and Software Development practices in designing and developing an AI-powered smart queue and appointment management solution for the healthcare domain.

By combining a cross-platform mobile application, a web-based management system, backend services, and a Python-based waiting-time prediction component, the project will explore how digital technologies can support appointment coordination and queue visibility.

The project will be developed using documented assumptions, synthetic datasets, iterative development, and structured testing.

The expected final outcome is a functional software demonstration supported by professional Business Analysis documentation, technical design materials, and a well-documented GitHub repository.

---

**End of Document**

**QueueWise – Project Brief**
**Document Version:** 1.0
**Document Status:** Initial Draft
