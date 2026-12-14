# Suhana Safar – Bus Transport Management System

Suhana Safar is a full-stack bus transport management web application that simplifies bus discovery, seat booking, schedule viewing, and passenger assistance. It combines an interactive map interface, simulated real-time bus tracking, booking management, and emergency contact features.

## Live Demo

- **Frontend:** [Suhana Safar](https://suhana-safar.vercel.app/)
- **Backend:** [Backend API](https://suhana-safar-backend.onrender.com)

## Features

### 1. User Authentication

- User registration and login.
- JWT-based authentication.
- Password hashing using bcryptjs.
- New user registrations default to the passenger role.
- Frontend protected routes check for the presence of an authentication token.
- Backend middleware verifies JWTs and identifies authenticated users.


### 2. Bus Management and Location Tracking

- View available buses with details such as bus number, route, driver, capacity, and fare.
- Search buses by bus number, route, or driver name.
- Visualize bus locations on an interactive map using Leaflet and OpenStreetMap.
- Store and update bus coordinates in MongoDB.
- Broadcast location updates to connected clients using Socket.IO.
- Select a bus and simulate its movement along predefined coordinates.
- View selected bus information alongside the map.

*Note: Bus movement is simulated using predefined coordinates. Physical GPS device integration is not implemented.*

### 3. Seat Booking Management

- Book seats on available buses.
- View personal booking history.
- Prevent booking a seat that already has an active booking.
- View booking status, including confirmed and cancelled bookings.
- Retrieve the number of booked seats for a selected bus.
- Display bus capacity, booked seats, and calculated available seats.


### 4. Bus Schedule Management

- View available bus schedules.
- Display bus number, route, travel date, departure time, and arrival time.
- Retrieve schedules along with their associated bus information.


### 5. Emergency Contact Management

- Display predefined emergency service numbers.
- Add, view, and delete personal emergency contacts.
- Store personal emergency contacts in MongoDB.
- Access phone numbers for quick communication.

### 6. Personal Contact Management

- Add and view personal contacts.
- Delete saved contacts.
- Support backend operations for creating, retrieving, updating, and deleting contacts.

### 7. Dashboard and Statistics

- Display the total number of buses.
- Show buses with saved location information.
- Display confirmed bookings, cancelled bookings, and total booking requests.
- View personal booking statistics, including confirmed, cancelled, and total requests.

### 8. Feedback Submission

- Submit feedback through the application.
- Store feedback in MongoDB.


### 9. Rule-Based Chat Assistant

- Respond to predefined questions related to buses, bookings, schedules, emergency support, and application usage.
- Provide quick-question suggestions.
- Display predefined conversational responses based on keyword matching.

*Note: The chatbot uses predefined responses and keyword matching. It does not currently integrate an external AI/LLM service.*

### 10. Light and Dark Theme

- Toggle between light and dark themes.
- Persist the selected theme using browser local storage.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React 19, Vite 7, JavaScript |
| Styling | Tailwind CSS 4 |
| Routing | React Router 7 |
| HTTP Client | Axios |
| Maps | Leaflet, React Leaflet, OpenStreetMap |
| Backend | Node.js, Express 5 |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| Real-Time Communication | Socket.IO, Socket.IO Client |
| Notifications | React Hot Toast |
| Development Tools | Nodemon, ESLint |

## Project Structure

```text
Suhana_Safar/
│
├── client/
│   ├── src/
│   │   ├── components/
│   │   │   ├── bus/
│   │   │   ├── chat/
│   │   │   ├── context/
│   │   │   ├── layout/
│   │   │   └── ProtectedRoute.jsx
│   │   ├── pages/
│   │   ├── services/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   ├── package.json
│   └── vite.config.js
│
├── server/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── index.js
│   ├── socket.js
│   ├── seedBuses.js
│   ├── seedSchedules.js
│   └── package.json
│
└── README.md
```

## Backend API Modules

The Express backend exposes the following API route groups under `/api`:

| API Route | Responsibility |
|---|---|
| `/api/users` | User registration, login, and admin-authorized user creation |
| `/api/buses` | Bus information and location management |
| `/api/bookings` | Seat booking, cancellation, booking retrieval, and booked-seat counts |
| `/api/emergency` | Emergency contact management |
| `/api/schedules` | Schedule retrieval and admin-protected schedule creation |
| `/api/contacts` | Personal contact management |
| `/api/feedback` | Feedback submission and admin-protected retrieval/deletion |
| `/api/dashboard` | Dashboard statistics |
| `/api/ai` | Rule-based chatbot responses |

## Getting Started

### Prerequisites

- Node.js and npm
- MongoDB database (local instance or MongoDB Atlas)

### 1. Clone the Repository

```bash
git clone https://github.com/Nandini-1811/Suhana_Safar.git
cd Suhana_Safar
```

### 2. Backend Setup

Navigate to the server directory and install dependencies:

```bash
cd server
npm install
```

Create a `.env` file inside the `server` directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Start the backend development server:

```bash
npm run dev
```

The backend uses port `5000` by default, or the port specified by the `PORT` environment variable.

### 3. Frontend Setup

Open another terminal and navigate to the client directory:

```bash
cd client
npm install
npm run dev
```

The frontend development server runs at:

```text
http://localhost:5173
```

**Important:** The current frontend API service points directly to the deployed Render backend URL. Starting the backend locally does not automatically redirect frontend API requests to localhost.

## Available Scripts

### Frontend (`client`)

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Build the frontend for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

### Backend (`server`)

| Command | Description |
|---|---|
| `npm run dev` | Start the backend using Nodemon |
| `npm start` | Start the backend using Node.js |

## Deployment

- **Frontend:** Vercel
- **Backend:** Render
- **Database:** MongoDB

