This sequence diagram shows the main user flow in SIGCMI across the **Patient**, **Web App (Express / Pug)**, **Database (PostgreSQL)**, **Email Service (SMTP)**, and **Doctor**:

1. **Login**: The patient submits credentials, the app queries PostgreSQL, and either displays an error message (if credentials are invalid or the account is unconfirmed/inactive) or sets a JWT session cookie and opens the Patient Panel.
2. **Check Availability**: The patient selects a doctor and the app queries the doctor's schedule and booked slots to display available times.
3. **Request Appointment**: The patient submits date, time, and reason; the app verifies availability, saves the appointment in `pendiente` status, and triggers an email to the doctor with Accept / Reject links.
4. **Doctor Decision**: The doctor accepts or rejects the appointment (from the email link or Medical Panel), updating its status (`confirmada` / `cancelada`) in PostgreSQL and sending a status notification email to the patient.

<br>
Version 1
<br>

![347fa10a-f4fd-47ca-b24b-6054db7333bc](https://github.com/user-attachments/assets/9ad31a12-7789-45b7-9897-f7b79f522b67)
<br>

Version 2 (Current)
<br>

![Sequence Diagram Version 2](diagrams/sequence-diagram-v2.drawio.svg)
