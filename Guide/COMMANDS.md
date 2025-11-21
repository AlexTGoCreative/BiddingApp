# Useful Commands Reference

Quick reference for common commands you'll need while developing the Bidding App.

---

## 🚀 Starting the Application

### Start Backend Server
```bash
cd backend
npm run dev          # Development mode with auto-reload
npm start            # Production mode
```

### Start Mobile App
```bash
cd mobile
npm start            # Start Expo dev server
npm run ios          # Run on iOS simulator (Mac only)
npm run android      # Run on Android emulator
```

---

## 📦 Installation & Setup

### Install Dependencies
```bash
# Backend
cd backend && npm install

# Mobile
cd mobile && npm install
```

### Database Setup
```bash
# Create database
createdb bidding_app

# Or using psql
psql -U postgres
CREATE DATABASE bidding_app;
\q

# Verify database
psql -U postgres -l | grep bidding_app
```

### Start Services
```bash
# PostgreSQL
# Mac
brew services start postgresql
brew services stop postgresql
brew services restart postgresql

# Linux
sudo systemctl start postgresql
sudo systemctl stop postgresql
sudo systemctl restart postgresql

# Check status
pg_isready

# Redis
# Mac
brew services start redis
brew services stop redis

# Linux
sudo systemctl start redis
sudo systemctl stop redis

# Check status
redis-cli ping  # Should return PONG
```

---

## 🔍 Database Commands

### PostgreSQL

```bash
# Connect to database
psql -U postgres -d bidding_app

# List databases
\l

# List tables
\dt

# Describe table
\d users

# View table contents
SELECT * FROM users;

# Drop database (careful!)
DROP DATABASE bidding_app;

# Create new database
CREATE DATABASE bidding_app;

# Exit psql
\q
```

### Common Queries

```sql
-- View all users
SELECT id, email, "firstName", "lastName", "createdAt" FROM users;

-- Count users
SELECT COUNT(*) FROM users;

-- Find user by email
SELECT * FROM users WHERE email = 'test@example.com';

-- Delete user (careful!)
DELETE FROM users WHERE email = 'test@example.com';

-- Clear all users (careful!)
TRUNCATE TABLE users CASCADE;
```

---

## 🔧 Redis Commands

```bash
# Connect to Redis
redis-cli

# Ping Redis
PING  # Should return PONG

# View all keys
KEYS *

# Get value
GET key_name

# Delete key
DEL key_name

# Clear all data (careful!)
FLUSHALL

# Exit Redis
exit
```

---

## 🧪 Testing API Endpoints

### Health Check
```bash
curl http://localhost:3000/api/health
```

### Register User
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

### Login
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "Test123"
  }'
```

### Get Current User
```bash
# Replace YOUR_TOKEN with actual access token
curl -X GET http://localhost:3000/api/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Refresh Token
```bash
# Replace YOUR_REFRESH_TOKEN with actual refresh token
curl -X POST http://localhost:3000/api/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{
    "refreshToken": "YOUR_REFRESH_TOKEN"
  }'
```

### Logout
```bash
curl -X POST http://localhost:3000/api/auth/logout \
  -H "Authorization: Bearer YOUR_TOKEN"
```

---

## 🐛 Debugging Commands

### Check Running Processes

```bash
# Check if port 3000 is in use
# Mac/Linux
lsof -i :3000

# Windows
netstat -ano | findstr :3000

# Kill process on port 3000
# Mac/Linux
kill -9 $(lsof -t -i:3000)

# Windows
# Find PID from netstat output, then:
taskkill /PID <PID> /F
```

### View Logs

```bash
# Backend logs
# Logs are printed to console where you ran npm run dev

# Mobile logs
# Logs appear in Expo Dev Tools or terminal

# PostgreSQL logs
# Mac
tail -f /usr/local/var/log/postgres.log

# Linux
sudo tail -f /var/log/postgresql/postgresql-*.log

# Redis logs
# Mac
tail -f /usr/local/var/log/redis.log

# Linux
sudo tail -f /var/log/redis/redis-server.log
```

### Clear Caches

```bash
# Backend - Clear node_modules
cd backend
rm -rf node_modules
npm install

# Mobile - Clear Expo cache
cd mobile
expo start -c

# Mobile - Clear node_modules
rm -rf node_modules
npm install

# Mobile - Clear watchman (Mac)
watchman watch-del-all
```

---

## 📱 Mobile Development Commands

### Expo Commands

```bash
# Start development server
npm start
expo start

# Clear cache and start
expo start -c

# Run on specific platform
expo start --ios
expo start --android
expo start --web

# Install Expo CLI globally
npm install -g expo-cli

# Update Expo CLI
npm install -g expo-cli@latest

# Check Expo version
expo --version
```

### React Native Commands

```bash
# Reload app
# In terminal: press 'r'
# In app: shake device or Cmd+R (iOS) / RR (Android)

# Open developer menu
# iOS Simulator: Cmd+D
# Android Emulator: Cmd+M (Mac) / Ctrl+M (Windows)
# Physical device: Shake

# Enable Fast Refresh
# Automatically enabled in Expo
```

---

## 🔒 Security Commands

### Generate JWT Secrets

```bash
# Generate random secret
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"

# Generate multiple secrets
node -e "console.log('JWT_SECRET=' + require('crypto').randomBytes(64).toString('hex'))"
node -e "console.log('JWT_REFRESH_SECRET=' + require('crypto').randomBytes(64).toString('hex'))"
```

### Hash Password Manually

```bash
# Using Node.js
node
> const bcrypt = require('bcryptjs');
> bcrypt.hash('password123', 10).then(hash => console.log(hash));
```

---

## 📊 Monitoring Commands

### Check System Resources

```bash
# Check disk space
df -h

# Check memory usage
free -h  # Linux
vm_stat  # Mac

# Check CPU usage
top

# Check Node.js processes
ps aux | grep node

# Check PostgreSQL processes
ps aux | grep postgres

# Check Redis processes
ps aux | grep redis
```

### Database Performance

```sql
-- Check database size
SELECT pg_size_pretty(pg_database_size('bidding_app'));

-- Check table sizes
SELECT 
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE schemaname = 'public'
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC;

-- Check active connections
SELECT count(*) FROM pg_stat_activity;

-- View running queries
SELECT pid, now() - query_start as duration, query 
FROM pg_stat_activity 
WHERE state = 'active';
```

---

## 🔄 Git Commands

### Basic Git Workflow

```bash
# Initialize git (if not already done)
git init

# Check status
git status

# Add files
git add .
git add backend/
git add mobile/

# Commit changes
git commit -m "Phase 1: Implement authentication system"

# View commit history
git log
git log --oneline

# Create branch
git checkout -b feature/listings

# Switch branch
git checkout main

# Merge branch
git merge feature/listings

# Push to remote
git push origin main

# Pull from remote
git pull origin main
```

### Useful Git Commands

```bash
# View changes
git diff

# Undo changes (before commit)
git checkout -- filename

# Undo last commit (keep changes)
git reset --soft HEAD~1

# View branches
git branch

# Delete branch
git branch -d feature/old-feature

# Stash changes
git stash
git stash pop

# View remote
git remote -v
```

---

## 🧹 Cleanup Commands

### Remove Dependencies

```bash
# Backend
cd backend
rm -rf node_modules
rm package-lock.json

# Mobile
cd mobile
rm -rf node_modules
rm package-lock.json
```

### Reset Database

```bash
# Drop and recreate database
dropdb bidding_app
createdb bidding_app

# Or using psql
psql -U postgres
DROP DATABASE bidding_app;
CREATE DATABASE bidding_app;
\q
```

### Clear Redis

```bash
redis-cli FLUSHALL
```

---

## 📦 Package Management

### NPM Commands

```bash
# Install package
npm install package-name

# Install dev dependency
npm install --save-dev package-name

# Install specific version
npm install package-name@1.2.3

# Update packages
npm update

# Check outdated packages
npm outdated

# Remove package
npm uninstall package-name

# List installed packages
npm list --depth=0

# Check for security vulnerabilities
npm audit

# Fix vulnerabilities
npm audit fix
```

---

## 🔍 Finding Your IP Address

### Get Local IP

```bash
# Mac
ifconfig | grep "inet " | grep -v 127.0.0.1

# Linux
ip addr show | grep "inet " | grep -v 127.0.0.1

# Windows (PowerShell)
ipconfig | findstr IPv4

# Or simply
# Mac/Linux
hostname -I

# The IP usually looks like: 192.168.1.XXX
```

---

## 🎯 Quick Troubleshooting

### Backend Won't Start

```bash
# Check if port is in use
lsof -i :3000

# Check PostgreSQL
pg_isready

# Check Redis
redis-cli ping

# View backend logs
cd backend && npm run dev
```

### Mobile Won't Connect

```bash
# Check backend is running
curl http://localhost:3000/api/health

# Check IP address in api.js
cat mobile/src/config/api.js | grep API_BASE_URL

# Clear cache
cd mobile && expo start -c
```

### Database Issues

```bash
# Check PostgreSQL is running
pg_isready

# Check database exists
psql -U postgres -l | grep bidding_app

# Check connection
psql -U postgres -d bidding_app -c "SELECT 1"
```

---

## 📝 Environment Variables

### View Environment Variables

```bash
# Backend
cd backend
cat .env

# Check specific variable
grep JWT_SECRET .env
```

### Edit Environment Variables

```bash
# Mac/Linux
nano .env
# or
vim .env

# Windows
notepad .env
```

---

## 🚀 Production Commands (Future)

### Build Mobile App

```bash
# Build for iOS
expo build:ios

# Build for Android
expo build:android

# Build for both
expo build:ios && expo build:android
```

### Backend Production

```bash
# Set environment
export NODE_ENV=production

# Start with PM2
pm2 start src/server.js --name bidding-api

# View PM2 processes
pm2 list

# View logs
pm2 logs bidding-api

# Stop process
pm2 stop bidding-api

# Restart process
pm2 restart bidding-api
```

---

## 💡 Tips

### Aliases (Add to ~/.bashrc or ~/.zshrc)

```bash
# Backend shortcuts
alias backend='cd ~/path/to/BiddingApp/backend && npm run dev'
alias mobile='cd ~/path/to/BiddingApp/mobile && npm start'

# Database shortcuts
alias dbconnect='psql -U postgres -d bidding_app'
alias dbreset='dropdb bidding_app && createdb bidding_app'

# Git shortcuts
alias gs='git status'
alias ga='git add .'
alias gc='git commit -m'
alias gp='git push'
```

---

**Keep this file handy for quick reference! 📚**

For more detailed information, see:
- [README.md](README.md) - Project overview
- [SETUP_GUIDE.md](SETUP_GUIDE.md) - Detailed setup
- [QUICK_START.md](QUICK_START.md) - Quick start guide

