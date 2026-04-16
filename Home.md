# 🏥🧑‍💻Integrated Medical Appointment Management System (SIGCMI)🧑‍💻🏥

## 1. Introduction
SIGCMI is a web/mobile platform with WhatsApp integration for the comprehensive management of medical appointments in healthcare centers, allowing:

* Patient registration
* Physician management
* Appointment scheduling
* Automatic confirmations
* Basic medical records
* Administrative panel with metrics

This system allows for:

* Roles
* Robust security
* Availability management
* Notifications
* Concurrency control
* Sensitive data management (an interesting challenge)

## 2. System Scope

The system will allow:
* User registration and authentication
* Profile management (Patient and Physician)
* Medical scheduling with availability by time slot
* Appointment booking
* Cancellation and rescheduling
* Automatic notifications
* Administrative panel
* Metrics dashboard

It does not include:
* Advanced medical records
* Actual billing
* Integration with actual Health Insurance Companies (EPS)

## 3. System architecture.
* [Software architecture diagram.](https://github.com/ADSO001/ADSO_3231252_001/wiki/Architecture-diagram.)
* [Components' diagram.](https://github.com/ADSO001/ADSO_3231252_001/wiki/Components%27-diagram.)
* [Deployment diagram.](https://github.com/ADSO001/ADSO_3231252_001/wiki/Deployment-diagram.)
* [UML class diagram.](https://github.com/ADSO001/ADSO_3231252_001/wiki/UML-class-diagram.)
* [Entity‐Relationship Diagram (ERD).](https://github.com/ADSO001/ADSO_3231252_001/wiki/Entity%E2%80%90Relationship-Diagram-%28ERD%29.)
* [Context diagram.](https://github.com/ADSO001/ADSO_3231252_001/wiki/Context-diagram.)
* [Sequence diagram.](https://github.com/ADSO001/ADSO_3231252_001/wiki/Sequence-diagram.)

## 4. Functional Requirements: 
* FR-01 Patient Registration
* FR-02 Doctor Registration
* FR-03 JWT Authentication
* FR-04 Availability Management (doctor)
* FR-05 Appointment Scheduling
* FR-06 Appointment Cancellation
* FR-07 Appointment Rescheduling
* FR-08 Automatic Notification
* FR-09 Medical History Consultation
* FR-10 Administrative Dashboard

## 5. Non-Functional Requirements

Security:
* Password encryption with bcrypt
* JWT with expiration
* Role-based access control
* Protection against SQL injection

Performance:

* The system must support at least 50 concurrent users
* Average response time must not exceed 3 seconds

Availability:

* 95% uptime in a local environment

Confidentiality:

* Protected medical data
* Role-based restricted access

## 6. Data Model (Required):

Must include an entity-relationship diagram with entities.

**Data Model (Entities):**

* Patient
* Doctor
* Specialty
* Appointment
* MedicalHistory
* Role
* User

## 7. Project Management

Scrum methodology with defined sprints and mandatory use of Git Flow.

## 8. Deliverables

Source code, documentation, demo video, diagrams, and technical manual.

**Important Academic Note**

The project **will NOT be evaluated as complete** if it does not include:

* [Software architecture diagram.](https://github.com/ADSO001/ADSO_3231252_001/wiki/Architecture-diagram.)
* [Components' diagram.](https://github.com/ADSO001/ADSO_3231252_001/wiki/Components%27-diagram.)
* [Deployment diagram.](https://github.com/ADSO001/ADSO_3231252_001/wiki/Deployment-diagram.)
* [UML class diagram.](https://github.com/ADSO001/ADSO_3231252_001/wiki/UML-class-diagram.)
* [Entity‐Relationship Diagram (ERD).](https://github.com/ADSO001/ADSO_3231252_001/wiki/Entity%E2%80%90Relationship-Diagram-%28ERD%29.)
* [Context diagram.](https://github.com/ADSO001/ADSO_3231252_001/wiki/Context-diagram.)
* [Sequence diagram.](https://github.com/ADSO001/ADSO_3231252_001/wiki/Sequence-diagram.)

Each diagram must:

* Be explained
* Be consistent with the code
* Match the implemented data model

## 9. User Stories (Minimum Backlog)
- [[UHW01 ‐ Patient registration.]]
- [[UHW02 ‐ Medical registration.]]
- [[UHW03 ‐ User login.]]
- [[UHW04 ‐ main dashboard ‐ admin view.]]
- [[UHW05 ‐ Patient management ‐ admin view.]]
- [[UHW06 ‐ Appointments ‐ patient view.]]
- [[UHW07 ‐ Reschedule an appointment ‐ patient view.]]
- [[UHW08 ‐ Medical history ‐ admin view.]]
- [[UHW09 ‐ Cancel an appointment ‐ patient view.]]
- [[UHW10 ‐ Management of specialties ‐ Admin view.]]
- [[UHW11 ‐ Medical history ‐ patient view.]]
- [[UHM12 ‐ Dashboard menu ‐ admin view.]]
- [[UHW13 ‐ Current schedule – Doctor view.]]
- [[UHW14 ‐ Next appointments ‐ Doctor view.]]
- [[UHW15 ‐ Appointments history ‐ Doctor view.]]
- [[UHW16 ‐ Make an appointment ‐ Patient view.]]
- [[UHW17 ‐ Appointments ‐ admin view.]]
- [[UHW18 ‐ General schedule ‐ admin view.]]
- [[UHW19 ‐ Create a medical record ‐ Doctor view.]]
- [[UHW20 ‐ Recover password.]]

Fibonacci estimation required.

## 10. Assumptions and Limitations
* Does not include integration with real EPS (health providers)
* Does not include real payments
* Does not include advanced clinical history





