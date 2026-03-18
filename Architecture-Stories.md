# HU-01 - Patient record.
| Identifier| HU-01 | 
|-----------|------|
| Name |Patient record|
|Description | As patient, I want to sign up an online account so that I can manage my health information.|
| Acceptance criteria | 1. The system should allow the patient to select his roll and enter full name, email, phone number, password, confirm password, date of birth by a display bar, gender by a display bar, address, type of personal ID by a display bar, ID number, and emergency phone number. <br> 2. All required fields must be validated before creating the account.<br> 3. The email should be uniqued and not previously registered.<br> 4. The password must meet defined security requirements: min 8-max 12, a cap letter, and a special character.<br> 5. The system must display an error message if any required field is empty or invalid.<br> 6. The patient account must be created inmediately after successful validation.<br> 7. The patient must be able to log in after registration.<br> 8. The system must store the password.|
| Mockups |PNG / LINK|
|Autor| @vinasco467|

## Review
|Criteria| Comment| Done by |
|-|-|-|
| Complete | It's complete because we added the process that the patient should go through when signing in a new account; also, we're considering the errors and how to fix them.|@calvoleo29|
| Consistent | It's the history for the patient to create the online account, it shouldn't be duplicated since this process should be done only one time.|@calvoleo29|
|Negotiable| The history can be updated by the master and developers to find the most intuitive and easies way for the patients to go through the registration process.| @calvoleo29|
|valuable|The patient will be able to access an online account and use the services provided by the health company|@calvoleo29|
|Estimable| It has the enough information for the developers to calculate the required time to build it|@calvoleo29|
|Short|A good developer can get it done by 1 week and a half.|@calvoleo29|
| verifiable| It's verifiable by creating the online account and saving the patient information on the system, if it doesn't appear on the data base or on the software, it'd mean the software is not working. |@calvoleo29|




# HU-02 - Medical record.
| Identifier| HU-02 | 
|-----------|------|
| Name |Registration and approval of doctor|
|Description | As a doctor, I want to sing up an online account to manage my patients' appointments and health history.|
| Acceptance criteria |1. The system should allow the doctor to enter full name, ID number, email, password, medical specialization, professional license number and years of experience.<br> 2. All required fields must be filled and validated before submitting the application.<br> 3. Medical specialization, professional license number, and year of experience must be .<br> 4. The "Years of experience" field must accept only numeric values greater than or equal to zero.<br>  5. The email should be unique and not previously registered.<br> 6. The password must meet defined security requirements.<br> 7. The registration button must display “Submit Application” instead of “Register”.<br> 8. After submiting the application, the doctor account must be set to “Pending Approval” status.<br> 9. The doctor must not be able to log in until the account is approved by an administrator.<br> 10. The system must notify the doctor that the application has been successfully submitted and is waiting for approval.<br> 11. The system must store the password securely.<br> 12. The system must store all professional information for administrative verification purposes.|
| Mockups |PNG / LINK|
|Autor| @vinasco467 @calvoleo29|


## Review
|Criteria| Comment| Done by |
|-|-|-|
| Complete | It's complete since the doctor will be able to go through the registration process, and the site will show him any error and how to fix it, also, the doctor will be informed about the application should be checked by the admin.  |@calvoleo29|
| Consistent |It's an unique history, so it won't be associated to any users' history |@calvoleo29|
|Negotiable|It's negotiable, so we can explore the easiest way to build it with the developers | @calvoleo29|
|valuable|By using this, the admin will be able to get the doctors added to the system, so they will be working for the company and making money.|@calvoleo29|
|Estimable| The history has the enough information for the developers to calculate the estimated time to build it.|@calvoleo29|
|Short|It can be done in just one sprint.|@calvoleo29|
|Verifiable|The system will create the application and submit it to the admin within the first 10 minutes, so the admin wil be able to review it and accept the application.|@calvoleo29|

# HU-03 - User login. 
| Identifier| HU-03 | 
|-----------|------|
| Name |User login.|
|Description |As a registered user, I want to log into the system so that I can access my account according to my role and permissions.|
| Acceptance criteria |1. The system must allow users to enter their registered email and password.<br> 2. Both fields must be filled in. <br> 3. The system must validate that the email exists in the database.<br> 4. The system must validate that the password matches the encrypted password stored in the system.<br> 5. If the credentials are incorrect, the system must display an error message.<br> 6. If the user is a Patient, the system must allow him to access the account after successful authentication. <br> 7. If the user is a Doctor with “Pending Approval” status, the system must deny access and display a message indicating that the account is under review.<br> 8. The system must redirect users to the appropriate dashboard based on their role. <br> 9. The system must create a secure session after successful login.<br> 10. The system must include a logout option to securely end the session.|
| Mockups |PNG / LINK|
|Autor| @vinasco467 @calvoleo29|

## Review
|Criteria| Comment| Done by |
|-|-|-|
| Complete | The history user is complete since we are describing the process to access the account and how the site will handle any error when entering the user information |@calvoleo29|
| Consistent | It's an unique history, so it won't be associated to any users' history |@calvoleo29|
|Negotiable| We can explore options with the developers, so it is negotiable | @calvoleo29|
|valuable| The users will be able to log in and make appointments, so the owner will be earning money by every appointment made |@calvoleo29|
|Estimable|The team will be able to calculate the time to get it done, based on the requirements of the history|@calvoleo29|
|Short|This user history can be done in 2 weeks or less.|@calvoleo29|
| verifiable| It is testable by entering the right log info and acessing the account without gtting a password error |@calvoleo29|
-------------------------------------------------------------------------------------------------------------

# HU-04 - TEMPLATE.
| Identifier| HU-04 | 
|-----------|------|
| Name |Patient record|
|Description | |
| Acceptance criteria | |
| Mockups ||
|Autor| @vinasco467|

Review
|Criteria| Comment| Done by |
|-|-|-|
| Complete | |@calvoleo29|
| Consistent | |@calvoleo29|
|Negotiable| | @calvoleo29|
|valuable||@calvoleo29|
|Estimable||@calvoleo29|
|Short||@calvoleo29|
| verifiable| |@calvoleo29|

--------------------------------------------------------------------------------------------------


# HU## - TEMPLATE.
| Identifier| HU## | 
|-----------|------|
| Name |Patient record|
|Description | |
| Acceptance criteria | |
| Mockups ||
|Autor| @vinasco467|

Review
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