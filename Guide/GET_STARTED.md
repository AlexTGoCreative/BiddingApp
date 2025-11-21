# 🚀 Get Started with Bidding App

Welcome! This guide will help you understand what has been implemented and how to start using the application.

---

## 📦 What's Been Built (Phase 1)

### ✅ Complete Authentication System

**Backend API:**
- User registration with validation
- User login with JWT tokens
- Token refresh mechanism
- Secure logout
- Password hashing with bcrypt
- Rate limiting for security
- Input validation and sanitization

**Mobile App:**
- Beautiful login screen
- Registration screen with form validation
- Automatic token management
- Secure token storage
- User profile screen
- Navigation system
- Logout functionality

---

## 🎯 Quick Start (5 Minutes)

### Step 1: Install Prerequisites

You need:
- Node.js (v16+)
- PostgreSQL
- Redis

**Check if installed:**
```bash
node --version
psql --version
redis-cli --version
```

**Not installed?** See [SETUP_GUIDE.md](SETUP_GUIDE.md) for detailed instructions.

### Step 2: Setup Database

```bash
# Start PostgreSQL and Redis (if not running)
# Mac: brew services start postgresql && brew services start redis
# Linux: sudo systemctl start postgresql && sudo systemctl start redis

# Create database
createdb bidding_app
```

### Step 3: Start Backend

```bash
cd backend
npm install
# Edit .env if needed (update DB_PASSWORD)
npm run dev
```

✅ Backend running on http://localhost:3000

### Step 4: Start Mobile App

```bash
cd mobile
npm install
# Edit src/config/api.js - replace YOUR_IP_ADDRESS with your computer's IP
npm start
```

Then press:
- `i` for iOS simulator (Mac only)
- `a` for Android emulator
- Scan QR code with Expo Go app

### Step 5: Test It!

1. Open the app
2. Tap "Sign Up"
3. Create an account
4. Explore the app!

---

## 📱 What You Can Do Now

### Current Features

1. **Register an Account**
   - Email and password
   - First name, last name
   - Optional phone number
   - Password validation

2. **Login**
   - Email and password
   - Automatic token management
   - Remember me functionality

3. **View Profile**
   - See your account information
   - View member since date
   - Access settings (placeholder)

4. **Navigate**
   - Home tab (listings placeholder)
   - Map tab (map view placeholder)
   - Post tab (create listing placeholder)
   - Profile tab (your profile)

5. **Logout**
   - Secure logout
   - Clears all tokens

---

## 🔧 Project Structure

```
BiddingApp/
│
├── backend/                 # Node.js API Server
│   ├── src/
│   │   ├── controllers/    # Business logic
│   │   ├── models/         # Database models
│   │   ├── routes/         # API endpoints
│   │   ├── middleware/     # Auth & validation
│   │   ├── config/         # Database & Redis
│   │   └── utils/          # Helper functions
│   ├── .env               # Configuration (edit this!)
│   └── package.json
│
├── mobile/                  # React Native App
│   ├── src/
│   │   ├── screens/        # App screens
│   │   │   ├── auth/      # Login & Register
│   │   │   └── main/      # Home, Map, Profile
│   │   ├── context/        # State management
│   │   ├── navigation/     # Navigation setup
│   │   └── config/         # API config (edit this!)
│   ├── App.js             # Entry point
│   └── package.json
│
├── README.md               # Project overview
├── QUICK_START.md          # Quick start guide
├── SETUP_GUIDE.md          # Detailed setup
├── ARCHITECTURE.md         # System architecture
└── PROJECT_STATUS.md       # Current status
```

---

## 🔑 Key Files to Know

### Backend

**`backend/.env`** - Configuration
- Database credentials
- JWT secrets
- Port settings

**`backend/src/server.js`** - Entry point
- Express app setup
- Middleware configuration

**`backend/src/models/User.js`** - User model
- User schema
- Password hashing

**`backend/src/controllers/authController.js`** - Auth logic
- Registration
- Login
- Token refresh

### Mobile

**`mobile/src/config/api.js`** - API configuration
- **⚠️ IMPORTANT: Update this with your IP address!**

**`mobile/src/context/AuthContext.js`** - Auth state
- Login/register functions
- User state management

**`mobile/src/navigation/AppNavigator.js`** - Navigation
- Auth flow
- Main app tabs

**`mobile/src/screens/auth/LoginScreen.js`** - Login UI
- Login form
- Validation

---

## 🧪 Testing the API

### Using curl

**Register:**
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "Test123",
    "firstName": "John",
    "lastName": "Doe"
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

**Get Profile:**
```bash
curl -X GET http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
```

### Using the Mobile App

1. Open the app
2. Tap "Sign Up"
3. Fill in the form:
   - Email: test@example.com
   - Password: Test123 (must have uppercase, lowercase, number)
   - First Name: John
   - Last Name: Doe
4. Tap "Sign Up"
5. You're logged in!

---

## 📚 Available Documentation

| Document | Description |
|----------|-------------|
| [README.md](README.md) | Project overview and features |
| [QUICK_START.md](QUICK_START.md) | 5-minute quick start |
| [SETUP_GUIDE.md](SETUP_GUIDE.md) | Detailed setup instructions |
| [ARCHITECTURE.md](ARCHITECTURE.md) | System architecture details |
| [PROJECT_STATUS.md](PROJECT_STATUS.md) | Current status and roadmap |
| [backend/README.md](backend/README.md) | Backend documentation |
| [mobile/README.md](mobile/README.md) | Mobile app documentation |

---

## 🎨 What's Next? (Phase 2)

The next phase will implement:

1. **Listings Management**
   - Create listing form
   - Browse listings
   - Listing details
   - Search and filter

2. **Image Upload**
   - Camera integration
   - Photo gallery
   - Image compression

3. **Map View**
   - Display listings on map
   - Current location
   - Distance filter

---

## 🐛 Common Issues & Solutions

### "Cannot connect to backend"

**Solution:**
1. Make sure backend is running
2. Check `mobile/src/config/api.js`
3. Use your IP address, not `localhost`
4. Ensure phone and computer on same WiFi

### "Database connection failed"

**Solution:**
```bash
# Check PostgreSQL is running
pg_isready

# Start if needed
brew services start postgresql  # Mac
sudo systemctl start postgresql # Linux
```

### "Redis connection failed"

**Solution:**
```bash
# Check Redis is running
redis-cli ping

# Start if needed
brew services start redis  # Mac
sudo systemctl start redis # Linux
```

### "Port 3000 already in use"

**Solution:**
Change `PORT` in `backend/.env` to another port (e.g., 3001)
Then update the API URL in `mobile/src/config/api.js`

---

## 💡 Development Tips

### Backend Development

**Auto-reload on changes:**
```bash
npm run dev  # Uses nodemon
```

**Check logs:**
- Server logs show in terminal
- Database queries logged in development mode

**Test endpoints:**
- Use curl, Postman, or Insomnia
- Health check: http://localhost:3000/api/health

### Mobile Development

**Reload app:**
- Shake device (physical)
- Press `r` in terminal (Expo)
- Cmd+R (iOS Simulator)
- RR (Android Emulator)

**Clear cache:**
```bash
expo start -c
```

**View logs:**
- Logs show in Expo Dev Tools
- Or in terminal where you ran `npm start`

---

## 🔒 Security Notes

### Passwords
- Minimum 6 characters
- Must have uppercase letter
- Must have lowercase letter
- Must have number
- Hashed with bcrypt before storage

### Tokens
- Access token: 1 hour expiry
- Refresh token: 7 days expiry
- Automatically refreshed when expired
- Stored securely in AsyncStorage

### API Security
- Rate limiting: 100 requests per 15 minutes
- Auth endpoints: 5 requests per 15 minutes
- CORS enabled
- Helmet security headers
- Input validation and sanitization

---

## 📞 Need Help?

1. **Check documentation** - Start with README.md
2. **Review setup guide** - SETUP_GUIDE.md has detailed instructions
3. **Check architecture** - ARCHITECTURE.md explains the system
4. **Look at code** - Code is well-commented
5. **Check issues** - Common problems in SETUP_GUIDE.md

---

## 🎉 You're Ready!

You now have:
- ✅ A fully functional backend API
- ✅ A beautiful mobile app
- ✅ Complete authentication system
- ✅ Secure token management
- ✅ Database setup
- ✅ Redis caching
- ✅ Professional project structure

**Start the servers and begin exploring!**

```bash
# Terminal 1 - Backend
cd backend && npm run dev

# Terminal 2 - Mobile
cd mobile && npm start
```

---

**Happy Coding! 🚀**

Next step: Implement listings management (Phase 2)
See [PROJECT_STATUS.md](PROJECT_STATUS.md) for the roadmap.

