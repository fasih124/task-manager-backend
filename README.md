# Task Management Web Application Backend (Node.js + Express + mongodb)

This repository contains the backend API for managing tasks web app. built using Node.js, Express, MongoDB.it handles JWT authentication, Task CRUD.

## 1. Features:

- User registration & login
- JWT-protected routes
- Task CRUD operations
- MongoDB database

## 2. Endpoints: (list routes)

```

POST /register - Create user

POST /login - Login user

GET /tasks - List tasks (auth required)

POST /tasks - Create task (auth required)

PUT /tasks/:id - Update task

DELETE /tasks/:id - Delete task

```

## 3. Folder Structure

```
server/
├── controllers/        # Request handling logic
├── models/             # Mongoose schemas
├── routes/             # API routes
├── middleware/         # Auth middleware
├── config/             # DB & environment config
├── app.js              # Express app setup
├── .env                # Environment variables
└── package.json
```

## 4. Installation

```

git clone <repo>
cd backend
npm install
npm start

```

## 5. Environment Variables

Create a .env file in the root of the backend folder:

```
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret


```

> Notes: “All endpoints tested with Postman. JWT required for private routes.”
