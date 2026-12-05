
# QueueWise – UI/UX Design and Prototyping Specification

## Document Information

| Field | Details |
|---|---|
| Document ID | QW-TECH-002 |
| Document Title | UI/UX Design and Prototyping Specification |
| Project Name | QueueWise – AI-Powered Smart Queue & Appointment Management System |
| Project Type | Cross-Platform Mobile Application and Web-Based Management System |
| Domain | Healthcare – Hospitals and Clinics |
| Category | Individual Portfolio Project |
| Prepared By | Parami Sandarenu Perera |
| Version | 1.0 |
| Status | Draft |
| Date Prepared | 05 December 2026 |

---

## 1. Introduction

### 1.1 Purpose

This document describes the user interface (UI) and user experience (UX) design approach adopted for the QueueWise project.

It records the visual design direction, design system, screen specifications, navigation structure, and interactive prototypes created for the patient mobile application, staff dashboard, and administrator dashboard.

The document also establishes the design principles that will guide the implementation of the actual application.

### 1.2 Design Objectives

The primary objectives of the QueueWise UI/UX design are to:

- Provide a simple and intuitive experience for patients.
- Make appointment booking and digital check-in easy to understand.
- Present queue positions and estimated waiting times clearly.
- Help healthcare staff manage appointments and patient queues efficiently.
- Provide administrators with an organised interface for managing facilities, services, staff, and system information.
- Maintain a consistent visual identity across all application interfaces.
- Support responsive layouts for different screen sizes.
- Reduce unnecessary navigation complexity.

---

## 2. UI/UX Design Approach

### 2.1 Selected Design Tool

Google Stitch was selected as the primary UI/UX design and prototyping tool for QueueWise.

The tool was used for AI-assisted interface generation, screen design exploration, and interactive prototype creation.

The design workflow involved:

1. Establishing the QueueWise visual identity.
2. Generating the patient mobile application screens.
3. Generating the staff web dashboard screens.
4. Generating the administrator web dashboard screens.
5. Creating consolidated interactive prototypes.
6. Reviewing the navigation and interactive controls.

### 2.2 Design Tool

| Tool | Purpose |
|---|---|
| Google Stitch | AI-assisted UI design, screen generation, and interactive prototyping |

The generated interfaces are design prototypes. They are not connected to the production backend, database, authentication services, or live healthcare systems.

### 2.3 Design Deliverables

The UI/UX design phase produced three interface groups:

| Interface | Number of Screens |
|---|---:|
| Patient Mobile Application | 23 |
| Staff Web Dashboard | 12 |
| Administrator Web Dashboard | 12 |
| **Total** | **47** |

Three interactive prototype experiences were also created to demonstrate the intended navigation and user interaction flows.

---

## 3. Visual Design System

### 3.1 Design Identity

The selected visual identity for QueueWise is:

**Arctic Intelligence**

The design direction combines a premium modern dashboard appearance with a clean, technology-oriented visual style.

The application uses a dark-only theme to maintain a consistent appearance across the patient, staff, and administrator interfaces.

### 3.2 Colour Palette

| Colour Name | Hex Code | Intended Usage |
|---|---|---|
| Obsidian | `#080B16` | Primary background |
| Midnight Indigo | `#11182B` | Secondary surfaces and panels |
| Royal Indigo | `#263B78` | Navigation and emphasis |
| Arctic Cyan | `#42D9E8` | Primary highlights and interactive accents |
| Sapphire | `#477BFA` | Primary actions and information highlights |
| Ice Platinum | `#E9F0FA` | Main text and headings |
| Mint | `#40D6A0` | Success indicators and positive states |
| Soft Violet | `#A99AFF` | Secondary highlights and supporting information |

### 3.3 Typography

The selected typography system uses:

| Font Family | Purpose |
|---|---|
| Plus Jakarta Sans | Headings and prominent interface titles |
| Inter | Body text, labels, descriptions, and supporting information |

Typography should maintain clear visual hierarchy and readability across different screen sizes.

### 3.4 Layout and Components

The design direction includes:

- Consistent spacing between interface elements.
- Clear content hierarchy.
- Rounded cards and interface containers.
- Subtle borders and surface separation.
- Clearly distinguishable primary and secondary actions.
- Consistent form fields and input controls.
- Reusable navigation patterns.
- Responsive layouts for supported device sizes.
- Appropriate visual feedback for interactive controls.

---

## 4. Patient Mobile Application Design

### 4.1 Overview

The patient mobile application provides the primary interface through which patients can access healthcare facilities, manage appointments, check in, and monitor their queue progress.

A total of 23 screens were generated using Google Stitch.

### 4.2 Screen Inventory

| No. | Screen Name | Main Purpose |
|---:|---|---|
| 1 | Splash | Introduce the application |
| 2 | Login | Authenticate existing patients |
| 3 | Registration | Register new patients |
| 4 | Forgot Password | Support account password recovery |
| 5 | Patient Home | Display the main patient dashboard |
| 6 | Healthcare Facilities | Browse available healthcare facilities |
| 7 | Facility Details | Display facility information |
| 8 | Departments and Services | Browse departments and services |
| 9 | Available Appointment Slots | Display available appointment times |
| 10 | Appointment Review | Review appointment information |
| 11 | Appointment Confirmation | Display booking confirmation |
| 12 | My Appointments | View patient appointments |
| 13 | Appointment Details | Display individual appointment details |
| 14 | Appointment Cancellation | Support appointment cancellation |
| 15 | Patient Check-in | Provide the check-in interface |
| 16 | Digital Queue Ticket | Display the patient's queue ticket |
| 17 | Live Queue Tracking | Display queue progress and estimated waiting time |
| 18 | Notifications | Display patient notifications |
| 19 | Patient Profile | Display patient account information |
| 20 | Edit Profile | Allow patient profile updates |
| 21 | Feedback | Allow patients to submit feedback |
| 22 | Settings | Display application preferences |
| 23 | Logout Confirmation | Confirm the logout action |

### 4.3 Main Navigation

The patient application uses a bottom navigation structure containing:

- Home
- Bookings
- Queue
- Alerts
- Profile

The navigation structure is intended to provide convenient access to the main patient functions.

---

## 5. Staff Web Dashboard Design

### 5.1 Overview

The staff dashboard provides healthcare staff with an interface for managing appointments, patient check-ins, and daily queue operations.

A total of 12 screens were generated using Google Stitch.

### 5.2 Screen Inventory

| No. | Screen Name | Main Purpose |
|---:|---|---|
| 1 | Staff Login | Authenticate staff members |
| 2 | Staff Dashboard Overview | Display operational information |
| 3 | Live Queue Management | Monitor and manage active queues |
| 4 | Appointment Management | Manage patient appointments |
| 5 | Patient Details | View relevant patient information |
| 6 | Check-in Management | Manage patient check-ins |
| 7 | Queue Ticket Management | Manage digital queue tickets |
| 8 | Serve Next Patient | Support the next-patient workflow |
| 9 | Department and Service View | View department and service information |
| 10 | Notifications | Display staff notifications |
| 11 | Staff Profile and Settings | Manage staff profile and preferences |
| 12 | Logout Confirmation | Confirm the logout action |

### 5.3 Navigation and Layout

The staff dashboard follows a modern web-dashboard layout.

The design includes:

- Sidebar-based navigation.
- Dashboard overview and operational information.
- Queue and appointment management interfaces.
- Patient information views.
- Notifications and account settings.
- Consistent navigation and interaction patterns.

---

## 6. Administrator Web Dashboard Design

### 6.1 Overview

The administrator dashboard provides system-level management interfaces for healthcare facilities, departments, services, staff accounts, permissions, and operational information.

A total of 12 screens were generated using Google Stitch.

### 6.2 Screen Inventory

| No. | Screen Name | Main Purpose |
|---:|---|---|
| 1 | Admin Login | Authenticate administrators |
| 2 | Admin Dashboard Overview | Display system-level information |
| 3 | Hospital and Clinic Management | Manage healthcare facilities |
| 4 | Facility Details | View and manage facility information |
| 5 | Department Management | Manage facility departments |
| 6 | Service Management | Manage healthcare services |
| 7 | Staff Account Management | Manage staff accounts |
| 8 | User Roles and Permissions | Manage access permissions |
| 9 | Appointment and Queue Monitoring | Monitor appointments and queues |
| 10 | Analytics and Reports | Display analytical information |
| 11 | System Settings | Manage system-level settings |
| 12 | Admin Profile and Logout | Manage administrator account and logout |

### 6.3 Navigation and Layout

The administrator dashboard includes:

- A persistent collapsible sidebar.
- Dashboard overview.
- Facility and department management interfaces.
- Service and staff management interfaces.
- Role and permission management.
- Appointment and queue monitoring.
- Analytics and reporting interfaces.
- System settings and profile management.

The design supports responsive desktop and mobile layouts.

---

## 7. Interactive Prototypes and Navigation

### 7.1 Prototype Deliverables

Three consolidated interactive prototype experiences were created:

1. Patient Mobile Application Prototype.
2. Staff Web Dashboard Prototype.
3. Administrator Web Dashboard Prototype.

### 7.2 Prototype Interactions

The prototypes demonstrate intended interface interactions, including:

- Screen-to-screen navigation.
- Bottom navigation interactions.
- Sidebar navigation.
- Back navigation.
- Buttons and action controls.
- Search and filtering controls.
- Tabs and dialogs.
- Confirmation interfaces.

### 7.3 Prototype Review

The consolidated prototypes were reviewed by interacting with their navigation elements and controls.

The project owner reported that the navigation and interactive controls worked in the reviewed prototypes.

This review confirms the intended prototype interactions only. It does not represent functional testing of the actual application or backend services.

---

## 8. UI/UX Design Principles

The QueueWise interfaces follow these principles:

### 8.1 Consistency

Common interface elements, colours, typography, and navigation patterns should remain consistent across the three application interfaces.

### 8.2 Simplicity

Frequently used functions should be easy to locate and understand without unnecessary navigation steps.

### 8.3 Accessibility and Readability

Text, controls, colours, and interface states should be designed to support clear reading and interaction.

### 8.4 Responsive Design

The interfaces should adapt to supported mobile, tablet, and desktop screen sizes.

### 8.5 Feedback and Visibility

The implemented application should provide appropriate feedback for user actions, including successful operations, errors, loading states, and confirmation requests.

### 8.6 User-Centred Design

The patient, staff, and administrator interfaces should reflect their different responsibilities and information requirements.

---

## 9. Design Limitations and Implementation Considerations

The current Google Stitch designs are UI/UX prototypes and do not represent a completed working application.

The following capabilities must be implemented and integrated during development:

- User registration and authentication.
- Database connectivity and data persistence.
- Appointment booking and management.
- Patient check-in validation.
- Digital queue ticket generation.
- Live queue updates.
- Waiting-time estimation.
- Notifications.
- Staff queue operations.
- Administrator management functions.
- Analytics and reporting.
- Role-based access control.

The displayed waiting times and queue information in the prototypes are visual representations of the intended functionality. Actual values must be supplied by the implemented application services.

The estimated waiting time must be presented as an approximation and must not be treated as a medical urgency or clinical decision.

---

## 10. Design Deliverables Summary

| Deliverable | Status |
|---|---|
| Arctic Intelligence visual identity | Defined |
| Patient mobile application screens | Generated – 23 screens |
| Staff web dashboard screens | Generated – 12 screens |
| Administrator web dashboard screens | Generated – 12 screens |
| Patient interactive prototype | Created and reviewed |
| Staff interactive prototype | Created and reviewed |
| Administrator interactive prototype | Created and reviewed |
| UI/UX design documentation | Prepared in this document |

---

## 11. Conclusion

The QueueWise UI/UX design phase established a consistent visual identity and generated 47 interface screens across the patient mobile application, staff dashboard, and administrator dashboard.

Google Stitch was used as the primary tool for AI-assisted UI design and interactive prototyping.

The resulting designs provide a visual reference for the subsequent system design and implementation phases.

The prototypes will guide the development of the actual application while allowing the interface structure and user journeys to be refined when necessary.

---

## Document Control

| Field | Details |
|---|---|
| Document ID | QW-TECH-002 |
| Version | 1.0 |
| Status | Draft |
