# Bidding App Backend

Backend API for the rental bidding application built with Node.js, Express, and MongoDB.

## Features

- ✅ User authentication with JWT (access & refresh tokens)
- ✅ Secure password hashing with bcrypt
- ✅ Input validation and sanitization
- ✅ Rate limiting for API protection
- ✅ MongoDB database with Mongoose ODM
- ✅ NoSQL injection protection
- ✅ Security headers with Helmet
- ✅ CORS configuration
- ✅ Compression middleware

## Prerequisites

- Node.js (v16 or higher)
- MongoDB (v5 or higher) - Local or MongoDB Atlas (cloud)

## Installation

1. Install dependencies:
```bash
cd backend
npm install
```

2. Install MongoDB:

**Option A: Local MongoDB**
- Windows: Download from [mongodb.com](https://www.mongodb.com/try/download/community)
- Mac: `brew install mongodb-community`
- Linux: `sudo apt install mongodb`

**Option B: MongoDB Atlas (Cloud - Free tier available)**
- Sign up at [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
- Create a free cluster
- Get your connection string

3. Copy `.env.example` to `.env` and update the values:
```bash
cp .env.example .env
```

4. Update the `.env` file with your MongoDB connection string.

## MongoDB Setup

### Option 1: Local MongoDB

1. Start MongoDB:
```bash
# Mac
brew services start mongodb-community

# Linux
sudo systemctl start mongod

# Windows
# MongoDB should start automatically as a service
```

2. Verify MongoDB is running:
```bash
mongosh
# Or
mongo
```

3. Your connection string in `.env`:
```
MONGODB_URI=mongodb://localhost:27017/bidding_app
```

### Option 2: MongoDB Atlas (Cloud)

1. Create account at [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
2. Create a free cluster
3. Add your IP address to whitelist (or use 0.0.0.0/0 for development)
4. Create a database user
5. Get connection string and update `.env`:
```
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/bidding_app?retryWrites=true&w=majority
```

### MongoDB Compass (GUI Tool)

1. Download MongoDB Compass from [mongodb.com/products/compass](https://www.mongodb.com/products/compass)
2. Connect using your connection string
3. Browse your database visually

## Running the Server

### Development mode (with auto-reload):
```bash
npm run dev
```

### Production mode:
```bash
npm start
```

The server will start on `http://localhost:3000`

## API Endpoints

### Authentication

#### Register
- **POST** `/api/auth/register`
- Body:
```json
{
  "email": "user@example.com",
  "password": "Password123",
  "firstName": "John",
  "lastName": "Doe",
  "phoneNumber": "+1234567890"
}
```

#### Login
- **POST** `/api/auth/login`
- Body:
```json
{
  "email": "user@example.com",
  "password": "Password123"
}
```

#### Refresh Token
- **POST** `/api/auth/refresh`
- Body:
```json
{
  "refreshToken": "your_refresh_token"
}
```

#### Get Current User
- **GET** `/api/auth/me`
- Headers: `Authorization: Bearer <access_token>`

#### Logout
- **POST** `/api/auth/logout`
- Headers: `Authorization: Bearer <access_token>`

### Health Check
- **GET** `/api/health`

## Project Structure

```
backend/
├── src/
│   ├── config/
│   │   └── database.js      # MongoDB configuration
│   ├── controllers/
│   │   └── authController.js # Authentication logic
│   ├── middleware/
│   │   ├── auth.js          # JWT authentication middleware
│   │   └── validator.js     # Input validation middleware
│   ├── models/
│   │   ├── User.js          # User model (Mongoose)
│   │   └── index.js         # Models index
│   ├── routes/
│   │   ├── authRoutes.js    # Auth routes
│   │   └── index.js         # Routes index
│   ├── utils/
│   │   └── jwt.js           # JWT utility functions
│   └── server.js            # Express app setup
├── .env                     # Environment variables
├── .env.example             # Environment variables template
├── .gitignore
├── package.json
└── README.md
```

## Security Features

- Password hashing with bcrypt (10 salt rounds)
- JWT with access and refresh tokens
- Rate limiting (100 requests per 15 minutes, 5 for auth endpoints)
- Helmet for security headers
- Input validation and sanitization
- NoSQL injection protection
- CORS configuration

## MongoDB vs PostgreSQL

This project now uses MongoDB instead of PostgreSQL:

**Advantages:**
- ✅ No complex setup - just install and run
- ✅ Flexible schema - easy to modify data structure
- ✅ MongoDB Compass for visual database management
- ✅ Free cloud hosting with MongoDB Atlas
- ✅ JSON-like documents - natural fit for Node.js
- ✅ No migrations needed
- ✅ Scales horizontally easily

**What Changed:**
- Replaced Sequelize (PostgreSQL ORM) with Mongoose (MongoDB ODM)
- Removed Redis dependency (not critical for Phase 1)
- Simplified database configuration
- Updated User model to use Mongoose schemas

## Troubleshooting

### MongoDB Connection Issues

**Error: "MongooseServerSelectionError"**
- Check if MongoDB is running: `mongosh` or `mongo`
- Verify connection string in `.env`
- For Atlas: Check IP whitelist and credentials

**Error: "Authentication failed"**
- Check username and password in connection string
- For Atlas: Verify database user credentials

### Port Already in Use

```bash
# Find process using port 3000
# Mac/Linux
lsof -i :3000

# Windows
netstat -ano | findstr :3000

# Change port in .env
PORT=3001
```

## MongoDB Commands

```bash
# Connect to MongoDB
mongosh

# Show databases
show dbs

# Use database
use bidding_app

# Show collections
show collections

# View users
db.users.find().pretty()

# Count users
db.users.countDocuments()

# Find user by email
db.users.findOne({ email: "test@example.com" })

# Delete user
db.users.deleteOne({ email: "test@example.com" })

# Drop collection
db.users.drop()

# Exit
exit
```

## Next Steps

- [ ] Add listing models and endpoints
- [ ] Implement bidding system
- [ ] Add media upload with AWS S3
- [ ] Implement WebSocket for real-time bidding
- [ ] Add push notifications with Firebase
- [ ] Implement messaging system
- [ ] Add geolocation features

## Testing with MongoDB Compass

1. Open MongoDB Compass
2. Connect to `mongodb://localhost:27017`
3. Select `bidding_app` database
4. View `users` collection
5. See your registered users visually
6. Query, edit, or delete documents easily

---

**Database**: MongoDB (No Redis required!)
**Status**: Ready for development ✅
