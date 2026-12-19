# EventSphere – Campus Event Management Portal

<p align="center">
  <strong>A centralized platform for managing campus events, registrations and student participation.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python" />
  <img src="https://img.shields.io/badge/Flask-Backend-black?logo=flask" />
  <img src="https://img.shields.io/badge/JavaScript-Frontend-yellow?logo=javascript" />
  <img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql" />
  <img src="https://img.shields.io/badge/Supabase-BaaS-3FCF8E?logo=supabase" />
  <img src="https://img.shields.io/badge/Deployment-Render-purple?logo=render" />
</p>

## 🌐 Live Application

- **Frontend:** https://eventsphere-395t.onrender.com/
- **Backend API:** https://eventspherebackend-azkp.onrender.com/

## 📌 About the Project

EventSphere is a web-based Campus Event Management Portal designed to simplify and centralize event-related activities within an educational institution.

The platform provides a common environment where students can discover and register for campus events, organizers can create and manage events, and administrators can oversee users and system activities.

It aims to reduce manual event-management processes and provide a structured, accessible and efficient digital experience.

## 🎯 Objectives

- Centralize campus event information.
- Simplify event creation and management.
- Enable online student registration.
- Provide role-based access to platform features.
- Improve communication through notifications.
- Digitize On-Duty (OD) letter generation and verification.

## 👥 User Roles

| Role | Responsibilities |
|---|---|
| Student | Discover events, register, view registrations and access OD letters. |
| Organizer | Create, update, publish and manage events and registrations. |
| Admin | Manage users, roles, events and system operations. |

## ✨ Key Features

### 1. Event Management
- Create and manage campus events.
- Publish and cancel events.
- Browse published events.
- Search and filter events.

### 2. Student Registration
- Online event registration.
- Registration management.
- Duplicate registration prevention.
- Registration capacity and deadline validation.

### 3. Role-Based Dashboards
- Separate dashboards for students, organizers and administrators.
- Role-based access control.
- Protected application operations.

### 4. Notification Management
- System notifications.
- Event-related notifications.
- Registration-related updates.

### 5. OD Letter Management
- Generate downloadable OD letters.
- Generate unique OD letter reference numbers.
- QR-based OD letter verification.
- PDF document generation.

### 6. Attendance Management
- Event attendance tracking.
- QR-based attendance functionality.

## 🛠️ Technology Stack

| Layer | Technologies | Purpose |
|---|---|---|
| Frontend | HTML5, CSS3, JavaScript | User interface and interactions |
| UI Framework | Bootstrap | Responsive interface components |
| Backend | Python | Server-side programming |
| Backend Framework | Flask | Application logic and REST APIs |
| API Communication | REST API, HTTPS | Frontend-backend communication |
| Data Format | JSON | Data exchange |
| Database | PostgreSQL | Relational data management |
| Backend Platform | Supabase | Database, authentication and storage |
| Authentication | Supabase Auth | User authentication |
| Database Security | Row-Level Security (RLS) | Data access control |
| PDF Generation | ReportLab | OD letter generation |
| QR Generation | Python qrcode | QR code generation |
| Version Control | Git and GitHub | Source code management |
| Deployment | Render | Frontend and backend hosting |

## 🏗️ System Architecture

```text
                  EVENTSPHERE
                       |
                Users / Roles
                       |
          Student | Organizer | Admin
                       |
                Web Frontend
             HTML | CSS | JavaScript
                       |
                  HTTPS / REST
                       |
                Flask Backend
                  (Python)
                       |
       +---------------+---------------+
       |               |               |
   Event Service   Registration    User & Role
                    Service         Service
       |               |               |
       +---------------+---------------+
                       |
              Notification Service
                       |
                 Supabase
                       |
          +------------+------------+
          |            |            |
      PostgreSQL    Supabase Auth  Storage
          |
      Application Data
```

## 🗄️ Database

EventSphere uses PostgreSQL hosted through Supabase.

The database manages application information, including:

- User profiles
- Categories
- Events
- Registrations
- Notifications
- Attendance
- OD letters

Row-Level Security (RLS) policies help enforce data-access restrictions.

## 🔐 Security

- Authentication through Supabase Auth.
- Role-based authorization.
- Database-level access control using RLS.
- Protected backend API endpoints.
- Environment-based configuration for sensitive credentials.
- HTTPS communication in production.

## 🚀 Deployment

The application uses GitHub for source code management and Render for deployment.

```text
Developer
    |
    v
  GitHub
    |
    v
  Render
   /   \
  v     v
Frontend Backend
          |
          v
       Supabase
```

## ⚙️ Local Development Setup

### Prerequisites

- Python 3.x
- Git
- pip
- A Supabase project

### 1. Clone the repository

```bash
git clone https://github.com/Deepak-3357/EventSphere.git
cd EventSphere
```

### 2. Set up the Python environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**

```bash
venv\Scripts\activate
```

**Linux / macOS:**

```bash
source venv/bin/activate
```

### 3. Install backend dependencies

```bash
pip install -r requirements.txt
```

If the requirements file is inside the backend directory, run the command from that directory instead.

### 4. Configure environment variables

Create your local environment configuration using the variables documented in the project's `.env.example`.

Add the required Supabase and application configuration values.

**Never commit `.env` or `.env.local` files to GitHub.**

### 5. Run the backend

Follow the Flask application entry point and startup command documented in the backend configuration.

### 6. Open the frontend

Serve the frontend using a local web server and configure its API base URL to point to your local Flask backend.

## 📂 Project Structure

```text
EventSphere/
│
├── backend/
│   └── app/
│       ├── routes/
│       ├── services/
│       └── ...
│
├── frontend/
│   ├── assets/
│   │   ├── css/
│   │   └── js/
│   └── ...
│
├── supabase/
│   └── migrations/
│
├── tests/
│
├── docs/
│
├── .env.example
├── .gitignore
└── README.md
```

*Note: This is a high-level project structure; individual files and directories may differ in the repository.*

## 🧪 Testing

The project includes automated tests for application functionality and backend operations.

Previously reported local verification:

- 82 tests passed.
- 7 integration tests skipped because they require explicit local database opt-in.
- Python compilation checks passed.
- JavaScript syntax checks passed.

## 🔮 Future Enhancements

- Advanced event analytics and reporting.
- Improved notification delivery.
- Enhanced event discovery and filtering.
- Additional administrative reporting tools.
- Further improvements to accessibility and user experience.

## 👨‍💻 Development

**Project:** EventSphere – Campus Event Management Portal

**Repository:** [Deepak-3357/EventSphere](https://github.com/Deepak-3357/EventSphere)

**Developed as an academic capstone project.**

## 📄 License

This project is developed for academic and educational purposes. Add an appropriate open-source license before permitting external reuse or redistribution.

---

<p align="center">
  <strong>EventSphere – Your Campus. Your Events. Your Community.</strong>
</p>
