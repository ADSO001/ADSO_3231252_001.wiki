This deployment diagram shows how SIGCMI is distributed across execution nodes. Users access the platform from a **Client** web browser over HTTP/HTTPS using session cookies (JWT and CSRF). The **Application Server (Node.js / Express, Port 3000)** runs the monolithic web application and its modules (Authentication, User Management, Appointments, Medical History, Admin Panel, and Email Module), along with local storage (`public/uploads/documentos/`) for uploaded doctor verification files.

The application server connects over TCP/5432 to the **Database Server (PostgreSQL)** hosting the `usuarios`, `citas`, and `historias_clinicas` tables, and over SMTP/TLS to the **Email Server (Mailtrap / SMTP Relay)** to deliver account and appointment emails.

<br>
Version 1
<br>

![58425784-220b-4256-915e-301e45777d66](https://github.com/user-attachments/assets/8cd1a587-0b9e-46e7-99b1-a5b54825ab49)
<br>

Version 2
<br>

<img width="1535" height="512" alt="deployment diagram Image 27 jul 2026, 20_40_44" src="https://github.com/user-attachments/assets/e03f05ad-98a2-4eb1-9c20-7723365bb555" />
<br>

Version 3 (Current)
<br>

![Deployment Diagram Version 3](diagrams/deployment-diagram-v3.drawio.svg)
