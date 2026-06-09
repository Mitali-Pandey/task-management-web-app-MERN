# Task Management Web Application (MERN Stack)

## Overview

A full-stack Task Management Web Application built using the MERN Stack (MongoDB, Express.js, React.js, and Node.js). The application allows users to register, log in, and manage their tasks efficiently.

## Features

* User Registration
* User Login & Authentication 
* Create Tasks
* View Tasks
* Update Tasks
* Delete Tasks
* Mark Tasks as Completed or Pending
* Protected Routes
* Responsive User Interface

## Tech Stack

### Frontend

* React.js
* React Router
* Axios
* Fetch
* CSS

### Backend

* Node.js
* Express.js
* JWT Authentication
* bcrypt.js

### Database

* MongoDB
* Mongoose

## Installation

### Clone Repository

```bash
git clone <repository-url>
```

### Backend Setup

```bash
cd backend
npm install
npm start
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

## Environment Variables

Create a `.env` file inside the backend folder and add:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
PORT=5000
```

## Project Structure

```text
project-root/
│
├── frontend/
├── backend/
├── screenshots/
└── README.md
```

## Expected Functionalities

* Secure user authentication
* Task CRUD operations
* Task status management
* Protected API routes
* Clean and responsive UI

## Author

Mitali Pandey
