| Identifier | UHW21 |
|---|---|
| Name | One-time email appointment decision (Doctor view) |
| Pug View(s) & Routes | `views/appointmentDecision.pug` (`GET/POST /citas/responder-correo/:token/:decision`) |
| Description | As a doctor, I want to review and confirm or reject a new appointment request directly from a secure one-time email link so that I can respond quickly without needing to navigate the full panel first. |
| Acceptance criteria | 1. Secure token validation: `GET /citas/responder-correo/:token/:decision` must hash the URL token with SHA-256, verify it matches `citas.token_decision_hash`, verify `token_decision_expira > NOW()`, verify `estado === 'pendiente'`, and ensure both doctor and patient accounts are active (returning HTTP `410` otherwise).<br>2. Explicit confirmation screen: Opening the email link must NOT mutate state on `GET`; it must display patient details, date, time, specialty, reason, and an explicit confirmation form (`POST`) with a valid CSRF token (`_csrf`).<br>3. One-time execution: Submitting `POST /citas/responder-correo/:token/:decision` must atomically update `estado` to `confirmada` or `cancelada` and nullify `token_decision_hash` and `token_decision_expira` so the link cannot be reused.<br>4. Patient notifications: After recording the decision, the system must notify the patient via email (`emailEstadoCitaPaciente`) and WhatsApp (`enviarNotificacionCitaWhatsApp`).<br>5. Clear feedback & UI: Must render confirmation or expiration messages cleanly with a link to `/login`, dark mode, 5-language support, and the circular SIGCMI favicon. |
| Mockup Web | <img width="900" alt="Email appointment decision web view" src="mockups/uhw21-web.png" /> |
| Mockup Mobile | <img width="320" alt="Email appointment decision mobile view" src="mockups/uhw21-mobile.png" /> |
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
