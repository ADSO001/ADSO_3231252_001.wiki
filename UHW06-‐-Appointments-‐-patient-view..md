| Identifier | UHW06 |
|---|---|
| Name | Patient panel (My Appointments) |
| Pug View(s) & Routes | `views/patientPanel.pug`, `views/miPerfil.pug`, `views/help.pug` (`GET /patientPanel`, `POST /citas/:id/cancelar`, `GET/POST /mi-perfil`, `GET /help`) |
| Description | As a patient, I want to access my personal portal to view my scheduled appointments, reschedule or cancel them, browse specialists, and consult my medical history. |
| Acceptance criteria | 1. Header & navigation: Must display the SIGCMI logo, patient identification, responsive mobile drawer, and action buttons for Profile (`/mi-perfil`), Help (`/help`), and Log Out (`/cerrar-sesion`).<br>2. KPI counters: Must display live database counters for Available Specialists (`Especialistas Disponibles`), Upcoming Appointments (`Próximas citas`), and Medical History records (`Historial médico`).<br>3. Tabbed navigation: Must provide three tabs — My Appointments (`Mis citas`), Find Specialists (`Buscar especialistas`), and Medical History (`Historial médico`).<br>4. Appointment cards: Each appointment must show date, time, doctor name, specialty, consultation reason, and status badge (`pendiente`, `confirmada`, `cancelada`, `completada`).<br>5. Reschedule action: Pending or confirmed appointments must include a "Reschedule" action redirecting to `views/patientScheduleAppointment.pug` (`/paciente/agendar?reprogramarId=:id`) with availability and 12-hour advance validation.<br>6. Cancel action: Pending or confirmed appointments must include a "Cancel" button that opens a confirmation dialog (`notificaciones.js`), sends a CSRF-protected `POST /citas/:id/cancelar` request validating ownership, updates status to `cancelada`, and triggers a WhatsApp cancellation notification.<br>7. Security & UI: Protected by `protegerRuta`, excluding sensitive doctor fields (`password`/`token`), with dark mode, 5-language support, and the circular SIGCMI favicon. |
| Mockup Web | <img width="1118" height="758" alt="image" src="https://github.com/user-attachments/assets/d74043ee-fdbc-4c18-b058-db32bb6b3c30" /> |
| Mockup Mobile | <img width="491" height="919" alt="image" src="https://github.com/user-attachments/assets/d7ffb8f5-2a9e-4247-afba-f46ec9fa9dae" /> |
| Mockups pop-up | <img width="938" height="766" alt="image" src="https://github.com/user-attachments/assets/1769456e-ce5a-4987-8041-eb5e4e5ad000" /> |
| Mockups pop-up | <img width="574" height="465" alt="image" src="https://github.com/user-attachments/assets/5f916151-9138-4548-887b-bb04ba8f7840" /> |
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
