This diagram shows the internal component structure of SIGCMI. Users (Patients, Doctors, and Administrators) interact through a web browser with the monolithic **Node.js / Express + Pug** application, which organizes its main responsibilities into six components: **Authentication** (JWT cookies, bcrypt, roles, and CSRF), **User Management**, **Appointment Management**, **Medical History & PDF** (CIE-10 records and PDFKit export), **Admin Dashboard**, and the **Email Notification Module** (Nodemailer).

The application connects to **PostgreSQL** via Sequelize ORM for data storage, **Local File Storage** (Multer) for uploaded verification documents, and an **External Email Server (SMTP / Mailtrap)** for sending transactional emails.

<br>
Version 1
<br>

![f4960ab3-288b-4d36-a2a7-0afb8cf1e967](https://github.com/user-attachments/assets/a11997e9-eac3-4baa-b544-1d788cce45d7)
<br>

Version 2
<br>

<img width="1448" height="1086" alt="image" src="https://github.com/user-attachments/assets/ad4a88b3-3048-4558-9143-e72e8b8b9078" />
<br>

Version 3 (Current)
<br>

![Components Diagram Version 3](diagrams/components-diagram-v3.drawio.svg)
