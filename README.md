# Employee Management System (Spring Boot)

This is a backend application built using Spring Boot to manage employee data efficiently through RESTful APIs.

## 🚀 Features
- Create, update, delete employees
- Fetch all employees and individual employee details
- REST API based architecture
- Layered structure (Controller → Service → Repository)
- Exception handling and validation

## 🛠 Tech Stack
- Java
- Spring Boot
- Hibernate (JPA)
- MySQL
- REST API

## 📂 Project Structure
- Controller Layer: Handles HTTP requests
- Service Layer: Contains business logic
- Repository Layer: Handles database operations
- Entity: Maps Java objects to database tables

## ▶️ How to Run
1. Clone the repository
2. Open in IntelliJ / Eclipse
3. Configure MySQL database in `application.properties`
4. Run the main class
5. Test APIs using Postman

## 📌 API Endpoints
- GET /api/employees
- GET /api/employees/{id}
- POST /api/employees
- PUT /api/employees/{id}
- DELETE /api/employees/{id}

## 💡 Description
This project demonstrates how to build a RESTful backend using Spring Boot and JPA with proper architecture and database integration.
