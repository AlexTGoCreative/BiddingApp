# Complete Setup Guide - Bidding App

This guide will walk you through setting up the Bidding App from scratch on your development machine.

## Table of Contents
1. [Prerequisites Installation](#prerequisites-installation)
2. [Database Setup](#database-setup)
3. [Backend Setup](#backend-setup)
4. [Mobile App Setup](#mobile-app-setup)
5. [Testing the Application](#testing-the-application)
6. [Common Issues](#common-issues)

---

## Prerequisites Installation

### 1. Install Node.js

**Windows:**
- Download from [nodejs.org](https://nodejs.org/)
- Install LTS version (v16 or higher)
- Verify installation:
```bash
node --version
npm --version
```

**Mac:**
```bash
brew install node
```

**Linux:**
```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs
```

### 2. Install PostgreSQL

**Windows:**
- Download from [postgresql.org](https://www.postgresql.org/download/windows/)
- Run installer and remember your password
- Add PostgreSQL to PATH

**Mac:**
```bash
brew install postgresql
brew services start postgresql
```

**Linux:**
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
sudo systemctl start postgresql
```

### 3. Install Redis

**Windows:**
- Download from [redis.io](https://redis.io/download) or use WSL
- Or use Docker: `docker run -d -p 6379:6379 redis`

**Mac:**
```bash
brew install redis
brew services start redis
```

**Linux:**
```bash
sudo apt update
sudo apt install redis-server
sudo systemctl start redis
```

### 4. Install Expo CLI

```bash
npm install -g expo-cli
```

### 5. Install Mobile Development Tools

**For iOS (Mac only):**
- Install Xcode from App Store
- Install Xcode Command Line Tools:
```bash
xcode-select --install
```

**For Android:**
- Download [Android Studio](https://developer.android.com/studio)
- Install Android SDK and create an emulator
- Add Android SDK to PATH

**Alternative: Use Physical Device**
- Install Expo Go app from App Store or Play Store

---

## Database Setup

### 1. Start PostgreSQL

**Windows:**
- PostgreSQL should start automatically
- Or use Services app to start it

**Mac/Linux:**
```bash
# Check if running
pg_isready

# Start if not running
brew services start postgresql  # Mac
sudo systemctl start postgresql # Linux
```

### 2. Create Database

**Option A: Using psql**
```bash
# Connect to PostgreSQL
psql -U postgres

# Create database
CREATE DATABASE bidding_app;

# Verify
\l

# Exit
\q
```

**Option B: Using command line**
```bash
createdb -U postgres bidding_app
```

### 3. Verify Database

```bash
psql -U postgres -d bidding_app -c "SELECT version();"
```

---

## Backend Setup

### 1. Navigate to Backend Directory

```bash
cd backend
```

### 2. Install Dependencies

```bash
npm install
```

This will install:
- Express (web framework)
- Sequelize (ORM)
- PostgreSQL driver
- JWT libraries
- bcrypt (password hashing)
- Redis client
- And more...

### 3. Configure Environment

```bash
# Copy example env file
cp .env.example .env
```

Edit `.env` file with your settings:

```env
# Server Configuration
PORT=3000
NODE_ENV=development

# Database Configuration
DB_HOST=localhost
DB_PORT=5432
DB_NAME=bidding_app
DB_USER=postgres
DB_PASSWORD=your_postgres_password

# JWT Configuration (generate random strings)
JWT_SECRET=your_super_secret_jwt_key_change_this
JWT_REFRESH_SECRET=your_super_secret_refresh_key_change_this
JWT_EXPIRE=1h
JWT_REFRESH_EXPIRE=7d

# Redis Configuration
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# AWS S3 (leave empty for now)
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=us-east-1
AWS_S3_BUCKET=
```

**Important:** Change the JWT secrets to random strings!

Generate secrets using Node.js:
```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

### 4. Test Database Connection

```bash
# Start the server
npm run dev
```

You should see:
```
✓ Database connection established successfully
✓ Database models synchronized
✓ Redis client connected
╔════════════════════════════════════════╗
║   Bidding App API Server Running      ║
║   Port: 3000                          ║
║   Environment: development            ║
╚════════════════════════════════════════╝
```

### 5. Test API

Open browser or use curl:
```bash
# Health check
curl http://localhost:3000/api/health

# Should return:
# {"success":true,"message":"API is running","timestamp":"..."}
```

---

## Mobile App Setup

### 1. Navigate to Mobile Directory

```bash
cd mobile
```

### 2. Install Dependencies

```bash
npm install
```

This will install:
- React Native
- Expo SDK
- React Navigation
- Axios
- AsyncStorage
- And more...

### 3. Configure API Connection

Edit `src/config/api.js`:

**Find your computer's IP address:**

**Windows:**
```bash
ipconfig
# Look for IPv4 Address under your active network adapter
```

**Mac/Linux:**
```bash
ifconfig
# Look for inet address under your active network adapter
```

**Update the API URL:**
```javascript
const API_BASE_URL = __DEV__ 
  ? 'http://YOUR_IP_ADDRESS:3000/api'  // e.g., http://192.168.1.100:3000/api
  : 'https://your-production-api.com/api';
```

**Important:** Don't use `localhost` or `127.0.0.1` - use your actual IP!

### 4. Start Expo Development Server

```bash
npm start
```

This will:
- Start the Metro bundler
- Open Expo Dev Tools in your browser
- Show a QR code

### 5. Run the App

**Option A: iOS Simulator (Mac only)**
```bash
npm run ios
```

**Option B: Android Emulator**
```bash
npm run android
```

**Option C: Physical Device**
1. Install Expo Go app from App Store or Play Store
2. Scan the QR code from the terminal
3. Make sure your phone is on the same WiFi network

---

## Testing the Application

### 1. Test Backend API

**Register a new user:**
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "Test123",
    "firstName": "John",
    "lastName": "Doe",
    "phoneNumber": "+1234567890"
  }'
```

**Login:**
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "Test123"
  }'
```

### 2. Test Mobile App

1. **Open the app** on your device/emulator
2. **Register a new account:**
   - Tap "Sign Up"
   - Fill in the form
   - Password must have uppercase, lowercase, and number
   - Tap "Sign Up"
3. **You should be logged in automatically**
4. **Navigate through tabs:**
   - Home (listings placeholder)
   - Map (map placeholder)
   - Post (post listing placeholder)
   - Profile (your profile)
5. **Test logout:**
   - Go to Profile tab
   - Tap "Logout"
   - Confirm logout
6. **Test login:**
   - Enter your credentials
   - Tap "Login"

---

## Common Issues

### Backend Issues

#### Issue: "Database connection failed"

**Solution:**
1. Check PostgreSQL is running:
```bash
pg_isready
```
2. Verify credentials in `.env`
3. Check database exists:
```bash
psql -U postgres -l
```

#### Issue: "Redis connection failed"

**Solution:**
1. Check Redis is running:
```bash
redis-cli ping
# Should return: PONG
```
2. Start Redis if not running:
```bash
# Mac
brew services start redis

# Linux
sudo systemctl start redis

# Windows/Docker
docker run -d -p 6379:6379 redis
```

#### Issue: "Port 3000 already in use"

**Solution:**
1. Find process using port:
```bash
# Windows
netstat -ano | findstr :3000

# Mac/Linux
lsof -i :3000
```
2. Kill the process or change PORT in `.env`

### Mobile App Issues

#### Issue: "Cannot connect to backend"

**Solution:**
1. Verify backend is running
2. Check API URL in `src/config/api.js`
3. Use IP address, not `localhost`
4. Ensure phone and computer on same WiFi
5. Check firewall settings

#### Issue: "Network request failed"

**Solution:**
1. Check backend logs for errors
2. Test API with curl/Postman
3. Verify IP address is correct
4. Try restarting both backend and mobile app

#### Issue: "Expo won't start"

**Solution:**
1. Clear cache:
```bash
expo start -c
```
2. Delete node_modules and reinstall:
```bash
rm -rf node_modules
npm install
```
3. Update Expo CLI:
```bash
npm install -g expo-cli
```

#### Issue: "Module not found"

**Solution:**
```bash
# Clear watchman (Mac)
watchman watch-del-all

# Clear Metro bundler cache
expo start -c

# Reinstall dependencies
rm -rf node_modules
npm install
```

### Database Issues

#### Issue: "Password authentication failed"

**Solution:**
1. Reset PostgreSQL password:
```bash
# Mac/Linux
sudo -u postgres psql
ALTER USER postgres PASSWORD 'newpassword';
```
2. Update `.env` file

#### Issue: "Database does not exist"

**Solution:**
```bash
createdb -U postgres bidding_app
```

---

## Verification Checklist

Before proceeding, verify:

- [ ] Node.js installed (`node --version`)
- [ ] PostgreSQL running (`pg_isready`)
- [ ] Redis running (`redis-cli ping`)
- [ ] Backend dependencies installed
- [ ] Database created and connected
- [ ] Backend server running on port 3000
- [ ] Mobile dependencies installed
- [ ] API URL configured with correct IP
- [ ] Expo running successfully
- [ ] Can register and login on mobile app

---

## Next Steps

Once everything is working:

1. **Explore the code:**
   - Backend: `backend/src/`
   - Mobile: `mobile/src/`

2. **Read the documentation:**
   - `README.md` - Project overview
   - `backend/README.md` - Backend details
   - `mobile/README.md` - Mobile app details

3. **Start development:**
   - Phase 2: Implement listings management
   - Phase 3: Add map and geolocation
   - Phase 4: Implement bidding system

---

## Getting Help

If you encounter issues:

1. Check the error messages carefully
2. Review this guide
3. Check the troubleshooting section
4. Search for the error online
5. Check project issues on GitHub

---

**Congratulations! 🎉**

You now have a fully functional authentication system with:
- ✅ Backend API with JWT authentication
- ✅ PostgreSQL database
- ✅ Redis caching
- ✅ Mobile app with login/register
- ✅ Secure token management
- ✅ Navigation and profile management

Ready to build the next features!

