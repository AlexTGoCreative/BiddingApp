# Quick Start with MongoDB (5 Minutes!)

Get the Bidding App running with MongoDB - no PostgreSQL or Redis needed!

---

## ✅ Prerequisites

You need:
- Node.js (v16+)
- MongoDB (local OR cloud)

**Check Node.js:**
```bash
node --version  # Should be v16+
```

---

## 🚀 Option 1: Quick Start with MongoDB Atlas (Cloud - Easiest!)

### Step 1: Create Free MongoDB Atlas Account (2 minutes)

1. Go to [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
2. Click "Try Free" and sign up
3. Create a FREE cluster (M0)
4. Create database user:
   - Username: `biddingapp`
   - Password: (save this!)
5. Whitelist IP: Click "Allow Access from Anywhere"
6. Get connection string (looks like):
   ```
   mongodb+srv://biddingapp:PASSWORD@cluster0.xxxxx.mongodb.net/
   ```

### Step 2: Setup Backend (1 minute)

```bash
cd backend
npm install

# Edit .env file - update this line:
MONGODB_URI=mongodb+srv://biddingapp:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/bidding_app?retryWrites=true&w=majority

# Start server
npm run dev
```

✅ **Backend running!**

### Step 3: Setup Mobile App (2 minutes)

```bash
cd mobile
npm install

# Edit src/config/api.js
# Replace YOUR_IP_ADDRESS with your computer's IP
# Find it: ipconfig (Windows) or ifconfig (Mac/Linux)

npm start
```

✅ **App running!**

---

## 🚀 Option 2: Quick Start with Local MongoDB

### Step 1: Install MongoDB (2 minutes)

**Windows:**
- Download from [mongodb.com/try/download/community](https://www.mongodb.com/try/download/community)
- Run installer, choose "Complete"
- It starts automatically!

**Mac:**
```bash
brew tap mongodb/brew
brew install mongodb-community
brew services start mongodb-community
```

**Linux:**
```bash
sudo apt-get install -y mongodb-org
sudo systemctl start mongod
```

### Step 2: Setup Backend (1 minute)

```bash
cd backend
npm install

# .env already configured for local MongoDB:
# MONGODB_URI=mongodb://localhost:27017/bidding_app

npm run dev
```

✅ **Backend running!**

### Step 3: Setup Mobile App (2 minutes)

```bash
cd mobile
npm install

# Edit src/config/api.js with your IP address

npm start
```

✅ **App running!**

---

## 📱 Test the App

1. Open app on device/emulator
2. Tap "Sign Up"
3. Create account
4. You're in! 🎉

---

## 🔍 View Your Data with MongoDB Compass

### Install MongoDB Compass (Optional but Recommended!)

1. Download from [mongodb.com/products/compass](https://www.mongodb.com/products/compass)
2. Install and open
3. Connect:
   - **Local:** `mongodb://localhost:27017`
   - **Atlas:** Use your connection string
4. Navigate to `bidding_app` → `users`
5. See your registered users! 👥

---

## ✅ What You Should See

### Backend Terminal:
```
✓ MongoDB Connected: localhost
✓ Database: bidding_app
╔════════════════════════════════════════╗
║   Bidding App API Server Running      ║
║   Port: 3000                          ║
║   Database: MongoDB                   ║
╚════════════════════════════════════════╝
```

### Mobile App:
- Login/Register screens
- Bottom tabs: Home, Map, Post, Profile
- Working authentication

---

## 🎯 Key Differences from PostgreSQL Version

### What Changed:
- ✅ **No PostgreSQL** - Using MongoDB instead
- ✅ **No Redis** - Not needed for Phase 1
- ✅ **Simpler setup** - One database instead of two
- ✅ **MongoDB Compass** - Beautiful GUI included
- ✅ **Free cloud option** - MongoDB Atlas

### What Stayed the Same:
- ✅ All API endpoints work exactly the same
- ✅ Mobile app unchanged
- ✅ Authentication works identically
- ✅ Same security features

---

## 🐛 Troubleshooting

### "MongooseServerSelectionError"

**Problem:** Can't connect to MongoDB

**Solution:**
```bash
# Check if MongoDB is running
mongosh  # Should connect

# If not running:
# Mac: brew services start mongodb-community
# Linux: sudo systemctl start mongod
# Windows: Check Services app
```

### "Authentication failed" (Atlas)

**Problem:** Wrong password

**Solution:**
- Check your connection string in `.env`
- Make sure you replaced `<password>` with actual password
- Verify credentials in MongoDB Atlas

### Mobile can't connect

**Solution:**
- Check backend is running: `curl http://localhost:3000/api/health`
- Update `mobile/src/config/api.js` with your IP address
- Use IP address, NOT `localhost`

---

## 📚 Next Steps

1. **Test API:**
```bash
curl http://localhost:3000/api/health
```

2. **Register user:**
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"Test123","firstName":"John","lastName":"Doe"}'
```

3. **View in Compass:**
   - Open MongoDB Compass
   - See your new user in `bidding_app.users`

4. **Start building:**
   - See [PROJECT_STATUS.md](PROJECT_STATUS.md) for roadmap
   - Phase 2: Implement listings

---

## 💡 Why MongoDB?

✅ **Easier setup** - No complex configuration
✅ **One database** - No Redis needed
✅ **Beautiful GUI** - MongoDB Compass
✅ **Free cloud** - MongoDB Atlas
✅ **Flexible** - Easy to modify schema
✅ **JSON-native** - Perfect for Node.js

---

## 🎉 You're Ready!

**Total setup time: 5 minutes**

**What you have:**
- ✅ MongoDB database (local or cloud)
- ✅ Working backend API
- ✅ Working mobile app
- ✅ Complete authentication
- ✅ MongoDB Compass for data viewing

**Start developing!** 🚀

For detailed MongoDB setup, see [MONGODB_SETUP.md](MONGODB_SETUP.md)

