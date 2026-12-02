# 🌍 Multilingual Travel Guide – Frontend

The frontend of the Multilingual Travel Guide Application is developed using **React and Vite**. It provides a responsive and multilingual user interface and communicates with the Spring Boot backend through REST APIs using Axios.

## ✨ Features

### 🗺️ Tourist Places
- View available tourist destinations.
- Search places by name or location.
- Filter places by category.
- View detailed information about destinations.

### ⭐ Reviews
- Add reviews after login.
- View reviews for individual destinations.
- Refresh reviews after submission.

### ❤️ Favourites
- Add and remove favourite destinations.
- Maintain favourite places using localStorage.

### 🌐 Multilingual Support
Implemented using i18next:
- English
- Hindi
- Marathi

### 👤 User Authentication
- User registration
- User login
- Frontend session handling using localStorage

### 🎨 User Interface
- Responsive layout
- Dark mode interface

## 🛠️ Frontend Technology Stack

| Category | Technology |
|---|---|
| UI Library | React.js |
| Build Tool | Vite |
| Language | JavaScript |
| Routing | React Router |
| API Integration | Axios |
| State Management | React Hooks |
| Internationalization | i18next |
| Styling | CSS |
| Browser Storage | localStorage |

## 📸 Frontend Screenshots

### Dashboard
![Dashboard](public/images/screenshots/Dashboard.png)

### Dark Mode Dashboard
![Dark Mode Dashboard](public/images/screenshots/Dark_Mode_Dashboard.png)

### Login
![Login](public/images/screenshots/Login.png)

### Registration
![Register](public/images/screenshots/Register.png)

### Favourite Places
![Favourite](public/images/screenshots/Favourite.png)

### Place Details
![View Details](public/images/screenshots/View_Details.png)

### Add to My Trip
![Add to My Trip](public/images/screenshots/Add_to_MY_TRIP.png)

## 📁 Frontend Folder Structure

```text
frontend/
│
├── public/
│   └── images/
│       └── screenshots/
│
├── src/
│   ├── components/
│   ├── pages/
│   ├── i18n/
│   ├── App.jsx
│   ├── main.jsx
│   └── App.css
│
├── package.json
├── vite.config.js
└── README.md
```

## ⚙️ Setup Instructions

### Prerequisites
- Node.js
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/pratiksha-bawaskar/travel-guide-application.git
cd travel-guide-application/frontend
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Start the Development Server

```bash
npm run dev
```

The frontend will be available at:

`http://localhost:5173/`

## 🔗 Backend Integration

The frontend communicates with the Spring Boot backend using Axios.

Ensure that the backend is running and that API requests point to the correct backend URL.

Example API endpoint:

```javascript
axios.get("http://localhost:8080/api/places");
```

Update the API base URL according to your local or deployed backend configuration.

## 🏗️ Build

To create a production build:

```bash
npm run build
```

The production files will be generated in the `dist/` directory.

## 🌐 Deployment

The frontend can be deployed using platforms such as:

- Netlify
- Vercel
- Other static hosting platforms

For production deployment, configure the backend API URL correctly.

## 👩‍💻 Author

**Pratiksha Bawaskar**

[GitHub](https://github.com/pratiksha-bawaskar) | [Portfolio](https://pratikshab-portfolio.netlify.app/)

For the complete project, visit the [Main Repository](https://github.com/pratiksha-bawaskar/travel-guide-application).
