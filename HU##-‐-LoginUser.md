HU## - LoginUser.

| Identifier | HU## |
|------------|------|
| Name | User login|
| Description | As a user (doctor or patient), I want to log into the system so that I can securely access my account |
| Acceptance criteria | 1. The system must allow users to enter their registered email and password. <br> 2. Both fields must be required. <br> 3. The system must validate that the email exists in the database. <br> 4. The system must validate that the password matches the encrypted password stored in the system. <br> 5. If the credentials are incorrect, the system must display an error message. <br> 6. If the user is a Patient, the system must allow access after successful authentication. <br> 7. If the user is a Doctor with “Pending Approval” status, the system must deny access and display a message indicating that the account is under review. <br> 8. The system must redirect users to the appropriate dashboard based on their role. <br> 9. The system must create a secure session after successful login. <br> 10. The system must include a logout option to securely end the session. |
| Mockups |  |
| Autor | felipxco |