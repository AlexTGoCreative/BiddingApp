# Environment Variables Setup Guide

Complete guide for setting up `.env` files for both backend and mobile app.

---

## 📁 Project Structure

```
BiddingApp/
├── backend/
│   ├── .env              ← Backend environment variables
│   └── .env.example      ← Backend template
└── mobile/
    ├── .env.example      ← Mobile template (optional)
    └── src/config/api.js ← Mobile API configuration
```

---

## 🔧 Backend .env Setup

### Location: `backend/.env`

### Step 1: Copy the Example File

```bash
cd backend
cp .env.example .env
```

Or on Windows:
```bash
cd backend
copy .env.example .env
```

### Step 2: Edit the .env File

Open `backend/.env` in your text editor and configure:

#### **MongoDB Configuration (Choose ONE):**

**Option A: Local MongoDB (if installed)**
```env
MONGODB_URI=mongodb://localhost:27017/bidding_app
```

**Option B: MongoDB Atlas (Cloud - Recommended)**
```env
MONGODB_URI=mongodb+srv://biddingapp:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/bidding_app?retryWrites=true&w=majority
```

**How to get MongoDB Atlas connection string:**
1. Sign up at [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
2. Create free cluster (M0)
3. Create database user:
   - Username: `biddingapp`
   - Password: Generate secure password (save it!)
4. Whitelist IP: Click "Allow Access from Anywhere" (0.0.0.0/0)
5. Click "Connect" → "Connect your application"
6. Copy connection string
7. Replace `<password>` with your actual password
8. Replace `<database>` with `bidding_app`

#### **JWT Secrets (IMPORTANT!):**

Generate secure random strings:

```bash
# Generate JWT_SECRET
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"

# Generate JWT_REFRESH_SECRET
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

Update in `.env`:
```env
JWT_SECRET=paste_generated_secret_here
JWT_REFRESH_SECRET=paste_generated_secret_here
```

### Complete Backend .env Example:

```env
# Server
PORT=3000
NODE_ENV=development

# MongoDB (choose one)
# Local:
MONGODB_URI=mongodb://localhost:27017/bidding_app
# OR Atlas:
# MONGODB_URI=mongodb+srv://biddingapp:MySecurePass123@cluster0.abc123.mongodb.net/bidding_app?retryWrites=true&w=majority

# JWT
JWT_SECRET=a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0u1v2w3x4y5z6a7b8c9d0e1f2
JWT_REFRESH_SECRET=z9y8x7w6v5u4t3s2r1q0p9o8n7m6l5k4j3i2h1g0f9e8d7c6b5a4z3y2x1w0v9u8
JWT_EXPIRE=1h
JWT_REFRESH_EXPIRE=7d

# AWS S3 (optional - for Phase 5)
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_REGION=us-east-1
AWS_S3_BUCKET=

# Firebase (optional - for Phase 6)
FIREBASE_PROJECT_ID=
FIREBASE_PRIVATE_KEY=
FIREBASE_CLIENT_EMAIL=
```

---

## 📱 Mobile API Configuration

### Location: `mobile/src/config/api.js`

The mobile app doesn't use a `.env` file by default. Instead, configure the API URL directly in the code.

### Step 1: Find Your Computer's IP Address

**Windows:**
```bash
ipconfig
```
Look for "IPv4 Address" under your active network adapter (usually starts with 192.168)

**Mac:**
```bash
ifconfig | grep "inet " | grep -v 127.0.0.1
```

**Linux:**
```bash
hostname -I
```

**Example IP:** `192.168.1.100`

### Step 2: Update api.js

Open `mobile/src/config/api.js` and update:

```javascript
// mobile/src/config/api.js
import axios from 'axios';
import AsyncStorage from '@react-native-async-storage/async-storage';

// API Configuration
const API_BASE_URL = __DEV__ 
  ? 'http://192.168.1.100:3000/api'  // ← Replace with YOUR IP!
  : 'https://your-production-api.com/api';  // Production URL

// ... rest of the file
```

**IMPORTANT:**
- ❌ **DO NOT** use `localhost` or `127.0.0.1`
- ✅ **DO** use your computer's actual IP address
- ✅ Make sure phone/emulator and computer are on same WiFi

### Example Configurations:

**Development (Local Backend):**
```javascript
const API_BASE_URL = __DEV__ 
  ? 'http://192.168.1.100:3000/api'  // Your computer's IP
  : 'https://api.yourdomain.com/api';
```

**Development (Backend on different port):**
```javascript
const API_BASE_URL = __DEV__ 
  ? 'http://192.168.1.100:3001/api'  // Different port
  : 'https://api.yourdomain.com/api';
```

**Using MongoDB Atlas (backend can be anywhere):**
```javascript
const API_BASE_URL = __DEV__ 
  ? 'http://192.168.1.100:3000/api'  // Still need your local IP
  : 'https://api.yourdomain.com/api';
```

---

## ✅ Verification Checklist

### Backend:
- [ ] `.env` file created in `backend/` folder
- [ ] `MONGODB_URI` configured (local or Atlas)
- [ ] `JWT_SECRET` and `JWT_REFRESH_SECRET` set to random strings
- [ ] `PORT` set (default 3000)
- [ ] File is NOT committed to git (check `.gitignore`)

### Mobile:
- [ ] Found your computer's IP address
- [ ] Updated `mobile/src/config/api.js` with your IP
- [ ] Used IP address (not localhost)
- [ ] Port matches backend PORT (default 3000)
- [ ] Phone/emulator on same WiFi as computer

---

## 🧪 Testing Your Configuration

### 1. Test Backend

Start the backend:
```bash
cd backend
npm run dev
```

You should see:
```
✓ MongoDB Connected: localhost (or your Atlas cluster)
✓ Database: bidding_app
╔════════════════════════════════════════╗
║   Bidding App API Server Running      ║
║   Port: 3000                          ║
║   Database: MongoDB                   ║
╚════════════════════════════════════════╝
```

Test the API:
```bash
curl http://localhost:3000/api/health
```

Should return:
```json
{"success":true,"message":"API is running","timestamp":"..."}
```

### 2. Test Mobile Connection

Start the mobile app:
```bash
cd mobile
npm start
```

In the app:
1. Try to register a new user
2. If it works → Configuration is correct! ✅
3. If it fails → Check your IP address in `api.js`

---

## 🐛 Common Issues

### Backend Issues

#### "MongooseServerSelectionError"

**Problem:** Can't connect to MongoDB

**Solutions:**

**For Local MongoDB:**
```bash
# Check if MongoDB is running
mongosh
# or
mongo

# If not running:
# Mac: brew services start mongodb-community
# Linux: sudo systemctl start mongod
# Windows: Check Services app
```

**For MongoDB Atlas:**
- Check connection string in `.env`
- Verify username and password
- Check IP whitelist in Atlas (use 0.0.0.0/0 for development)
- Make sure you replaced `<password>` with actual password

#### "Port 3000 already in use"

**Solution:**
```env
# Change port in backend/.env
PORT=3001
```

Then update mobile `api.js`:
```javascript
const API_BASE_URL = __DEV__ 
  ? 'http://192.168.1.100:3001/api'  // New port
  : 'https://api.yourdomain.com/api';
```

### Mobile Issues

#### "Network request failed"

**Problem:** Can't connect to backend

**Solutions:**

1. **Check backend is running:**
```bash
curl http://localhost:3000/api/health
```

2. **Verify IP address in api.js:**
```javascript
// Should be your computer's IP, not localhost!
const API_BASE_URL = 'http://192.168.1.100:3000/api';
```

3. **Check same WiFi network:**
- Phone and computer must be on same network
- Try pinging your computer from phone

4. **Check firewall:**
- Windows: Allow Node.js through firewall
- Mac: System Preferences → Security → Firewall
- Add exception for port 3000

#### "Cannot connect to localhost"

**Problem:** Using localhost instead of IP

**Solution:**
```javascript
// ❌ WRONG:
const API_BASE_URL = 'http://localhost:3000/api';
const API_BASE_URL = 'http://127.0.0.1:3000/api';

// ✅ CORRECT:
const API_BASE_URL = 'http://192.168.1.100:3000/api';  // Your actual IP
```

---

## 🔒 Security Notes

### Development:
- ✅ Use simple passwords for MongoDB
- ✅ Allow all IPs (0.0.0.0/0) for Atlas
- ✅ Use default JWT secrets (but change them!)

### Production:
- ❌ Never commit `.env` to git
- ✅ Use strong, random JWT secrets
- ✅ Whitelist specific IPs only
- ✅ Use strong MongoDB passwords
- ✅ Use HTTPS for API
- ✅ Set `NODE_ENV=production`
- ✅ Use environment variables on hosting platform

---

## 📋 Quick Reference

### Backend .env Template:
```env
PORT=3000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/bidding_app
JWT_SECRET=your_secret_here
JWT_REFRESH_SECRET=your_refresh_secret_here
JWT_EXPIRE=1h
JWT_REFRESH_EXPIRE=7d
```

### Mobile api.js Template:
```javascript
const API_BASE_URL = __DEV__ 
  ? 'http://YOUR_IP_HERE:3000/api'
  : 'https://api.yourdomain.com/api';
```

### Generate JWT Secrets:
```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
```

### Find Your IP:
```bash
# Windows
ipconfig

# Mac/Linux
ifconfig | grep "inet " | grep -v 127.0.0.1
```

---

## 🎯 Next Steps

After setting up environment variables:

1. ✅ Start backend: `cd backend && npm run dev`
2. ✅ Verify MongoDB connection
3. ✅ Test API: `curl http://localhost:3000/api/health`
4. ✅ Start mobile: `cd mobile && npm start`
5. ✅ Test registration in app
6. ✅ Check MongoDB Compass to see data

---

## 📚 Related Documentation

- [MONGODB_SETUP.md](MONGODB_SETUP.md) - MongoDB installation guide
- [QUICK_START_MONGODB.md](QUICK_START_MONGODB.md) - Quick start guide
- [START_HERE_MONGODB.md](START_HERE_MONGODB.md) - Getting started
- [README.md](README.md) - Project overview

---

**Environment setup complete!** 🎉

**Now you're ready to start the servers!** 🚀

