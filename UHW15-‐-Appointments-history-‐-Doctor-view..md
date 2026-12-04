| Identifier | UHW15 |
|---|---|
| Name | Appointment & Clinical History (Doctor view) |
| Pug View(s) & Routes | `views/medicalPanel.pug`, `views/templates/clinical-history-detail.pug` (`GET /medicalPanel`, `GET /historia-clinica/:id`, `GET /historia-clinica/pdf/:id`) |
| Description | As a doctor, I want to consult completed clinical histories of my patients and export them as PDFs so that I can review previous diagnoses, treatments, and follow-up plans. |
| Acceptance criteria | 1. Shared panel navigation: Must maintain the doctor header (`Mi perfil`, `Mi agenda semanal`, `Ayuda`, `Cerrar sesión`), live counters (`Citas hoy`, `Próximas citas`, `Consultas totales`), and 4 section tabs.<br>2. Clinical history tab (`Historias clínicas`): Must display all clinical history records authored by the doctor or associated with patients who have an active clinical relationship with the doctor, ordered from newest to oldest.<br>3. Preserved patient info: Each card must display patient name (falling back to `paciente_archivado` JSONB if the patient's account was deleted), document, elaboration date, consultation reason, CIE-10 code, and primary diagnosis.<br>4. Detail & PDF access: Each record must provide actions to inspect the full structured clinical history (`GET /historia-clinica/:id` -> `views/templates/clinical-history-detail.pug`) and download the A4 PDF report (`GET /historia-clinica/pdf/:id` via `PDFKit`).<br>5. Authorization & privacy: Access must be validated via `protegerRuta` and `puedeConsultarHistoria`, preventing doctors from viewing records of unrelated patients.<br>6. UI consistency: Supports dark mode, 5 languages, mobile drawer navigation, and the circular SIGCMI favicon. |
| Mockup Web | <img width="1117" height="754" alt="image" src="https://github.com/user-attachments/assets/7eba9347-ebe5-4f4c-939a-220a69cd95f9" /> |
| Mockup Mobile | <img width="494" height="975" alt="image" src="https://github.com/user-attachments/assets/af66fd37-9f9a-4f72-b5ce-f0f3d5aa7ab9" /> |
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
