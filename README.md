# Experiment 7: Role-Based Authorization (RBAC) in Spring Boot

## 🎯 Objective
Implement Role-Based Access Control (RBAC) in a Spring Boot application using Spring Security, JPA, and H2 database to demonstrate authentication and authorization with proper 401/403 responses.

## 🧩 Features
- **User Authentication** using Spring Security with HTTP Basic Auth
- **Role-Based Authorization** with `ROLE_USER` and `ROLE_ADMIN`
- **Custom Login Endpoint** via `POST /api/auth/login`
- **Protected APIs** accessible only to authorized roles
- **H2 In-Memory Database** for user/role persistence
- **BCrypt Password Encoding** for secure password storage

## 🔐 Roles & Access Control

| Endpoint | Method | Access Rule | Role Required |
| :--- | :--- | :--- | :--- |
| `/api/public/hello` | GET | Public | None |
| `/api/auth/login` | POST | Public | None |
| `/api/user/profile` | GET | Authenticated | ROLE_USER, ROLE_ADMIN |
| `/api/admin/dashboard` | GET | Admin Only | ROLE_ADMIN |

## 👤 Demo Credentials (Seeded on Startup)

| Username | Password | Role |
| :--- | :--- | :--- |
| `user1` | `user123` | ROLE_USER |
| `admin1` | `admin123` | ROLE_ADMIN |

## 📁 Project Structure

```
src/
├── main/
│   ├── java/
│   │   └── com/example/experiment7/
│   │       ├── config/
│   │       │   └── SecurityConfig.java
│   │       ├── controller/
│   │       │   ├── AuthController.java
│   │       │   ├── PublicController.java
│   │       │   ├── UserController.java
│   │       │   └── AdminController.java
│   │       ├── dto/
│   │       │   ├── LoginRequest.java
│   │       │   └── LoginResponse.java
│   │       ├── entity/
│   │       │   ├── User.java
│   │       │   └── Role.java
│   │       ├── repository/
│   │       │   └── UserRepository.java
│   │       ├── service/
│   │       │   ├── CustomUserDetailsService.java
│   │       │   └── AuthService.java
│   │       ├── util/
│   │       │   └── DataInitializer.java
│   │       └── Experiment7Application.java
│   └── resources/
│       ├── application.properties
│       └── data.sql
├── test/
└── pom.xml

screenshots/
├── 01-login-success.png
├── 02-user-endpoint-success.png
├── 03-admin-endpoint-success.png
└── 04-access-denied.png
```

## 🚀 How to Run

### Prerequisites
- Java 17 or higher
- Maven 3.8+

### Steps
1. Clone the repository
2. Navigate to the project root
3. Run the application:
   ```bash
   mvn spring-boot:run
   ```
4. The server starts on `http://localhost:8080`

## 🧪 Postman Testing Guide

### Case 1: Access Public Endpoint (No auth needed)
- **Method**: GET
- **URL**: `http://localhost:8080/api/public/hello`
- **Expected**: `200 OK`
```json
{ "message": "This is a public endpoint" }
```

### Case 2: Login with Valid Credentials
- **Method**: POST
- **URL**: `http://localhost:8080/api/auth/login`
- **Body** (JSON):
```json
{ "username": "user1", "password": "user123" }
```
- **Expected**: `200 OK`
```json
{ "message": "Login successful", "username": "user1", "role": "ROLE_USER" }
```

### Case 3: Login with Invalid Credentials
- **Method**: POST
- **URL**: `http://localhost:8080/api/auth/login`
- **Body** (JSON):
```json
{ "username": "user1", "password": "wrongpassword" }
```
- **Expected**: `401 Unauthorized`
```json
{ "message": "Invalid credentials", "username": null, "role": null }
```

### Case 4: USER Accessing User Endpoint
- **Method**: GET
- **URL**: `http://localhost:8080/api/user/profile`
- **Auth**: Basic Auth → username: `user1`, password: `user123`
- **Expected**: `200 OK`
```json
{ "message": "Welcome, authenticated user" }
```

### Case 5: USER Accessing Admin Endpoint (Should be denied)
- **Method**: GET
- **URL**: `http://localhost:8080/api/admin/dashboard`
- **Auth**: Basic Auth → username: `user1`, password: `user123`
- **Expected**: `403 Forbidden`

### Case 6: ADMIN Accessing Admin Endpoint
- **Method**: GET
- **URL**: `http://localhost:8080/api/admin/dashboard`
- **Auth**: Basic Auth → username: `admin1`, password: `admin123`
- **Expected**: `200 OK`
```json
{ "message": "Welcome, admin" }
```

### Case 7: No Authentication (Should get 401)
- **Method**: GET
- **URL**: `http://localhost:8080/api/user/profile`
- **Auth**: None
- **Expected**: `401 Unauthorized`

## 📸 Screenshots
See the `screenshots/` folder for Postman testing screenshots demonstrating:
1. ✅ Login request with valid credentials
2. ✅ USER accessing `/api/user/profile` successfully
3. ✅ ADMIN accessing `/api/admin/dashboard` successfully
4. ✅ USER denied access to `/api/admin/dashboard` (403 Forbidden)

## 🛠️ Technologies Used
- **Spring Boot 3.2.4**
- **Spring Security** (HTTP Basic Auth)
- **Spring Data JPA**
- **H2 Database** (in-memory)
- **Maven**
- **Java 17**
