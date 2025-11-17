# 🚀 Travel Management Application - Full Setup Guide

## ✅ System Status

### Running Services

| Service | Status | URL | Port | Technology |
|---------|--------|-----|------|-----------|
| **Backend API** | ✅ Running | http://localhost:8081 | 8081 | Spring Boot 3.4.10 |
| **Frontend UI** | ✅ Running | http://localhost:5173 | 5173 | React 19.1.1 + Vite 7.1.9 |
| **Database** | ✅ Running | localhost:3306 | 3306 | MySQL 8.0.40 |

---

## 📋 Project Structure

```
travel-backend-main/
├── pom.xml                           # Maven configuration
├── mvnw / mvnw.cmd                   # Maven wrapper
├── src/
│   ├── main/
│   │   ├── java/com/klu/travelmanagement/
│   │   │   ├── TravelmanagementApplication.java
│   │   │   ├── controller/
│   │   │   │   └── AuthController.java       # Login/Signup endpoints
│   │   │   ├── entity/
│   │   │   │   └── User.java                 # User entity
│   │   │   ├── repository/
│   │   │   │   └── UserRepository.java
│   │   │   ├── security/
│   │   │   │   ├── SecurityConfig.java       # CORS + Security config
│   │   │   │   ├── JwtUtil.java              # JWT token generation
│   │   │   │   └── UserDetailsServiceImpl.java
│   │   │   └── service/
│   │   │       └── UserService.java          # User registration/login logic
│   │   └── resources/
│   │       └── application.properties        # DB connection config
│   └── test/

travel-frontend-main/
├── package.json                      # NPM dependencies
├── vite.config.js                    # Vite configuration
├── src/
│   ├── App.jsx                       # Main React app
│   ├── main.jsx                      # Entry point
│   ├── components/
│   │   └── Navbar.jsx
│   └── pages/
│       ├── Login.jsx                 # Login form
│       ├── Signup.jsx                # Signup form
│       └── Dashboard.jsx             # Dashboard page
```

---

## 🔧 API Endpoints

### Authentication Endpoints

#### 1. **Signup (Register New User)**
- **Method:** `POST`
- **URL:** `http://localhost:8081/auth/signup`
- **Headers:** `Content-Type: application/json`
- **Request Body:**
```json
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "password123"
}
```
- **Response:** 
```json
"User registered successfully!"
```

#### 2. **Login (Authenticate User)**
- **Method:** `POST`
- **URL:** `http://localhost:8081/auth/login`
- **Headers:** `Content-Type: application/json`
- **Request Body:**
```json
{
  "username": "john_doe",
  "password": "password123"
}
```
- **Response:** 
```json
"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."  // JWT Token
```

---

## 🌐 Frontend Features

### Pages Available

1. **Login Page** (`/`)
   - Enter username and password
   - Login with existing account
   - Navigate to signup

2. **Signup Page** (`/signup`)
   - Register new account
   - Enter username, email, password
   - Navigate back to login

3. **Dashboard Page** (`/dashboard`)
   - Protected page (requires login)
   - Accessible after successful authentication

### Frontend API Integration

```javascript
// Example: Frontend calls backend API
const handleSignup = async (e) => {
  e.preventDefault();
  try {
    const res = await axios.post("http://localhost:8081/auth/signup", {
      username: form.username,
      email: form.email,
      password: form.password
    });
    alert(res.data);  // "User registered successfully!"
    navigate("/");    // Redirect to login
  } catch (error) {
    alert("Registration failed – username/email already exists.");
  }
};
```

---

## 🗄️ Database Setup

### MySQL Database Configuration

**Database Name:** `travelmanagement`

**Connection Details:**
- **Host:** localhost
- **Port:** 3306
- **Username:** root
- **Password:** root

### Database Tables

**Users Table:**
```sql
CREATE TABLE users (
  id BIGINT NOT NULL AUTO_INCREMENT,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL,
  username VARCHAR(255) NOT NULL UNIQUE,
  PRIMARY KEY (id)
) ENGINE=InnoDB;
```

---

## 🔐 Security Features

### Enabled Security Mechanisms

1. **CORS (Cross-Origin Resource Sharing)**
   - ✅ Enabled for development (all origins)
   - ✅ Supports all HTTP methods (GET, POST, PUT, DELETE, OPTIONS)
   - ✅ Credentials allowed

2. **Password Encoding**
   - ✅ BCrypt password hashing
   - ✅ Passwords never stored in plain text

3. **JWT Authentication**
   - ✅ JWT token generation on login
   - ✅ 1-day token expiration
   - ✅ Token stored in localStorage on frontend

4. **Session Management**
   - ✅ Stateless authentication
   - ✅ No server-side sessions

---

## 🚀 How to Start the Application

### Step 1: Ensure MySQL is Running
```bash
# Make sure MySQL service is running on port 3306
# Create database if needed
mysql -u root -p
> CREATE DATABASE travelmanagement;
> EXIT;
```

### Step 2: Start Backend Server
```bash
cd "d:\DEVOPS\END SEM LAB\travel-backend-main"
./mvnw spring-boot:run
```
**Output should show:** `Started TravelmanagementApplication in X seconds`

### Step 3: Start Frontend Server
```bash
cd "d:\DEVOPS\END SEM LAB\travel-frontend-main"
npm install
npm run dev
```
**Output should show:** `➜  Local:   http://localhost:5173/`

### Step 4: Open Application
Open your browser and go to: **http://localhost:5173**

---

## 🧪 Testing the Signup Feature

### Step-by-Step Test

1. **Open Application**
   - Go to http://localhost:5173

2. **Navigate to Signup**
   - Click "Register here" link or go to `/signup`

3. **Fill Registration Form**
   - **Username:** testuser123
   - **Email:** testuser@example.com
   - **Password:** TestPass123

4. **Click Sign Up Button**
   - Frontend sends POST request to backend
   - Backend validates data
   - Password is encoded with BCrypt
   - User data saved to MySQL database

5. **Verify Success**
   - Alert message: "User registered successfully!"
   - Redirected to login page
   - Can now login with credentials

### Verify in Database

```sql
-- Login to MySQL
mysql -u root -p

-- Select database
USE travelmanagement;

-- View registered users
SELECT username, email FROM users;
```

---

## 📊 Data Flow Diagram

### Signup Flow

```
┌─────────────────────┐
│   React Frontend    │
│  (http://5173)      │
│                     │
│  1. User fills form │
│     and clicks      │
│     "Sign Up"       │
└──────────┬──────────┘
           │
           │ 2. POST /auth/signup
           │    (username, email, password)
           ↓
┌─────────────────────────────────┐
│   Spring Boot Backend           │
│  (http://8081)                  │
│                                 │
│  3. Validate user data          │
│  4. Check duplicates            │
│  5. Encode password (BCrypt)    │
│  6. Save to database            │
└──────────┬──────────────────────┘
           │
           │ 7. "User registered    
           │     successfully!"
           ↓
┌──────────────────────┐
│   MySQL Database     │
│   (localhost:3306)   │
│                      │
│  - User saved        │
│  - Password encoded  │
│  - Unique email/     │
│    username checked  │
└──────────────────────┘
```

---

## 🔗 Connection Verification

### Check Backend Connection
```powershell
# Test backend API
$response = Invoke-WebRequest -Uri "http://localhost:8081/auth/login" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body '{"username":"test","password":"test"}' `
  -ErrorAction SilentlyContinue

if ($response) { 
  Write-Host "Backend Status: $($response.StatusCode)" 
} else { 
  Write-Host "Backend not responding" 
}
```

### Check Frontend Connection
```powershell
# Test frontend server
$response = Invoke-WebRequest -Uri "http://localhost:5173" `
  -ErrorAction SilentlyContinue

if ($response) { 
  Write-Host "Frontend Status: $($response.StatusCode)" 
} else { 
  Write-Host "Frontend not responding" 
}
```

---

## 🐛 Troubleshooting

### Issue: Backend won't start

**Error:** `Unknown database 'travelmanagement'`

**Solution:**
```sql
mysql -u root -p
CREATE DATABASE travelmanagement;
EXIT;
```

### Issue: Frontend can't connect to backend

**Error:** CORS error or connection refused

**Verify:**
1. Backend is running on port 8081
2. Frontend is running on port 5173
3. CORS is enabled in `SecurityConfig.java`
4. Check browser console for errors

### Issue: Password mismatch on login

**Reason:** Passwords are BCrypt encoded and can't be compared directly

**Check:** The backend properly handles password validation in `UserService.java`

---

## 📚 Technology Stack

### Backend
- **Framework:** Spring Boot 3.4.10
- **Language:** Java 21
- **Security:** Spring Security + JWT (JJWT 0.11.5)
- **Database:** MySQL 8.0.40
- **ORM:** Hibernate + JPA
- **Build Tool:** Maven

### Frontend
- **Framework:** React 19.1.1
- **Build Tool:** Vite 7.1.9
- **HTTP Client:** Axios 1.12.2
- **Routing:** React Router v7.9.4
- **Package Manager:** npm 11.3.0

---

## ✨ Key Features

✅ User Registration with email and username validation
✅ Secure password encryption (BCrypt)
✅ JWT-based authentication
✅ CORS enabled for frontend-backend communication
✅ Responsive React UI
✅ Form validation
✅ Error handling and user feedback
✅ Token storage in localStorage
✅ Protected routes (Dashboard requires login)
✅ User session management

---

## 📝 Notes

- **Security Note:** Update JWT secret key in production (currently using placeholder)
- **CORS Note:** Update allowed origins in production (currently allowing all for development)
- **Email Validation:** Implement proper email validation in production
- **Token Expiration:** Currently set to 1 day (86400000 ms), can be adjusted in `JwtUtil.java`

---

## 🎉 Application Ready!

Your Travel Management application is fully set up and running. You can now:

1. ✅ Create new user accounts via signup
2. ✅ Login with credentials
3. ✅ Access protected pages after authentication
4. ✅ Store data in MySQL database

Happy coding! 🚀

