| Identifier | UHW03 |
|---|---|
| Name | User login |
| Pug View(s) & Routes | `views/login.pug` (`GET/POST /login`, `GET/POST /cerrar-sesion`, `GET /verificar-sesion`) |
| Description | As a registered user (Patient, Doctor, Administrator, or Superadmin), I want to log in securely with my email and password so that I am redirected to my role-specific portal. |
| Acceptance criteria | 1. Navigation links: The view must provide a "Create Account" link (`/pacientRegistration`), a "Forgot your password?" link (`/forgotPassword`), and a "Login" submit button.<br>2. Unified credential login: The view must allow entering registered email and password with client-side and server-side (`express-validator`) validation plus CSRF protection (`_csrf`).<br>3. Account state & approval checks: Authentication must verify `bcrypt` password hashes, require confirmed accounts (purging expired unconfirmed patients after 2 hours), block inactive or deleted accounts (`estado_cuenta: 'inactiva' | 'eliminada'`) with clear messages, and block unapproved doctors (`estado_aprobacion !== 'aprobado'`).<br>4. Automatic role redirection: Upon successful authentication, the server must issue a 7-day `httpOnly` JWT cookie (`_token`, `sameSite: 'lax'`) and redirect automatically according to role (`admin`/`superadmin` -> `/adminPanel`, `medico` -> `/medicalPanel`, `paciente` -> `/patientPanel`).<br>5. Session protection: Authenticated pages must include anti-cache headers and `sesionSync.js` cross-tab session verification (`/verificar-sesion`), and already-authenticated users visiting `/login` must be redirected to their panel.<br>6. UI consistency: The view must support dark mode, 5 languages, password visibility toggle, and the circular SIGCMI favicon. |
| Mockup Web | <img width="1267" height="937" alt="Desktop" src="https://github.com/user-attachments/assets/226555cd-2f37-4c88-b1db-128b713696e4" /> |
| Mockup Mobile | <img width="424" height="916" alt="image" src="https://github.com/user-attachments/assets/f505b159-513b-478f-84c8-94edd2d2d219" /> |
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
