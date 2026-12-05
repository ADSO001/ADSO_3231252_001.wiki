| Identifier | UHW22 |
|---|---|
| Name | Clinical record and appointment deletion (Superadmin view) |
| Pug View(s) & Routes | `views/confirmarEliminacion.pug` (`GET/POST /superadmin/citas/:id/eliminar`, `GET/POST /superadmin/historias/:id/eliminar`) |
| Description | As a superadmin, I want an explicit, protected confirmation screen to permanently delete a specific appointment or clinical history record when strictly required, while preventing standard administrators or other roles from performing destructive deletions. |
| Acceptance criteria | 1. Exclusive Superadmin authorization: Protected by `protegerRuta` + `rutaSuperadmin`, returning HTTP `403` to standard `admin`, `medico`, and `paciente` roles.<br>2. Identifier validation: Must validate UUID format for appointments (`citas`) and positive 32-bit integer format for clinical histories (`historias_clinicas`), returning HTTP `400` on invalid IDs or `404` when not found.<br>3. Explicit irreversible warning (`views/confirmarEliminacion.pug`): Must display the record identifier/date, clearly explain side effects (deleting an appointment keeps linked clinical histories unlinked; deleting a clinical history keeps the appointment state), and display Cancel and Confirm Deletion buttons.<br>4. Strict CSRF & transactional deletion: `POST` must always enforce CSRF (excluded from multipart exemptions), require `confirmacion === 'eliminar'`, execute inside a transaction (`helpers/eliminarRegistroClinico.js`), check for unexpected FK relations (`409`), and redirect back with `?eliminado=1`.<br>5. UI consistency: Supports dark mode, 5 languages, mobile responsiveness, and the circular SIGCMI favicon. |
| Mockup Web | <img width="900" alt="Superadmin record deletion confirmation web view" src="mockups/uhw22-web.png" /> |
| Mockup Mobile | <img width="320" alt="Superadmin record deletion confirmation mobile view" src="mockups/uhw22-mobile.png" /> |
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
