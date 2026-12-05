| Identifier | UHW09 |
|---|---|
| Name | Doctor's hours and availability (Admin view) |
| Pug View(s) & Routes | `views/doctorsHours.pug` (`GET /doctorsHours`, `GET /doctorsHours?medicoId=:id&fecha=YYYY-MM-DD`) |
| Description | As an administrator, I want to inspect any approved doctor's weekly working hours and booked appointments in a structured grid so that I can verify availability across the clinic. |
| Acceptance criteria | 1. Sidebar: Must maintain the responsive left-side admin navigation menu (drawer on mobile).<br>2. Doctor selector & week navigation: Must include a dropdown listing approved active doctors with their specialty (`GET /doctorsHours?medicoId=...`) and week navigation controls (`fecha` parameter).<br>3. Three visual slot states: The weekly grid must use three distinct color styles to differentiate Available, Occupied (`pendiente` / `confirmada`), and Unavailable time slots.<br>4. Multi-slot schedule support: The system must read each doctor's configured `horarios_detalle` JSON (supporting multiple daily time blocks, with fallback to legacy `horarios` text) and overlay active appointments from PostgreSQL in their exact day/hour cells.<br>5. Responsive scrolling: The schedule table must support horizontal scrolling for usability on mobile devices.<br>6. Access control & UI: Protected by `protegerRuta` + `rutaAdmin`, with dark mode, 5-language support, and the circular SIGCMI favicon. |
| Mockup Web | <img width="900" alt="Doctor hours admin web view" src="mockups/uhw09-web.png" /> |
| Mockup Mobile | <img width="320" alt="Doctor hours admin mobile view" src="mockups/uhw09-mobile.png" /> |
| Autor | @Vinasco467 |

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
