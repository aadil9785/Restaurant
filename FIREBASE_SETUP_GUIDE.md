# Firebase Setup Guide for SnackDelight

## Step 1: Create Firebase Project
1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Click "Create a project" or "Add project"
3. Enter project name: `snackdelight` (or your preferred name)
4. Enable Google Analytics (optional)
5. Click "Create project"

## Step 2: Enable Realtime Database
1. In your Firebase project, go to "Realtime Database" in the left sidebar
2. Click "Create database"
3. Choose a location close to your users (e.g., asia-south1 for India)
4. Start in test mode (allows read/write access for development)
5. Click "Done"

## Step 3: Get Firebase Configuration
1. Go to Project Settings (gear icon next to "Project Overview")
2. Scroll down to "Your apps" section
3. Click the web icon (`</>`) to add a web app
4. Register your app with a name (e.g., "SnackDelight Web")
5. Copy the configuration object

## Step 4: Update Firebase Configuration
Replace the placeholder values in `firebase-config.js` with your actual Firebase configuration:

```javascript
// Firebase configuration - UPDATE THESE VALUES
const firebaseConfig = {
    apiKey: "your-actual-api-key-here",
    authDomain: "your-project-id.firebaseapp.com",
    databaseURL: "https://your-project-id-default-rtdb.firebaseio.com",
    projectId: "your-actual-project-id",
    storageBucket: "your-project-id.appspot.com",
    messagingSenderId: "your-actual-sender-id",
    appId: "your-actual-app-id"
};

// Initialize Firebase
firebase.initializeApp(firebaseConfig);
const database = firebase.database();
```

## Step 5: Test the Setup
1. Open `index.html` in your browser
2. Click any "Order Now" button
3. Fill out the order form on `signup.html`
4. Submit the form - it should save to Firebase
5. Open `admin.html` to view all orders

## Step 6: Security Rules (Production)
For production use, update your Firebase security rules:

```javascript
{
  "rules": {
    "orders": {
      ".read": "auth != null",  // Only authenticated users can read
      ".write": true           // Anyone can write (for demo)
    }
  }
}
```

## Troubleshooting
- **CORS errors**: Make sure your Firebase domain is allowed
- **Permission errors**: Check your database security rules
- **Connection errors**: Verify your Firebase configuration values

## Important Notes
- The current setup uses test mode which allows public read/write
- For production, implement proper authentication and security rules
- Regularly backup your Firebase data
- Monitor usage in the Firebase console

## Firebase Console Features
- **Analytics**: Track user interactions
- **Authentication**: Add user login (optional)
- **Storage**: Add image uploads for menu items
- **Hosting**: Deploy your website with Firebase Hosting
