
# QueueWise – Project Brief

## Document Information

| Field | Details |
|---|---|
| Project Name | QueueWise |
| Document Name | Project Brief |
| Document ID | QW-BA-001 |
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

## 1. Project Overview

QueueWise is an AI-powered smart queue and appointment management system proposed for hospitals and clinics.

The system aims to improve appointment coordination, patient check-in, queue visibility, and waiting-time estimation through a digital platform.

QueueWise will consist of three main software components:

1. A cross-platform mobile application for patients.
2. A web-based management dashboard for healthcare staff and administrators.
3. A backend system that manages application data, authentication, and communication between system components.

Additionally, the system will include a Python-based waiting-time prediction component that analyses queue-related information and generates estimated waiting times.

The project will be developed as an individual portfolio project using synthetic data and hypothetical healthcare workflows. It is intended as a functional prototype and will not be presented as a deployed or validated hospital system.

## 2. Background and Business Problem

Hospitals and clinics may experience challenges in coordinating appointments, managing patient queues, and communicating waiting-time information.

Potential challenges include:

- Patients having limited visibility into their current queue position.
- Difficulty coordinating appointment schedules and patient arrivals.
- Manual queue management requiring staff attention.
- Limited availability of estimated waiting-time information.
- Difficulty monitoring queue activity and operational information.

These challenges provide the motivation for exploring a digital appointment and queue management solution.

The problems described in this section represent potential business challenges. They have not been independently verified through hospital observations, interviews, or stakeholder research.

## 3. Project Purpose

The purpose of QueueWise is to design and develop a digital system that supports appointment management and queue operations through a patient mobile application and a staff-facing web dashboard.

The project will also explore the use of machine learning techniques to estimate patient waiting times using queue-related data.

The system is intended to demonstrate practical skills in:

- Business analysis and requirements engineering.
- Cross-platform mobile application development.
- Web application development.
- Database design and backend development.
- API development and integration.
- Machine learning experimentation.
- Software testing and documentation.

## 4. Project Objectives

The main objectives are:

1. Develop a cross-platform mobile application that allows patients to access QueueWise services.
2. Provide patient registration and authentication.
3. Allow patients to browse healthcare facilities and services represented in the prototype.
4. Enable patients to request and manage appointments.
5. Support patient check-in and digital queue ticket generation.
6. Allow patients to view queue position and status.
7. Develop a waiting-time estimation component using Python.
8. Provide a web-based dashboard for authorised healthcare staff.
9. Enable administrators to manage system information and user access.
10. Provide basic operational analytics and reports.
11. Evaluate the system using functional, integration, usability, and other appropriate testing activities.

## 5. Proposed Solution

QueueWise will provide an integrated solution through the following components.

### 5.1 Patient Mobile Application

The patient mobile application will be developed using React Native, Expo, and TypeScript.

Its proposed features include:

- Patient registration and login.
- User profile management.
- Healthcare facility and department browsing.
- Healthcare service browsing.
- Appointment availability viewing.
- Appointment booking and cancellation.
- Appointment history.
- Patient check-in.
- Digital queue ticket generation and viewing.
- Queue position and status tracking.
- Estimated waiting-time display.
- Appointment and queue notifications.

The application will target Android and iOS platforms, subject to the capabilities of the development and testing environment.

### 5.2 Staff Web Dashboard

The staff dashboard will be developed using React and TypeScript.

Its proposed features include:

- Secure staff authentication.
- Dashboard overview.
- Appointment management.
- Patient arrival and check-in management.
- Queue entry management.
- Queue status updates.
- Service-counter management.
- Waiting-time monitoring.
- Operational information display.

### 5.3 Administrator Dashboard

The administrator dashboard will provide authorised administrative functions.

Its proposed features include:

- User account management.
- Staff role management.
- Healthcare facility and department management.
- Healthcare service management.
- System information management.
- Operational analytics and reports.

Administrative functions will be restricted according to user permissions.

### 5.4 Backend and Database

The backend will support communication between the patient application, staff dashboard, and prediction component.

Proposed responsibilities include:

- Authentication and authorisation.
- Patient account management.
- Appointment information management.
- Queue information management.
- Healthcare facility and service information.
- Database operations.
- Real-time queue updates where supported.
- API communication.
- Access control and data protection.

Supabase and PostgreSQL are proposed for backend services and database management.

### 5.5 AI-Based Waiting-Time Prediction

QueueWise will include a Python-based waiting-time estimation component.

The component will analyse relevant queue information to generate approximate waiting-time estimates.

Potential input variables include:

- Number of patients ahead in the queue.
- Number of active service counters.
- Average service duration.
- Queue activity.
- Time-related information.
- Historical synthetic queue records.

The initial implementation will establish a baseline estimation approach. A machine learning model, such as Random Forest Regression, may then be developed and evaluated using synthetic datasets.

The prediction component will be exposed through a FastAPI service for integration with the backend.

Model evaluation may include:

- Mean Absolute Error (MAE).
- Root Mean Squared Error (RMSE).
- R-squared (R²), where appropriate.

All model evaluation results will be based on the datasets and test conditions used. They will not be presented as evidence of actual hospital prediction accuracy.

Waiting-time estimates will be approximate and will not be guaranteed.

## 6. Project Scope

### 6.1 In-Scope Features

The following features are included in the proposed prototype.

**Patient Mobile Application**

- Patient registration and authentication.
- Profile management.
- Healthcare facility and department browsing.
- Healthcare service browsing.
- Appointment availability viewing.
- Appointment booking and cancellation.
- Appointment history.
- Patient check-in.
- Digital queue ticket generation.
- Queue position and status tracking.
- Estimated waiting-time display.
- Notifications.

**Staff Web Dashboard**

- Staff authentication.
- Appointment management.
- Patient check-in management.
- Queue entry management.
- Queue status updates.
- Service-counter status management.
- Queue monitoring.

**Administrator Dashboard**

- User and staff account management.
- Role-based access management.
- Healthcare facility and department management.
- Healthcare service management.
- Basic analytics and reports.

**Backend and AI Component**

- Backend and database configuration.
- Authentication and authorisation.
- API development and integration.
- Real-time queue updates where supported.
- Synthetic dataset preparation.
- Waiting-time estimation.
- Machine learning experimentation and evaluation.

**Project Activities**

- Business analysis and requirements documentation.
- UI/UX design.
- System architecture and database design.
- Software implementation.
- Software testing.
- GitHub project documentation.

### 6.2 Out-of-Scope Features

The following features are excluded from the initial prototype:

- Medical diagnosis or treatment recommendations.
- Clinical decision-making.
- Emergency triage and medical urgency prioritisation.
- Integration with national health record systems.
- Integration with production hospital information systems.
- Payment gateway integration.
- Prescription management.
- Real-world hospital deployment without appropriate permission and validation.
- Guaranteed waiting-time accuracy.
- Advanced hospital resource optimisation.

These features may be considered for future development if the project scope is expanded.

## 7. Target Stakeholders

The proposed system identifies the following stakeholder groups.

| Stakeholder | Main Interest |
|---|---|
| Patients | Booking appointments, checking in, and monitoring queue information. |
| Receptionists | Managing appointments, patient arrivals, and queue entries. |
| Doctors / Healthcare Staff | Viewing relevant queue information and managing service progress where authorised. |
| Hospital Administrators | Monitoring operations and managing system information. |
| System Administrators | Managing accounts, permissions, and system configuration. |
| Project Owner / Developer | Analysing, designing, developing, testing, and documenting the system. |

These stakeholder groups are hypothetical profiles created for requirements analysis. No actual hospital stakeholders have been interviewed or consulted.

## 8. Proposed Technology Stack

The following technologies are proposed for implementation.

| Component | Proposed Technology |
|---|---|
| Mobile Application | React Native |
| Mobile Development Environment | Expo |
| Mobile Programming Language | TypeScript |
| Staff Web Dashboard | React |
| Dashboard Programming Language | TypeScript |
| Backend Platform | Supabase |
| Database | PostgreSQL |
| Prediction Component | Python |
| Prediction API | FastAPI |
| Machine Learning | scikit-learn |
| UI/UX Design and Prototyping | Google Stitch |
| Version Control | Git and GitHub |
| Project Management | Jira |
| Diagramming | Draw.io |

The technology stack is a proposed implementation direction. Specific versions, configurations, and integration details will be confirmed during technical design and development.

## 9. Development Approach

QueueWise will follow an Agile-Inspired Iterative Development approach.

The project will be developed in manageable stages, allowing requirements, designs, implementation, and testing activities to progress incrementally.

The proposed development stages are:

| Phase | Main Activities |
|---|---|
| Phase 1 – Planning and Analysis | Finalise project scope, requirements, user stories, and documentation. |
| Phase 2 – UI/UX Design | Establish the design system, user flows, and application screen designs. |
| Phase 3 – System Design | Prepare system architecture, database design, and API specifications. |
| Phase 4 – Project Setup | Configure development environments, repositories, and backend services. |
| Phase 5 – Mobile Application Development | Implement patient authentication, browsing, appointments, and queue tracking. |
| Phase 6 – Web Dashboard Development | Implement staff and administrator functionality. |
| Phase 7 – AI Component Development | Prepare synthetic data, develop estimation models, and integrate the prediction API. |
| Phase 8 – Testing and Integration | Test application features, backend integration, security controls, and prediction performance. |
| Phase 9 – Finalisation | Resolve defects, prepare project documentation, and create a demonstration build. |

## 10. Project Constraints

The project will be developed under the following constraints:

- The project is an individual portfolio project.
- Development time and available resources are limited.
- Development tools and services should be free or offer suitable free-tier access wherever practical.
- No real hospital operational data is currently available.
- Synthetic data will be used for development and testing.
- Actual hospital workflows have not been independently verified.
- External service capabilities may be limited by free-tier restrictions.
- Mobile platform testing and distribution may depend on available hardware and development tools.
- The waiting-time model's usefulness will depend on the quality and representativeness of the available synthetic dataset.

## 11. Project Assumptions

The following assumptions are established for initial project planning:

1. Patients will access the system through a mobile application.
2. Healthcare staff will use a web-based dashboard.
3. Administrators will have access to additional management functions.
4. Users will have access to a compatible device and internet connection.
5. Sample healthcare facilities, departments, services, and appointment schedules will be created for demonstration.
6. Synthetic patient and queue information will be used.
7. Queue status information will be updated by authorised staff or supported system processes.
8. The prediction component will use available queue-related inputs.
9. The system will use role-based access controls.
10. Real-world deployment will require appropriate institutional cooperation, security assessment, and operational validation.

## 12. Expected Project Deliverables

The expected deliverables include:

1. Project proposal and business analysis documentation.
2. Software Requirements Specification.
3. User stories and acceptance criteria.
4. Use case specifications.
5. Requirements traceability matrix.
6. Test plan and test cases.
7. UI/UX designs and prototypes.
8. System architecture diagram.
9. Database design and entity relationship diagram.
10. Patient mobile application prototype.
11. Staff and administrator web dashboard.
12. Backend and database implementation.
13. Python-based waiting-time estimation component.
14. Prediction API integration.
15. Testing and evaluation records.
16. GitHub repository with source code and setup instructions.
17. Project README and user documentation.
18. Demonstration build.

## 13. Project Success Criteria

The project will be evaluated against the following proposed criteria:

- The patient mobile application supports the documented patient workflows.
- Users can register and authenticate successfully.
- Patients can browse healthcare services and manage appointments.
- Eligible patients can check in and receive queue information.
- Authorised staff can manage queue entries and update permitted statuses.
- Patients can view their queue position and available waiting-time estimates.
- The prediction component accepts valid inputs and produces estimates.
- The staff and administrator dashboards support their documented functions.
- Access restrictions are enforced according to user roles.
- Implemented functionality is tested against the documented acceptance criteria.
- Project source code and technical documentation are maintained in GitHub.

These criteria describe intended prototype outcomes. Their achievement will only be claimed after implementation and appropriate testing.

## 14. Preliminary Risks and Mitigation

| Risk ID | Risk | Potential Impact | Mitigation |
|---|---|---|---|
| R-01 | Limited access to real healthcare workflows | Some assumptions may not reflect actual operations. | Clearly document hypothetical workflows and limitations. |
| R-02 | Limited availability of realistic queue data | Prediction evaluation may not represent real hospital conditions. | Create varied synthetic datasets and explain their limitations. |
| R-03 | Prediction errors | Estimated waiting times may be inaccurate. | Compare against a baseline and evaluate model errors. |
| R-04 | Backend integration difficulties | Mobile and web components may not communicate correctly. | Develop and test APIs incrementally. |
| R-05 | Limited development time | Some features may not be completed within the planned period. | Prioritise essential features and manage the backlog. |
| R-06 | Data privacy and security weaknesses | Unauthorised access or exposure of information. | Apply access controls, secure credential handling, and security testing. |
| R-07 | Free-tier service limitations | Backend or deployment capabilities may be restricted. | Monitor service limits and consider suitable alternatives. |
| R-08 | Scope expansion | Additional features may delay core development. | Maintain the agreed project scope and prioritise future enhancements separately. |

## 15. Ethical and Data Protection Considerations

QueueWise will be developed with attention to privacy and responsible use of data.

The following principles will guide implementation:

- Use synthetic data for development and testing.
- Avoid collecting unnecessary personal information.
- Restrict access to information according to user roles.
- Protect credentials and sensitive configuration values.
- Avoid exposing patient details through public queue displays.
- Clearly communicate that waiting-time estimates are approximate.
- Do not use the system for diagnosis, treatment, or clinical triage.
- Do not claim real-world clinical or operational validation.

## 16. Future Enhancements

The following enhancements may be considered after completing the initial prototype:

- QR-code-based patient check-in.
- Advanced notification preferences.
- Additional queue analytics.
- Improved prediction models using more representative authorised datasets.
- Multi-facility support.
- Additional accessibility features.
- More advanced operational reporting.
- Integration with external healthcare systems, subject to permission and feasibility.

These enhancements are not commitments for the initial implementation.

## 17. Conclusion

QueueWise proposes a digital appointment and queue management solution that combines a cross-platform patient mobile application, a web-based staff and administrator dashboard, backend services, and a Python-based waiting-time estimation component.

The project will demonstrate the application of business analysis, software development, database management, API integration, machine learning experimentation, and software testing.

Development will proceed incrementally using synthetic data and clearly documented assumptions. The final prototype will be evaluated against its documented requirements and acceptance criteria.

---

**End of Document**

| Field | Details |
|---|---|
| Document ID | QW-BA-001 |
| Document Version | 1.0 |
| Document Status | Draft |
