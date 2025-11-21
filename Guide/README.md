# Bidding App - Rental Property Bidding Platform

A full-stack mobile application for bidding on rental properties, built with React Native (Expo) and Node.js.

## 🎯 Project Overview

This application allows users to:
- **Browse** rental listings on a map or list view
- **Post** properties for rent with photos/videos
- **Bid** on available rentals in real-time
- **Message** property owners
- **Track** bid history and listings

## 🏗️ Architecture

```
BiddingApp/
├── backend/          # Node.js + Express API
│   ├── src/
│   │   ├── config/      # Database & Redis configuration
│   │   ├── controllers/ # Business logic
│   │   ├── middleware/  # Auth & validation
│   │   ├── models/      # Database models
│   │   ├── routes/      # API routes
│   │   └── utils/       # Helper functions
│   └── package.json
│
├── mobile/           # React Native (Expo) app
│   ├── src/
│   │   ├── config/      # API configuration
│   │   ├── context/     # React Context (Auth, etc.)
│   │   ├── navigation/  # Navigation setup
│   │   └── screens/     # App screens
│   └── package.json
│
└── README.md
```

## 🚀 Tech Stack

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: JWT (Access & Refresh tokens)
- **Security**: Helmet, bcrypt, rate limiting, NoSQL injection protection
- **Media Storage**: AWS S3 (planned)
- **Real-time**: Socket.IO (planned)

### Mobile
- **Framework**: React Native with Expo
- **Navigation**: React Navigation
- **State Management**: React Context API
- **HTTP Client**: Axios
- **Storage**: AsyncStorage
- **Maps**: React Native Maps (planned)
- **Camera**: Expo Camera (planned)
- **Notifications**: Expo Notifications (planned)

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **MongoDB** (v5 or higher) - Local installation OR free MongoDB Atlas account
- **MongoDB Compass** (optional but recommended) - GUI for database management
- **Expo CLI**: `npm install -g expo-cli`
- **iOS Simulator** (Mac only) or **Android Studio** (for emulator)

## 🛠️ Installation & Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd BiddingApp
```

### 2. Backend Setup

```bash
# Navigate to backend directory
cd backend

# Install dependencies
npm install

# Setup MongoDB (Choose one option):

# Option A: Local MongoDB
# Mac: brew services start mongodb-community
# Linux: sudo systemctl start mongod
# Windows: MongoDB starts automatically

# Option B: MongoDB Atlas (Cloud - Free)
# 1. Sign up at mongodb.com/cloud/atlas
# 2. Create free cluster
# 3. Get connection string

# Edit .env file with your MongoDB connection
# For local: MONGODB_URI=mongodb://localhost:27017/bidding_app
# For Atlas: MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/bidding_app

# Start the server
npm run dev
```

The backend will start on `http://localhost:3000`

**See [MONGODB_SETUP.md](MONGODB_SETUP.md) for detailed MongoDB setup instructions.**

### 3. Mobile App Setup

```bash
# Navigate to mobile directory
cd mobile

# Install dependencies
npm install

# Update API URL in src/config/api.js
# Use your computer's IP address instead of localhost
# Example: http://192.168.1.100:3000/api

# Start Expo development server
npm start

# Run on iOS (Mac only)
npm run ios

# Run on Android
npm run android
```

## 🔧 Configuration

### Backend Environment Variables

Create a `.env` file in the `backend` directory:

```env
# Server
PORT=3000
NODE_ENV=development

# MongoDB (Choose one)
# Local MongoDB:
MONGODB_URI=mongodb://localhost:27017/bidding_app
# OR MongoDB Atlas (Cloud):
# MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/bidding_app

# JWT
JWT_SECRET=your_super_secret_jwt_key
JWT_REFRESH_SECRET=your_super_secret_refresh_key
JWT_EXPIRE=1h
JWT_REFRESH_EXPIRE=7d

# AWS S3 (for future use)
AWS_ACCESS_KEY_ID=your_aws_key
AWS_SECRET_ACCESS_KEY=your_aws_secret
AWS_REGION=us-east-1
AWS_S3_BUCKET=bidding-app-media
```

### Mobile API Configuration

Update `mobile/src/config/api.js`:

```javascript
const API_BASE_URL = __DEV__ 
  ? 'http://YOUR_COMPUTER_IP:3000/api'  // e.g., http://192.168.1.100:3000/api
  : 'https://your-production-api.com/api';
```

## 📱 Features Implemented (Phase 1)

### ✅ Completed Features

#### Backend
- [x] User registration with validation
- [x] User login with JWT authentication
- [x] Access & refresh token management
- [x] Password hashing with bcrypt
- [x] Rate limiting for API protection
- [x] Input validation and sanitization
- [x] MongoDB database with Mongoose
- [x] NoSQL injection protection
- [x] Security headers with Helmet
- [x] CORS configuration

#### Mobile App
- [x] User registration screen
- [x] User login screen
- [x] Form validation
- [x] JWT token management
- [x] Automatic token refresh
- [x] Secure token storage
- [x] Bottom tab navigation
- [x] User profile screen
- [x] Logout functionality

## 🔮 Upcoming Features (Next Phases)

### Phase 2: Listings Management
- [ ] Create listing model and API
- [ ] Post listing screen with form
- [ ] Browse listings (list view)
- [ ] Listing detail screen
- [ ] Image upload with compression
- [ ] Search and filter listings

### Phase 3: Geolocation & Maps
- [ ] Integrate React Native Maps
- [ ] Display listings on map
- [ ] Location permission handling
- [ ] Nearby listings based on GPS
- [ ] Distance filtering

### Phase 4: Bidding System
- [ ] Bidding model and API
- [ ] Real-time bidding with WebSocket
- [ ] Bid history tracking
- [ ] Optimistic locking for concurrent bids
- [ ] Bid notifications

### Phase 5: Media & Camera
- [ ] Camera integration
- [ ] Photo/video capture
- [ ] Media gallery
- [ ] AWS S3 upload
- [ ] Image compression

### Phase 6: Messaging & Notifications
- [ ] In-app messaging system
- [ ] Push notifications with FCM
- [ ] Notification preferences
- [ ] Real-time message updates

### Phase 7: Additional Features
- [ ] User ratings and reviews
- [ ] Favorites/Bookmarks
- [ ] Reporting system
- [ ] Admin panel
- [ ] Analytics

## 🧪 Testing

### Backend API Testing

Test the authentication endpoints:

```bash
# Register a new user
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "Test123",
    "firstName": "John",
    "lastName": "Doe"
  }'

# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "Test123"
  }'

# Get current user (replace TOKEN with actual token)
curl -X GET http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer TOKEN"
```

### Mobile App Testing

1. Start the backend server
2. Start the mobile app with Expo
3. Test registration flow
4. Test login flow
5. Navigate through tabs
6. Test logout

## 📚 API Documentation

### Authentication Endpoints

#### Register
- **POST** `/api/auth/register`
- **Body**: `{ email, password, firstName, lastName, phoneNumber }`
- **Response**: `{ user, accessToken, refreshToken }`

#### Login
- **POST** `/api/auth/login`
- **Body**: `{ email, password }`
- **Response**: `{ user, accessToken, refreshToken }`

#### Refresh Token
- **POST** `/api/auth/refresh`
- **Body**: `{ refreshToken }`
- **Response**: `{ accessToken, refreshToken }`

#### Get Current User
- **GET** `/api/auth/me`
- **Headers**: `Authorization: Bearer <token>`
- **Response**: `{ user }`

#### Logout
- **POST** `/api/auth/logout`
- **Headers**: `Authorization: Bearer <token>`
- **Response**: `{ success: true }`

## 🔒 Security Features

- Password hashing with bcrypt (10 salt rounds)
- JWT authentication with access & refresh tokens
- Token auto-refresh on expiry
- Rate limiting (100 req/15min, 5 for auth endpoints)
- Input validation and sanitization
- SQL injection protection via ORM
- XSS protection with Helmet
- CORS configuration
- Secure password requirements

## 🐛 Troubleshooting

### Backend Issues

**Database connection fails:**
- Ensure MongoDB is running: `mongosh` or `mongo`
- Check connection string in `.env`
- For local: MongoDB should be running as a service
- For Atlas: Check IP whitelist and credentials

### Mobile App Issues

**Cannot connect to backend:**
- Use computer's IP address, not `localhost`
- Ensure backend is running
- Check firewall settings
- Verify both devices are on same network

**Expo not starting:**
- Clear cache: `expo start -c`
- Delete `node_modules` and reinstall
- Update Expo CLI: `npm install -g expo-cli`

## 📖 Project Structure Details

### Backend Structure
```
backend/src/
├── config/
│   ├── database.js       # Sequelize configuration
│   └── redis.js          # Redis client setup
├── controllers/
│   └── authController.js # Auth business logic
├── middleware/
│   ├── auth.js           # JWT verification
│   └── validator.js      # Input validation
├── models/
│   ├── User.js           # User model
│   └── index.js          # Model associations
├── routes/
│   ├── authRoutes.js     # Auth endpoints
│   └── index.js          # Route aggregation
├── utils/
│   └── jwt.js            # JWT utilities
└── server.js             # Express app entry
```

### Mobile Structure
```
mobile/src/
├── config/
│   └── api.js            # Axios configuration
├── context/
│   └── AuthContext.js    # Auth state management
├── navigation/
│   └── AppNavigator.js   # Navigation setup
└── screens/
    ├── auth/
    │   ├── LoginScreen.js
    │   └── RegisterScreen.js
    └── main/
        ├── HomeScreen.js
        ├── MapScreen.js
        ├── PostListingScreen.js
        └── ProfileScreen.js
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## 📄 License

This project is licensed under the ISC License.

## 👥 Authors

Your Name - Initial work

## 🙏 Acknowledgments

- React Native community
- Expo team
- Node.js community
- PostgreSQL team

---

**Status**: Phase 1 Complete - Authentication & Basic Structure ✅

**Next Steps**: Implement listings management and browsing functionality

