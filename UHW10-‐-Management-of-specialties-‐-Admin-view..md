| Identifier | UHW10 |
|---|---|
| Name | Doctor verification and specialty review (Admin view) |
| Pug View(s) & Routes | `views/managementSpecialities.pug` (`GET /managementSpecialities`, `POST /aprobar-medico/:id`, `POST /rechazar-medico/:id`) |
| Description | As an administrator, I want to review pending doctor registration requests, verify their professional credentials and specialty documentation, and approve or reject their access to the platform. |
| Acceptance criteria | 1. Sidebar: Must maintain the responsive left-side admin navigation menu linking to Main Panel, Appointments, Patients, Doctors, Verify Doctors, Schedules, Configuration, and Log Out.<br>2. Pending verification cards: Must display all pending doctor applications (`rol: 'medico'`, `estado_aprobacion: 'pendiente'`, `estado_cuenta: 'activa'`) in a card-based layout showing photo, full name, medical specialty, professional license (`tarjeta_profesional`), years of experience, email, phone, consultation fee, and configured schedule.<br>3. Protected document inspection: Each pending card must include a link to view the uploaded verification document (`/uploads/documentos/:documento_verificacion`), restricted strictly to authenticated administrators.<br>4. Approve doctor action: Each card must include an "Approve" button submitting a CSRF-protected `POST /aprobar-medico/:id` request that updates `estado_aprobacion` to `aprobado` and sends `emailMedicoAprobado`.<br>5. Reject doctor modal: Each card must include a "Reject" button opening a modal to enter a rejection reason and submit a CSRF-protected `POST /rechazar-medico/:id` request that sends `emailMedicoRechazado`, deletes the uploaded verification file from disk, and marks the account `rechazado`/`eliminada`.<br>6. Empty state & UI: Displays a clear empty-state message when no pending requests exist, with dark mode, 5-language support, and the circular SIGCMI favicon. |
| Mockup Web | <img width="900" alt="Doctor verification web view" src="mockups/uhw10-web.png" /> |
| Mockup Mobile | <img width="320" alt="Doctor verification mobile view" src="mockups/uhw10-mobile.png" /> |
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
