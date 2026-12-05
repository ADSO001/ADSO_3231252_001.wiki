| Identifier | UHW13 |
|---|---|
| Name | Today's Schedule & Clinical Attention (Doctor view) |
| Pug View(s) & Routes | `views/medicalPanel.pug`, `views/medicalSchedule.pug` (`GET /medicalPanel`, `GET /medico/mi-agenda`, `POST /medico/historia-clinica`, `POST /citas/:id/reprogramar`) |
| Description | As a doctor, I want to view my appointments for today and complete the outpatient clinical history with my handwritten signature so that I can manage daily consultations accurately. |
| Acceptance criteria | 1. Header & navigation: Must display the SIGCMI logo, doctor profile info, responsive mobile drawer, and links for Profile (`/mi-perfil`), Weekly Schedule (`/medico/mi-agenda` -> `views/medicalSchedule.pug`), Help (`/help`), and Log Out (`/cerrar-sesion`).<br>2. KPI counters & tabs: Must display live counters (`Citas hoy`, `Próximas citas`, `Consultas totales`) and 4 tabs: Pending Requests (`Solicitudes de citas` with badge counter), Today's Schedule (`Agenda del día`), Upcoming Appointments (`Próximas citas`), and Clinical Histories (`Historias clínicas`).<br>3. Today's Schedule section: Must list today's non-completed appointments with patient details, time, reason, status, Reschedule button (`#modalReprogramar`), and "Attend Patient" (`Atender Paciente`) button for confirmed appointments.<br>4. Clinical history modal (`#modalCrearHistoria`): Must capture 9 structured clinical sections stored in PostgreSQL (`historias_clinicas` + `datos_clinicos` JSONB): (1) Attention context, (2) Personal/family background & allergies, (3) Current illness, (4) Review of systems, (5) Vital signs & anthropometry, (6) Physical exam, (7) Mandatory CIE-10 code & primary diagnosis, (8) Mandatory management plan/medications, and (9) **Mandatory handwritten doctor signature canvas** (`validarFirmaClinica`, with Clear Signature and Sign & Finalize buttons).<br>5. Transactional completion: Submitting `POST /medico/historia-clinica` (with CSRF protection) must save the clinical record and mark the appointment `completada` atomically inside a database transaction.<br>6. Role security & UI: Protected by `protegerRuta` + `rutaMedico`, with dark mode, 5-language support, and the circular SIGCMI favicon. |
| Mockup Web | <img width="900" alt="Doctor today schedule web view" src="mockups/uhw13-web.png" /> |
| Mockup Mobile | <img width="320" alt="Doctor today schedule mobile view" src="mockups/uhw13-mobile.png" /> |
| Mockup pop-up | <img width="900" alt="Outpatient clinical history modal with signature" src="mockups/uhw13-modal-web.png" /> |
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
