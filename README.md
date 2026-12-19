# AI-Based Wastewater Quality Assessment and Treatment Recommendation System

An intelligent, full-stack web application designed to support wastewater quality assessment and treatment recommendations using water quality parameters and digital analysis.

## Project Overview

Wastewater quality assessment is important for environmental protection, water reuse, and sustainable water management. Traditional assessment methods often require laboratory testing and expert interpretation, which can make the process time-consuming.

The **AI-Based Wastewater Quality Assessment and Treatment Recommendation System** aims to simplify preliminary wastewater assessment through a digital platform.

The application allows users to submit water quality parameters such as **pH and Total Dissolved Solids (TDS)**, view assessment results, and explore treatment guidance.

It also supports wastewater image uploads, user dashboards, analysis history, and administrative management.

## Problem Statement

Wastewater may contain different physical and chemical contaminants that affect its suitability for reuse or discharge.

Manual assessment can be time-consuming and requires technical knowledge. A digital decision-support platform can help organize water quality information and provide preliminary assessment results.

## Proposed Solution

This project provides a web-based platform with two analysis channels:

1. **Parameter-Based Analysis:** Accepts pH and TDS values to generate preliminary wastewater quality assessments and treatment guidance.
2. **Image-Based Analysis:** Allows users to upload wastewater images for storage and future computer-vision integration.

The system is designed with a modular architecture so that advanced machine-learning services can be integrated into the backend.

## Key Features

### 1. Parameter-Based Wastewater Analysis

- Enter wastewater pH values.
- Enter Total Dissolved Solids (TDS).
- Submit water quality parameters for analysis.
- View preliminary assessment results.
- Access treatment recommendations.

### 2. Wastewater Image Upload

- Upload wastewater sample images.
- Drag-and-drop image upload support.
- Secure server-side image storage.
- View uploaded image records.
- Supports JPG, PNG, and WEBP formats.

*Image upload is implemented separately from actual computer-vision classification.*

### 3. User Authentication

- User registration and login.
- JWT-based authentication.
- Password hashing using bcryptjs.
- Protected application routes.
- User profile management.
- Password change functionality.

### 4. Dashboard and Analytics

- View analysis statistics.
- Monitor wastewater assessment history.
- Explore quality distribution.
- Visualize parameter trends using charts.

### 5. Analysis History

- View previous parameter analyses.
- Access uploaded image records.
- Search and filter analysis history.
- Review previous assessment results.

### 6. Admin Dashboard

- View registered users.
- Search user records.
- Activate or deactivate user accounts.
- Monitor overall platform statistics.

## Technology Stack

| Technology | Purpose |
|---|---|
| React.js 18 | Frontend development |
| Vite | Frontend development environment |
| Tailwind CSS | Responsive UI styling |
| React Router DOM | Frontend routing |
| Axios | API communication |
| Recharts | Data visualization |
| Lucide React | Icons |
| Node.js | Backend runtime |
| Express.js | REST API development |
| MongoDB | NoSQL database |
| Mongoose | MongoDB object modeling |
| JWT | User authentication |
| bcryptjs | Password hashing |
| Multer | Image upload handling |
| Helmet | HTTP security headers |
| Zod | Input validation |
| Express Rate Limit | Request rate limiting |

## System Architecture

```text
             USER
               |
               v
       REACT FRONTEND
         React + Vite
               |
               v
        EXPRESS BACKEND
          Node.js API
               |
       -------------------
       |        |        |
       v        v        v
   MongoDB   JWT Auth  Multer
   Database            Uploads
       |
       v
  Analysis & Recommendation
       |
       v
  Dashboard and Results

       FUTURE INTEGRATION
               |
               v
       PYTHON ML SERVICE
          FastAPI
               |
               v
       Random Forest Model
```

## Project Structure

```text
Ai-wastewater-Recommendation/
│
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── layouts/
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   │
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── package.json
│
├── server/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── services/
│   ├── scripts/
│   ├── uploads/
│   ├── app.js
│   ├── server.js
│   ├── .env.example
│   └── package.json
│
├── WaterModel/
│   └── Ganesh_Project/
│
├── package.json
├── package-lock.json
└── README.md
```

## Installation and Setup

### Prerequisites

Install the following:

- Node.js 18 or higher
- npm 9 or higher
- MongoDB
- Visual Studio Code (recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/Ganesh-Machale/Ai-wastewater-Recommendation.git
```

### Step 2: Navigate to the Project

```bash
cd Ai-wastewater-Recommendation
```

### Step 3: Configure the Backend

```bash
cd server
npm install
```

Create a `.env` file inside the server directory.

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/wastewater_db
JWT_SECRET=your_secure_random_secret
CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

Use your own secure JWT secret. Never commit real credentials or secret keys to GitHub.

### Step 4: Start the Backend

```bash
npm run dev
```

Backend server:

```text
http://localhost:5000
```

### Step 5: Configure the Frontend

Open another terminal:

```bash
cd client
npm install
```

### Step 6: Start the Frontend

```bash
npm run dev
```

Frontend application:

```text
http://localhost:5173
```

Make sure MongoDB is running before starting the backend.

## API Documentation

### Authentication APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Authenticate user |
| GET | `/api/auth/me` | Get logged-in user |
| PUT | `/api/auth/profile` | Update user profile |
| PUT | `/api/auth/change-password` | Change password |

### Wastewater Analysis APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/analysis/parameters` | Submit pH and TDS values |
| GET | `/api/analysis/parameters` | Retrieve parameter analysis history |
| POST | `/api/analysis/image` | Upload wastewater image |
| GET | `/api/analysis/images` | Retrieve uploaded images |
| GET | `/api/analysis/history` | Retrieve combined analysis history |

### Dashboard APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/dashboard/stats` | Retrieve dashboard statistics |

### Admin APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/admin/users` | View and search users |
| PATCH | `/api/admin/users/:id/status` | Update user account status |
| GET | `/api/admin/stats` | Retrieve system statistics |

## Security Features

- JWT-based authentication.
- Password hashing with bcryptjs.
- Protected routes and role-based access.
- Helmet security headers.
- CORS configuration.
- API rate limiting.
- Input validation.
- File type and MIME type validation.
- Secure image filenames.
- File upload size restrictions.
- Centralized error handling.

## Machine Learning Integration

The project is designed to support a separate Python-based machine-learning service.

A Random Forest model is part of the planned ML integration architecture. The backend uses a separate prediction service so that a future Python API can be connected without major frontend changes.

Potential future ML capabilities include:

- Water quality classification.
- Wastewater quality prediction.
- Treatment recommendation generation.
- Analysis of additional chemical parameters.
- Improved predictive accuracy through validated datasets.

Model performance should be reported only after evaluating the trained model on an appropriate independent test dataset.

## Future Enhancements

- Integrate a fully operational Python ML prediction service.
- Expand analysis beyond pH and TDS.
- Add validated wastewater datasets.
- Introduce image-based wastewater classification.
- Improve treatment recommendations using additional water quality parameters.
- Add downloadable assessment reports.
- Introduce real-time monitoring using IoT sensors.
- Add historical water quality trend analysis.
- Deploy the application to a cloud platform.

## Learning Outcomes

Through this project, I gained practical experience in:

- Building a full-stack MERN application.
- Developing REST APIs using Node.js and Express.
- Connecting MongoDB using Mongoose.
- Implementing JWT authentication.
- Managing user roles and protected routes.
- Handling file uploads using Multer.
- Creating dashboards and visualizations.
- Structuring a modular backend.
- Understanding machine-learning integration in web applications.
- Applying security practices in full-stack development.

## Project Repository

[View Source Code on GitHub](https://github.com/Ganesh-Machale/Ai-wastewater-Recommendation)

## Author

**Ganesh Machale**

B.Tech – Computer Science and Engineering

GitHub: [Ganesh-Machale](https://github.com/Ganesh-Machale)

---

**AI-Based Wastewater Quality Assessment and Treatment Recommendation System**

*Using technology and intelligent decision support to promote sustainable water management.*
