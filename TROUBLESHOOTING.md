# 🔧 Troubleshooting Guide - Travel Management Application

## Problem: Registration Failed

### Common Causes and Solutions

---

## 1. ❌ "Cannot connect to server. Backend not running on port 8081"

### Cause:
Backend server is not running or not accessible.

### Solutions:

**Step 1: Check if backend is running**
```bash
# Open PowerShell and check if port 8081 is listening
netstat -ano | findstr :8081
```

**Step 2: Start the backend**
```bash
cd "d:\DEVOPS\END SEM LAB\travel-backend-main"
./mvnw spring-boot:run
```

**Step 3: Verify backend is running**
- Look for message: `Started TravelmanagementApplication in X seconds`
- Backend should show: `Tomcat started on port 8081`

**Step 4: Test backend connection**
```powershell
# Test API endpoint
$response = Invoke-WebRequest -Uri "http://localhost:8081/auth/login" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body '{"username":"test","password":"test"}' `
  -ErrorAction SilentlyContinue

if ($response) { 
  Write-Host "Backend is responding: $($response.StatusCode)" 
}
```

---

## 2. ❌ "Username or email already exists"

### Cause:
The username or email is already registered in the database.

### Solutions:

**Option 1: Use different credentials**
- Try with a unique username and email
- Example: `user_$(Get-Random)` or add timestamp to username

**Option 2: Clear the database (reset)**
```sql
-- Login to MySQL
mysql -u root -p

-- Select the database
USE travelmanagement;

-- Delete all users (CAREFUL!)
DELETE FROM users;

-- Verify it's empty
SELECT * FROM users;
```

**Option 3: Drop and recreate database**
```sql
-- Login to MySQL
mysql -u root -p

-- Drop the database
DROP DATABASE travelmanagement;

-- Create new database
CREATE DATABASE travelmanagement;

-- Exit
EXIT;
```

Then restart the backend - it will automatically recreate the table.

---

## 3. ❌ "All fields are required"

### Cause:
One or more form fields are empty when submitting.

### Solutions:

**Verify:**
- Username field has text
- Email field has valid email format
- Password field has text (minimum 4 characters)

**Example valid input:**
- **Username:** `traveler123`
- **Email:** `traveler@example.com`
- **Password:** `secure123`

---

## 4. ❌ "Password must be at least 4 characters long"

### Cause:
Password entered is too short.

### Solutions:

**Use a stronger password:**
- Minimum: 4 characters (as per validation)
- Better: 8+ characters with mixed case and numbers
- Example: `TravelPass2024`

---

## 5. ❌ "Invalid input - please check your details"

### Cause:
Backend received malformed or invalid data.

### Solutions:

**Check email format:**
- Must contain `@` symbol
- Must have domain like `.com`
- Valid: `user@example.com`
- Invalid: `user@`, `user.com`, `user`

**Check username:**
- No special characters
- No spaces
- Use alphanumeric: `user123`

---

## 6. ❌ "Unknown database 'travelmanagement'"

### Cause:
MySQL database doesn't exist.

### Solutions:

**Step 1: Verify MySQL is running**
```bash
# Check MySQL service
Get-Service MySQL* | Select-Object Name, Status
```

**Step 2: Create the database**
```sql
mysql -u root -p
CREATE DATABASE travelmanagement;
EXIT;
```

**Step 3: Restart backend**
```bash
cd "d:\DEVOPS\END SEM LAB\travel-backend-main"
./mvnw spring-boot:run
```

The backend will automatically create the `users` table on startup.

---

## 7. ❌ Frontend shows "Network Error"

### Cause:
Frontend cannot reach backend API due to network or CORS issues.

### Solutions:

**Step 1: Verify both servers are running**
```bash
# Terminal 1: Backend
cd "d:\DEVOPS\END SEM LAB\travel-backend-main"
./mvnw spring-boot:run

# Terminal 2: Frontend
cd "d:\DEVOPS\END SEM LAB\travel-frontend-main"
npm run dev
```

**Step 2: Check CORS configuration**
- File: `travel-backend-main/src/main/java/com/klu/travelmanagement/security/SecurityConfig.java`
- Verify: `c.setAllowedOriginPatterns(List.of("*"));` is present

**Step 3: Check API endpoint URL**
- Frontend file: `travel-frontend-main/src/pages/Signup.jsx`
- Verify: `axios.post("http://localhost:8081/auth/signup", ...)`
- Make sure port `8081` matches backend port

**Step 4: Check browser console**
- Press `F12` to open Developer Tools
- Go to Console tab
- Look for error messages

---

## 8. ❌ "An error occurred during registration"

### Cause:
Server-side error occurred (500 Internal Server Error).

### Solutions:

**Step 1: Check backend logs**
- Look at terminal where backend is running
- Search for `ERROR` or `Exception` messages

**Step 2: Restart backend**
```bash
# Ctrl+C to stop
# Then restart
cd "d:\DEVOPS\END SEM LAB\travel-backend-main"
./mvnw spring-boot:run
```

**Step 3: Check UserService for exceptions**
- File: `travel-backend-main/src/main/java/com/klu/travelmanagement/service/UserService.java`
- Look for error handling logic

**Step 4: Enable debug logging**
- Edit: `travel-backend-main/src/main/resources/application.properties`
- Add: `logging.level.root=DEBUG`
- Restart backend

---

## 9. ⚠️ "Graceful shutdown" message

### Cause:
Backend was shut down gracefully (intentional).

### Solutions:

**Just restart it:**
```bash
cd "d:\DEVOPS\END SEM LAB\travel-backend-main"
./mvnw spring-boot:run
```

---

## 10. ❌ Form submission doesn't respond

### Cause:
Frontend is still waiting for backend response (button shows "Signing Up...").

### Solutions:

**Step 1: Check backend is running**
```bash
netstat -ano | findstr :8081
```

**Step 2: Check for timeouts**
- Backend might be slow
- Wait 10+ seconds

**Step 3: Check browser console**
- Open DevTools (F12)
- Network tab → check HTTP requests
- Look for 404, 500, or timeout errors

**Step 4: Restart both servers**
```bash
# Stop backend: Ctrl+C
# Stop frontend: Ctrl+C
# Restart backend
# Restart frontend
```

---

## 11. ✅ Successful Registration Verification

### What you should see:

**Frontend:**
- ✅ Form submitted
- ✅ Success message alert: "User registered successfully!"
- ✅ Redirected to login page (`/`)

**Backend logs:**
- ✅ POST request logged: `POST /auth/signup`
- ✅ HTTP 200 response

**Database:**
- ✅ New user record in `users` table

**Verify in database:**
```sql
mysql -u root -p
USE travelmanagement;
SELECT username, email FROM users;
```

---

## 🔍 Debugging Checklist

### Before registering, verify:

- [ ] MySQL is running and `travelmanagement` database exists
- [ ] Backend is running on port 8081 (`mvnw spring-boot:run`)
- [ ] Frontend is running on port 5173 (`npm run dev`)
- [ ] Form fields are filled with valid data
- [ ] Password is at least 4 characters
- [ ] Email contains `@` symbol
- [ ] Browser console shows no errors (F12)

### If registration fails:

1. [ ] Check backend logs for errors
2. [ ] Verify backend is still running (look for `Tomcat started`)
3. [ ] Test backend API directly using curl or Postman
4. [ ] Check if username/email already exists in database
5. [ ] Review browser console for network errors
6. [ ] Restart both backend and frontend

---

## 🧪 Testing API Directly

### Using PowerShell to test backend directly:

```powershell
# Test Signup
$signupBody = @{
    username = "testuser"
    email = "test@example.com"
    password = "password123"
} | ConvertTo-Json

$response = Invoke-WebRequest -Uri "http://localhost:8081/auth/signup" `
  -Method POST `
  -Headers @{"Content-Type"="application/json"} `
  -Body $signupBody

Write-Host "Status: $($response.StatusCode)"
Write-Host "Response: $($response.Content)"
```

### Expected responses:

**Success (200):**
```
Status: 200
Response: User registered successfully!
```

**Conflict (409):**
```
Status: 409
Response: User already exists!
```

**Bad Request (400):**
```
Status: 400
Response: All fields are required!
```

---

## 📞 Still Having Issues?

### Check these files:

1. **Backend Configuration:**
   - `travel-backend-main/src/main/resources/application.properties`
   - Verify DB URL, username, password

2. **Backend Error Handling:**
   - `travel-backend-main/src/main/java/com/klu/travelmanagement/controller/AuthController.java`
   - Look for try-catch blocks

3. **Frontend Configuration:**
   - `travel-frontend-main/src/pages/Signup.jsx`
   - Check API endpoint URL

4. **Security Settings:**
   - `travel-backend-main/src/main/java/com/klu/travelmanagement/security/SecurityConfig.java`
   - Verify CORS is enabled

---

## 💡 Quick Reference

| Issue | Solution |
|-------|----------|
| Backend not responding | Check port 8081 is listening; restart backend |
| DB doesn't exist | Run `CREATE DATABASE travelmanagement;` in MySQL |
| User already exists | Clear DB or use different username/email |
| Form won't submit | Check all fields are filled; wait for response |
| Network error | Verify both servers running; check CORS |
| Internal server error | Check backend logs; restart backend |
| Email not valid | Use format: `user@example.com` |
| Password too short | Use minimum 4 characters |

---

Generated: November 17, 2025
Application: Travel Management System
Versions: Spring Boot 3.4.10, React 19.1.1, MySQL 8.0.40
