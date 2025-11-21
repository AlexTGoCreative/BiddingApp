# MongoDB Setup Guide

Complete guide for setting up MongoDB for the Bidding App.

---

## Why MongoDB?

✅ **Easier Setup** - No complex configuration
✅ **No Redis Required** - Simplified architecture
✅ **MongoDB Compass** - Beautiful GUI for database management
✅ **Flexible Schema** - Easy to modify as you develop
✅ **Free Cloud Option** - MongoDB Atlas free tier
✅ **Perfect for Development** - Quick to get started

---

## Option 1: Local MongoDB (Recommended for Development)

### Windows

1. **Download MongoDB Community Server:**
   - Go to [mongodb.com/try/download/community](https://www.mongodb.com/try/download/community)
   - Download the Windows MSI installer
   - Run the installer
   - Choose "Complete" installation
   - Install as a Windows Service (recommended)

2. **Verify Installation:**
```powershell
mongod --version
```

3. **MongoDB should start automatically**
   - Check Services app (services.msc)
   - Look for "MongoDB Server"

4. **Connect to MongoDB:**
```powershell
mongosh
# Or if using older version:
mongo
```

### Mac

1. **Install with Homebrew:**
```bash
# Install Homebrew if not installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Add MongoDB tap
brew tap mongodb/brew

# Install MongoDB Community Edition
brew install mongodb-community

# Start MongoDB
brew services start mongodb-community
```

2. **Verify Installation:**
```bash
mongod --version
mongosh --version
```

3. **Connect to MongoDB:**
```bash
mongosh
```

### Linux (Ubuntu/Debian)

1. **Install MongoDB:**
```bash
# Import public key
wget -qO - https://www.mongodb.org/static/pgp/server-7.0.asc | sudo apt-key add -

# Create list file
echo "deb [ arch=amd64,arm64 ] https://repo.mongodb.org/apt/ubuntu $(lsb_release -cs)/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list

# Update package database
sudo apt-get update

# Install MongoDB
sudo apt-get install -y mongodb-org

# Start MongoDB
sudo systemctl start mongod

# Enable MongoDB to start on boot
sudo systemctl enable mongod
```

2. **Verify Installation:**
```bash
mongod --version
sudo systemctl status mongod
```

3. **Connect to MongoDB:**
```bash
mongosh
```

---

## Option 2: MongoDB Atlas (Cloud - Free Tier)

Perfect if you don't want to install anything locally!

### Setup Steps

1. **Create Account:**
   - Go to [mongodb.com/cloud/atlas](https://www.mongodb.com/cloud/atlas)
   - Click "Try Free"
   - Sign up with email or Google

2. **Create Cluster:**
   - Choose "FREE" tier (M0)
   - Select cloud provider (AWS, Google Cloud, or Azure)
   - Choose region closest to you
   - Click "Create Cluster" (takes 3-5 minutes)

3. **Create Database User:**
   - Go to "Database Access" in left menu
   - Click "Add New Database User"
   - Choose "Password" authentication
   - Username: `biddingapp`
   - Password: Generate secure password (save it!)
   - Database User Privileges: "Atlas admin"
   - Click "Add User"

4. **Whitelist IP Address:**
   - Go to "Network Access" in left menu
   - Click "Add IP Address"
   - For development: Click "Allow Access from Anywhere" (0.0.0.0/0)
   - For production: Add your specific IP
   - Click "Confirm"

5. **Get Connection String:**
   - Go to "Database" in left menu
   - Click "Connect" on your cluster
   - Choose "Connect your application"
   - Copy the connection string
   - It looks like: `mongodb+srv://biddingapp:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority`

6. **Update .env file:**
```env
MONGODB_URI=mongodb+srv://biddingapp:YOUR_PASSWORD@cluster0.xxxxx.mongodb.net/bidding_app?retryWrites=true&w=majority
```
Replace `YOUR_PASSWORD` with your actual password!

---

## MongoDB Compass (GUI Tool)

MongoDB Compass is a beautiful desktop application to view and manage your database.

### Installation

1. **Download:**
   - Go to [mongodb.com/products/compass](https://www.mongodb.com/products/compass)
   - Download for your OS
   - Install the application

2. **Connect to Local MongoDB:**
   - Open MongoDB Compass
   - Connection string: `mongodb://localhost:27017`
   - Click "Connect"

3. **Connect to MongoDB Atlas:**
   - Open MongoDB Compass
   - Paste your Atlas connection string
   - Click "Connect"

### Using MongoDB Compass

1. **View Databases:**
   - See all your databases on the left
   - Click `bidding_app` to explore

2. **View Collections:**
   - Collections are like tables in SQL
   - Click `users` to see all users

3. **View Documents:**
   - Documents are like rows in SQL
   - See all user data in JSON format

4. **Query Data:**
   - Use the filter bar to search
   - Example: `{ "email": "test@example.com" }`

5. **Edit Documents:**
   - Click on any document
   - Edit fields directly
   - Click "Update"

6. **Delete Documents:**
   - Hover over document
   - Click trash icon

---

## Configuration

### Update Backend .env

**For Local MongoDB:**
```env
MONGODB_URI=mongodb://localhost:27017/bidding_app
```

**For MongoDB Atlas:**
```env
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/bidding_app?retryWrites=true&w=majority
```

### No Redis Configuration Needed!

The app now works without Redis. The `.env` file has been simplified.

---

## Starting the Application

1. **Make sure MongoDB is running:**

**Local MongoDB:**
```bash
# Mac
brew services start mongodb-community

# Linux
sudo systemctl start mongod

# Windows - should start automatically

# Verify
mongosh
```

**MongoDB Atlas:**
- Always running, no need to start!

2. **Start the backend:**
```bash
cd backend
npm install
npm run dev
```

3. **You should see:**
```
✓ MongoDB Connected: localhost
✓ Database: bidding_app
╔════════════════════════════════════════╗
║   Bidding App API Server Running      ║
║   Port: 3000                          ║
║   Environment: development            ║
║   Database: MongoDB                   ║
╚════════════════════════════════════════╝
```

---

## Testing the Database

### Using MongoDB Shell (mongosh)

```bash
# Connect
mongosh

# Switch to database
use bidding_app

# View all users
db.users.find().pretty()

# Count users
db.users.countDocuments()

# Find specific user
db.users.findOne({ email: "test@example.com" })

# View all collections
show collections

# Exit
exit
```

### Using MongoDB Compass

1. Open MongoDB Compass
2. Connect to your database
3. Navigate to `bidding_app` → `users`
4. See all your registered users!

### Using the API

```bash
# Register a user
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "Test123",
    "firstName": "John",
    "lastName": "Doe"
  }'

# Then check MongoDB Compass to see the new user!
```

---

## Advantages Over PostgreSQL + Redis

### Before (PostgreSQL + Redis):
- ❌ Install PostgreSQL
- ❌ Create database with SQL
- ❌ Install Redis
- ❌ Configure both services
- ❌ Learn SQL syntax
- ❌ Manage migrations

### Now (MongoDB Only):
- ✅ Install MongoDB only
- ✅ Database created automatically
- ✅ No Redis needed
- ✅ One service to manage
- ✅ JSON-like documents (familiar for JavaScript devs)
- ✅ No migrations needed

---

## Common MongoDB Commands

### Database Operations

```javascript
// Show all databases
show dbs

// Use/create database
use bidding_app

// Show current database
db

// Drop database
db.dropDatabase()
```

### Collection Operations

```javascript
// Show collections
show collections

// Create collection
db.createCollection("users")

// Drop collection
db.users.drop()
```

### Document Operations

```javascript
// Insert document
db.users.insertOne({
  email: "test@example.com",
  firstName: "John",
  lastName: "Doe"
})

// Find all documents
db.users.find()

// Find with filter
db.users.find({ email: "test@example.com" })

// Find one document
db.users.findOne({ email: "test@example.com" })

// Update document
db.users.updateOne(
  { email: "test@example.com" },
  { $set: { firstName: "Jane" } }
)

// Delete document
db.users.deleteOne({ email: "test@example.com" })

// Count documents
db.users.countDocuments()

// Pretty print
db.users.find().pretty()
```

---

## Troubleshooting

### "MongooseServerSelectionError: connect ECONNREFUSED"

**Problem:** MongoDB is not running

**Solution:**
```bash
# Mac
brew services start mongodb-community

# Linux
sudo systemctl start mongod

# Windows
# Check Services app, start "MongoDB Server"
```

### "Authentication failed"

**Problem:** Wrong username or password (Atlas)

**Solution:**
- Check your connection string
- Verify username and password in Atlas
- Make sure you replaced `<password>` with actual password

### "IP not whitelisted"

**Problem:** Your IP is not allowed (Atlas)

**Solution:**
- Go to Network Access in Atlas
- Add your current IP
- Or use 0.0.0.0/0 for development

### Can't connect with MongoDB Compass

**Solution:**
- Check connection string
- For local: `mongodb://localhost:27017`
- For Atlas: Use the connection string from Atlas
- Make sure MongoDB is running

---

## MongoDB vs PostgreSQL Comparison

| Feature | MongoDB | PostgreSQL |
|---------|---------|------------|
| Setup | ⭐⭐⭐⭐⭐ Easy | ⭐⭐⭐ Moderate |
| Schema | Flexible | Rigid |
| Query Language | JavaScript-like | SQL |
| GUI Tools | Compass (beautiful) | pgAdmin (complex) |
| Cloud Free Tier | Yes (Atlas) | Limited |
| Migrations | Not needed | Required |
| Learning Curve | Low | Moderate |
| JSON Support | Native | Added feature |

---

## Next Steps

1. ✅ Install MongoDB (local or Atlas)
2. ✅ Install MongoDB Compass
3. ✅ Update backend `.env` file
4. ✅ Run `npm install` in backend
5. ✅ Start backend with `npm run dev`
6. ✅ Test registration endpoint
7. ✅ View users in MongoDB Compass

---

## Resources

- [MongoDB Documentation](https://docs.mongodb.com/)
- [Mongoose Documentation](https://mongoosejs.com/)
- [MongoDB University](https://university.mongodb.com/) - Free courses
- [MongoDB Compass Guide](https://docs.mongodb.com/compass/)

---

**You're now ready to use MongoDB! No Redis required! 🎉**

The setup is much simpler and you have a beautiful GUI to manage your data!

