| Identifier | UHW16 |
|---|---|
| Name | Doctor management (Admin view) |
| Pug View(s) & Routes | `views/physicianManagement.pug`, `views/configuracionAdmin.pug`, `views/doctorsHours.pug` (`GET /physicianManagement`, `GET /managementDoctors`, `GET /doctorsHours?medicoId=:id`, `GET /admin/configuracion`, `POST /admin/cuentas/:id/estado`) |
| Description | As an administrator, I want to view, search, and manage registered doctors, their schedules, and their account status so that the active medical directory remains accurate and up to date. |
| Acceptance criteria | 1. Sidebar: Must maintain the responsive left-side admin navigation menu (drawer on mobile).<br>2. Live search bar: Must allow filtering doctors dynamically by full name, medical specialty, or email.<br>3. Doctor cards: Each card must load live PostgreSQL data displaying the doctor's profile photo (`/uploads/documentos/:foto` or default avatar), full name, document number, specialty, professional license (`tarjeta_profesional`), email, phone, consultation fee (`precio_consulta`), working schedules, approval status, and account status (`activa`/`inactiva`).<br>4. Schedule inspection: Each doctor card must include a "View Schedule" button redirecting to `views/doctorsHours.pug` (`/doctorsHours?medicoId=:id`).<br>5. Account lifecycle actions: Administrators can deactivate, reactivate, or delete doctor accounts (with CSRF protection via `POST /admin/cuentas/:id/estado` in `views/configuracionAdmin.pug` / `views/physicianManagement.pug`), preserving existing appointments and clinical records via `JSONB` identity archiving (`eliminarCuenta.js`).<br>6. Access control & UI: Protected by `protegerRuta` + `rutaAdmin`, with dark mode, 5-language support, and the circular SIGCMI favicon. |
| Mockup Web | <img width="900" alt="Admin doctor management web view" src="mockups/uhw16-web.png" /> |
| Mockup Mobile | <img width="320" alt="Admin doctor management mobile view" src="mockups/uhw16-mobile.png" /> |
| Autor | @DylanCardona |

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
