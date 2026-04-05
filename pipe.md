# HU## - TEMPLATE.

| Identifier | HU## |
|------------|------|
| Name | Login – User |
| Description | As a user (doctor or patient), I want to log into the system so that I can securely access my account |
| Acceptance criteria | 1. The system must allow users to enter their registered email and password. <br> 2. Both fields must be required. <br> 3. The system must validate that the email exists in the database. <br> 4. The system must validate that the password matches the encrypted password stored in the system. <br> 5. If the credentials are incorrect, the system must display an error message. <br> 6. If the user is a Patient, the system must allow access after successful authentication. <br> 7. If the user is a Doctor with “Pending Approval” status, the system must deny access and display a message indicating that the account is under review. <br> 8. The system must redirect users to the appropriate dashboard based on their role. <br> 9. The system must create a secure session after successful login. <br> 10. The system must include a logout option to securely end the session. |
| Mockups | SIGCMI login screen with user type selection (Doctor / Patient), email and password fields, login button and create account button |
| Autor | felipxco |


# HU## - TEMPLATE.

| Identifier | HU## |
|------------|------|
| Name | Create Account – Patient |
| Description | As a patient, I want to create an account in the system so that I can access medical services and manage my appointments |
| Acceptance criteria | 1. The system must allow the patient to select the user type as "Patient". <br> 2. The system must require the user to fill in all personal information fields (names, surnames, email, phone number, password, confirm password, date of birth, gender, document type, document number, address, emergency contact). <br> 3. The system must validate that all required fields are completed. <br> 4. The system must validate that the email is not already registered in the database. <br> 5. The system must validate that the password meets security requirements (minimum 8–12 characters, including uppercase, lowercase, and special character). <br> 6. The system must validate that the password and confirm password fields match. <br> 7. The system must validate the format of the email and phone number. <br> 8. The system must allow the user to select options from dropdown fields (gender, document type). <br> 9. The system must store the patient information securely in the database. <br> 10. After successful registration, the system must allow the patient to log in or redirect to the login screen. |
| Mockups | |
| Autor | felipxco | 
	

# HU## - TEMPLATE.

| Identifier | HU## |
|------------|------|
| Name | Create Account – Doctor |
| Description | As a doctor, I want to create an account in the system so that I can offer my services and manage my medical appointments |
| Acceptance criteria | 1. The system must allow the user to select the user type as "Doctor". <br> 2. The system must require the user to complete all personal information fields (names, surnames, email, phone number, password, confirm password, date of birth, gender, document type, document number, address). <br> 3. The system must require additional professional information (specialty, professional license number, years of experience). <br> 4. The system must allow the doctor to upload professional verification documents (license or supporting documents). <br> 5. The system must validate that all required fields are completed. <br> 6. The system must validate that the email is not already registered in the database. <br> 7. The system must validate that the password meets security requirements (minimum 8–12 characters, including uppercase, lowercase, and special character). <br> 8. The system must validate that the password and confirm password fields match. <br> 9. The system must validate the format of the email and phone number. <br> 10. The system must store the doctor’s information securely in the database. <br> 11. After registration, the doctor’s status must be set to "Pending Approval". <br> 12. The system must display a message indicating that the account will be reviewed before activation. |
| Mockups | |
| Autor | felipxco |


# HU## - TEMPLATE.

| Identifier | HU## |
|------------|------|
| Name | Main Menu – Administrator |
| Description | As an administrator, I want to access a main menu so that I can manage the different system functionalities |
| Acceptance criteria | 1. The system must display a main menu accessible from the administrator dashboard. <br> 2. The menu must include the following options: "Panel principal", "Agenda de citas", "Pacientes", "Médicos", "Verificar médicos", and "Horarios". <br> 3. The system must allow the administrator to select any menu option. <br> 4. The system must redirect the administrator to the corresponding section when an option is selected. <br> 5. The system must highlight the currently selected option. <br> 6. The menu must display active administrator information (name or role). <br> 7. The system must restrict access to this menu only to users with the administrator role. <br> 8. The system must allow closing the menu or returning to the main dashboard. |
| Mockups | |
| Autor | felipxco |


# HU## - TEMPLATE.

| Identifier | HU## |
|------------|------|
| Name | Dashboard – Administrator |
| Description | As an administrator, I want to view a dashboard with system metrics so that I can monitor the performance and activity of the platform |
| Acceptance criteria | 1. The system must display the main dashboard after the administrator logs in. <br> 2. The dashboard must include summary cards with the following labels: "Total pacientes", "Médicos activos", "Citas hoy", and "Citas del mes". <br> 3. Each summary card must display a numeric value corresponding to the metric. <br> 4. The system must display a section called "Tasas de rendimiento" including "Tasa de confirmación" and "Tasa de inasistencia". <br> 5. The system must visually represent performance rates (e.g., progress bars). <br> 6. The dashboard must include a section called "Canales de confirmación"  "WhatsApp", "Email", "Teléfono" y "Manual". <br> 7. The system must display percentages for each confirmation channel. <br> 8. The dashboard must include a list of "Citas de hoy" showing scheduled appointments. <br> 9. Each appointment must display time, patient name, and status (example, "Confirmado", "Pendiente"). <br> 10. The system must include the title "Panel principal" visible at the top. <br> 11. The system must allow access to the side menu from the dashboard. |
| Mockups | |
| Autor | |