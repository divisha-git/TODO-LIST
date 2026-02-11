# Todo List Application

A full-stack todo list application with React frontend and Node.js/Express backend with MongoDB connectivity.

## Project Structure

```
todolist/
├── frontend/          # React frontend application
├── backend/           # Node.js/Express backend API
└── README.md         # This file
```

## Features

- Create, read, update, and delete todos
- MongoDB database integration
- RESTful API endpoints
- Modern React frontend with responsive design
- Real-time updates

## Getting Started

### Prerequisites

- Node.js installed
- MongoDB installed and running
- npm or yarn package manager

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file with your MongoDB connection string:
   ```
   MONGODB_URI=mongodb://localhost:27017/todolist
   PORT=5000
   ```

4. Start the backend server:
   ```bash
   npm start
   ```

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the frontend development server:
   ```bash
   npm start
   ```

The frontend will be available at `http://localhost:3000` and the backend API at `http://localhost:5000`.

## API Endpoints

- `GET /api/todos` - Get all todos
- `POST /api/todos` - Create a new todo
- `PUT /api/todos/:id` - Update a todo
- `DELETE /api/todos/:id` - Delete a todo

## Technologies Used

### Backend
- Node.js
- Express.js
- MongoDB
- Mongoose

### Frontend
- React
- Axios
- Tailwind CSS
- Lucide Icons
