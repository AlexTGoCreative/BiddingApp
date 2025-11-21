# Quick Start Guide

Get the Bidding App running in 5 minutes!

## Prerequisites Check

Make sure you have these installed:
```bash
node --version    # Should be v16+
psql --version    # PostgreSQL
redis-cli --version  # Redis
```

If not installed, see [SETUP_GUIDE.md](SETUP_GUIDE.md) for detailed installation instructions.

## 1. Database Setup (2 minutes)

```bash
# Start PostgreSQL (if not running)
# Mac: brew services start postgresql
# Linux: sudo systemctl start postgresql
# Windows: Should start automatically

# Start Redis (if not running)
# Mac: brew services start redis
# Linux: sudo systemctl start redis
# Windows: redis-server or use Docker

# Create database
createdb bidding_app
# Or: psql -U postgres -c "CREATE DATABASE bidding_app;"
```

## 2. Backend Setup (1 minute)

```bash
# Navigate to backend
cd backend

# Install dependencies
npm install

# Edit .env file with your PostgreSQL password
# The file is already created, just update DB_PASSWORD if needed

# Start the server
npm run dev
```

✅ Backend should be running on http://localhost:3000

## 3. Mobile App Setup (2 minutes)

```bash
# Open a new terminal
cd mobile

# Install dependencies
npm install

# Find your computer's IP address
# Windows: ipconfig
# Mac/Linux: ifconfig
# Look for something like 192.168.1.100

# Edit src/config/api.js and replace YOUR_IP_ADDRESS with your actual IP
# Example: 'http://192.168.1.100:3000/api'

# Start Expo
npm start

# Then press:
# - 'i' for iOS simulator (Mac only)
# - 'a' for Android emulator
# - Scan QR code with Expo Go app on your phone
```

## 4. Test It Out!

1. **Open the app** on your device/emulator
2. **Tap "Sign Up"** and create an account
3. **You'll be logged in automatically**
4. **Explore the app:**
   - Home tab - Browse listings (placeholder)
   - Map tab - Map view (placeholder)
   - Post tab - Create listing (placeholder)
   - Profile tab - Your profile
5. **Test logout** and login again

## Troubleshooting

### Can't connect to backend?
- Make sure backend is running (check terminal)
- Use your IP address, not `localhost` in `api.js`
- Ensure phone and computer are on same WiFi

### Database error?
```bash
# Check PostgreSQL is running
pg_isready

# Check database exists
psql -U postgres -l | grep bidding_app
```

### Redis error?
```bash
# Check Redis is running
redis-cli ping
# Should return: PONG
```

### Port 3000 in use?
```bash
# Change PORT in backend/.env to 3001
# Update mobile/src/config/api.js accordingly
```

## What's Next?

Now that everything is running:

1. **Test the API** - See [README.md](README.md#-testing) for API examples
2. **Explore the code** - Check out the project structure
3. **Read the docs** - Full documentation in README.md
4. **Start developing** - Add new features!

## Project Structure

```
BiddingApp/
├── backend/           # Node.js API
│   ├── src/
│   │   ├── controllers/  # Business logic
│   │   ├── models/       # Database models
│   │   ├── routes/       # API endpoints
│   │   └── middleware/   # Auth & validation
│   └── .env           # Configuration
│
└── mobile/            # React Native app
    ├── src/
    │   ├── screens/      # App screens
    │   ├── context/      # State management
    │   ├── navigation/   # Navigation
    │   └── config/       # API config
    └── App.js         # Entry point
```

## Available Scripts

### Backend
```bash
npm run dev     # Start with auto-reload
npm start       # Start production mode
```

### Mobile
```bash
npm start       # Start Expo dev server
npm run ios     # Run on iOS simulator
npm run android # Run on Android emulator
```

## Need Help?

- **Setup issues**: See [SETUP_GUIDE.md](SETUP_GUIDE.md)
- **Project overview**: See [README.md](README.md)
- **Backend docs**: See [backend/README.md](backend/README.md)
- **Mobile docs**: See [mobile/README.md](mobile/README.md)

---

**That's it! You're ready to start building! 🚀**

