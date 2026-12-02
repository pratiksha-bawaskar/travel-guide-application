# 🌍 Multilingual Travel Guide Application

A full-stack Multilingual Travel Guide Application built using **React, Spring Boot, REST APIs, and MySQL**. The application allows users to explore tourist destinations, search and filter places, view destination details, submit reviews, manage favourite places, and use the interface in **English, Hindi, and Marathi**.

## ✨ Key Features

- Browse tourist destinations.
- Search places by name or location.
- Filter destinations by category.
- View detailed information about tourist places.
- Register and log in using email and password.
- Add and view reviews for destinations.
- Automatically refresh reviews after submission.
- Add and remove favourite places using localStorage.
- Switch between English, Hindi, and Marathi.
- Responsive user interface.
- REST API integration with Spring Boot.
- MySQL database integration.
- Backend validation and exception handling.

## 🛠️ Technology Stack

### Frontend
- React.js
- Vite
- JavaScript
- React Router
- Axios
- React Hooks
- i18next
- HTML5 and CSS3
- localStorage

### Backend
- Java 17
- Spring Boot
- Spring Web
- Spring Data JPA
- Hibernate
- Maven
- MySQL
- JUnit
- Mockito
- MockMvc

## 🏗️ System Architecture

The application follows a frontend-backend architecture.

**React Frontend → REST APIs → Spring Boot Backend → MySQL Database**

- The React frontend provides the user interface.
- Axios communicates with the backend through REST APIs.
- The Spring Boot backend handles business logic, validation, and database operations.
- MySQL stores application data.

## 🔄 Application Flow

1. Users open the Travel Guide application.
2. Tourist places are retrieved from the backend REST API.
3. Users can search, filter, and explore destinations.
4. Users can view detailed information about a selected place.
5. Registered users can log in and submit reviews.
6. Users can manage their favourite places.
7. The interface supports English, Hindi, and Marathi.

## 📸 Application Screenshots

### 1. Dashboard
![Travel Guide Dashboard](frontend/public/images/screenshots/Dashboard.png)

### 2. Dark Mode Dashboard
![Dark Mode Dashboard](frontend/public/images/screenshots/Dark_Mode_Dashboard.png)

### 3. Login
![Login Page](frontend/public/images/screenshots/Login.png)

### 4. Registration
![Registration Page](frontend/public/images/screenshots/Register.png)

### 5. Favourite Places
![Favourite Places](frontend/public/images/screenshots/Favourite.png)

### 6. Place Details
![Place Details](frontend/public/images/screenshots/View_Details.png)

### 7. Add to My Trip
![Add to My Trip](frontend/public/images/screenshots/Add_to_MY_TRIP.png)

## 💻 Frontend Overview

The frontend is developed using React and Vite.

Main components and functionality include:

- Tourist place listing
- Search and category filtering
- Place details
- User authentication pages
- Reviews
- Favourite places
- Multilingual interface using i18next
- API integration using Axios
- Responsive UI

For frontend-specific information, refer to [`frontend/README.md`](frontend/README.md).

## ⚙️ Backend Overview

The backend is developed using Spring Boot and follows a layered architecture.

Main backend components include:

- Controllers
- Services
- Repositories
- Entities and Models
- DTOs
- Validation
- Exception handling
- MySQL database integration

For backend-specific information, refer to [`backend/README.md`](backend/README.md).

## 🔗 REST API Endpoints

### Places API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/places` | Retrieve all places, with search and filtering support |
| GET | `/api/places/{id}` | Retrieve details of a place |
| POST | `/api/places` | Add a place |

### Users API

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/users/register` | Register a user |
| POST | `/api/users/login` | Authenticate a user |
| GET | `/api/users/{id}` | Retrieve user details |

### Reviews API

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/reviews/place/{placeId}` | Retrieve reviews for a place |
| POST | `/api/reviews` | Submit a review |

## 🗄️ Database

The application uses **MySQL** with Spring Data JPA and Hibernate.

The database manages information related to:

- Users
- Tourist places
- Reviews

## 🔐 Authentication

The application provides user registration and login using email and password.

User session information is maintained on the frontend using localStorage.

**Note:** The current implementation uses localStorage-based session handling. JWT-based authentication and stronger authorization can be considered future enhancements.

## 📁 Repository Structure

```text
travel-guide-application/
│
├── frontend/
│   ├── public/
│   │   └── images/
│   │       └── screenshots/
│   ├── src/
│   ├── package.json
│   ├── vite.config.js
│   └── README.md
│
├── backend/
│   ├── src/
│   ├── .mvn/
│   ├── pom.xml
│   ├── mvnw
│   ├── mvnw.cmd
│   ├── Dockerfile
│   └── README.md
│
├── Multilingual-Travel_Guide.pdf
└── README.md
```

## 🚀 Setup and Installation

### Prerequisites

- Java 17 or compatible JDK
- Node.js and npm
- MySQL
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/pratiksha-bawaskar/travel-guide-application.git
cd travel-guide-application
```

### 2. Backend Setup

Open a terminal:

```bash
cd backend
```

Configure your MySQL database and update the database credentials in:

`src/main/resources/application.properties`

Example configuration:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/travel_db
spring.datasource.username=root
spring.datasource.password=your_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Run the backend on Windows:

```bash
mvnw.cmd spring-boot:run
```

Alternatively, use Maven:

```bash
mvn spring-boot:run
```

### 3. Frontend Setup

Open another terminal from the repository root:

```bash
cd frontend
npm install
npm run dev
```

The frontend will be available at:

`http://localhost:5173/`

### 4. Frontend and Backend Integration

Ensure the backend is running and the frontend API configuration points to the correct backend URL.

## 🧪 Testing

The backend uses the following testing technologies, where implemented:

- JUnit
- Mockito
- MockMvc

Run backend tests from the backend directory:

```bash
mvnw.cmd test
```

## 🌐 Deployment

The frontend and backend can be deployed separately.

- **Frontend:** Netlify, Vercel, or other static hosting platforms.
- **Backend:** Render, Railway, AWS, or other Java-compatible hosting platforms.

Deployment requires the frontend API configuration to point to the deployed backend URL.

## 🔮 Future Enhancements

- JWT-based authentication
- Role-based authorization
- Improved application security
- Advanced search and recommendation features
- Additional Indian and international languages
- Swagger/OpenAPI documentation
- Enhanced deployment and monitoring

## 👩‍💻 Author

**Pratiksha Bawaskar**

- GitHub: [pratiksha-bawaskar](https://github.com/pratiksha-bawaskar)
- Portfolio: [Visit Portfolio](https://pratikshab-portfolio.netlify.app/)
