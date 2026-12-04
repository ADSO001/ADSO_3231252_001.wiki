| Identifier | UHW01 |
|---|---|
| Name | Patient registration |
| Pug View(s) & Routes | `views/pacientRegistration.pug`, `views/templates/mensaje.pug`, `views/confirmar.pug` (`GET/POST /pacientRegistration`, `GET /confirmar/:token`) |
| Description | As a patient, I want to register an online account and confirm it via email so that I can log in, schedule medical appointments, and consult my clinical history. |
| Acceptance criteria | 1. Role selector: The view must allow switching between Patient (`/pacientRegistration`) and Doctor (`/medicalRegistration`) registration.<br>2. Personal information fields: The form must capture first name (`nombre`), last name (`apellido`), email, phone number, date of birth (`fecha_nacimiento`), gender (`genero`, including Non-binary and Prefer not to say), address (`direccion`), ID type (`tipo_documento`), ID number (`numero_documento`), ID confirmation (`confirmar_documento`), and emergency contact phone (`telefono_emergencia`).<br>3. Strong password policy: The form must require password and confirmation (`password`, `repeat_password`) with 8–72 characters, uppercase, lowercase, number, and special character, validated both client-side (`password-strength.js`) and server-side (`express-validator`).<br>4. Security & uniqueness: The form must include CSRF protection (`_csrf`), prevent duplicate emails or document numbers, hash passwords with `bcrypt`, and generate a cryptographic confirmation token (`crypto.randomBytes`).<br>5. Email confirmation & 2-hour TTL: Upon registration, the system must send an SMTP confirmation link (`emailRegistro`), display a masked-email confirmation page (`views/templates/mensaje.pug`), activate the account at `GET /confirmar/:token`, and automatically purge unconfirmed patient accounts older than 2 hours.<br>6. Accessibility & UI: The view must include a "Create Account" button, a link to `/login`, circular white-background SIGCMI favicon (`/img/favicon.png`), dark mode toggle, and 5-language preference support (`theme-bootstrap.pug`). |
| Mockup Web | ![d1d651c6-b41d-4b79-8043-8a6cc56dddfd](https://github.com/user-attachments/assets/1aed0b58-c697-401f-89e5-289ce8f99a36) |
| Mockup Mobile | <img width="267" height="849" alt="image" src="https://github.com/user-attachments/assets/91122022-06cf-49de-9861-69b938edbfc3" /> |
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
