# Banking Workflow Application

A full-stack banking workflow application designed to manage users, employees, administrators, and loan applications through a role-based workflow.

The application provides a centralized platform where users can register, submit loan applications, track their applications, while employees can review assigned applications and administrators can manage users and employees.

## 🚀 Features

### 👤 User

- User registration and login
- User profile management
- Submit loan applications
- View submitted applications
- View individual application details
- Generate/print application details as PDF
- Track application status

### 👨‍💼 Employee

- Employee login
- Employee-specific dashboard
- View assigned loan applications
- Review application details
- Access applicant information

### 🛡️ Administrator

- Administrator dashboard
- View all registered users
- Register employees
- View all loan applications
- Manage banking workflow through an administrative interface

## 🏗️ Architecture

The application follows a full-stack layered architecture:

```text
┌──────────────────────────────┐
│        React Frontend        │
│                              │
│  Login / Register            │
│  User Dashboard              │
│  Employee Dashboard          │
│  Admin Dashboard             │
└──────────────┬───────────────┘
               │ REST API
               ▼
┌──────────────────────────────┐
│       Spring Boot API        │
│                              │
│ Controllers                  │
│      ↓                       │
│ Services                     │
│      ↓                       │
│ Repositories                 │
│      ↓                       │
│ JPA / Hibernate              │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│          MySQL               │
│      Banking Database        │
└──────────────────────────────┘
```

## 🛠️ Technology Stack

### Frontend

- React 18
- JavaScript / JSX
- Vite
- React Router
- Axios
- Bootstrap 5
- react-to-print

### Backend

- Java 17
- Spring Boot 3.4
- Spring Web
- Spring Data JPA
- Hibernate
- Spring AOP
- Maven

### Database

- MySQL
- JPA / Hibernate ORM

## 📁 Project Structure

```text
Anflow-Banking_Workflow_Application/
│
├── Backend/
│   └── BankingWorkFlowApp/
│       ├── src/
│       │   └── main/
│       │       ├── java/
│       │       │   └── com/
│       │       │       └── bankingworkflowapp/
│       │       │           ├── aop/
│       │       │           ├── controller/
│       │       │           ├── dto/
│       │       │           ├── entity/
│       │       │           ├── enums/
│       │       │           ├── exceptions/
│       │       │           ├── repositories/
│       │       │           └── services/
│       │       │
│       │       └── resources/
│       │
│       ├── pom.xml
│       └── mvnw
│
├── client/
│   ├── src/
│   │   ├── Context/
│   │   ├── Layouts/
│   │   ├── Pages/
│   │   ├── assets/
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
└── database/
    └── bankingworkflow_db.sql
```

## 🔐 Role-Based Workflow

The application separates the experience based on user roles.

```text
                    ┌─────────────┐
                    │    User     │
                    └──────┬──────┘
                           │
                    Submit Application
                           │
                           ▼
                  ┌─────────────────┐
                  │     Submitted   │
                  └────────┬────────┘
                           │
                           ▼
                    ┌─────────────┐
                    │   Employee  │
                    │    Review   │
                    └──────┬──────┘
                           │
                           ▼
                    Application
                     Processing
                           │
                           ▼
                    ┌─────────────┐
                    │    Admin    │
                    │   Dashboard │
                    └─────────────┘
```

## 🔌 API Endpoints

### Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/authentication` | Authenticate a user |
| POST | `/register` | Register a new user |

### User

| Method | Endpoint | Description |
|---|---|---|
| GET | `/user/{userId}` | Get user information |

### Applications

| Method | Endpoint | Description |
|---|---|---|
| GET | `/application/all` | Get all applications |
| GET | `/application/{applicationId}` | Get application by ID |
| GET | `/application/user/{userId}` | Get applications belonging to a user |
| POST | `/application/create/{userId}` | Create a loan application |
| GET | `/application/details/{applicationId}` | Get application/loan details |
| GET | `/application/approval/{userId}` | Get applications assigned to an employee |

### Administration

| Method | Endpoint | Description |
|---|---|---|
| GET | `/admin/allusers` | Get all users |
| POST | `/admin/register-emp` | Register an employee |

## ⚙️ Getting Started

### Prerequisites

Make sure the following are installed:

- Java 17+
- Maven
- Node.js and npm
- MySQL

### 1. Clone the repository

```bash
git clone https://github.com/harsh12chauhan/Anflow-Banking_Workflow_Application.git
cd Anflow-Banking_Workflow_Application
```

### 2. Configure MySQL

Create a MySQL database:

```sql
CREATE DATABASE bankingworkflow;
```

Configure your database connection using environment-specific configuration rather than committing database credentials to Git.

### 3. Start the Backend

Navigate to the Spring Boot application:

```bash
cd Backend/BankingWorkFlowApp
```

Run:

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

The backend is configured to run on:

```text
http://localhost:3000
```

### 4. Start the Frontend

Open another terminal:

```bash
cd client
npm install
npm run dev
```

The frontend can then be accessed through the URL displayed by Vite.

## 🧩 Backend Design

The backend follows a layered architecture:

```text
Controller
    ↓
Service Interface
    ↓
Service Implementation
    ↓
Repository
    ↓
Database
```

DTOs are used to transfer application data between the backend and frontend, while entities represent persistent database models.

The project also contains dedicated exception handling and an AOP package for cross-cutting concerns.

## 📋 Application Workflow

1. A user registers an account.
2. The user logs into the application.
3. The user submits a loan application.
4. The application is stored with a `SUBMITTED` status.
5. The application is assigned for employee processing.
6. Employees can view applications assigned to them.
7. Administrators can monitor users and applications.

## 🔒 Security Note

This project is intended as a learning/portfolio application.

Before deploying to production:

- Store database credentials in environment variables or a secret manager.
- Never commit passwords or other secrets to Git.
- Implement secure password hashing.
- Use a proper authentication mechanism such as JWT/session-based authentication.
- Add authorization checks on protected API endpoints.
- Configure production CORS appropriately.
- Use HTTPS in production.

## 📌 Current Status

This project is a full-stack banking workflow application demonstrating:

- REST API development
- Spring Boot
- Spring Data JPA
- Hibernate
- MySQL
- React
- Role-based frontend routing
- DTO-based API communication
- Service/repository architecture
- Exception handling
- AOP
- Full-stack application integration

## 🔮 Future Improvements

Potential improvements include:

- JWT-based authentication
- Password hashing with BCrypt
- Backend authorization using Spring Security
- Improved application approval/rejection workflow
- Application status history
- Pagination and filtering
- Validation using Bean Validation
- Automated unit and integration tests
- API documentation with Swagger/OpenAPI
- Docker support
- Environment-based configuration
- Production deployment

## 👨‍💻 Author

**Harsh Chauhan**

GitHub: [harsh12chauhan](https://github.com/harsh12chauhan)

---

⭐ If you find this project useful, consider giving the repository a star.
