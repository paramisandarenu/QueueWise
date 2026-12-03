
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
| Document Status | Initial Draft |
| Date Prepared | 03 December 2026 |

---

## 1. Project Overview

QueueWise is a proposed AI-powered smart queue and appointment management system designed for hospitals and clinics.

The system aims to improve the management of patient appointments and queues by providing patients with convenient access to appointment information, queue status, and estimated waiting times.

QueueWise will consist of a cross-platform mobile application for patients and a web-based management dashboard for authorized hospital staff and administrators.

The system will also incorporate a Python-based waiting-time prediction component that estimates patient waiting times using queue information and historical data.

This project is being developed as an individual portfolio project to demonstrate Business Analysis and Software Development skills.

## 2. Background and Business Problem

Hospitals and clinics may experience challenges in managing patient appointments and queues.

Potential challenges include:

- Patients may have limited visibility into their current queue status.
- Patients may experience uncertainty about expected waiting times.
- Reception staff may need to manage appointments and queue information manually.
- Healthcare administrators may have limited access to centralized queue information.
- Inefficient queue management may contribute to longer perceived waiting times and patient inconvenience.

These challenges represent potential business problems identified for this proposed project. They have not been validated through real hospital interviews or operational research.

## 3. Project Purpose

The purpose of QueueWise is to design and develop a smart digital solution that supports appointment scheduling, queue management, and estimated waiting-time monitoring.

The system aims to improve information accessibility, support staff in managing queues, and provide administrators with useful operational insights.

## 4. Project Objectives

The main objectives are:

1. Develop a user-friendly mobile application for patients.
2. Provide appointment booking and management functionality.
3. Enable patients to monitor their queue status.
4. Develop a web-based dashboard for hospital staff and administrators.
5. Implement an AI-based waiting-time prediction component using Python.
6. Provide real-time or near-real-time queue information where supported by the implementation.
7. Generate analytical reports and visualizations.
8. Apply appropriate authentication and role-based access control.
9. Demonstrate Business Analysis and Software Development practices through structured project documentation and implementation.

## 5. Proposed Solution

QueueWise will include the following main components.

### 5.1 Patient Mobile Application

The mobile application will allow patients to:

- Register and log in.
- View available hospitals or clinics.
- View available services and appointment information.
- Book appointments.
- View upcoming appointments.
- Check their queue position.
- View estimated waiting times.
- Receive relevant appointment and queue notifications where supported.

### 5.2 Staff Management Dashboard

The web-based staff dashboard will support authorized staff in:

- Viewing daily appointments.
- Managing patient queue information.
- Updating queue status.
- Managing service counters.
- Monitoring patients waiting for services.
- Viewing estimated waiting times.

### 5.3 Administrator Dashboard

The administrator dashboard will provide:

- Overview of queue activities.
- Appointment statistics.
- Queue performance information.
- Service and counter management.
- Analytical charts and reports.
- User and role management.

### 5.4 AI-Based Waiting-Time Prediction

QueueWise will include a Python-based prediction component to estimate patient waiting times.

The initial prediction approach will use a self-developed algorithm. A machine learning model may be introduced in a later development stage.

Potential prediction inputs include:

- Number of patients ahead in the queue.
- Number of active service counters.
- Average service duration.
- Historical queue information.
- Day of the week.
- Time of day.

The prediction component will initially be developed and evaluated using synthetic data.

Predicted waiting times will be estimates and will not guarantee actual waiting times.

## 6. Project Scope

### 6.1 In Scope

The project will include:

- Patient mobile application.
- Patient registration and authentication.
- Appointment booking and management.
- Queue position monitoring.
- Estimated waiting-time prediction.
- Staff management dashboard.
- Administrator dashboard.
- Queue and counter management.
- Database design and implementation.
- Backend API development.
- Basic analytics and reporting.
- Role-based access control.
- Software testing and documentation.

### 6.2 Out of Scope

The following features are excluded from the initial project scope:

- Medical diagnosis and treatment recommendations.
- Electronic medical record management.
- Prescription management.
- Payment gateway integration.
- Direct integration with real hospital information systems.
- Deployment in an actual hospital environment.
- Use of real patient medical information.

These features may be considered for future development if appropriate requirements and resources become available.

## 7. Target Stakeholders

The proposed system identifies the following potential stakeholders:

| Stakeholder | Main Interest |
|---|---|
| Patients | Appointment booking and queue monitoring |
| Receptionists | Appointment and queue management |
| Doctors and Healthcare Staff | Access to relevant queue information |
| Hospital Administrators | Operational monitoring and reporting |
| System Administrators | System and user management |
| IT Support Personnel | Technical support and maintenance |
| Project Owner/Developer | Requirements analysis, design, development, and testing |

These stakeholder groups are hypothetical and are identified based on the proposed system domain.

## 8. Proposed Technology Stack

| Component | Proposed Technology |
|---|---|
| Mobile Application | React Native, Expo, TypeScript |
| Web Dashboard | React, TypeScript |
| Backend | Supabase and FastAPI |
| Database | PostgreSQL |
| AI/ML Development | Python, scikit-learn |
| API Development | FastAPI |
|Code Editor / Development Environment | Visual Studio Code (VS Code) |
| UI/UX Design | Figma |
| Version Control | Git and GitHub |
| Project Management | Jira |
| System Diagrams | Draw.io |

The technology choices may be refined during the technical design and implementation phases.

## 9. Project Constraints

The project has the following constraints:

- It is an individual portfolio project.
- Development will be completed without direct access to hospital environments.
- No real hospital stakeholders will be interviewed or consulted.
- Synthetic data will be used for development and testing.
- The project will prioritize free development tools and services.
- Development time and available computing resources may limit certain advanced features.
- Real-world performance and operational suitability cannot be established through this portfolio project alone.

## 10. Project Assumptions

The following assumptions will guide the initial project design:

- Patients will have access to a smartphone and an internet connection.
- Hospital staff will access the management dashboard through a web browser.
- Queue information will be updated by authorized staff or through supported system processes.
- Historical queue data will be available in the form of synthetic datasets for model development.
- Users will have different access permissions depending on their roles.
- The proposed workflows represent hypothetical hospital and clinic operations.

These assumptions will be reviewed and refined during requirements analysis.

## 11. Expected Deliverables

The expected project deliverables include:

### Business Analysis Deliverables

- Project Brief.
- Stakeholder Analysis.
- Business Requirements Document.
- Business Process Analysis.
- Software Requirements Specification.
- User Stories and Acceptance Criteria.
- Use Case Specifications.
- Requirements Traceability Matrix.

### Design Deliverables

- UI/UX wireframes and prototypes.
- System architecture diagram.
- Database Entity Relationship Diagram (ERD).
- Process flow diagrams.

### Development Deliverables

- QueueWise patient mobile application.
- Staff and administrator web dashboard.
- Backend services and database.
- Python-based waiting-time prediction component.
- Analytics and reporting features.

### Testing and Documentation Deliverables

- Test Plan and Test Cases.
- Simulated User Acceptance Testing documentation.
- Technical documentation.
- Project README.
- Screenshots and project demonstration materials.

## 12. Project Success Criteria

The project will be considered successfully completed when:

1. The planned core features are implemented.
2. Patients can complete the main appointment and queue-monitoring workflows.
3. Authorized staff can manage queue information.
4. Administrators can access relevant system analytics.
5. The waiting-time prediction component produces estimates using the available input data.
6. The application and backend components communicate correctly.
7. Core functional requirements pass the defined software tests.
8. Project documentation is maintained and organized.
9. The project is presented clearly as an individual portfolio project.

Success will be evaluated through implementation results and simulated testing, not real hospital deployment or stakeholder validation.

## 13. Development Approach

QueueWise will follow an Agile-inspired iterative development approach.

The proposed development phases are:

| Phase | Description |
|---|---|
| Phase 1 | Project initiation and requirements analysis |
| Phase 2 | UI/UX design and system architecture |
| Phase 3 | Database and backend development |
| Phase 4 | Patient mobile application development |
| Phase 5 | Staff and administrator dashboard development |
| Phase 6 | AI-based waiting-time prediction development |
| Phase 7 | System integration and testing |
| Phase 8 | Documentation and portfolio presentation |

Each phase will be completed progressively, with requirements and design decisions reviewed as development continues.

## 14. Project Risks and Mitigation

| Risk | Proposed Mitigation |
|---|---|
| Limited access to real hospital data | Use clearly identified synthetic datasets |
| Inaccurate waiting-time estimates | Evaluate the prediction model using suitable metrics |
| Limited development resources | Prioritize essential features and use free tools |
| Technical integration difficulties | Develop and test components incrementally |
| Security and privacy concerns | Apply authentication, authorization, and data protection practices |
| Scope expansion | Maintain a defined initial project scope |

## 15. Conclusion

QueueWise is a proposed smart queue and appointment management system intended to demonstrate how digital technologies and data-driven approaches can support hospital and clinic queue management.

The project combines Business Analysis activities with practical software development, including requirements engineering, system design, mobile application development, web development, database management, and AI-based waiting-time prediction.

As an individual portfolio project, QueueWise will use hypothetical workflows and synthetic data. It will not claim to represent a validated or deployed hospital solution.

---

**End of Document**

| Field | Details |
|---|---|
| Project | QueueWise |
| Document | Project Brief |
| Document ID | QW-BA-001 |
| Version | 1.0 |
| Status | Initial Draft |