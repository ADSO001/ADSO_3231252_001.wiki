| Identifier | UHW19 |
|---|---|
| Name | Account configuration and lifecycle (Admin view) |
| Pug View(s) & Routes | `views/configuracionAdmin.pug` (`GET /admin/configuracion`, `POST /admin/cuentas/:id/estado`) |
| Description | As an administrator (or superadmin), I want to deactivate, reactivate, or permanently delete patient and doctor accounts while preserving their clinical histories so that access control and legal record retention are both enforced. |
| Acceptance criteria | 1. Sidebar & access control: Protected by `protegerRuta` + `rutaAdmin`, maintaining the responsive admin sidebar/drawer and a quick link to Archived Clinical Histories (`/admin/historias-archivadas`).<br>2. Active & inactive accounts list: Must list all non-deleted `paciente` and `medico` accounts ordered alphabetically with full name, email, role, approval status, and account status (`activa` / `inactiva`).<br>3. Deactivate & reactivate actions: Must provide CSRF-protected actions (`POST /admin/cuentas/:id/estado` with `accion: 'desactivar' | 'reactivar'`) that toggle `estado_cuenta` and immediately invalidate active sessions of deactivated accounts.<br>4. Safe transactional deletion: Deleting an account (`accion: 'eliminar'`) must run inside a PostgreSQL transaction (`helpers/eliminarCuenta.js`) that cancels active appointments, snapshots identity fields into `paciente_archivado`/`medico_archivado` (`JSONB`), sets foreign keys to `NULL`, and removes the `usuarios` row.<br>5. Confirmation & feedback: Must require user confirmation before changing account state and display clear status banners via query feedback (`?cuenta=activa|inactiva|eliminada|...`).<br>6. UI consistency: Supports dark mode, 5 languages, mobile responsiveness, and the circular SIGCMI favicon. |
| Mockup Web | <img width="900" alt="Admin account configuration web view" src="mockups/uhw19-web.png" /> |
| Mockup Mobile | <img width="320" alt="Admin account configuration mobile view" src="mockups/uhw19-mobile.png" /> |
| Autor | @calvoleo29 |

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
