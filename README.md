# Secure Todo List App

A modern, secure, and feature-rich todo list application with password protection, built with React, Node.js, Express, and MongoDB.

![Todo App Screenshot](https://via.placeholder.com/800x500.png?text=Todo+App+Screenshot)

## Features

- 🔒 User authentication (register/login)
- 🔑 Password hashing and JWT token-based authentication
- 📝 Create, read, update, and delete todos
- 🏷️ Priority levels (high, medium, low)
- 📅 Due dates with visual indicators
- 🔍 Filter todos by status (all, active, completed)
- ✨ Modern, responsive UI with smooth animations
- 📱 Mobile-friendly design

## Tech Stack

- **Frontend**: React, Material-UI, Framer Motion
- **Backend**: Node.js, Express
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT (JSON Web Tokens)

## Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- MongoDB (local or cloud instance)

## Setup Instructions

### 1. Clone the repository

```bash
git clone <repository-url>
cd todo-list-app
```

### 2. Set up the backend

```bash
# Navigate to server directory
cd server

# Install dependencies
npm install

# Create a .env file in the server directory and add your environment variables
# (A sample .env file is provided as .env.example)

# Start the development server
npm run dev
```

### 3. Set up the frontend

```bash
# In a new terminal, navigate to the client directory
cd client

# Install dependencies
npm install

# Start the development server
npm start
```

### 4. Access the application

Open your browser and navigate to [http://localhost:3000](http://localhost:3000)

## Environment Variables

Create a `.env` file in the `server` directory with the following variables:

```
PORT=5000
MONGODB_URI=mongodb://localhost:27017/secure_todo
JWT_SECRET=your_jwt_secret_key_here
NODE_ENV=development
```

## Available Scripts

### Backend (server directory)

- `npm start` - Start the production server
- `npm run dev` - Start the development server with nodemon

### Frontend (client directory)

- `npm start` - Start the development server
- `npm build` - Build for production
- `npm test` - Run tests
- `npm eject` - Eject from create-react-app

## Project Structure

```
todo-list-app/
├── client/                  # Frontend React application
│   ├── public/             # Static files
│   └── src/                # React source code
│       ├── components/     # Reusable UI components
│       ├── contexts/       # React contexts
│       ├── pages/          # Page components
│       └── App.js          # Main App component
└── server/                 # Backend Node.js/Express server
    ├── models/            # MongoDB models
    ├── routes/            # API routes
    ├── middleware/        # Express middleware
    └── server.js          # Main server file
```

## Contributing

1. Fork the repository
2. Create a new branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Material-UI for the beautiful UI components
- Framer Motion for smooth animations
- React for the component-based architecture
- MongoDB for the flexible NoSQL database

---

Made with ❤️ by [Your Name]
