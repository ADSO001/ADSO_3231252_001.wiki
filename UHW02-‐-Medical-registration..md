| Identifier | UHW02 |
|---|---|
| Name | Registration and approval of doctor |
| Pug View(s) & Routes | `views/medicalRegistration.pug`, `views/templates/mensaje.pug` (`GET/POST /medicalRegistration`) |
| Description | As a doctor, I want to register an online professional account with my credentials, schedule, and verification document so that an administrator can approve my profile and let me manage appointments and clinical histories. |
| Acceptance criteria | 1. Role selector: The view must include buttons to switch between Patient (`/pacientRegistration`) and Doctor (`/medicalRegistration`) registration.<br>2. Pending approval notice: Selecting Doctor must inform the user that the account requires administrative verification and starts in `pendiente` approval status.<br>3. Personal & professional fields: The form must capture `nombre`, `apellido`, `tipo_documento`, `numero_documento`, `confirmar_documento`, `fecha_nacimiento`, `genero`, `telefono`, `direccion`, `email`, `password`, `repetir_password`, `especialidad`, `tarjeta_profesional`, `experiencia`, and `precio_consulta`.<br>4. Multi-slot schedule configuration: The view must allow configuring weekly availability with multiple daily time slots stored in `horarios` and structured JSON (`horarios_detalle`).<br>5. Verification file upload: The form (`multipart/form-data`) must require uploading a verification document (`documento_verificacion`) and optionally a profile photo (`foto`) in PDF, JPG, or PNG formats (max 5 MB via `Multer`), protected by post-Multer CSRF validation with automatic temp-file cleanup on validation or CSRF errors.<br>6. Strong validation & storage: The system must enforce password complexity (8–72 chars, upper/lower/number/special), check duplicate emails, save the user with `rol: 'medico'` and `estado_aprobacion: 'pendiente'`, and render `views/templates/mensaje.pug`.<br>7. UI consistency: The view must include the "Create Account" button, dark mode and 5-language support, and the circular SIGCMI favicon. |
| Mockup Web | <img width="900" alt="Medical registration web view" src="mockups/uhw02-web.png" /> |
| Mockup Mobile | <img width="320" alt="Medical registration mobile view" src="mockups/uhw02-mobile.png" /> |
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
