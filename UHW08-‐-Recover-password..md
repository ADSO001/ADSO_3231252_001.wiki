| Identifier | UHW08 |
|---|---|
| Name | Recover password |
| Pug View(s) & Routes | `views/forgotPassword.pug`, `views/resetPassword.pug`, `views/templates/mensaje.pug`, `views/confirmar.pug` (`GET/POST /forgotPassword`, `GET/POST /forgotPassword/:token`) |
| Description | As a user, I want to recover my account password via an email reset link when I forget my credentials. |
| Acceptance criteria | 1. Split layout & branding (`views/forgotPassword.pug`): Must display the medical illustration on the left, SIGCMI logo, email icon, "Forgot your password?" heading, instructional text, email input with placeholder, submit button, and "Back to login" link (`/login`).<br>2. Validation & CSRF: Must validate email format on both client and server (`express-validator`) and require a valid CSRF token (`_csrf`).<br>3. Cryptographic token & masked feedback: For active accounts, the server must generate a cryptographic token (`crypto.randomBytes(24)`), send the recovery email via Nodemailer (`emailOlvidePassword`), and render `views/templates/mensaje.pug` displaying the masked email address (`ocultarCorreo`).<br>4. Password reset view (`views/resetPassword.pug`): Clicking `GET /forgotPassword/:token` must validate the token and render the reset form with `password`, `repeat_password`, password strength meter (`password-strength.js`), and CSRF protection.<br>5. Strong password update: `POST /forgotPassword/:token` must enforce 8–72 characters with uppercase, lowercase, number, and special character, hash the new password with `bcrypt`, clear `usuario.token`, and display a confirmation message (`views/confirmar.pug`).<br>6. UI consistency: Both views support dark mode, 5 languages, and the circular SIGCMI favicon. |
| Mockup Web | <img width="900" alt="Forgot password web view" src="mockups/uhw08-web.png" /> |
| Mockup Mobile | <img width="320" alt="Forgot password mobile view" src="mockups/uhw08-mobile.png" /> |
| Mockup Reset | <img width="900" alt="Reset password web view" src="mockups/uhw08-reset-web.png" /> |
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
