| Identifier | UHW20 |
|---|---|
| Name | Archived clinical histories (Admin view) |
| Pug View(s) & Routes | `views/historiasArchivadas.pug`, `views/templates/clinical-history-detail.pug` (`GET /admin/historias-archivadas`, `GET /historia-clinica/:id`, `GET /historia-clinica/pdf/:id`) |
| Description | As an administrator (or superadmin), I want to consult and filter clinical histories belonging to deleted patient or doctor accounts so that preserved medical records remain auditable and exportable. |
| Acceptance criteria | 1. Sidebar & access control: Protected by `protegerRuta` + `rutaAdmin`, maintaining the responsive admin sidebar/drawer and a link back to Account Configuration (`/admin/configuracion`).<br>2. Archived records query: Must list all `historias_clinicas` where `paciente_id IS NULL` or `medico_id IS NULL`, ordered by `fecha_elaboracion DESC`.<br>3. Doctor filter: Must provide a dropdown filter (`GET /admin/historias-archivadas?medico=...`) powered by `filtrarHistoriasArchivadas()` to narrow archived records by attending doctor.<br>4. Archived identity display: Each card must render patient and doctor identity cleanly from `paciente_archivado` / `medico_archivado` (`JSONB`) along with consultation date, reason, and diagnosis.<br>5. Detail view, PDF & Superadmin deletion: Must allow opening the full clinical history detail (`GET /historia-clinica/:id`), downloading its A4 PDF (`GET /historia-clinica/pdf/:id`), and—when logged in as `superadmin`—navigating to explicit record deletion (`views/confirmarEliminacion.pug`).<br>6. UI consistency: Supports dark mode, 5 languages, mobile responsiveness, and the circular SIGCMI favicon. |
| Mockup Web | <img width="900" alt="Archived clinical histories web view" src="mockups/uhw20-web.png" /> |
| Mockup Mobile | <img width="320" alt="Archived clinical histories mobile view" src="mockups/uhw20-mobile.png" /> |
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
