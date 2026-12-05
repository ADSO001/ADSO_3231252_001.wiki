| Identifier | UHW07 (Reschedule) |
|---|---|
| Name | Reschedule an appointment (Patient view) |
| Pug View(s) & Routes | `views/patientScheduleAppointment.pug`, `views/patientPanel.pug` (`GET /paciente/agendar?reprogramarId=:id`, `POST /citas/:id/reprogramar`) |
| Description | As a patient, I want to reschedule an existing pending or confirmed appointment to a new available time slot if I cannot attend on the original date. |
| Acceptance criteria | 1. Current appointment context: Opening `/paciente/agendar?reprogramarId=:id` must load and display the appointment being rescheduled along with the assigned doctor's weekly multi-slot schedule grid.<br>2. Ownership & status validation: The server must verify that the appointment belongs to the authenticated patient (`cita.paciente_id === req.usuario.id`) and is in `pendiente` or `confirmada` status.<br>3. Availability & time rules: The system must reject past dates, slots with less than 12 hours of advance notice, hours outside the doctor's configured `horarios_detalle`, and slots already occupied by another active appointment.<br>4. Confirmation & CSRF protection: The patient must confirm the new date and time before submitting `POST /citas/:id/reprogramar` with a valid CSRF token.<br>5. Persistence & notifications: Once saved in PostgreSQL, the updated date and time must appear immediately in `views/patientPanel.pug`, reset `recordatorio_enviado` to `false`, and trigger a WhatsApp rescheduling notification.<br>6. UI consistency: Supports dark mode, 5 languages, mobile responsiveness, and the circular SIGCMI favicon. |
| Mockup Web | <img width="900" alt="Reschedule appointment web view" src="mockups/uhw07-reschedule-web.png" /> |
| Mockup Mobile | <img width="320" alt="Reschedule appointment mobile view" src="mockups/uhw07-reschedule-mobile.png" /> |
| Autor | @Vinasco467 |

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
