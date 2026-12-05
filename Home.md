# 🏥🧑‍💻 Integrated Medical Appointment Management System (SIGCMI) 🧑‍💻🏥

## 1. Introduction
SIGCMI is a web platform built with **Node.js, Express, Pug, Tailwind CSS, PostgreSQL (Sequelize), and Nodemailer (SMTP)** for the comprehensive management of medical appointments in healthcare centers, allowing:

* Patient registration and email confirmation
* Doctor registration with document verification and administrative approval
* Appointment scheduling, cancellation, and rescheduling
* Automatic email confirmations and appointment status notifications
* Basic medical records with PDF export
* Administrative panel with metrics and user account management

This system allows for:

* Roles (`paciente`, `medico`, `admin`)
* Robust security (`bcrypt`, JWT cookies, CSRF protection)
* Availability management
* Email notifications (SMTP / Mailtrap)
* Concurrency and schedule collision control
* Sensitive medical data management and clinical history preservation

## 2. System Scope

The system allows:
* User registration, email confirmation, and authentication
* Profile management (Patient and Doctor)
* Medical scheduling with availability by time slot
* Appointment booking, confirmation, cancellation, and rescheduling
* Automatic email notifications (SMTP)
* Clinical history recording and PDF download
* Administrative panel and metrics dashboard

It does not include:
* Actual billing or online payments
* Integration with external Health Insurance Companies (EPS)
* WhatsApp or native mobile push notifications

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
* FR-08 Automatic Email Notification (SMTP)
* FR-09 Medical History Consultation & PDF Export
* FR-10 Administrative Dashboard

## 5. Non-Functional Requirements

Security:
* Password encryption with bcrypt
* JWT with expiration stored in HTTP-only cookies
* Role-based access control
* CSRF protection and SQL injection prevention via Sequelize ORM

Performance:
* The system must support at least 50 concurrent users
* Average response time must not exceed 3 seconds

Availability:
* 95% uptime in a local environment

Confidentiality:
* Protected medical data
* Role-based restricted access

## 6. Data Model (Implemented in PostgreSQL):

The required domain concepts (`User`, `Role`, `Patient`, `Doctor`, `Specialty`, `Appointment`, and `MedicalHistory`) are implemented in **PostgreSQL** across **3 tables**:

* **`usuarios`**: Consolidates User, Role (`rol`), Patient, Doctor, Admin, and Specialty (`especialidad`) using Single Table Inheritance.
* **`citas`**: Stores appointments (`UUID` primary key) linking patient and doctor (`paciente_id`, `medico_id`) with date, time, status, and archived snapshots.
* **`historias_clinicas`**: Stores medical history records linked to the appointment (`cita_uuid`), patient (`paciente_id`), and doctor (`medico_id`), with structured `JSONB` clinical data and `ON DELETE SET NULL` history preservation.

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
- [[UHW07 ‐ Appointments ‐ admin view.]]
- [[UHW08 ‐ Recover password.]]
- [[UHW09 ‐ General schedule ‐ admin view.]]
- [[UHW10 ‐ Management of specialties ‐ Admin view.]]
- [[UHW11 ‐ Medical history ‐ patient view.]]
- [[UHW12 ‐ Make an appointment ‐ Patient view.]]
- [[UHW13 ‐ Current schedule – Doctor view.]]
- [[UHW14 ‐ Next appointments ‐ Doctor view.]]
- [[UHW15 ‐ Appointments history ‐ Doctor view.]]
- [[UHW16 ‐ list of doctors ‐ Admin view.]]
- [[UHW17 ‐ Landing page ‐ Public view.]]
- [[UHW18 ‐ Profile management ‐ Patient and Doctor view.]]
- [[UHW19 ‐ Account configuration ‐ Admin view.]]
- [[UHW20 ‐ Archived clinical histories ‐ Admin view.]]
- [[UHW21 ‐ Email appointment decision ‐ Doctor view.]]
- [[UHW22 ‐ Superadmin record deletion ‐ Superadmin view.]]
- [[UHW23 ‐ Help center ‐ Public and user view.]]

## 10. Assumptions and Limitations
* Does not include integration with real EPS (health providers)
* Does not include real payments
* Uses email notifications (SMTP / Mailtrap) instead of WhatsApp or mobile push
