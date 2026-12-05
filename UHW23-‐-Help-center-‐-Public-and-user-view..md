| Identifier | UHW23 |
|---|---|
| Name | Help center and user guide (Public and User view) |
| Pug View(s) & Routes | `views/help.pug` (`GET /help`) |
| Description | As a visitor, patient, or doctor, I want to access a centralized Help Center with step-by-step guides and FAQs tailored to my role so that I can resolve questions about registration, appointments, and clinical histories easily. |
| Acceptance criteria | 1. Public & authenticated access: Accessible via `GET /help` both for visitors and authenticated users, detecting the active session (`obtenerUsuarioActivo`) to display role-relevant navigation (back to Patient Panel, Medical Panel, Admin Panel, or Login/Home).<br>2. Role-aware guidance: Must present organized help topics covering account registration/confirmation, appointment booking/rescheduling/cancellation, email/WhatsApp notifications, and clinical history PDF downloads.<br>3. Header & branding: Must display the SIGCMI logo, responsive layout on desktop and mobile, and clean return navigation.<br>4. UI consistency: Must include dark mode and 5-language preferences (`theme-bootstrap.pug`, `preferences.js`) and the circular white-background SIGCMI favicon (`/img/favicon.png`). |
| Mockup Web | <img width="900" alt="Help center web view" src="mockups/uhw23-web.png" /> |
| Mockup Mobile | <img width="320" alt="Help center mobile view" src="mockups/uhw23-mobile.png" /> |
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
