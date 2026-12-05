| Identifier | UHW04 |
|---|---|
| Name | Administrator main dashboard |
| Pug View(s) & Routes | `views/adminPanel.pug` (`GET /adminPanel`, `GET /adminPanel?fecha=YYYY-MM-DD`) |
| Description | As an administrator (or superadmin), I want to monitor real-time platform statistics, appointment performance metrics, and daily appointments from a central dashboard so that I can oversee healthcare operations efficiently. |
| Acceptance criteria | 1. Role-based access & navigation: Protected by `protegerRuta` + `rutaAdmin`, maintaining the responsive left-side navigation sidebar (collapsible drawer on mobile via `admin-drawer.js`) with links to Main Panel (`/adminPanel`), Appointments (`/appointmentScheduleAdmin`), Patients (`/patientManagement`), Doctors (`/physicianManagement`), Verify Doctors (`/managementSpecialities`), Schedules (`/doctorsHours`), Configuration (`/admin/configuracion`), and Log Out (`/cerrar-sesion`).<br>2. Live database statistics: The dashboard must display four KPI cards queried dynamically from PostgreSQL: Active Patients (`Pacientes Activos`), Active Doctors (`Médicos Activos`), Appointments on Selected Date (`Citas de la Fecha`), and Appointments in the Last 3 Months (`Citas (Últimos 3 meses)`).<br>3. Performance metrics: The view must display 3-month progress bars calculated from the database for Attended with Clinical History (`Atendidas (Con historia)`), No-Shows (`Inasistencias`), and Upcoming Pending (`Pendientes a futuro`).<br>4. Confirmation channels widget: The dashboard must show the confirmation channels breakdown (WhatsApp, Email, Phone, Manual).<br>5. Date-filtered appointment list: The view must include a date selector (`GET /adminPanel?fecha=...`) listing all appointments for that day with time, color-coded status badge (`pendiente`, `confirmada`, `completada`, `cancelada`), patient, doctor, specialty, and reason.<br>6. UI consistency: Supports dark mode, 5 languages, and the circular SIGCMI favicon. |
| Mockup Web | <img width="900" alt="Admin dashboard web view" src="mockups/uhw04-web.png" /> |
| Mockup Mobile | <img width="320" alt="Admin dashboard mobile view" src="mockups/uhw04-mobile.png" /> |
| Autor | @DylanCardona |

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
