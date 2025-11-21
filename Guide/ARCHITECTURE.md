# System Architecture - Bidding App

## Overview

The Bidding App is a full-stack mobile application built with a modern, scalable architecture designed to handle real-time bidding, geolocation services, and media management.

---

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Mobile Application                       │
│                   (React Native + Expo)                      │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │  Auth    │  │ Listings │  │   Map    │  │  Bidding │   │
│  │  Screens │  │  Screens │  │  Screen  │  │  Screens │   │
│  └──────────┘  └──────────┘  └──────────┘  └──────────┘   │
│                                                              │
│  ┌──────────────────────────────────────────────────────┐  │
│  │           Navigation & State Management              │  │
│  └──────────────────────────────────────────────────────┘  │
└──────────────────────┬───────────────────────────────────────┘
                       │ HTTPS / WebSocket
                       │
┌──────────────────────▼───────────────────────────────────────┐
│                     API Gateway / Load Balancer              │
└──────────────────────┬───────────────────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────────────────┐
│                     Backend API Server                       │
│                   (Node.js + Express)                        │
│                                                              │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐   │
│  │   Auth   │  │ Listings │  │ Bidding  │  │ Messages │   │
│  │Controller│  │Controller│  │Controller│  │Controller│   │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘  └────┬─────┘   │
│       │             │              │              │          │
│  ┌────▼─────────────▼──────────────▼──────────────▼─────┐  │
│  │              Middleware Layer                         │  │
│  │  (Auth, Validation, Rate Limiting, Error Handling)   │  │
│  └───────────────────────────────────────────────────────┘  │
└──────────────────────┬───────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
┌───────▼──────┐ ┌────▼─────┐ ┌─────▼──────┐
│  PostgreSQL  │ │  Redis   │ │   AWS S3   │
│   Database   │ │  Cache   │ │   Storage  │
└──────────────┘ └──────────┘ └────────────┘
```

---

## Component Architecture

### 1. Mobile Application Layer

#### Technology Stack
- **Framework**: React Native with Expo
- **Navigation**: React Navigation (Stack + Tabs)
- **State Management**: React Context API
- **HTTP Client**: Axios
- **Storage**: AsyncStorage
- **Maps**: React Native Maps
- **Camera**: Expo Camera
- **Notifications**: Expo Notifications

#### Architecture Pattern
**MVVM (Model-View-ViewModel)**

```
┌─────────────────────────────────────────────┐
│                   Views                      │
│  (Screens & Components - React Native UI)   │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│              ViewModels                      │
│  (Context Providers - Business Logic)       │
│  - AuthContext                              │
│  - ListingContext                           │
│  - BiddingContext                           │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│                Models                        │
│  (API Services - Data Layer)                │
│  - authService                              │
│  - listingService                           │
│  - biddingService                           │
└─────────────────────────────────────────────┘
```

#### Directory Structure
```
mobile/src/
├── screens/          # UI Screens
│   ├── auth/        # Authentication screens
│   ├── main/        # Main app screens
│   └── listing/     # Listing-related screens
├── components/       # Reusable components
│   ├── common/      # Common UI components
│   └── listing/     # Listing-specific components
├── navigation/       # Navigation configuration
├── context/          # Context providers (state)
├── services/         # API service layer
├── utils/            # Utility functions
├── config/           # Configuration files
└── hooks/            # Custom React hooks
```

---

### 2. Backend API Layer

#### Technology Stack
- **Runtime**: Node.js
- **Framework**: Express.js
- **ORM**: Sequelize
- **Authentication**: JWT
- **Validation**: express-validator
- **Real-time**: Socket.IO
- **File Upload**: Multer
- **Security**: Helmet, bcrypt, rate-limit

#### Architecture Pattern
**MVC (Model-View-Controller) + Service Layer**

```
┌─────────────────────────────────────────────┐
│                  Routes                      │
│  (API Endpoints - HTTP Interface)           │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│              Controllers                     │
│  (Request Handlers - Orchestration)         │
│  - authController                           │
│  - listingController                        │
│  - biddingController                        │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│               Services                       │
│  (Business Logic Layer)                     │
│  - authService                              │
│  - listingService                           │
│  - biddingService                           │
└──────────────────┬──────────────────────────┘
                   │
┌──────────────────▼──────────────────────────┐
│                Models                        │
│  (Data Layer - Database Entities)           │
│  - User                                     │
│  - Listing                                  │
│  - Bid                                      │
└─────────────────────────────────────────────┘
```

#### Directory Structure
```
backend/src/
├── controllers/      # Request handlers
├── services/         # Business logic
├── models/           # Database models
├── routes/           # API routes
├── middleware/       # Express middleware
├── utils/            # Utility functions
├── config/           # Configuration
└── server.js         # Entry point
```

---

### 3. Database Layer

#### PostgreSQL Schema

```sql
┌─────────────────────────────────────────────┐
│                   Users                      │
├─────────────────────────────────────────────┤
│ id (UUID, PK)                               │
│ email (VARCHAR, UNIQUE)                     │
│ password (VARCHAR, HASHED)                  │
│ firstName (VARCHAR)                         │
│ lastName (VARCHAR)                          │
│ phoneNumber (VARCHAR)                       │
│ profilePicture (VARCHAR)                    │
│ isVerified (BOOLEAN)                        │
│ role (ENUM: user, admin)                    │
│ refreshToken (TEXT)                         │
│ lastLogin (TIMESTAMP)                       │
│ createdAt (TIMESTAMP)                       │
│ updatedAt (TIMESTAMP)                       │
└─────────────────────────────────────────────┘
                   │
                   │ 1:N
                   │
┌──────────────────▼──────────────────────────┐
│                 Listings                     │
├─────────────────────────────────────────────┤
│ id (UUID, PK)                               │
│ userId (UUID, FK)                           │
│ title (VARCHAR)                             │
│ description (TEXT)                          │
│ startingPrice (DECIMAL)                     │
│ currentPrice (DECIMAL)                      │
│ rentType (ENUM: daily, monthly, yearly)     │
│ propertyType (ENUM: apartment, house, etc)  │
│ address (VARCHAR)                           │
│ latitude (DECIMAL)                          │
│ longitude (DECIMAL)                         │
│ bedrooms (INTEGER)                          │
│ bathrooms (INTEGER)                         │
│ area (DECIMAL)                              │
│ status (ENUM: active, closed, rented)       │
│ biddingEndDate (TIMESTAMP)                  │
│ createdAt (TIMESTAMP)                       │
│ updatedAt (TIMESTAMP)                       │
└─────────────────────────────────────────────┘
                   │
                   │ 1:N
                   │
┌──────────────────▼──────────────────────────┐
│                   Bids                       │
├─────────────────────────────────────────────┤
│ id (UUID, PK)                               │
│ listingId (UUID, FK)                        │
│ userId (UUID, FK)                           │
│ amount (DECIMAL)                            │
│ status (ENUM: pending, accepted, rejected)  │
│ createdAt (TIMESTAMP)                       │
│ updatedAt (TIMESTAMP)                       │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│                   Media                      │
├─────────────────────────────────────────────┤
│ id (UUID, PK)                               │
│ listingId (UUID, FK)                        │
│ type (ENUM: image, video)                   │
│ url (VARCHAR)                               │
│ thumbnailUrl (VARCHAR)                      │
│ order (INTEGER)                             │
│ createdAt (TIMESTAMP)                       │
└─────────────────────────────────────────────┘

┌─────────────────────────────────────────────┐
│                 Messages                     │
├─────────────────────────────────────────────┤
│ id (UUID, PK)                               │
│ conversationId (UUID, FK)                   │
│ senderId (UUID, FK)                         │
│ content (TEXT)                              │
│ isRead (BOOLEAN)                            │
│ createdAt (TIMESTAMP)                       │
└─────────────────────────────────────────────┘
```

---

### 4. Cache Layer (Redis)

#### Use Cases

```
┌─────────────────────────────────────────────┐
│              Redis Cache                     │
├─────────────────────────────────────────────┤
│                                             │
│  1. Session Management                      │
│     - Refresh tokens                        │
│     - User sessions                         │
│                                             │
│  2. Bidding Locks                           │
│     - Optimistic locking                    │
│     - Prevent concurrent bids               │
│                                             │
│  3. Rate Limiting                           │
│     - API rate limits                       │
│     - Per-user limits                       │
│                                             │
│  4. Caching                                 │
│     - Popular listings                      │
│     - User profiles                         │
│     - Search results                        │
│                                             │
│  5. Real-time Data                          │
│     - Active bidders                        │
│     - Online users                          │
│     - Notification queue                    │
│                                             │
└─────────────────────────────────────────────┘
```

---

## Data Flow

### 1. Authentication Flow

```
Mobile App                Backend API              Database
    │                         │                       │
    │  POST /auth/register    │                       │
    ├────────────────────────>│                       │
    │                         │  Create User          │
    │                         ├──────────────────────>│
    │                         │  User Created         │
    │                         │<──────────────────────┤
    │                         │  Generate JWT         │
    │                         │  (Access + Refresh)   │
    │  Tokens + User Data     │                       │
    │<────────────────────────┤                       │
    │  Store in AsyncStorage  │                       │
    │                         │                       │
```

### 2. Listing Creation Flow

```
Mobile App                Backend API              Database        S3
    │                         │                       │            │
    │  Select Images          │                       │            │
    │  Fill Form              │                       │            │
    │  POST /listings         │                       │            │
    ├────────────────────────>│                       │            │
    │                         │  Validate Data        │            │
    │                         │  Create Listing       │            │
    │                         ├──────────────────────>│            │
    │                         │  Listing Created      │            │
    │                         │<──────────────────────┤            │
    │                         │  Upload Images        │            │
    │                         ├───────────────────────────────────>│
    │                         │  Image URLs           │            │
    │                         │<───────────────────────────────────┤
    │                         │  Update Listing       │            │
    │                         ├──────────────────────>│            │
    │  Listing Data           │                       │            │
    │<────────────────────────┤                       │            │
    │                         │                       │            │
```

### 3. Real-time Bidding Flow

```
User A                    Backend API              Redis         User B
  │                           │                      │             │
  │  Place Bid                │                      │             │
  ├──────────────────────────>│                      │             │
  │                           │  Acquire Lock        │             │
  │                           ├─────────────────────>│             │
  │                           │  Lock Acquired       │             │
  │                           │<─────────────────────┤             │
  │                           │  Validate Bid        │             │
  │                           │  Save to DB          │             │
  │  Bid Accepted             │                      │             │
  │<──────────────────────────┤                      │             │
  │                           │  Release Lock        │             │
  │                           ├─────────────────────>│             │
  │                           │  Broadcast via WS    │             │
  │                           ├──────────────────────┼────────────>│
  │                           │                      │  New Bid!   │
  │                           │                      │             │
```

---

## Security Architecture

### 1. Authentication & Authorization

```
┌─────────────────────────────────────────────┐
│           Security Layers                    │
├─────────────────────────────────────────────┤
│                                             │
│  Layer 1: HTTPS/TLS                         │
│  └─ All communication encrypted             │
│                                             │
│  Layer 2: JWT Authentication                │
│  ├─ Access Token (short-lived)             │
│  └─ Refresh Token (long-lived)             │
│                                             │
│  Layer 3: Authorization Middleware          │
│  ├─ Role-based access control              │
│  └─ Resource ownership validation          │
│                                             │
│  Layer 4: Input Validation                  │
│  ├─ Schema validation                       │
│  └─ Sanitization                            │
│                                             │
│  Layer 5: Rate Limiting                     │
│  ├─ Per-IP limits                           │
│  └─ Per-user limits                         │
│                                             │
│  Layer 6: Security Headers                  │
│  └─ Helmet.js configuration                │
│                                             │
└─────────────────────────────────────────────┘
```

### 2. Data Protection

- **Passwords**: Hashed with bcrypt (10 salt rounds)
- **Tokens**: Signed with HS256 algorithm
- **Sensitive Data**: Encrypted at rest
- **API Keys**: Stored in environment variables
- **File Uploads**: Validated and sanitized

---

## Scalability Considerations

### Horizontal Scaling

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Client    │     │   Client    │     │   Client    │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
                  ┌────────▼────────┐
                  │  Load Balancer  │
                  └────────┬────────┘
                           │
       ┌───────────────────┼───────────────────┐
       │                   │                   │
┌──────▼──────┐     ┌──────▼──────┐     ┌──────▼──────┐
│  API Server │     │  API Server │     │  API Server │
│  Instance 1 │     │  Instance 2 │     │  Instance 3 │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │                   │                   │
       └───────────────────┼───────────────────┘
                           │
              ┌────────────┼────────────┐
              │            │            │
       ┌──────▼──────┐ ┌──▼───┐ ┌─────▼─────┐
       │  PostgreSQL │ │Redis │ │   AWS S3  │
       │  (Primary)  │ │Cluster│ │           │
       └─────────────┘ └──────┘ └───────────┘
```

### Performance Optimization

1. **Database**
   - Indexing on frequently queried fields
   - Connection pooling
   - Query optimization
   - Read replicas for scaling

2. **Caching**
   - Redis for frequently accessed data
   - CDN for static assets
   - API response caching

3. **API**
   - Compression middleware
   - Pagination for large datasets
   - Lazy loading
   - Request batching

---

## Monitoring & Logging

```
┌─────────────────────────────────────────────┐
│            Monitoring Stack                  │
├─────────────────────────────────────────────┤
│                                             │
│  Application Logs                           │
│  ├─ Winston/Morgan (Node.js)               │
│  └─ Centralized logging (ELK Stack)        │
│                                             │
│  Performance Monitoring                     │
│  ├─ Response times                          │
│  ├─ Database query performance             │
│  └─ API endpoint metrics                   │
│                                             │
│  Error Tracking                             │
│  └─ Sentry/Bugsnag integration             │
│                                             │
│  Infrastructure Monitoring                  │
│  ├─ Server health                           │
│  ├─ Database metrics                        │
│  └─ Redis metrics                           │
│                                             │
└─────────────────────────────────────────────┘
```

---

## Deployment Architecture

### Development
- Local PostgreSQL & Redis
- Local API server
- Expo development server

### Staging
- Cloud PostgreSQL (managed)
- Cloud Redis (managed)
- API on cloud platform (Heroku/AWS/DigitalOcean)
- Expo build for testing

### Production
- Production database with backups
- Redis cluster
- Load-balanced API servers
- CDN for static assets
- App Store & Play Store deployment

---

## Technology Decisions

| Aspect | Technology | Rationale |
|--------|-----------|-----------|
| Mobile Framework | React Native + Expo | Cross-platform, fast development, large ecosystem |
| Backend Runtime | Node.js | JavaScript everywhere, async I/O, large ecosystem |
| Web Framework | Express.js | Mature, flexible, middleware-based |
| Database | PostgreSQL | Relational data, geospatial support, ACID compliance |
| Cache | Redis | Fast, versatile, pub/sub support |
| Authentication | JWT | Stateless, scalable, standard |
| ORM | Sequelize | Mature, TypeScript support, migrations |
| Real-time | Socket.IO | Easy WebSocket implementation, fallbacks |
| Storage | AWS S3 | Scalable, reliable, cost-effective |
| Maps | Google Maps | Comprehensive, reliable, good mobile SDK |

---

This architecture is designed to be:
- **Scalable**: Can handle growing user base
- **Maintainable**: Clear separation of concerns
- **Secure**: Multiple security layers
- **Performant**: Optimized for speed
- **Reliable**: Fault-tolerant design

