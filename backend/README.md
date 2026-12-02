# 🌍 Multilingual Travel Guide – Backend

The backend service of the Multilingual Travel Guide Application is developed using **Java 17, Spring Boot, Spring Data JPA, Hibernate, and MySQL**.

It provides REST APIs to manage tourist places, users, and reviews, and integrates with the React frontend.

## ✨ Backend Features

- RESTful API development.
- Tourist place retrieval and management.
- Search and category filtering support.
- User registration and login endpoints.
- Review creation and retrieval.
- MySQL database integration.
- Layered architecture.
- DTO-based request and response handling.
- Validation and exception handling.

## 🛠️ Backend Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Java 17 |
| Framework | Spring Boot |
| Web Layer | Spring Web |
| Persistence | Spring Data JPA |
| ORM | Hibernate |
| Database | MySQL |
| Build Tool | Maven |
| Testing | JUnit, Mockito, MockMvc |

## 🏗️ Backend Architecture

The backend follows a layered architecture:

```text
Client Request
      |
      v
Controller Layer
      |
      v
Service Layer
      |
      v
Repository Layer
      |
      v
MySQL Database
```

### Main Components

- **Controller:** Handles incoming REST API requests.
- **Service:** Contains application business logic.
- **Repository:** Performs database operations.
- **Entity/Model:** Represents database entities.
- **DTO:** Structures API request and response data.
- **Exception Handling:** Handles application errors and exceptions.
- **Validation:** Validates incoming data.

## 📁 Backend Folder Structure

```text
backend/
│
├── .mvn/
│   └── wrapper/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/travelguide/
│   │   │       ├── controller/
│   │   │       ├── service/
│   │   │       ├── repository/
│   │   │       ├── model/
│   │   │       ├── dto/
│   │   │       └── util/
│   │   │
│   │   └── resources/
│   │       └── application.properties
│   │
│   └── test/
│       └── java/
│
├── pom.xml
├── mvnw
├── mvnw.cmd
├── Dockerfile
└── README.md
```

*Note: The package and folder names above should match the actual source code structure.*

## 🔗 REST API Endpoints

### 📍 Places API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/places` | Retrieve all tourist places |
| GET | `/api/places/{id}` | Retrieve a specific place |
| POST | `/api/places` | Add a tourist place |

### 👤 Users API

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/users/register` | Register a user |
| POST | `/api/users/login` | Login a user |
| GET | `/api/users/{id}` | Retrieve user details |

### ⭐ Reviews API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/reviews/place/{placeId}` | Retrieve reviews for a place |
| POST | `/api/reviews` | Submit a review |

## 🗄️ Database Configuration

The backend uses MySQL with Spring Data JPA and Hibernate.

### 1. Create a Database

Open MySQL and execute:

```sql
CREATE DATABASE travel_db;
```

### 2. Configure application.properties

Open:

`src/main/resources/application.properties`

Example configuration:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/travel_db
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Replace the username and password with your local MySQL credentials.

**Security:** Do not commit actual database passwords or other secrets to GitHub.

## ⚙️ Setup and Installation

### Prerequisites

- Java 17 or compatible JDK
- MySQL
- Git
- Maven (optional if using Maven Wrapper)

### 1. Clone the Repository

```bash
git clone https://github.com/pratiksha-bawaskar/travel-guide-application.git
cd travel-guide-application/backend
```

### 2. Configure MySQL

Create the `travel_db` database and update `application.properties` with your database credentials.

### 3. Build the Application

On Windows:

```bash
mvnw.cmd clean install
```

### 4. Run the Application

On Windows:

```bash
mvnw.cmd spring-boot:run
```

Alternatively, if Maven is installed:

```bash
mvn spring-boot:run
```

The backend runs on the configured Spring Boot server port (commonly `8080`, unless changed in the application configuration).

## 🧪 Testing

The project uses the following testing technologies where implemented:

- JUnit
- Mockito
- MockMvc

Run tests on Windows:

```bash
mvnw.cmd test
```

## 🌐 Frontend Integration

The backend exposes REST APIs that are consumed by the React frontend using Axios.

The frontend and backend must both be running for the complete application to work locally.

## 🐳 Docker

The backend repository contains a Dockerfile for container-based deployment.

Docker image build and run commands depend on the actual Dockerfile configuration.

## 🔮 Future Enhancements

- JWT-based authentication
- Role-based authorization
- Enhanced API security
- Swagger/OpenAPI documentation
- Improved logging and monitoring
- Additional backend validations

## 👩‍💻 Author

**Pratiksha Bawaskar**

[GitHub](https://github.com/pratiksha-bawaskar) | [Portfolio](https://pratikshab-portfolio.netlify.app/)

For the complete application, visit the [Main Repository](https://github.com/pratiksha-bawaskar/travel-guide-application).
