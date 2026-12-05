| Identifier | UHW05 |
|---|---|
| Name | Patient management |
| Pug View(s) & Routes | `views/patientManagement.pug`, `views/paciente_detalle.pug`, `views/templates/clinical-history-detail.pug`, `views/configuracionAdmin.pug` (`GET /patientManagement`, `GET /patientManagement/:id`, `GET /historiaClinica/:id`) |
| Description | As an administrator (or superadmin), I want to search patients, view their personal information, and inspect their appointment history and clinical records so that I can manage patient files accurately. |
| Acceptance criteria | 1. Sidebar & branding: The view must display the SIGCMI logo and responsive left-side admin menu (drawer on mobile) linking to Main Panel, Appointments, Patients, Doctors, Verify Doctors, Schedules, Configuration, and Log Out.<br>2. Header & live search: The view must display the "Patients" title, subtitle, and a real-time search input to filter patient cards by name, email, or document.<br>3. Patient summary cards: Each card must display patient icon/avatar, full name, document, contact information (email, phone), account status, total appointments count, and a button to view the full dossier (`/patientManagement/:id`).<br>4. Patient dossier (`views/paciente_detalle.pug`): Clicking a patient must open their detailed record with three sections: Contact Information (`Información de Contacto`), Clinical Records (`Registros Clínicos` with web detail view and A4 PDF download), and Appointment History table (`Fecha`, `Médico`, `Motivo`, `Estado`, `Historia clínica`).<br>5. Superadmin & account controls: Administrators can manage account states (`activa`, `inactiva`, `eliminada`) and archived histories via `/admin/configuracion` and `/admin/historias-archivadas`; Superadmins also have explicit deletion actions (`views/confirmarEliminacion.pug`).<br>6. Access control & UI: Restricted by `protegerRuta` + `rutaAdmin`, with dark mode, 5-language support, and the circular SIGCMI favicon. |
| Mockup Web | <img width="900" alt="Patient management web view" src="mockups/uhw05-web.png" /> |
| Mockup Mobile | <img width="320" alt="Patient management mobile view" src="mockups/uhw05-mobile.png" /> |
| Mockup Detail | <img width="900" alt="Patient detail dossier view" src="mockups/uhw05-detail-web.png" /> |
| Autor | @felipxco |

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
