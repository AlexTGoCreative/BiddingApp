# Bidding App Mobile

React Native mobile application for the rental bidding platform built with Expo.

## Features

- ✅ User authentication (Login & Register)
- ✅ JWT token management with auto-refresh
- ✅ Secure token storage with AsyncStorage
- ✅ Bottom tab navigation
- ✅ User profile management
- 🚧 Listing browsing (coming soon)
- 🚧 Map view with geolocation (coming soon)
- 🚧 Camera integration for property photos (coming soon)
- 🚧 Real-time bidding (coming soon)

## Prerequisites

- Node.js (v16 or higher)
- npm or yarn
- Expo CLI (`npm install -g expo-cli`)
- iOS Simulator (Mac only) or Android Studio for emulator
- Expo Go app on your physical device (optional)

## Installation

1. Navigate to the mobile directory:
```bash
cd mobile
```

2. Install dependencies:
```bash
npm install
```

3. Update the API URL in `src/config/api.js`:
   - For local development, use your computer's IP address instead of `localhost`
   - Example: `http://192.168.1.100:3000/api`

## Running the App

### Start the Expo development server:
```bash
npm start
```

This will open the Expo Dev Tools in your browser.

### Run on iOS Simulator (Mac only):
```bash
npm run ios
```

### Run on Android Emulator:
```bash
npm run android
```

### Run on Physical Device:
1. Install the Expo Go app from App Store or Play Store
2. Scan the QR code from the Expo Dev Tools
3. Make sure your phone and computer are on the same network

## Project Structure

```
mobile/
├── src/
│   ├── config/
│   │   └── api.js              # Axios configuration & interceptors
│   ├── context/
│   │   └── AuthContext.js      # Authentication context & state
│   ├── navigation/
│   │   └── AppNavigator.js     # Navigation configuration
│   ├── screens/
│   │   ├── auth/
│   │   │   ├── LoginScreen.js
│   │   │   └── RegisterScreen.js
│   │   └── main/
│   │       ├── HomeScreen.js
│   │       ├── MapScreen.js
│   │       ├── PostListingScreen.js
│   │       └── ProfileScreen.js
├── App.js                       # Root component
├── app.json                     # Expo configuration
├── babel.config.js
├── package.json
└── README.md
```

## Key Features Implemented

### Authentication
- User registration with validation
- User login with email and password
- JWT token management (access & refresh tokens)
- Automatic token refresh on expiry
- Secure logout

### Navigation
- Stack navigation for auth flow
- Bottom tab navigation for main app
- Conditional rendering based on auth state

### User Interface
- Modern, clean design
- Form validation with error messages
- Loading states
- Alert dialogs
- Responsive layouts

## API Integration

The app connects to the backend API with the following endpoints:

- `POST /api/auth/register` - User registration
- `POST /api/auth/login` - User login
- `POST /api/auth/refresh` - Refresh access token
- `POST /api/auth/logout` - User logout
- `GET /api/auth/me` - Get current user

## Environment Configuration

For development:
- Backend API runs on `http://localhost:3000`
- Mobile app should use your computer's local IP (e.g., `http://192.168.1.100:3000`)

For production:
- Update `API_BASE_URL` in `src/config/api.js` with your production API URL

## Permissions

The app will request the following permissions (when features are implemented):

- **Camera**: To take photos of rental properties
- **Photo Library**: To select existing photos
- **Location**: To show nearby listings on the map

## Next Steps

- [ ] Implement listing browsing and search
- [ ] Add map view with react-native-maps
- [ ] Integrate camera for property photos
- [ ] Implement bidding functionality
- [ ] Add real-time updates with WebSocket
- [ ] Implement push notifications
- [ ] Add messaging between users
- [ ] Implement filters and search

## Troubleshooting

### Cannot connect to backend
- Make sure the backend server is running
- Use your computer's IP address instead of `localhost` in `api.js`
- Check that your phone and computer are on the same network
- Disable any firewall that might block the connection

### Expo Go app not connecting
- Make sure both devices are on the same WiFi network
- Try restarting the Expo development server
- Clear the Expo cache: `expo start -c`

## Testing Credentials

After registering, you can use your credentials to test the app. The backend validates:
- Email format
- Password strength (min 6 chars, uppercase, lowercase, number)
- Required fields

