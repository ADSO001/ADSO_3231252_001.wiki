| Identifier | UHW12 |
|---|---|
| Name | Make an appointment (Patient view) |
| Pug View(s) & Routes | `views/patientPanel.pug`, `views/patientScheduleAppointment.pug`, `views/appointmentDecision.pug` (`GET /patientPanel?especialidad=...`, `GET /paciente/agendar`, `POST /citas/crear`) |
| Description | As a patient, I want to filter approved specialists, inspect their weekly availability, and book an appointment online so that I can receive timely medical care. |
| Acceptance criteria | 1. Specialist discovery (`views/patientPanel.pug`): The `Buscar especialistas` tab must allow filtering approved active doctors by specialty and selecting a doctor to open their schedule (`/paciente/agendar?medicoId=:id`).<br>2. Weekly availability grid (`views/patientScheduleAppointment.pug`): Must display a doctor selector, week navigation, and available time slots derived from `horarios_detalle` (supporting multiple daily blocks) excluding occupied slots and times within less than 12 hours.<br>3. Booking form: Must include selected doctor, date, time, consultation reason (`motivo`), Cancel/Back link (`/patientPanel`), CSRF token (`_csrf`), and Schedule Appointment submit button (`POST /citas/crear`).<br>4. Server-side validation: Must verify active accounts, 12-hour advance rule, doctor schedule range, and absence of hourly collisions (`pendiente` or `confirmada`).<br>5. Notifications & pending approval: Creating an appointment saves it in `pendiente` status with a 7-day SHA-256 one-time decision token, sends an email (`emailNuevaSolicitudCita`) with Accept/Reject links (`views/appointmentDecision.pug`) plus a WhatsApp alert to the doctor, and sends a pending-request WhatsApp notification to the patient.<br>6. UI consistency: Supports dark mode, 5 languages, mobile responsiveness, and the circular SIGCMI favicon. |
| Mockup Web | <img width="608" height="550" alt="image" src="https://github.com/user-attachments/assets/28b1366d-be01-4908-9b18-5bfe0c37823f" /> |
| Mockup Mobile | <img width="459" height="458" alt="image" src="https://github.com/user-attachments/assets/76687f41-de96-454c-8de9-82decacbe150" /> |
| Autor | @vinasco467 |

## Review
| Criteria | Comment | Done by |
|---|---|---|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Short | | |
| Verifiable | | |
