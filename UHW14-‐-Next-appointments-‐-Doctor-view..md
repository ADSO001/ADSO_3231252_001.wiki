| Identifier | UHW14 |
|---|---|
| Name | Upcoming Appointments & Requests (Doctor view) |
| Pug View(s) & Routes | `views/medicalPanel.pug`, `views/medicalSchedule.pug`, `views/appointmentDecision.pug` (`GET /medicalPanel`, `GET /medico/mi-agenda`, `POST /medico/citas/:id/estado`, `GET/POST /citas/responder-correo/:token/:decision`, `POST /citas/:id/reprogramar`) |
| Description | As a doctor, I want to review pending appointment requests and upcoming scheduled appointments so that I can accept, reject, or reschedule consultations in advance. |
| Acceptance criteria | 1. Shared panel navigation: Must maintain the doctor header (`Mi perfil`, `Mi agenda semanal`, `Ayuda`, `Cerrar sesión`), live counters (`Citas hoy`, `Próximas citas`, `Consultas totales`), and 4 section tabs (`Solicitudes de citas`, `Agenda del día`, `Próximas citas`, `Historias clínicas`).<br>2. Pending requests (`Solicitudes de citas`): Must display pending appointment requests with patient details, date, time, and reason, allowing the doctor to Accept (`confirmada`) or Reject (`cancelada`) directly from the panel (`POST /medico/citas/:id/estado` with CSRF) or via one-time email links (`views/appointmentDecision.pug`).<br>3. Upcoming appointments (`Próximas citas`): Must list future non-completed appointments (`fecha > today`) with patient details, status, `Atender Paciente` button (for confirmed appointments), and `Reprogramar` modal (`#modalReprogramar` -> `POST /citas/:id/reprogramar`).<br>4. Weekly calendar (`views/medicalSchedule.pug`): Must allow navigating week by week (`GET /medico/mi-agenda?fecha=...`, protected by `protegerRuta` + `rutaMedico`) to visualize pending and confirmed slots.<br>5. Automatic patient notifications: Confirming, rejecting, or rescheduling an appointment must notify the patient via email (`emailEstadoCitaPaciente`) and WhatsApp (`enviarNotificacionCitaWhatsApp`).<br>6. UI consistency: Supports dark mode, 5 languages, mobile drawer navigation, and the circular SIGCMI favicon. |
| Mockup Web | <img width="1121" height="752" alt="image" src="https://github.com/user-attachments/assets/0df31c18-f110-47c8-a1a2-bef0b9850fec" /> |
| Mockup Mobile | <img width="493" height="972" alt="image" src="https://github.com/user-attachments/assets/0b279fe5-9377-44af-b1cb-06022019cd39" /> |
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
