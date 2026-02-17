# FocusFlow

A production-ready RESTful API for task management built with Node.js, Express, and MongoDB. FocusFlow provides secure user authentication and comprehensive task CRUD operations with advanced filtering, sorting, and pagination capabilities.

Repository: https://github.com/SelvaAjeethS/task-management-api

## 🌐 Live API

```
Production Base URL: https://focusflow-api-4egl.onrender.com/api

Health Check: https://focusflow-api-4egl.onrender.com/api/health

Local Base URL: http://localhost:8000/api
```

## 🛠️ Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js v5.2.1
- **Database:** MongoDB with Mongoose ODM v9.2.1
- **Authentication:** JWT (JSON Web Tokens) v9.0.3
- **Password Hashing:** bcryptjs v3.0.3
- **CORS:** Enabled for cross-origin requests
- **Environment Management:** dotenv v17.3.1
- **Development:** Nodemon v3.1.11

## ✨ Features

- **User Authentication**
  - User registration with encrypted passwords
  - Secure login with JWT token generation
  - Protected routes with Bearer token authentication
  - Token expiration set to 7 days

- **Task Management**
  - Create, read, update, and delete tasks
  - User-specific task isolation (users can only access their own tasks)
  - Task prioritization (Low, Medium, High)
  - Task status tracking (Todo, In Progress, Done)
  - Optional due date assignment
  - Timestamps for creation and updates

- **Advanced Query Features**
  - Filter by status and priority
  - Search across task titles and descriptions
  - Custom sorting (by any field, ascending/descending)
  - Pagination with configurable page size
  - Default sorting by creation date (newest first)

- **Error Handling**
  - Centralized error handling middleware
  - 404 route handling for undefined endpoints
  - Detailed error messages in development mode
  - Secure error responses in production

## 🔐 Authentication Flow

1. **Registration:** User submits name, email, and password → Password is hashed with bcrypt → User document created in MongoDB → JWT token returned
2. **Login:** User submits email and password → Password verified against hashed version → JWT token generated and returned
3. **Protected Routes:** Client includes JWT in Authorization header as `Bearer <token>` → Middleware verifies token → User object attached to request → Route handler executes

## 📁 Project Structure

```
focusflow/
├── server/
│   ├── config/
│   │   └── db.js                 # MongoDB connection configuration
│   ├── controllers/
│   │   ├── authController.js     # Authentication logic (register, login, getMe)
│   │   └── taskController.js     # Task CRUD operations
│   ├── middleware/
│   │   ├── authMiddleware.js     # JWT verification middleware
│   │   └── errorMiddleware.js    # Error handling middleware
│   ├── models/
│   │   ├── User.js               # User schema with password hashing
│   │   └── Task.js               # Task schema with validation
│   ├── routes/
│   │   ├── authRoutes.js         # Authentication endpoints
│   │   └── taskRoutes.js         # Task management endpoints
│   ├── app.js                    # Express app configuration
│   └── server.js                 # Server entry point
├── .env                          # Environment variables
├── .gitignore
├── package.json
└── README.md
```

## 🚀 Installation

### Prerequisites

- Node.js (v14 or higher)
- MongoDB Atlas account or local MongoDB instance
- npm or yarn package manager

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd focusflow
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   PORT=8000
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key
   NODE_ENV=development
   ```

4. **Start the server**
   
   Development mode (with auto-restart):
   ```bash
   npm run dev
   ```
   
   Production mode:
   ```bash
   npm start
   ```

5. **Verify the server is running**
   ```bash
   curl http://localhost:8000/api/health
   ```

## 🔑 Environment Variables

| Variable | Description | Example |
|----------|-------------|---------|
| `PORT` | Server port number | `8000` |
| `MONGO_URI` | MongoDB connection string | `mongodb+srv://user:pass@cluster.mongodb.net/dbname` |
| `JWT_SECRET` | Secret key for JWT signing | `your_secure_random_string` |
| `NODE_ENV` | Environment mode | `development` or `production` |

## 📡 API Endpoints

### Health Check

```http
GET /api/health
```

**Response:**
```json
{
  "status": "OK",
  "message": "FocusFlow backend is running"
}
```

---

### Authentication Routes (`/api/auth`)

#### Register User

```http
POST /api/auth/register
```

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "securePassword123"
}
```

**Response:**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "name": "John Doe",
  "email": "john@example.com",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### Login User

```http
POST /api/auth/login
```

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "securePassword123"
}
```

**Response:**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "name": "John Doe",
  "email": "john@example.com",
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

#### Get Current User

```http
GET /api/auth/me
```

**Headers:**
```
Authorization: Bearer <token>
```

**Response:**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "name": "John Doe",
  "email": "john@example.com"
}
```

---

### Task Routes (`/api/tasks`)

> **Note:** All task routes require authentication. Include `Authorization: Bearer <token>` header in all requests.

#### Get All Tasks

```http
GET /api/tasks
```

**Query Parameters:**

| Parameter | Type | Description | Example |
|-----------|------|-------------|---------|
| `status` | String | Filter by status | `Todo`, `In Progress`, `Done` |
| `priority` | String | Filter by priority | `Low`, `Medium`, `High` |
| `search` | String | Search in title and description | `meeting` |
| `sort` | String | Sort by field (format: `field:order`) | `priority:desc`, `dueDate:asc` |
| `page` | Number | Page number for pagination | `1` |
| `limit` | Number | Items per page | `10` |

**Example Request:**
```http
GET /api/tasks?status=Todo&priority=High&search=urgent&sort=dueDate:asc&page=1&limit=5
```

**Response:**
```json
{
  "tasks": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "title": "Complete project documentation",
      "description": "Write comprehensive API documentation",
      "priority": "High",
      "status": "Todo",
      "dueDate": "2026-02-25T00:00:00.000Z",
      "user": "507f191e810c19729de860ea",
      "createdAt": "2026-02-17T10:00:00.000Z",
      "updatedAt": "2026-02-17T10:00:00.000Z"
    }
  ],
  "page": 1,
  "totalPages": 3,
  "totalTasks": 15
}
```

#### Get Task by ID

```http
GET /api/tasks/:id
```

**Response:**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "title": "Complete project documentation",
  "description": "Write comprehensive API documentation",
  "priority": "High",
  "status": "Todo",
  "dueDate": "2026-02-25T00:00:00.000Z",
  "user": "507f191e810c19729de860ea",
  "createdAt": "2026-02-17T10:00:00.000Z",
  "updatedAt": "2026-02-17T10:00:00.000Z"
}
```

#### Create Task

```http
POST /api/tasks
```

**Request Body:**
```json
{
  "title": "Complete project documentation",
  "description": "Write comprehensive API documentation",
  "priority": "High",
  "status": "Todo",
  "dueDate": "2026-02-25"
}
```

**Response:**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "title": "Complete project documentation",
  "description": "Write comprehensive API documentation",
  "priority": "High",
  "status": "Todo",
  "dueDate": "2026-02-25T00:00:00.000Z",
  "user": "507f191e810c19729de860ea",
  "createdAt": "2026-02-17T10:00:00.000Z",
  "updatedAt": "2026-02-17T10:00:00.000Z"
}
```

#### Update Task

```http
PUT /api/tasks/:id
```

**Request Body:**
```json
{
  "status": "In Progress",
  "priority": "Medium"
}
```

**Response:**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "title": "Complete project documentation",
  "description": "Write comprehensive API documentation",
  "priority": "Medium",
  "status": "In Progress",
  "dueDate": "2026-02-25T00:00:00.000Z",
  "user": "507f191e810c19729de860ea",
  "createdAt": "2026-02-17T10:00:00.000Z",
  "updatedAt": "2026-02-17T12:30:00.000Z"
}
```

#### Delete Task

```http
DELETE /api/tasks/:id
```

**Response:**
```json
{
  "id": "507f1f77bcf86cd799439011"
}
```

## 🔍 Query Parameters Guide

### Filtering

Filter tasks by status or priority:
```
GET /api/tasks?status=In Progress
GET /api/tasks?priority=High
GET /api/tasks?status=Todo&priority=High
```

### Searching

Search across task titles and descriptions (case-insensitive):
```
GET /api/tasks?search=meeting
GET /api/tasks?search=urgent&status=Todo
```

### Sorting

Sort by any field in ascending or descending order:
```
GET /api/tasks?sort=createdAt:desc    # Newest first (default)
GET /api/tasks?sort=dueDate:asc       # Earliest due date first
GET /api/tasks?sort=priority:desc     # High priority first
GET /api/tasks?sort=title:asc         # Alphabetical order
```

### Pagination

Control the number of results and page:
```
GET /api/tasks?page=1&limit=10        # First 10 tasks
GET /api/tasks?page=2&limit=5         # Next 5 tasks
```

Default values: `page=1`, `limit=5`

### Combined Example

```
GET /api/tasks?status=Todo&priority=High&search=urgent&sort=dueDate:asc&page=1&limit=10
```

This returns the first 10 high-priority, todo tasks containing "urgent", sorted by earliest due date.

## 🚢 Deployment

### Prerequisites for Production

1. Set `NODE_ENV=production` in environment variables
2. Use a strong, randomly generated `JWT_SECRET`
3. Ensure MongoDB Atlas is configured with proper network access
4. Configure CORS for your frontend domain

### Deployment Platforms

Backend deployed on Render.
Database hosted on MongoDB Atlas.

### Environment Configuration

Ensure all environment variables are set in your deployment platform:
- `PORT` (usually auto-assigned by platform)
- `MONGO_URI`
- `JWT_SECRET`
- `NODE_ENV=production`

## 🔮 Future Improvements

- Email verification for user registration
- Password reset functionality
- Task categories and tags
- Task collaboration and sharing
- File attachments for tasks
- Real-time notifications
- Task comments and activity logs
- Analytics dashboard
- Rate limiting for API endpoints
- API documentation with Swagger/OpenAPI

## 📄 License

This project is licensed under the MIT License.

---

**Built with ❤️ using Node.js, Express, and MongoDB**
