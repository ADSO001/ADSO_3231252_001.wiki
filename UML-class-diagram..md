This UML Class Diagram represents SIGCMI's implemented domain classes and core notification service:

- **`Usuario`**: Stores personal, authentication, role (`paciente | medico | admin`), approval/account state, and optional doctor attributes (`especialidad`, `tarjeta_profesional`, `horarios_detalle`, `precio_consulta`), along with `verificarPassword(pwd)`.
- **`Cita`**: Uses a `UUID` identifier and connects a patient (`paciente_id`) and doctor (`medico_id`) with date, time, reason, specialty, and status (`EstadoCita`: `pendiente`, `confirmada`, `cancelada`, `completada`).
- **`HistoriaClinica`**: Linked to a `Cita` (`cita_uuid`) and `Usuario` (`paciente_id`, `medico_id`), storing clinical findings (`diagnostico_principal`, `codigo_cie10`, `datos_clinicos`) with PDF export support.
- **`EmailService`**: Uses Nodemailer to send account confirmation, password recovery, doctor approval/rejection, and appointment notification emails.

<br>
Version 1
<br>

![1ddf67cf-9dd4-4dbc-bcec-35cf98e765c3](https://github.com/user-attachments/assets/67639c12-b536-4460-a43b-fbfb3c7f5975)
<br>

Version 2
<br>

<img width="1600" height="918" alt="image" src="https://github.com/user-attachments/assets/424407e0-79c9-4f19-8180-5573782a7c44" />
<br>

Version 3
<br>

<img width="1651" height="953" alt="image" src="https://github.com/user-attachments/assets/d6ad11b7-47b8-40e9-a43b-61c46825f5b6" />
<br>

Version 4 (Current)
<br>

![UML Class Diagram Version 4](diagrams/uml-class-diagram-v4.drawio.svg)
