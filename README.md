# SecureTaskManage
## Project Overview

This project is a secure REST API based Task Manager application developed for the Backend Developer Intern assignment. It includes user registration, login, JWT authentication, role-based access control, protected CRUD APIs, PostgreSQL database integration, validation, error handling, and a basic frontend UI to interact with the APIs.

---

# Tech Stack

## Backend
- Java 21
- Spring Boot 4
- Spring Web
- Spring Security
- Spring Data JPA
- PostgreSQL
- JWT Authentication
- BCrypt Password Hashing
- Maven

## Frontend
- HTML
- CSS
- JavaScript

## Tools
- Docker
- Postman
- GitHub

---

# Features Implemented

## Authentication
- User registration
- User login
- Password hashing using BCrypt
- JWT token generation
- JWT-based protected APIs

## Role-Based Access
- USER role
- ADMIN role
- USER can manage own tasks
- ADMIN can access user list

## Task CRUD
- Create task
- Get own tasks
- Update task
- Delete task

## Security
- Stateless JWT authentication
- Password hashing
- Protected task routes
- Admin-only route
- Validation and global error handling

## Frontend UI
- Register page
- Login page
- Dashboard page
- Create task
- View tasks
- JWT token stored in localStorage

---

# Project Structure

```text
secureTaskManager
│
├── src/main/java/com/jsp/secureTaskManager
│   ├── controller
│   ├── service
│   ├── serviceImpl
│   ├── repository
│   ├── entity
│   ├── dto
│   ├── security
│   ├── config
│   └── exception
│
├── src/main/resources/static/frontend
│   ├── index.html
│   ├── login.html
│   ├── dashboard.html
│   ├── style.css
│   └── script.js
│
├── docker-compose.yml
├── postman_collection.json
├── pom.xml
└── README.md
Database

Database used: PostgreSQL

Database name:

secure_task_manager
Docker Setup

Start PostgreSQL container:

docker compose up -d

Check running containers:

docker ps
Application Properties
spring.application.name=secure-task-manager-backend

spring.datasource.url=jdbc:postgresql://localhost:5432/secure_task_manager
spring.datasource.username=postgres
spring.datasource.password=postgres

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
How to Run Project
Step 1

Start Docker Desktop.

Step 2

Run PostgreSQL container:

docker compose up -d
Step 3

Run Spring Boot application:

Right Click Project → Run As → Spring Boot App
Step 4

Test APIs using Postman.

Step 5

Open frontend:

http://localhost:8080/frontend/index.html
API Endpoints
Register User
POST http://localhost:8080/api/v1/auth/register

Request body:

{
  "name": "Pramod",
  "email": "pramod@gmail.com",
  "password": "12345",
  "role": "USER"
}
Login User
POST http://localhost:8080/api/v1/auth/login

Request body:

{
  "email": "pramod@gmail.com",
  "password": "12345"
}

Response contains JWT token.

Create Task
POST http://localhost:8080/api/v1/tasks

Authorization:

Bearer Token required

Request body:

{
  "title": "Complete Backend Assignment",
  "description": "Finish JWT authentication project",
  "completed": false
}
Get My Tasks
GET http://localhost:8080/api/v1/tasks

Authorization:

Bearer Token required
Update Task
PUT http://localhost:8080/api/v1/tasks/1

Authorization:

Bearer Token required

Request body:

{
  "title": "Updated Task",
  "description": "Updated description",
  "completed": true
}
Delete Task
DELETE http://localhost:8080/api/v1/tasks/1

Authorization:

Bearer Token required
Admin: Get All Users
GET http://localhost:8080/api/v1/admin/users

Authorization:

Admin Bearer Token required
Role-Based Access Rules
API	Access
/api/v1/auth/register	Public
/api/v1/auth/login	Public
/api/v1/tasks/**	USER / ADMIN
/api/v1/admin/**	ADMIN only
Frontend Flow
User registers from index.html
User logs in from login.html
JWT token is stored in browser localStorage
User is redirected to dashboard
User can create and view tasks from dashboard
Scalability Note

The project follows a modular layered architecture with separate controller, service, repository, DTO, security, configuration, and exception layers. This structure makes it easy to add new modules in the future.

For scalability, the system can be extended by separating authentication, user management, and task management into independent microservices. Redis caching can be added for frequently accessed data, and load balancing can be used when multiple backend instances are deployed. Since JWT authentication is stateless, the backend can be horizontally scaled easily.

Project Status

Completed:

Authentication
JWT security
Role-based access
Task CRUD
PostgreSQL integration
Basic frontend UI
Postman API documentation
README documentation
