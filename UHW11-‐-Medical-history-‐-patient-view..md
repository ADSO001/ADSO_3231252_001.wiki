| Identifier | UHW11 |
|---|---|
| Name | Medical history (Patient view) |
| Pug View(s) & Routes | `views/patientPanel.pug`, `views/templates/clinical-history-detail.pug` (`GET /patientPanel`, `GET /historia-clinica/:id`, `GET /historia-clinica/pdf/:id`) |
| Description | As a patient, I want to consult my completed medical history records and download them as formatted PDF documents so that I have permanent access to my diagnoses and treatment plans. |
| Acceptance criteria | 1. Portal header & counters: Inside `views/patientPanel.pug`, must maintain the Profile, Help, and Log Out buttons, patient info header, and live counters (`Especialistas Disponibles`, `Próximas citas`, `Historial médico`).<br>2. Tab navigation: Must provide navigation tabs for `Mis citas`, `Buscar especialistas`, and `Historial médico`.<br>3. Clinical history list: The `Historial médico` section must display all clinical records (`historias_clinicas`) belonging to the authenticated patient ordered from most recent to oldest, showing consultation date, attending doctor (or `medico_archivado` JSONB if the doctor's account was deleted), specialty, reason, and primary diagnosis.<br>4. Detailed web view (`views/templates/clinical-history-detail.pug`): Clicking a record must open `GET /historia-clinica/:id` displaying patient identification, age, CIE-10 code, primary diagnosis, structured clinical sections (`datos_clinicos` JSONB), and attending doctor signature metadata.<br>5. PDF export: Must provide a button to download the official A4 clinical history PDF (`GET /historia-clinica/pdf/:id` generated with `PDFKit`).<br>6. Strict authorization & UI: Both view and PDF routes must enforce `protegerRuta` and `puedeConsultarHistoria` (returning `403` for unauthorized records), with dark mode, 5-language support, and the circular SIGCMI favicon. |
| Mockup Web | <img width="900" alt="Patient medical history tab web view" src="mockups/uhw11-web.png" /> |
| Mockup Mobile | <img width="320" alt="Patient medical history tab mobile view" src="mockups/uhw11-mobile.png" /> |
| Mockup Detail | <img width="900" alt="Clinical history detail view" src="mockups/uhw11-detail-web.png" /> |
| Autor | @vinasco467 |

## Review
| Criteria | Comment | Done by |
|---|---|---|
| Complete | | @calvoleo29 |
| Consistent | | @calvoleo29 |
| Negotiable | | @calvoleo29 |
| Valuable | | @calvoleo29 |
| Estimable | | @calvoleo29 |
| Short | | @calvoleo29 |
| Verifiable | | @calvoleo29 |
