This Entity-Relationship Diagram (ERD) represents the **PostgreSQL** database schema implemented in SIGCMI with Sequelize.

To keep user management and medical history preservation simple and consistent, the domain entities (`User`, `Role`, `Patient`, `Doctor`, `Admin`, `Specialty`, `Appointment`, and `MedicalHistory`) are implemented in **3 tables**:

- **`usuarios`**: Consolidates Patients, Doctors, and Administrators in a single table distinguished by `rol` (`paciente | medico | admin`), including approval/account state (`estado_aprobacion`, `estado_cuenta`) and optional doctor fields (`especialidad`, `tarjeta_profesional`, `horarios`, `horarios_detalle`, `precio_consulta`).
- **`citas`**: Uses a `UUID` primary key, references `usuarios` via `paciente_id` and `medico_id`, tracks `estado` (`pendiente | confirmada | cancelada | completada`), stores one-time email decision token fields, and preserves archived user data in `JSONB`.
- **`historias_clinicas`**: Linked optionally to an appointment (`cita_uuid`) and to both `paciente_id` and `medico_id`, storing `diagnostico_principal`, `codigo_cie10`, structured `datos_clinicos` (`JSONB`), and archived identity snapshots (`JSONB`). All user foreign keys use `ON DELETE SET NULL` so clinical records are preserved if an account is deleted.

<br>
Diagram 1
<br>

<img width="1186" height="667" alt="image" src="https://github.com/user-attachments/assets/e58a82fa-c6bd-454b-aea4-f25fc670fff2" />
<br>

Diagram 2
<br>

<img width="1102" height="537" alt="image" src="https://github.com/user-attachments/assets/d374b21e-ac20-4088-ae44-e79c615aaee1" />
<br>

Version 3 (Current)
<br>

![Entity-Relationship Diagram Version 3](diagrams/erd-diagram-v3.drawio.svg)
