# Local Passport Authentication Service

## Student Information
- **Student ID:** 22684591
- **Full Name:** Tran Thi Thanh Thao
- **Course:** Service-Oriented Programming

## Overview
This is a Node.js authentication service using Passport.js with local strategy. It provides user registration, login, logout, and protected route functionality with session-based authentication.

## Features
- ✅ User registration with password hashing
- ✅ User login with local strategy
- ✅ Session-based authentication
- ✅ Protected routes
- ✅ User logout functionality
- ✅ Password validation and encryption using bcryptjs

## Technology Stack
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **Passport.js** - Authentication middleware
- **Passport-Local** - Local authentication strategy
- **MongoDB** - Database
- **Mongoose** - MongoDB ODM
- **bcryptjs** - Password hashing
- **express-session** - Session management

## Project Structure
```
local_passport_auth_service/
├── app.js                 # Main application file
├── config/
│   └── passport.js        # Passport configuration
├── models/
│   └── User.js           # User model with password hashing
├── routes/
│   └── auth.js           # Authentication routes
├── package.json          # Dependencies and scripts
└── README.md            # This file
```

## Installation & Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (running on localhost:27017)
- npm or yarn

### Installation Steps

1. **Navigate to the project directory:**
   ```bash
   cd /Users/tranthithanhthao/Documents/GitHub/service-oriented-programming-practice/Lab06/src/local_passport_auth_service
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Start MongoDB:**
   ```bash
   # Make sure MongoDB is running on localhost:27017
   mongod
   ```

4. **Start the server:**
   ```bash
   node app.js
   ```

The server will start on `http://localhost:3000`

## API Endpoints

### Test POSTMAN Authentication Routes

#### 1. Register User
- **POST** `/auth/register`
- **Description:** Create a new user account
- **Request Body:**
  ```json
  {
    "username": "string",
    "password": "string"
  }
  ```
- **Response:**
  ```json
  {
    "message": "User registered successfully"
  }
  ```
**Test Result:**
![Register Test](public/results/image.png)


#### 2. Login User
- **POST** `/auth/login`
- **Description:** Authenticate user and create session
- **Request Body:**
  ```json
  {
    "username": "string",
    "password": "string"
  }
  ```
- **Response:**
  ```json
  {
    "message": "Logged in successfully",
    "user": {
      "_id": "user_id",
      "username": "username"
    }
  }
  ```
**Test Result:**
![Login Test](public/results/image-1.png)


#### 3. Logout User
- **GET** `/auth/logout`
- **Description:** End user session
- **Response:**
  ```json
  {
    "message": "Logged out"
  }
  ```
**Test Result:**
![Logout Test](public/results/image-2.png)

#### 4. Get User Profile (Protected)
- **GET** `/auth/profile`
- **Description:** Get authenticated user's profile
- **Headers:** Requires session cookie
- **Response:**
  ```json
  {
    "message": "Profile data",
    "user": {
      "_id": "user_id",
      "username": "username"
    }
  }
  ```
**Test Result:**
![Login Test](public/results/image-3.png)

## Security Features

### Password Security
- Passwords are hashed using bcryptjs with salt rounds of 10
- Passwords are never stored in plain text
- Password comparison is done securely using bcrypt.compare()

### Session Security
- Sessions are managed using express-session
- Session secret is configured (should be changed in production)
- Sessions are properly destroyed on logout

### Authentication Flow
1. User registers with username and password
2. Password is automatically hashed before saving to database
3. Login verifies password using secure comparison
4. Successful login creates a session
5. Protected routes check for authentication
6. Logout destroys the session

## Error Handling

The service includes proper error handling for:
- Duplicate username registration
- Invalid login credentials
- Unauthorized access to protected routes
- Database connection errors
- Password validation errors

## Database Schema

### User Model
```javascript
{
  username: String (required, unique),
  password: String (required, hashed)
}
```

## Production Considerations

1. **Environment Variables:** Move sensitive data to environment variables
2. **Session Secret:** Use a strong, random session secret
3. **HTTPS:** Use HTTPS in production
4. **Database Security:** Secure MongoDB connection
5. **Rate Limiting:** Implement rate limiting for auth endpoints
6. **Input Validation:** Add comprehensive input validation
7. **Logging:** Implement proper logging for security events

## Troubleshooting

### Common Issues

1. **MongoDB Connection Error:**
   - Ensure MongoDB is running on localhost:27017
   - Check if the database name is correct

2. **Session Not Persisting:**
   - Check if cookies are enabled in your client
   - Verify session configuration

3. **Authentication Failing:**
   - Verify username and password are correct
   - Check if user exists in database
   - Ensure password hashing is working

### Debug Mode
Add console.log statements in the passport configuration to debug authentication flow:

```javascript
// In config/passport.js
console.log('Attempting login for:', username);
console.log('User found:', user);
console.log('Password match:', isMatch);
```

## Contributing

This is a learning project for Service-Oriented Programming course. The code demonstrates:
- Passport.js local strategy implementation
- Session-based authentication
- Password security best practices
- RESTful API design
- Error handling patterns

## License

This project is for educational purposes as part of the Service-Oriented Programming course.
