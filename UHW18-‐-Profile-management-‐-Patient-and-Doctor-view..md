| Identifier | UHW18 |
|---|---|
| Name | Profile management (Patient and Doctor view) |
| Pug View(s) & Routes | `views/miPerfil.pug` (`GET/POST /mi-perfil`) |
| Description | As an authenticated patient or doctor, I want to view and update my contact information so that my phone number, address, and emergency contact details remain accurate for notifications and consultations. |
| Acceptance criteria | 1. Role restriction: Protected by `protegerRuta` and restricted strictly to `paciente` and `medico` roles (returning `403` to admin accounts).<br>2. Editable contact fields: Must display current account data and allow updating contact information validated server-side via `validarContacto(req.body, req.usuario.rol)` (such as phone, address, and emergency phone for patients).<br>3. CSRF & safe field updates: Must require a valid CSRF token (`_csrf`) and update only whitelisted contact fields (`fields: Object.keys(valores)`), preventing modification of role, password, or approval status.<br>4. Feedback & navigation: Must display validation errors on HTTP 400 or redirect with a success banner (`/mi-perfil?guardado=1`) on HTTP 303, plus a link back to the user's panel.<br>5. UI consistency: Supports dark mode, 5 languages, mobile layout, and the circular SIGCMI favicon. |
| Mockup Web | <img width="900" alt="User profile management web view" src="mockups/uhw18-web.png" /> |
| Mockup Mobile | <img width="320" alt="User profile management mobile view" src="mockups/uhw18-mobile.png" /> |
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
