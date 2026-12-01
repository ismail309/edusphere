# EduSphere

## Education Management & Learning Platform

EduSphere is a full-stack education platform that combines **School Management System (SMS)** and **Learning Management System (LMS)** capabilities into a single scalable application.

The goal of EduSphere is to provide a complete ecosystem for educational institutions to manage administrative operations while enabling digital learning experiences.

---

# Overview

Traditional education systems often use separate applications for:

- Student information management
- Academic operations
- Online learning
- Assessments
- Reporting

EduSphere brings these capabilities together into one platform.

The system is designed using a **feature-based monolithic architecture** that allows the application to scale while maintaining clear boundaries between business domains.

---

# Key Features

## School Management

### Student Management

- Student registration
- Student profiles
- Guardian information
- Enrollment management
- Student search and filtering


### Teacher Management

- Teacher profiles
- Subject assignment
- Teacher workload management


### Academic Management

- Academic years
- Classes
- Sections
- Subjects
- Course assignments


### Attendance

- Daily attendance
- Attendance history
- Attendance reports


### Examination Management

- Exam scheduling
- Question management
- Result processing
- Grade calculation


### Finance

- Fee structures
- Student invoices
- Payment tracking
- Financial reports


---

# Learning Management System

## Course Management

- Course creation
- Lesson management
- Learning materials
- Student enrollment


## Question Bank

- Question repository
- Subject categorization
- Difficulty levels
- Exam paper generation


## Assignments

- Assignment creation
- Student submissions
- Evaluation


## Learning Analytics

- Student progress tracking
- Performance reports
- Learning insights


---

# Architecture

EduSphere follows a **feature-based monolithic architecture**.

Each business feature owns its:

- Models
- Schemas
- Business logic
- Repository layer
- API endpoints


## Backend Architecture

```text
Client
|
|
FastAPI Router
|
|
Service Layer
|
|
Repository Layer
|
|
Database
```

## Project Structure

```text
edusphere/
│
├── backend/
│   │
│   ├── src/
│   │   │
│   │   └── edusphere/
│   │       │
│   │       ├── __init__.py
│   │       ├── main.py
│   │       │
│   │       ├── core/
│   │       │   ├── __init__.py
│   │       │   ├── config.py
│   │       │   ├── database.py
│   │       │   ├── security.py
│   │       │   └── exceptions.py
│   │       │
│   │       ├── shared/
│   │       │   ├── __init__.py
│   │       │   ├── base_model.py
│   │       │   ├── enums.py
│   │       │   └── validators.py
│   │       │
│   │       ├── authentication/
│   │       │   ├── __init__.py
│   │       │   ├── models.py
│   │       │   ├── schemas.py
│   │       │   ├── service.py
│   │       │   ├── repository.py
│   │       │   └── router.py
│   │       │
│   │       ├── users/
│   │       │   ├── models.py
│   │       │   ├── schemas.py
│   │       │   ├── service.py
│   │       │   ├── repository.py
│   │       │   └── router.py
│   │       │
│   │       ├── organizations/
│   │       │
│   │       ├── students/
│   │       │   ├── models.py
│   │       │   ├── schemas.py
│   │       │   ├── service.py
│   │       │   ├── repository.py
│   │       │   ├── validators.py
│   │       │   └── router.py
│   │       │
│   │       ├── teachers/
│   │       │
│   │       ├── academics/
│   │       │
│   │       ├── attendance/
│   │       │
│   │       ├── courses/
│   │       │
│   │       ├── question_bank/
│   │       │
│   │       ├── examinations/
│   │       │
│   │       ├── grading/
│   │       │
│   │       ├── fees/
│   │       │
│   │       └── reports/
│   │
│   ├── tests/
│   │   ├── unit/
│   │   └── integration/
│   │
│   ├── migrations/
│   │
│   ├── scripts/
│   │
│   ├── .env
│   ├── .env.example
│   ├── pyproject.toml
│   └── README.md
│
│
├── frontend/
│   │
│   ├── src/
│   │   │
│   │   ├── main.tsx
│   │   ├── App.tsx
│   │   │
│   │   ├── api/
│   │   │   ├── client.ts
│   │   │   └── endpoints.ts
│   │   │
│   │   ├── features/
│   │   │   │
│   │   │   ├── authentication/
│   │   │   │   ├── components/
│   │   │   │   ├── pages/
│   │   │   │   ├── api.ts
│   │   │   │   └── types.ts
│   │   │   │
│   │   │   ├── students/
│   │   │   │   ├── components/
│   │   │   │   ├── pages/
│   │   │   │   ├── api.ts
│   │   │   │   └── types.ts
│   │   │   │
│   │   │   ├── teachers/
│   │   │   │
│   │   │   ├── courses/
│   │   │   │
│   │   │   └── examinations/
│   │   │
│   │   ├── components/
│   │   │   ├── Button.tsx
│   │   │   ├── Modal.tsx
│   │   │   └── Table.tsx
│   │   │
│   │   ├── layouts/
│   │   │   ├── AuthLayout.tsx
│   │   │   └── DashboardLayout.tsx
│   │   │
│   │   ├── routes/
│   │   │   └── index.tsx
│   │   │
│   │   ├── hooks/
│   │   │
│   │   ├── context/
│   │   │
│   │   ├── types/
│   │   │
│   │   └── utils/
│   │
│   ├── public/
│   │
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   └── README.md
│
│
├── docker-compose.yml
├── README.md
├── .gitignore
└── LICENSE

```

# Technology Stack

## Backend

- Python
- FastAPI
- SQLAlchemy
- PostgreSQL
- Alembic
- Pydantic
- JWT Authentication


## Frontend

- React
- TypeScript
- Tailwind CSS
- React Query
- React Router


## Development Tools

- Git
- Docker
- Pytest
- VS Code


---

# Repository Structure

```text
edusphere

  ├── backend
  │
  ├── frontend
  │
  ├── docker-compose.yml
  │
  └── README.md

```

## 💻 How to Run Locally

### 1️⃣ Prerequisites

Ensure you have the following installed on your machine:

Python 3.10+
PostgreSQL (running on port 5432)
Node.js & npm (for the React frontend)
uv (Python package manager)

### 2️⃣ Set Up the Database

Create a PostgreSQL database named edusphere_db.
Duplicate config.example.py and rename it to config.py.
Open config.py and update the DB_PASS with your PostgreSQL password.

### 3️⃣ Create virtual environment and install dependencies

```sh
# Create virtual environment and install dependencies
uv venv
uv pip install -r requirements.txt

# Run the deployment tool
uv run python db_deploy/deploy.py
```

### 4️⃣ Start the FastAPI Backend

Open a terminal and run:

```sh
uv run uvicorn main:app --reload
```

The API will run at http://127.0.0.1:8000
You can view the interactive Swagger API documentation at http://127.0.0.1:8000/docs

### 5️⃣ Start the React Frontend

Open a new terminal window, navigate to the frontend folder, and run:

```sh
cd frontend
npm install
npm run dev
```

The React app will run at http://localhost:5173

## 🔥 Future Vision
EduSphere aims to evolve into a complete education SaaS platform supporting:
- Schools
- Colleges
- Universities
- Training institutes
with capabilities including:
- Multi-tenant architecture
- Mobile applications
- AI-assisted learning
- Advanced analytics

## 🤝 Contribution

Feel free to fork this repository and submit pull requests! Contributions are welcome.

## 📜 License

This project is licensed under the MIT License.

For queries or collaborations, reach out to me at:

- 🔗 [LinkedIn Profile](https://www.linkedin.com/in/mohammad-ismail-382087105/)
