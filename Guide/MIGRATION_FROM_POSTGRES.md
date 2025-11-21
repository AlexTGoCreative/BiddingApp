# Migration from PostgreSQL to MongoDB

This document explains what changed when we migrated from PostgreSQL + Redis to MongoDB.

---

## Why the Change?

### Problems with PostgreSQL + Redis:
- ❌ Complex setup (two databases to install and configure)
- ❌ Requires SQL knowledge
- ❌ Database migrations needed
- ❌ Redis not critical for Phase 1
- ❌ More moving parts = more things to break

### Benefits of MongoDB:
- ✅ Single database to install
- ✅ Simpler setup process
- ✅ No migrations needed
- ✅ MongoDB Compass (beautiful GUI)
- ✅ Free cloud option (MongoDB Atlas)
- ✅ JSON-native (perfect for Node.js)
- ✅ Flexible schema

---

## What Changed

### 1. Dependencies

**Removed:**
- `pg` - PostgreSQL driver
- `pg-hstore` - PostgreSQL data types
- `sequelize` - PostgreSQL ORM
- `redis` - Redis client

**Added:**
- `mongoose` - MongoDB ODM
- `express-mongo-sanitize` - NoSQL injection protection

### 2. Database Configuration

**Before (PostgreSQL):**
```javascript
// backend/src/config/database.js
const { Sequelize } = require('sequelize');

const sequelize = new Sequelize(
  process.env.DB_NAME,
  process.env.DB_USER,
  process.env.DB_PASSWORD,
  {
    host: process.env.DB_HOST,
    port: process.env.DB_PORT,
    dialect: 'postgres'
  }
);
```

**After (MongoDB):**
```javascript
// backend/src/config/database.js
const mongoose = require('mongoose');

const connectDB = async () => {
  await mongoose.connect(process.env.MONGODB_URI);
  console.log('✓ MongoDB Connected');
};
```

### 3. User Model

**Before (Sequelize):**
```javascript
const User = sequelize.define('User', {
  id: {
    type: DataTypes.UUID,
    defaultValue: DataTypes.UUIDV4,
    primaryKey: true
  },
  email: {
    type: DataTypes.STRING,
    allowNull: false,
    unique: true
  }
  // ... more fields
});
```

**After (Mongoose):**
```javascript
const userSchema = new mongoose.Schema({
  email: {
    type: String,
    required: true,
    unique: true,
    lowercase: true
  }
  // ... more fields
}, {
  timestamps: true  // Adds createdAt/updatedAt automatically
});

const User = mongoose.model('User', userSchema);
```

### 4. Queries

**Before (Sequelize):**
```javascript
// Find user
const user = await User.findOne({ where: { email } });

// Find by ID
const user = await User.findByPk(userId);

// Create user
const user = await User.create({ email, password });
```

**After (Mongoose):**
```javascript
// Find user
const user = await User.findOne({ email });

// Find by ID
const user = await User.findById(userId);

// Create user
const user = await User.create({ email, password });
```

### 5. Environment Variables

**Before:**
```env
DB_HOST=localhost
DB_PORT=5432
DB_NAME=bidding_app
DB_USER=postgres
DB_PASSWORD=your_password

REDIS_HOST=localhost
REDIS_PORT=6379
```

**After:**
```env
MONGODB_URI=mongodb://localhost:27017/bidding_app
# Or for Atlas:
# MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/bidding_app
```

### 6. ID Fields

**Before (PostgreSQL):**
- Used UUID: `550e8400-e29b-41d4-a716-446655440000`
- Field name: `id`

**After (MongoDB):**
- Uses ObjectId: `507f1f77bcf86cd799439011`
- Field name: `_id` (but can access as `id`)

---

## Code Changes Summary

### Files Modified:
1. `backend/package.json` - Updated dependencies
2. `backend/src/config/database.js` - MongoDB connection
3. `backend/src/models/User.js` - Mongoose schema
4. `backend/src/controllers/authController.js` - MongoDB queries
5. `backend/src/middleware/auth.js` - MongoDB queries
6. `backend/src/server.js` - Removed Redis, added mongo-sanitize
7. `backend/.env` - MongoDB connection string

### Files Deleted:
1. `backend/src/config/redis.js` - No longer needed

### Files Added:
1. `MONGODB_SETUP.md` - MongoDB setup guide
2. `QUICK_START_MONGODB.md` - Quick start with MongoDB
3. `MIGRATION_FROM_POSTGRES.md` - This file

---

## API Compatibility

**Good news:** All API endpoints work exactly the same!

The mobile app doesn't need any changes because:
- Same endpoints
- Same request/response format
- Same authentication flow
- Same JWT tokens

---

## Data Structure Comparison

### PostgreSQL Table:
```sql
CREATE TABLE users (
  id UUID PRIMARY KEY,
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  first_name VARCHAR(255),
  last_name VARCHAR(255),
  created_at TIMESTAMP,
  updated_at TIMESTAMP
);
```

### MongoDB Collection:
```javascript
{
  _id: ObjectId("507f1f77bcf86cd799439011"),
  email: "user@example.com",
  password: "$2a$10$...",  // Hashed
  firstName: "John",
  lastName: "Doe",
  createdAt: ISODate("2024-01-01T00:00:00.000Z"),
  updatedAt: ISODate("2024-01-01T00:00:00.000Z")
}
```

---

## Migration Steps (If You Had PostgreSQL Data)

If you were using PostgreSQL and want to migrate to MongoDB:

### Step 1: Export PostgreSQL Data
```bash
# Export users to JSON
psql -U postgres -d bidding_app -c "COPY (SELECT row_to_json(users) FROM users) TO '/tmp/users.json'"
```

### Step 2: Transform Data
```javascript
// transform.js
const fs = require('fs');

const pgData = JSON.parse(fs.readFileSync('/tmp/users.json'));

const mongoData = pgData.map(user => ({
  email: user.email,
  password: user.password,  // Already hashed
  firstName: user.first_name,
  lastName: user.last_name,
  phoneNumber: user.phone_number,
  profilePicture: user.profile_picture,
  isVerified: user.is_verified,
  role: user.role,
  lastLogin: user.last_login,
  createdAt: user.created_at,
  updatedAt: user.updated_at
}));

fs.writeFileSync('/tmp/mongo_users.json', JSON.stringify(mongoData));
```

### Step 3: Import to MongoDB
```bash
mongoimport --db bidding_app --collection users --file /tmp/mongo_users.json --jsonArray
```

---

## Testing After Migration

### 1. Test Database Connection
```bash
cd backend
npm run dev

# Should see:
# ✓ MongoDB Connected: localhost
# ✓ Database: bidding_app
```

### 2. Test Registration
```bash
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"Test123","firstName":"John","lastName":"Doe"}'
```

### 3. View in MongoDB Compass
- Open MongoDB Compass
- Connect to `mongodb://localhost:27017`
- Navigate to `bidding_app` → `users`
- See your user!

### 4. Test Mobile App
- Start mobile app
- Register/login
- Everything should work!

---

## Performance Comparison

| Operation | PostgreSQL | MongoDB |
|-----------|------------|---------|
| Insert | Fast | Fast |
| Find by ID | Fast | Fast |
| Find by email | Fast (indexed) | Fast (indexed) |
| Complex joins | Excellent | Good (with aggregation) |
| Schema changes | Requires migration | Instant |
| Setup time | 10-15 minutes | 3-5 minutes |

---

## When to Use Each

### Use PostgreSQL when:
- Complex relationships between data
- Need ACID transactions
- Strict schema requirements
- Complex SQL queries

### Use MongoDB when:
- Flexible schema needed
- Rapid development
- JSON-like documents
- Horizontal scaling
- Simple setup preferred

**For this project:** MongoDB is perfect because:
- We're in early development (schema will change)
- Data structure is relatively simple
- Want fast iteration
- JSON documents match our API responses

---

## Redis Removal

### What Redis Was For:
- Session management (not needed - using JWT)
- Bidding locks (Phase 4 - not implemented yet)
- Rate limiting (using express-rate-limit instead)
- Caching (not critical for Phase 1)

### When We'll Add It Back:
- Phase 4: Real-time bidding (need locks)
- Phase 6: High traffic (need caching)

For now, the app works perfectly without Redis!

---

## Rollback (If Needed)

If you need to go back to PostgreSQL:

1. Checkout the previous commit
2. Run `npm install` in backend
3. Start PostgreSQL and Redis
4. Update `.env` with PostgreSQL credentials

But MongoDB is recommended for easier development!

---

## Questions?

**Q: Will this affect the mobile app?**
A: No! The mobile app doesn't change at all.

**Q: Is MongoDB as secure as PostgreSQL?**
A: Yes! We have NoSQL injection protection, same security measures.

**Q: Can I use MongoDB Atlas instead of local?**
A: Yes! It's actually easier. See [MONGODB_SETUP.md](MONGODB_SETUP.md)

**Q: What about Redis?**
A: Not needed for Phase 1. We'll add it back in Phase 4 for bidding.

**Q: Is this production-ready?**
A: Yes! MongoDB is used by many large companies in production.

---

**Migration Complete!** 🎉

Enjoy the simpler setup with MongoDB!

