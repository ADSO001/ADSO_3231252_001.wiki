This diagram shows the monolithic web architecture of SIGCMI. Users access the platform through a web browser over HTTP/HTTPS using form submissions and JWT session cookies, receiving HTML pages rendered by the server with Pug and Tailwind CSS.

Inside the Node.js / Express application, the Presentation Layer renders Pug templates, the Application Layer (MVC) handles routes, controllers, security middleware (JWT cookies, roles, and CSRF), medical history PDF generation (PDFKit), email integration (Nodemailer), and file uploads (Multer), and the Data Access Layer connects via Sequelize ORM to a **PostgreSQL** database. The application also connects to an external SMTP email service (Mailtrap / SMTP) to send confirmations and appointment notices.

<br>
Diagram 1
<br>

![80f108f5-8995-44a3-b96f-9455ed8b9cd9](https://github.com/user-attachments/assets/0684cf29-e116-4742-ba02-657c97ad73c8)
<br>

Diagram 2
<br>

<img width="425" height="581" alt="Diagrama sin título drawio (1)" src="https://github.com/user-attachments/assets/f0c0f5e5-6a3a-453d-8c7b-8307d28bdf46" />
<br>

Version 3 (Current)
<br>

![Architecture Diagram Version 3](diagrams/architecture-diagram-v3.drawio.svg)
