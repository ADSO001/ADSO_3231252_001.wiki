# HU-01 - Patient record.
| Identifier| HU-01 | 
|-----------|------|
| Name |Patient record|
|Description | As patient, I want to sign up an online account so that I can manage my health information.|
| Acceptance criteria | 1. The system should allow the patient to select his roll and enter full name, email, phone number, password, confirm password, date of birth by a display bar, gender by a display bar, address, type of personal ID by a display bar, ID number, and emergency phone number. <br> 2. All required fields must be validated before creating the account.<br> 3. The email should be uniqued and not previously registered.<br> 4. The password must meet defined security requirements: min 8-max 12, a cap letter, and a special character.<br> 5. The system must display an error message if any required field is empty or invalid.<br> 6. The patient account must be created inmediately after successful validation.<br> 7. The patient must be able to log in after registration.<br> 8. The system must store the password.|
| Mockups |PNG / LINK|
|Autor| @vinasco467|



# HU-02 - Medical record.
| Identifier| HU-02 | 
|-----------|------|
| Name |Registration and approval of doctor|
|Description | As a doctor, I want to sing up an online account to manage my patients' appointments and health history.|
| Acceptance criteria |1. The system should allow the doctor to enter full name, ID number, email, password, medical specialization, professional license number and years of experience.<br> 2. All required fields must be filled and validated before submitting the application.<br> 3. Medical specialization, professional license number, and year of experience must be .<br> 4. The "Years of experience" field must accept only numeric values greater than or equal to zero.<br>  5. The email should be unique and not previously registered.<br> 6. The password must meet defined security requirements.<br> 7. The registration button must display “Submit Application” instead of “Register”.<br> 8. After submiting the application, the doctor account must be set to “Pending Approval” status.<br> 9. The doctor must not be able to log in until the account is approved by an administrator.<br> 10. The system must notify the doctor that the application has been successfully submitted and is waiting for approval.<br> 11. The system must store the password securely.<br> 12. The system must store all professional information for administrative verification purposes.|
| Mockups |PNG / LINK|
|Autor| @vinasco467 @calvoleo29|



# HU-03 - User login. 
| Identifier| HU-03 | 
|-----------|------|
| Name |User login.|
|Description |As a registered user, I want to log into the system so that I can access my account according to my role and permissions.|
| Acceptance criteria |1. The system must allow users to enter their registered email and password.<br> 2. Both fields must be filled in. <br> 3. The system must validate that the email exists in the database.<br> 4. The system must validate that the password matches the encrypted password stored in the system.<br> 5. If the credentials are incorrect, the system must display an error message.<br> 6. If the user is a Patient, the system must allow him to access the account after successful authentication. <br> 7. If the user is a Doctor with “Pending Approval” status, the system must deny access and display a message indicating that the account is under review.<br> 8. The system must redirect users to the appropriate dashboard based on their role. <br> 9. The system must create a secure session after successful login.<br> 10. The system must include a logout option to securely end the session.|
| Mockups |PNG / LINK|
|Autor| @vinasco467 @calvoleo29|


# HU-04 - Administrator main dashboard.
| Identifier| HU04 | 
|-----------|------|
| Name |Administrator main dashboard|
|Description |As an administrator, I want to access a main dashboard with key system metrics so that I can monitor the overall performance of the platform.|
|Acceptance criteria|1. The dashboard shows the total number of registered patients.<br> 2. The dashboard shows the number of active doctors.<br> 3.It includes today’s scheduled appointments.<br> 4. It includes the total appointments for the current month.<br> 5. Confirmation performance rates are visible.<br> 6. Confirmation channels used by patients are displayed.<br> 7. A list of today’s appointments appears with their current status.<br> 8. Data is updated automatically when the page loads.|
|Mockups|PNG/LINK|
|Autor| @vinasco467|




# HU-05 - Make an appointment.
| Identifier| HU-05 | 
|-----------|------|
| Name |Make an appointment|
|Description | As an user, I want to to make an appointment with a health professional|
| Acceptance criteria | 1. The section will require a "New Appointment" button.<br>2. It must display confirmed appointments and those pending acceptance.<br>3. It will include a search bar, where users can search by patient, doctor, or reason for the appointment.<br>4. It will allow viewing the details of each appointment, whether confirmed or pending.<br>5. It must include the page’s default left-side menu.<br>6. In each appointment, the following must be displayed: the patient’s name, the doctor’s name who will attend them, and the reason for the consultation.<br>7. It must include a small dropdown menu in which appointments can be filtered by: All Statuses, Scheduled, Confirmed, Completed, Canceled, No-Show.|
| Mockups |PNG/LINK|
|Autor| @vinasco467|



# HU-06 - Cancel Appointment.
| Identifier| HU06 | 
|-----------|------|
| Name |Cancel Appointment|
|Description |As an administrator, I want to cancel a medical appointment so that the schedule remains accurate and the time slot becomes available again.|
|Acceptance criteria|1. The administrator can select a scheduled appointment.<br> 2. An option to cancel the appointment is available.<br> 3. The system asks for confirmation before completing the cancellation.<br> 4. The appointment status changes to “Cancelled”.<br> 5. The time slot becomes available again in the schedule.<br> 6. The patient receives a notification about the cancellation.<br> 7. The cancellation is recorded in the appointment history.|
|Mockups|PNG/LINK|
|Autor| @vinasco467|




# HU## - TEMPLATE.
| Identifier| HU## | 
|-----------|------|
| Name |Patient record|
|Description | |
| Acceptance criteria | |
| Mockups ||
|Autor| @vinasco467|

##Review
|Criteria| Comment| Done by |
|-|-|-|
| Complete | |@calvoleo29|
| Consistent | |@calvoleo29|
|Negotiable| | @calvoleo29|
|valuable||@calvoleo29|
|Estimable||@calvoleo29|
|Short||@calvoleo29|
| verifiable| |@calvoleo29|

HU-01 Registro de Paciente
HU-02 Registro de Médico
HU-03 Login Seguro
HU-04 Gestión de Disponibilidad
HU-05 Agendar Cita
HU-06 Cancelar Cita
HU-07 Reprogramar Cita
HU-08 Notificación Recordatorio
HU-09 Historial Médico
HU-10 Dashboard Administrativo
HU-11 Gestión de Especialidades

-------------------------------------------------------------------------------------------------