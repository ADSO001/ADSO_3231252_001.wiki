| Identifier | UHW07 |
|---|---|
| Name | Appointment schedule (Admin view) |
| Pug View(s) & Routes | `views/appointmentScheduleAdmin.pug`, `views/confirmarEliminacion.pug` (`GET /appointmentScheduleAdmin`, `GET/POST /superadmin/citas/:id/eliminar`) |
| Description | As an administrator (or superadmin), I want to review, search, and filter all medical appointments across the system so that I can monitor scheduling activity and appointment statuses. |
| Acceptance criteria | 1. Sidebar: Must maintain the responsive left-side admin navigation menu (drawer on mobile).<br>2. Search bar: Must include a search input to filter appointments dynamically by patient name, doctor name, specialty, or consultation reason.<br>3. Status filter: Must include a dropdown filter matching the implemented database ENUM states: All (`Todos los estados`), Pending (`pendiente`), Confirmed (`confirmada`), Completed (`completada`), and Canceled (`cancelada`).<br>4. Extended appointment details: Each appointment entry must display date, time, patient name (falling back to `paciente_archivado` JSONB if the account was deleted), doctor name (or `medico_archivado`), specialty, consultation reason, and color-coded status badge.<br>5. Superadmin management: When authenticated as `superadmin`, appointments must include a link to the explicit deletion confirmation screen (`views/confirmarEliminacion.pug` -> `POST /superadmin/citas/:id/eliminar` with CSRF protection).<br>6. Access control & UI: Protected by `protegerRuta` + `rutaAdmin`, with dark mode, 5-language support, and the circular SIGCMI favicon. |
| Mockup Web | <img width="913" height="774" alt="image" src="https://github.com/user-attachments/assets/3d7c2089-b022-4986-8bf0-6b7672022810" /> |
| Mockup Mobile | <img width="291" height="635" alt="image" src="https://github.com/user-attachments/assets/2c9030de-5111-403a-884b-02df7ec69a23" /><br><img width="296" height="635" alt="image" src="https://github.com/user-attachments/assets/7644e90f-0dc0-4c64-a972-7673b85d66f0" /> |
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
