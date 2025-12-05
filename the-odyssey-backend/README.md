# The Odyssey Backend API

Backend API for The Odyssey bookstore built with Node.js, Express, and MongoDB.

## Features

- User authentication (register/login) with JWT
- Role-based access control (user/admin)
- Books management (CRUD operations)
- Order management
- User profile management
- Admin dashboard endpoints

## Setup Instructions

### 1. Install Dependencies

```bash
cd backend
npm install
```

### 2. Install MongoDB

Download and install MongoDB from: https://www.mongodb.com/try/download/community

Or use MongoDB Atlas (cloud): https://www.mongodb.com/cloud/atlas

### 3. Configure Environment Variables

The `.env` file is already created with default values:

```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/the-odyssey
JWT_SECRET=your_jwt_secret_key_change_this_in_production
NODE_ENV=development
```

**Important:** Change `JWT_SECRET` to a strong random string in production!

### 4. Start MongoDB (if using local installation)

```bash
mongod
```

### 5. Start the Server

Development mode (with auto-restart):
```bash
npm run dev
```

Production mode:
```bash
npm start
```

The server will run on http://localhost:5000

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user

### Books
- `GET /api/books` - Get all books (public)
- `GET /api/books/:id` - Get single book (public)
- `POST /api/books` - Create book (admin only)
- `PUT /api/books/:id` - Update book (admin only)
- `DELETE /api/books/:id` - Delete book (admin only)

### Orders
- `POST /api/orders` - Create order (authenticated)
- `GET /api/orders` - Get all orders (admin only)
- `GET /api/orders/my-orders` - Get user's orders (authenticated)
- `GET /api/orders/:id` - Get single order (authenticated)
- `PUT /api/orders/:id/status` - Update order status (admin only)
- `DELETE /api/orders/:id` - Delete order (admin only)

### Users
- `GET /api/users/profile` - Get current user profile (authenticated)
- `PUT /api/users/profile` - Update user profile (authenticated)
- `GET /api/users` - Get all users (admin only)
- `GET /api/users/:id` - Get user by ID (admin only)
- `PUT /api/users/:id` - Update user (admin only)
- `DELETE /api/users/:id` - Delete user (admin only)

## Admin Access

Admin role is automatically assigned to users with these emails:
- kawtharkhalil@gmail.com
- admin@theodyssey.com

## Testing with Postman/Thunder Client

1. Register a new user:
```json
POST http://localhost:5000/api/auth/register
{
  "name": "Test User",
  "email": "test@example.com",
  "password": "password123",
  "phone": "12345678",
  "zipCode": "1000"
}
```

2. Login:
```json
POST http://localhost:5000/api/auth/login
{
  "email": "test@example.com",
  "password": "password123"
}
```

3. Use the returned token in Authorization header for protected routes:
```
Authorization: Bearer YOUR_TOKEN_HERE
```

## Connecting Frontend

Update your React app to use this API instead of local state. Install axios in the frontend:

```bash
cd ..
npm install axios
```

Example API call from React:
```javascript
import axios from 'axios';

const API_URL = 'http://localhost:5000/api';

// Login
const login = async (email, password) => {
  const response = await axios.post(`${API_URL}/auth/login`, { email, password });
  localStorage.setItem('token', response.data.token);
  return response.data.user;
};

// Get books
const getBooks = async () => {
  const response = await axios.get(`${API_URL}/books`);
  return response.data;
};
```

## Project Structure

```
backend/
├── models/           # Mongoose models
│   ├── User.js
│   ├── Book.js
│   └── Order.js
├── routes/           # Express routes
│   ├── auth.js
│   ├── books.js
│   ├── orders.js
│   └── users.js
├── middleware/       # Custom middleware
│   └── auth.js
├── .env             # Environment variables
├── .gitignore       # Git ignore file
├── server.js        # Entry point
└── package.json     # Dependencies
```

## Technologies Used

- Node.js
- Express.js
- MongoDB with Mongoose
- JWT for authentication
- bcryptjs for password hashing
- express-validator for input validation
- CORS for cross-origin requests
