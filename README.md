# Task Management App

A full-stack web application built with React (Material UI) frontend and Python FastAPI backend, featuring user authentication, profile management, and CRUD operations for tasks.

## Features

- **User Authentication**: JWT-based authentication with secure password hashing
- **User Profile**: View and update user profile information
- **Task Management**: Full CRUD operations for tasks
- **Search & Filter**: Search tasks by title/description and filter by status
- **Responsive Design**: Modern UI built with Material UI and custom CSS
- **Protected Routes**: Secure dashboard accessible only after login

## Tech Stack

### Frontend
- React.js 18
- Material UI (MUI) 5
- React Router DOM
- Axios for API calls

### Backend
- Python 3.8+
- FastAPI
- SQLAlchemy (ORM)
- SQLite (easily switchable to Postgres/MySQL)
- JWT authentication
- Bcrypt for password hashing

## Setup Instructions

### Backend Setup

```bash
cd backend
python3 -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

The API will be available at `http://localhost:8000`
API documentation (Swagger UI) will be available at `http://localhost:8000/docs`

### Frontend Setup

```bash
cd frontend
npm install
npm start
```

The frontend will be available at `http://localhost:3000`

## Usage

1. Start both backend and frontend servers
2. Navigate to `http://localhost:3000`
3. Register a new account or login
4. Access the dashboard to manage your tasks
5. Use search and filter to find specific tasks
6. Click on your profile icon to update your profile

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login and get JWT token

### Profile
- `GET /api/profile` - Get current user profile (requires auth)
- `PUT /api/profile` - Update user profile (requires auth)

### Tasks
- `GET /api/tasks` - Get all tasks (supports search and filter query params)
- `POST /api/tasks` - Create a new task
- `GET /api/tasks/{task_id}` - Get a specific task
- `PUT /api/tasks/{task_id}` - Update a task
- `DELETE /api/tasks/{task_id}` - Delete a task

## Security Features

- Passwords are hashed using bcrypt
- JWT tokens for authentication
- Protected API routes with middleware
- CORS configured for frontend origin
- Input validation on both client and server side

## License

This project is created for educational purposes.

