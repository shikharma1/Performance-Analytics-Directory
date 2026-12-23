# AuraPerformance AI — Performance Analytics Directory

A full-stack **MERN** (MongoDB, Express, React, Node.js) HR performance analytics and employee directory platform with **JWT authentication**, **multi-criteria search & filtering**, and **AI-powered promotion, training, and comparative ranking insights** powered by OpenRouter.

---

## Overview

**AuraPerformance AI** enables HR teams and engineering managers to:
- Securely manage an organization's employee directory with performance scores, skill inventories, departments, and experience tracking.
- Monitor real-time workforce KPIs and filter talent by department, skill/keyword, performance range, and tenure.
- Generate structured AI performance audits for individual employees and comparative team rankings across multiple employees.

---

## Key Features

- **HR/Admin Authentication**
  - Registration (`/register` → `POST /api/auth/signup`) and login (`/login` → `POST /api/auth/login`) with `bcryptjs` password hashing and 30-day JWT tokens.
  - All employee and AI endpoints are protected by Bearer token verification (`authMiddleware.js`), and frontend routes are guarded by `ProtectedRoute`.
- **Employee Directory & Analytics Dashboard (`/`)**
  - **KPI Summary Cards**: Displays total employees, average performance score, and promotion-ready candidates (`performanceScore >= 80` and `experience >= 3` years).
  - **Full CRUD Modal (`EmployeeForm`)**: Create, edit, and delete employee profiles across supported departments (`Development`, `Design`, `Marketing`, `Sales`, `HR`, `Product`).
  - **Debounced Search & Multi-Filters**: Filter in real time by department, keyword (`name`, `email`, or `skills`), performance score range (`minScore`–`maxScore`), and minimum experience (`minExperience`).
  - **Table & Card Views**: Toggle between structured table rows and visual employee cards.
- **AI Performance Recommendations (`/recommendations`)**
  - **Single Employee Audit**: Evaluates an individual employee and returns promotion eligibility (`eligible` + `justification`), prioritized skill training suggestions (`High` / `Medium` / `Low`), and qualitative feedback (`strengths`, `improvements`, `summary`).
  - **Comparative Team Ranking**: Compares 2 or more selected employees and produces a ranked leaderboard (`rank`, `score`, `experience`, `reason`, `promotionRecommendation`: `Promote Now` | `Growth Watchlist` | `Needs Development`) alongside an executive `overallSummary`.
- **Seed Data & Integration Test Suite**
  - `backend/seed.js` populates MongoDB with 6 realistic sample employees across multiple departments.
  - `test_script.js` runs 15 automated API integration tests covering auth, validation, CRUD, search/filtering, and OpenRouter AI endpoints.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, Vite 8, React Router DOM 7, Axios |
| **Backend** | Node.js, Express 5, Mongoose 9 |
| **Authentication** | JSON Web Tokens (`jsonwebtoken`), `bcryptjs` |
| **Database** | MongoDB |
| **AI Provider** | OpenRouter Chat Completions API (default: `google/gemini-2.5-flash`) |
| **Middleware & Tooling** | `cors`, `dotenv`, `nodemon`, ESLint |

---

## Project Structure

```text
Performance-Analytics-Directory/
├── backend/
│   ├── config/
│   │   └── db.js                  # MongoDB connection helper
│   ├── controllers/
│   │   ├── aiController.js        # OpenRouter single audit & team ranking logic
│   │   ├── authController.js      # HR/Admin signup & login handlers
│   │   └── employeeController.js  # Employee CRUD & search/filter handlers
│   ├── middleware/
│   │   ├── authMiddleware.js      # JWT Bearer token verification (protect)
│   │   └── errorMiddleware.js     # Centralized Mongoose & Express error handler
│   ├── models/
│   │   ├── Employee.js            # Employee schema & validation rules
│   │   └── User.js                # HR/Admin user schema & bcrypt pre-save hook
│   ├── routes/
│   │   ├── aiRoutes.js            # AI recommendation route
│   │   ├── authRoutes.js          # Auth signup & login routes
│   │   └── employeeRoutes.js      # Protected employee routes
│   ├── package.json
│   ├── seed.js                    # Sample employee database seeder
│   └── server.js                  # Express app, route bindings & health checks
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   │   ├── EmployeeForm.jsx   # Create/Edit employee modal form
│   │   │   ├── Navbar.jsx         # Navigation bar & logout controls
│   │   │   └── ProtectedRoute.jsx # Client-side auth guard
│   │   ├── context/
│   │   │   └── AuthContext.jsx    # Auth state, localStorage & Axios instance
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx      # KPIs, filters, Table/Card directory views
│   │   │   ├── Login.jsx          # HR Admin login page
│   │   │   ├── Recommendations.jsx# Single audit & team ranking workspace
│   │   │   └── Register.jsx       # HR Admin registration page
│   │   ├── App.jsx                # Route definitions
│   │   └── main.jsx
│   ├── eslint.config.js
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
└── test_script.js                 # End-to-end API integration test script
```

---

## Data Models

### `User` (`backend/models/User.js`)
| Field | Type | Rules |
| :--- | :--- | :--- |
| `name` | `String` | Required, trimmed |
| `email` | `String` | Required, unique, lowercase, valid email format |
| `password` | `String` | Required, min 6 characters (hashed with `bcryptjs`) |

### `Employee` (`backend/models/Employee.js`)
| Field | Type | Rules |
| :--- | :--- | :--- |
| `name` | `String` | Required, trimmed |
| `email` | `String` | Required, unique, lowercase, valid email format |
| `department` | `String` | Required, trimmed |
| `skills` | `[String]` | Required, at least 1 skill |
| `performanceScore` | `Number` | Required, `0`–`100` |
| `experience` | `Number` | Required, minimum `0` (years) |
| `addedBy` | `ObjectId` | Optional reference to `User` |

---

## Getting Started

### Prerequisites

- **Node.js** v18+ (required for native `fetch` used in `backend/controllers/aiController.js`)
- **npm**
- **MongoDB** (local instance or MongoDB Atlas URI)
- **OpenRouter API Key** ([openrouter.ai](https://openrouter.ai))

### 1. Clone the Repository

```bash
git clone https://github.com/shikharma1/Performance-Analytics-Directory.git
cd Performance-Analytics-Directory
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `backend/.env` file:

```env
PORT=5000
NODE_ENV=development
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
OPENROUTER_API_KEY=your_openrouter_api_key
AI_MODEL=google/gemini-2.5-flash
```

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `MONGO_URI` | Yes | — | MongoDB connection string |
| `JWT_SECRET` | Yes | — | Secret key used to sign/verify JWTs |
| `OPENROUTER_API_KEY` | Yes | — | API key for OpenRouter AI completions |
| `AI_MODEL` | No | `google/gemini-2.5-flash` | OpenRouter model identifier |
| `PORT` | No | `5000` | Express server port |
| `NODE_ENV` | No | `development` | Controls error stack trace visibility |

*(Optional)* Seed MongoDB with 6 initial sample employees (clears existing employee records first):

```bash
node seed.js
```

Start the backend server:

```bash
# Development (with nodemon)
npm run dev

# Production
npm start
```

The backend runs on `http://localhost:5000`.

### 3. Frontend Setup

Open a second terminal from the repository root:

```bash
cd frontend
npm install
```

> **Note on API Base URL:**
> In `frontend/src/context/AuthContext.jsx`, `api` is configured with `baseURL: 'https://performance-analytics-directory.onrender.com'`. If you want the frontend to talk to your local backend instead, update `baseURL` to `'http://localhost:5000'`.

Available frontend scripts:

```bash
npm run dev      # Start Vite dev server
npm run build    # Build production bundle
npm run lint     # Run ESLint
npm run preview  # Preview production build
```

---

## API Reference

All routes are exposed under both `/api/...` and root aliases (for example, `/api/auth/login` and `/auth/login`). Private endpoints require:

```http
Authorization: Bearer <your_jwt_token>
```

### Health & Status

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/` | Public | Returns `"Performance Analytics API is running"` |
| `GET` | `/api/health`, `/health` | Public | Returns `{ "status": "healthy", "timestamp": "..." }` |

### Authentication

| Method | Endpoint | Access | Request Body |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/signup` | Public | `{ "name", "email", "password" }` |
| `POST` | `/api/auth/login` | Public | `{ "email", "password" }` |

### Employees

| Method | Endpoint | Access | Description |
| :--- | :--- | :--- | :--- |
| `GET` | `/api/employees` | Private | Fetch all employees (newest first) |
| `GET` | `/api/employees/search` | Private | Filter via query params: `department`, `search`, `minScore`, `maxScore`, `minExperience` |
| `POST` | `/api/employees` | Private | Create a new employee profile |
| `PUT` | `/api/employees/:id` | Private | Update an existing employee by ID |
| `DELETE` | `/api/employees/:id` | Private | Delete an employee by ID |

### AI Recommendations

| Method | Endpoint | Access | Request Body | Description |
| :--- | :--- | :--- | :--- | :--- |
| `POST` | `/api/ai/recommend` | Private | `{ "employeeId": "<id>" }` | Single-employee promotion, training, and feedback audit |
| `POST` | `/api/ai/recommend` | Private | `{ "employeeIds": ["<id1>", "<id2>"] }` | Multi-employee comparative ranking and executive summary |

---

## Running Integration Tests

The root `test_script.js` executes 15 end-to-end API checks (admin signup/login, JWT guard, duplicate email & schema validation errors, CRUD, department search, single high/low-score AI audits, and multi-employee AI ranking).

To run against the configured `API_URL` (or edit `API_URL` in `test_script.js` to `http://localhost:5000` for local testing):

```bash
node test_script.js
```

---

## License

Backend package metadata specifies the **ISC** license (`backend/package.json`).
