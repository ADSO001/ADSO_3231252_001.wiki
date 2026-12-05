| Identifier | UHW06 |
|---|---|
| Name | Patient panel (My Appointments) |
| Pug View(s) & Routes | `views/patientPanel.pug`, `views/miPerfil.pug`, `views/help.pug` (`GET /patientPanel`, `POST /citas/:id/cancelar`, `GET/POST /mi-perfil`, `GET /help`) |
| Description | As a patient, I want to access my personal portal to view my scheduled appointments, reschedule or cancel them, browse specialists, and consult my medical history. |
| Acceptance criteria | 1. Header & navigation: Must display the SIGCMI logo, patient identification, responsive mobile drawer, and action buttons for Profile (`/mi-perfil`), Help (`/help`), and Log Out (`/cerrar-sesion`).<br>2. KPI counters: Must display live database counters for Available Specialists (`Especialistas Disponibles`), Upcoming Appointments (`Próximas citas`), and Medical History records (`Historial médico`).<br>3. Tabbed navigation: Must provide three tabs — My Appointments (`Mis citas`), Find Specialists (`Buscar especialistas`), and Medical History (`Historial médico`).<br>4. Appointment cards: Each appointment must show date, time, doctor name, specialty, consultation reason, and status badge (`pendiente`, `confirmada`, `cancelada`, `completada`).<br>5. Reschedule action: Pending or confirmed appointments must include a "Reschedule" action redirecting to `views/patientScheduleAppointment.pug` (`/paciente/agendar?reprogramarId=:id`) with availability and 12-hour advance validation.<br>6. Cancel action: Pending or confirmed appointments must include a "Cancel" button that opens a confirmation dialog (`notificaciones.js`), sends a CSRF-protected `POST /citas/:id/cancelar` request validating ownership, updates status to `cancelada`, and triggers a WhatsApp cancellation notification.<br>7. Security & UI: Protected by `protegerRuta`, excluding sensitive doctor fields (`password`/`token`), with dark mode, 5-language support, and the circular SIGCMI favicon. |
| Mockup Web | <img width="900" alt="Patient appointments panel web view" src="mockups/uhw06-web.png" /> |
| Mockup Mobile | <img width="320" alt="Patient appointments panel mobile view" src="mockups/uhw06-mobile.png" /> |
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
