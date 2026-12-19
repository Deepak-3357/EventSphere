# EventSphere – Campus Event Management Portal

\<p align="center">   \<img src="docs/images/homepage.png" width="100%" alt="EventSphere Homepage"> \</p>

\<p align="center">   \<strong>Your Campus. Your Events. Your Community.\</strong> \</p>

\<p align="center">   \<a href="[https://eventsphere-395t.onrender.com/](https://eventsphere-395t.onrender.com/)">🌐 Visit Live Website\</a>   \&nbsp; | \&nbsp;   \<a href="[https://github.com/Deepak-3357/EventSphere](https://github.com/Deepak-3357/EventSphere)">GitHub Repository\</a> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-Backend-blue?logo=python](https://img.shields.io/badge/Python-Backend-blue?logo=python)">   \<img src="[https://img.shields.io/badge/Flask-Framework-black?logo=flask](https://img.shields.io/badge/Flask-Framework-black?logo=flask)">   \<img src="[https://img.shields.io/badge/JavaScript-Frontend-yellow?logo=javascript](https://img.shields.io/badge/JavaScript-Frontend-yellow?logo=javascript)">   \<img src="[https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql)">   \<img src="[https://img.shields.io/badge/Supabase-Platform-3FCF8E?logo=supabase](https://img.shields.io/badge/Supabase-Platform-3FCF8E?logo=supabase)">   \<img src="[https://img.shields.io/badge/Deployed%20on-Render-purple?logo=render](https://img.shields.io/badge/Deployed%20on-Render-purple?logo=render)"> \</p>

## 📌 About EventSphere

EventSphere is a web-based Campus Event Management Portal designed to centralize and simplify event-related activities within an educational institution.

The platform provides a common environment where students can discover and register for campus events, organizers can create and manage events, and administrators can oversee users and system activities.

It aims to reduce manual event-management processes and provide a structured digital experience for campus communities.

## 🎯 Objectives

- Centralize campus event information.
- Simplify event creation and management.
- Enable online student registration.
- Provide role-based access to platform features.
- Improve communication through notifications.
- Digitize On-Duty (OD) letter generation and verification.

## 👥 User Roles

| Role      | Responsibilities                                                     |
| --------- | -------------------------------------------------------------------- |
| Student   | Discover events, register, view registrations and access OD letters. |
| Organizer | Create, update, publish and manage events and registrations.         |
| Admin     | Manage users, roles, events and system operations.                   |

## ✨ Key Features

### Event Management

- Create, update and manage campus events.
- Publish and cancel events.
- Browse published events.
- Search and filter events.

### Student Registration

- Online event registration.
- Registration management.
- Duplicate registration prevention.
- Registration capacity and deadline validation.

### Role-Based Dashboards

- Separate dashboards for students, organizers and administrators.
- Role-based access control.
- Protected application operations.

### Notification Management

- System notifications.
- Event-related notifications.
- Registration-related updates.

### OD Letter Management

- Generate downloadable OD letters.
- Unique OD letter reference numbers.
- QR-based OD letter verification.
- PDF document generation.

### Attendance Management

- Event attendance tracking.
- QR-based attendance functionality.

## 🛠️ Technology Stack

| Layer             | Technologies             | Purpose                                       |
| ----------------- | ------------------------ | --------------------------------------------- |
| Frontend          | HTML5, CSS3, JavaScript  | User interface and interactions               |
| UI Framework      | Bootstrap                | Responsive UI components                      |
| Backend           | Python, Flask            | Server-side programming and application logic |
| API Communication | REST API, HTTPS          | Frontend-backend communication                |
| Data Format       | JSON                     | Data exchange                                 |
| Database          | PostgreSQL               | Relational data management                    |
| Backend Platform  | Supabase                 | Database, authentication and storage          |
| Authentication    | Supabase Auth            | User authentication                           |
| Database Security | Row-Level Security (RLS) | Data access control                           |
| PDF Generation    | ReportLab                | OD letter generation                          |
| QR Generation     | Python qrcode            | QR code generation                            |
| Version Control   | Git, GitHub              | Source code management                        |
| Deployment        | Render                   | Frontend and backend hosting                  |

## 🏗️ System Architecture

EventSphere follows a three-layer architecture:

1. **Presentation Layer:** HTML, CSS and JavaScript-based frontend.
2. **Application Layer:** Python Flask backend providing REST APIs and business logic.
3. **Data Layer:** Supabase PostgreSQL database, authentication and file storage.

The frontend communicates with the Flask backend through HTTPS-based REST APIs, exchanging data in JSON format.

## 🗄️ Database

EventSphere uses PostgreSQL hosted through Supabase.

The database manages:

- User profiles
- Categories
- Events
- Registrations
- Notifications
- Attendance
- OD letters

Row-Level Security (RLS) policies help enforce database-level access restrictions.

## 🔐 Security

- Authentication through Supabase Auth.
- Role-based authorization.
- Database-level access control using RLS.
- Protected backend API endpoints.
- Environment-based configuration for sensitive credentials.
- HTTPS communication in production.

## 🚀 Live Deployment

| Component   | Platform | URL                                                                                            |
| ----------- | -------- | ---------------------------------------------------------------------------------------------- |
| Frontend    | Render   | [https://eventsphere-395t.onrender.com/](https://eventsphere-395t.onrender.com/)               |
| Backend API | Render   | [https://eventspherebackend-azkp.onrender.com/](https://eventspherebackend-azkp.onrender.com/) |
| Database    | Supabase | PostgreSQL                                                                                     |

**Explore EventSphere:** [https://eventsphere-395t.onrender.com/](https://eventsphere-395t.onrender.com/)

## ⚙️ Local Development Setup

### Prerequisites

- Python 3.x
- Git
- pip
- Supabase project credentials

### 1. Clone the repository

```bash
git clone https://github.com/Deepak-3357/EventSphere.git
cd EventSphere
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

Run this from the directory containing the requirements file.

### 4. Configure environment variables

Use the variables documented in `.env.example` and provide the required local configuration values.

Never commit `.env` or `.env.local` files to GitHub.

### 5. Run the application

Follow the Flask application entry point and frontend local-serving instructions provided in the repository.

## 🧪 Testing

The project has undergone local automated verification.

Previously reported results:

- 82 tests passed.
- 7 integration tests skipped because they require explicit local database opt-in.
- Python compilation checks passed.
- JavaScript syntax checks passed.

## 🔮 Future Enhancements

- Advanced event analytics and reporting.
- Improved notification delivery.
- Enhanced event discovery and filtering.
- Additional administrative reporting.
- Further accessibility and user-experience improvements.

## 👨‍💻 Project Information

**Project:** EventSphere – Campus Event Management Portal

**Repository:** [Deepak-3357/EventSphere](https://github.com/Deepak-3357/EventSphere)

**Live Application:** [EventSphere](https://eventsphere-395t.onrender.com/)

Developed as an academic capstone project.

## 📄 License

Developed for academic and educational purposes. An appropriate open-source license should be added before permitting external reuse or redistribution.

---

\<p align="center">
&#x20; \<strong>EventSphere – Your Campus. Your Events. Your Community.\</strong>
\</p>
