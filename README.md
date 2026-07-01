# Customer App - Food Ordering & Restaurant Discovery Platform

A comprehensive, full-featured mobile and web application for seamless food ordering and restaurant discovery. Customer App empowers users to browse restaurants, explore menus, place orders, track deliveries, and share reviews across iOS, Android, and Web platforms with an intuitive and feature-rich interface.

---

## Table of Contents

- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation & Setup](#installation--setup)
- [Running the App](#running-the-app)
- [Configuration](#configuration)
- [Scripts](#scripts)
- [Database Structure](#database-structure)
- [Services Overview](#services-overview)
- [Contexts & State Management](#contexts--state-management)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Customer App is a comprehensive food ordering platform that bridges the gap between customers and restaurants. The platform provides:

- **For Customers**: Easy restaurant discovery, menu browsing, order placement, real-time delivery tracking, and review sharing
- **Multi-Platform**: Native support for iOS, Android, and Web platforms through a unified codebase
- **Real-Time Features**: Live order status updates, restaurant availability, and friend activity tracking
- **Social Integration**: Friend connections, treat rooms for group ordering, and shared dining experiences

The app leverages Firebase for backend services, including authentication, real-time database operations, cloud storage, and notifications.

---

## Tech Stack

### Frontend Framework
- **React Native** (v0.81.5) - Cross-platform mobile development with native performance
- **Expo** (v54.0.30) - React Native framework and development environment
- **Expo Router** (v6.0.21) - File-based routing for React Native applications
- **React** (19.1.0) - Component-based UI library

### Language & Type Safety
- **TypeScript** (~5.9.2) - Static type checking for JavaScript
- **TSBuild** - TypeScript build information for optimization

### Navigation & UI Components
- **React Navigation** (7.1.8) - Routing and navigation management
- **React Native Screens** (~4.16.0) - Native navigation components
- **React Native Gesture Handler** (~2.28.0) - Advanced gesture recognition
- **React Native Safe Area Context** (~5.6.0) - Safe area management for notched devices
- **React Native Reanimated** (~4.1.1) - Powerful animation library for smooth transitions
- **Expo Vector Icons** (15.0.3) - Scalable vector icons library

### Backend & Data
- **Firebase** (^12.7.0) - Comprehensive backend services:
  - Firebase Authentication (email/password and OAuth)
  - Firestore - Real-time NoSQL database with offline support
  - Firebase Storage - Image and file management
  - Cloud Messaging - Push notifications

### Payment Integration
- **React Native Razorpay** (2.3.1) - Payment gateway integration for orders

### Storage & State Management
- **AsyncStorage** (2.2.0) - Persistent local device storage for auth tokens and preferences
- **React Context API** - Global state management for authentication, cart, theme, and filters

### Native Modules & Utilities
- **Expo Haptics** (~15.0.8) - Haptic feedback for user interactions
- **Expo Font** (~14.0.10) - Custom font loading and management
- **Expo Constants** (~18.0.12) - App-level constants and configuration
- **Expo Linking** (~8.0.11) - Deep linking support
- **Expo Linear Gradient** (15.0.8) - Gradient backgrounds and UI elements
- **Expo Splash Screen** (~31.0.13) - Splash screen management
- **Expo Status Bar** (~3.0.9) - Status bar styling
- **Expo Web Browser** (~15.0.10) - Web browser opening functionality

### Fonts
- **@expo-google-fonts/inter** (^0.4.2) - Inter font family from Google Fonts

---

## Features Implemented

### Authentication & Account Management
- **User Registration** - Create new customer accounts with email and password validation
- **Email/Password Login** - Secure authentication with Firebase Authentication
- **Session Management** - Auto-login on app launch, persistent session handling
- **Profile Management** - View and edit user profile, name, email, and preferences
- **Logout Functionality** - Secure session termination

### Restaurant Discovery & Browsing
- **Restaurant Search** - Find restaurants by name, cuisine, or location
- **Restaurant Listing** - Browse all available restaurants with status indicators
- **Restaurant Details** - View detailed restaurant information including hours, description, and cuisine types
- **Busyness Indicator** - Real-time restaurant crowding status
- **Operating Hours** - Display restaurant open/close times and schedule management
- **Hero Image Display** - Showcase restaurant featured image

### Menu Management
- **Menu Browsing** - Explore restaurant menus with detailed item information
- **Category Filtering** - Organize and filter menu items by categories
- **Vegetarian Filter** - Quick filter to show only vegetarian menu items
- **Item Details** - View comprehensive item information including price, description, and images
- **Menu Item Rating** - Rate individual menu items based on previous orders
- **Smart Suggestions** - AI-powered menu recommendations based on preferences

### Shopping Cart
- **Add to Cart** - Add menu items with quantity selection
- **Cart Persistence** - Save cart state across app sessions
- **Cart Management** - Update quantities, remove items, and clear cart
- **Cart Summary** - View total price and item count
- **Cart Display** - Floating cart bar for quick access

### Order Management
- **Order Placement** - Seamless checkout process with order confirmation
- **Multiple Payment Methods** - Razorpay integration for secure payments
- **Order History** - View all past orders with details
- **Order Tracking** - Real-time order status updates (pending, confirmed, preparing, ready, completed)
- **Order Details** - Complete order information including items, total, and delivery address
- **Delivery Address Management** - Save and select delivery addresses
- **Order Cancellation** - Cancel orders within allowed timeframe
- **Payment Failure Handling** - Graceful error handling and retry options

### Reviews & Ratings
- **Write Reviews** - Submit detailed reviews for completed orders
- **Star Rating** - Rate restaurants on a 5-star scale
- **Review Browsing** - View customer reviews for restaurants
- **Item Rating** - Rate specific menu items from past orders
- **Review History** - Track all submitted reviews

### Social Features
- **Friend Connections** - Add and manage friends within the app
- **Friend Activity Tracking** - See what friends have ordered
- **Treat Rooms** - Create shared dining experiences for group ordering
- **Invite Friends** - Send invitations to friends for treat rooms
- **Shared Orders** - Collaborative ordering with friends

### Budget & Spending Management
- **Budget Tracker** - Monitor spending against set budget limits
- **Spending Insights** - View spending analytics by restaurant, category, or time period
- **Monthly Reports** - Track monthly spending and trends
- **Budget Alerts** - Receive notifications when approaching budget limit

### Advanced Features
- **Scheduling** - Schedule orders for future delivery times
- **Money Owed** - Track shared expenses among friends
- **Notifications** - Push notifications for order updates and promotions
- **Dark/Light Theme** - Automatic theme switching based on device settings
- **Multi-Platform Support** - Consistent experience on iOS, Android, and Web
- **Responsive Design** - Optimized layouts for all device sizes
- **Offline Support** - Limited functionality with offline data caching

---

## Project Structure

```
customerapp-main/
├── app/                                 # Main application screens and routes (Expo Router)
│   ├── (tabs)/                         # Tab-based navigation screens
│   │   ├── _layout.tsx                # Tab navigation layout
│   │   ├── index.tsx                  # Home/feed screen
│   │   ├── orders.tsx                 # Orders history tab
│   │   └── profile.tsx                # User profile tab
│   ├── index.tsx                       # App entry point (welcome/splash)
│   ├── login.tsx                       # Login screen
│   ├── signup.tsx                      # User registration screen
│   ├── cart.tsx                        # Shopping cart screen
│   ├── checkout.tsx                    # Order checkout and payment
│   ├── payment-failed.tsx              # Payment failure handling
│   ├── review-orders.tsx               # Reviews pending list
│   ├── review/[orderId].tsx            # Individual order review screen
│   ├── order/[id].tsx                  # Order details screen
│   ├── restaurant/[id].tsx             # Restaurant details and menu
│   ├── restaurant-orders/[id].tsx      # Restaurant-specific orders
│   ├── restaurant-reviews/[id].tsx     # Restaurant reviews listing
│   ├── treat-room/create.tsx           # Create treat room screen
│   ├── treat-room/[id].tsx             # Treat room details screen
│   ├── edit-profile.tsx                # Edit user profile
│   ├── friends.tsx                     # Friends management
│   ├── money-owed.tsx                  # Split bills and money tracking
│   ├── insights.tsx                    # Spending analytics
│   ├── welcome.tsx                     # Welcome/onboarding screen
│   ├── your-reviews.tsx                # User's submitted reviews
│   ├── modal.tsx                       # Modal presentation controller
│   └── _layout.tsx                     # Root layout and navigation setup
│
├── components/                          # Reusable React components
│   ├── menu/                           # Menu-related components
│   │   ├── MenuItemCard.tsx            # Menu item display card
│   │   ├── CategoryTabs.tsx            # Category filtering tabs
│   │   ├── VegToggle.tsx               # Vegetarian filter toggle
│   │   ├── ClosedBanner.tsx            # Restaurant closed indicator
│   │   ├── FriendBoughtBadge.tsx       # Friend activity badge
│   │   ├── SuggestedComboCard.tsx      # Suggested item combinations
│   │   └── index.ts                    # Barrel export
│   │
│   ├── cart/                           # Shopping cart components
│   │   ├── CartBar.tsx                 # Floating cart summary bar
│   │   └── index.ts                    # Barrel export
│   │
│   ├── budget/                         # Budget tracking components
│   │   ├── BudgetTracker.tsx           # Budget visualization and tracking
│   │   └── index.ts                    # Barrel export
│   │
│   ├── restaurant/                     # Restaurant components
│   │   ├── BusynessIndicator.tsx       # Restaurant crowding indicator
│   │   └── index.ts                    # Barrel export
│   │
│   ├── treat/                          # Treat room components
│   │   ├── TreatBanner.tsx             # Treat mode promotion banner
│   │   ├── TreatInviteCard.tsx         # Treat room invitation card
│   │   └── index.ts                    # Barrel export
│   │
│   ├── scheduling/                     # Order scheduling components
│   │   ├── ScheduleToggle.tsx          # Schedule/ASAP toggle
│   │   └── index.ts                    # Barrel export
│   │
│   ├── ui/                             # Generic UI primitives
│   │   ├── Button.tsx                  # Reusable button component
│   │   ├── Input.tsx                   # Text input field component
│   │   ├── Skeleton.tsx                # Loading skeleton component
│   │   ├── Header.tsx                  # Header component
│   │   ├── collapsible.tsx             # Collapsible section component
│   │   ├── icon-symbol.tsx             # Platform-specific icons
│   │   ├── icon-symbol.ios.tsx         # iOS-specific icon handling
│   │   └── index.ts                    # Barrel export
│   │
│   ├── ReviewCard.tsx                  # Review display card
│   ├── StarRating.tsx                  # Star rating component
│   ├── themed-text.tsx                 # Themed text with dark mode support
│   ├── themed-view.tsx                 # Themed view with dark mode support
│   ├── parallax-scroll-view.tsx         # Parallax scrolling view
│   ├── haptic-tab.tsx                  # Tab button with haptic feedback
│   ├── hello-wave.tsx                  # Greeting animation component
│   └── external-link.tsx               # External link opener component
│
├── services/                            # Business logic and API integration
│   ├── firebase.js                     # Firebase initialization and configuration
│   ├── firestore.js                    # Firestore database operations and queries
│   ├── orders.ts                       # Order management business logic
│   ├── reviews.ts                      # Review submission and retrieval
│   ├── friends.ts                      # Friend connection management
│   ├── friendsOrders.ts                # Friends' order history and activity
│   ├── treatMode.ts                    # Treat room and group ordering logic
│   ├── budget.ts                       # Budget tracking and calculations
│   ├── itemRatings.ts                  # Menu item rating system
│   ├── scheduling.ts                   # Order scheduling functionality
│   ├── busyness.ts                     # Restaurant busyness calculations
│   ├── notifications.ts                # Push notification management
│   ├── suggestions.ts                  # AI-powered menu recommendations
│   └── razorpay.ts                     # Razorpay payment gateway integration
│
├── contexts/                            # React Context for state management
│   ├── AuthContext.tsx                 # Authentication state and provider
│   ├── CartContext.tsx                 # Shopping cart state management
│   ├── ThemeContext.tsx                # Theme (dark/light) state
│   └── VegFilterContext.tsx            # Vegetarian filter state
│
├── hooks/                               # Custom React hooks
│   ├── useColors.ts                    # Hook for theme colors
│   ├── use-theme-color.ts              # Hook for specific theme colors
│   ├── use-color-scheme.ts             # Hook for color scheme detection
│   └── use-color-scheme.web.ts         # Web-specific color scheme hook
│
├── constants/                           # App-wide constants and configuration
│   ├── colors.ts                       # Color palette definitions
│   ├── theme.ts                        # Theme configuration
│   └── typography.ts                   # Typography and font settings
│
├── utils/                               # Utility functions
│   └── restaurant.ts                   # Restaurant helper functions
│
├── tests/                               # Firebase and integration tests
│   ├── test-auth-system.js             # Authentication flow tests
│   ├── test-orders.js                  # Order system tests
│   ├── test-customer-collection.js     # Customer data validation
│   ├── seed-database.js                # Database seeding for development
│   ├── check-all-collections.js        # Collection structure validation
│   ├── verify-fallback.js              # Fallback mechanism tests
│   └── [other test files]              # Additional test utilities
│
├── assets/                              # Static assets
│   └── images/                         # Image files
│       ├── icon.png                    # App icon
│       ├── splash-icon.png             # Splash screen image
│       ├── favicon.png                 # Web favicon
│       ├── android-icon-*.png          # Android adaptive icons
│       ├── react-logo*.png             # Demo images
│       └── partial-react-logo.png      # Additional assets
│
├── scripts/                             # Utility scripts
│   └── reset-project.js                # Reset project to clean state
│
├── app.json                             # Expo configuration file
├── package.json                         # Project dependencies and scripts
├── tsconfig.json                        # TypeScript configuration
├── eslint.config.js                    # ESLint rules and configuration
├── eas.json                             # EAS Build configuration
├── .gitignore                           # Git ignore rules
└── README.md                            # This file
```

---

## Prerequisites

Before you begin, ensure you have the following installed:

### Required
- **Node.js** (v18 or higher) - [Download](https://nodejs.org/)
- **npm** or **yarn** - Comes with Node.js installation
- **Git** - Version control system
- **Expo CLI** - Install globally with `npm install -g expo-cli`

### For iOS Development (macOS only)
- **Xcode** - Apple's development environment [Download](https://developer.apple.com/xcode/)
- **CocoaPods** - Dependency manager: `sudo gem install cocoapods`
- **iOS Deployment Target** - Minimum iOS 13.0 or higher

### For Android Development
- **Android Studio** - [Download](https://developer.android.com/studio)
- **Android SDK** - Configure through Android Studio SDK Manager
- **Java Development Kit (JDK)** - Version 11 or higher
- **Android Emulator** - Configure through Android Studio or use physical device

### Firebase Setup
- **Firebase Account** - Create at [firebase.google.com](https://firebase.google.com)
- **Firebase Project** - Create a new project for the app
- **Firebase Credentials** - Service account key for backend operations (optional)

---

## Installation & Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/customerapp-main.git
cd customerapp-main
```

### Step 2: Install Dependencies

```bash
npm install
```

Or with yarn:

```bash
yarn install
```

### Step 3: Firebase Configuration

1. Create a Firebase project at [firebase.google.com](https://firebase.google.com)

2. Enable the following Firebase services:
   - **Authentication** - Enable Email/Password provider
   - **Firestore Database** - Create a new database
   - **Storage** - Set up Firebase Storage for images
   - **Cloud Messaging** - Enable for push notifications

3. Get your Firebase configuration:
   - Go to Project Settings in Firebase Console
   - Click on "Your apps" and select your app
   - Copy the Firebase config object

4. Update `services/firebase.js` with your Firebase credentials:

```javascript
const firebaseConfig = {
  apiKey: "YOUR_API_KEY",
  authDomain: "YOUR_AUTH_DOMAIN",
  projectId: "YOUR_PROJECT_ID",
  storageBucket: "YOUR_STORAGE_BUCKET",
  messagingSenderId: "YOUR_MESSAGING_SENDER_ID",
  appId: "YOUR_APP_ID"
};
```

### Step 4: Environment Variables (Optional)

Create a `.env.local` file in the root directory if needed:

```env
EXPO_PUBLIC_FIREBASE_API_KEY=your_api_key
EXPO_PUBLIC_FIREBASE_AUTH_DOMAIN=your_auth_domain
EXPO_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
EXPO_PUBLIC_FIREBASE_STORAGE_BUCKET=your_storage_bucket
```

### Step 5: Start Development

```bash
npm start
```

This opens the Expo CLI menu with available options.

---

## Running the App

### Start the Development Server

```bash
npm start
```

Displays a menu with different platform options.

### Running on Different Platforms

#### iOS (macOS only)

```bash
npm run ios
```

- Starts the app in the iOS Simulator
- Requires Xcode installed
- Automatically opens the simulator

#### Android

```bash
npm run android
```

- Starts the app in the Android Emulator
- Ensure an emulator is running or connect a physical device via USB
- Requires Android Studio and SDK properly configured

#### Web

```bash
npm run web
```

- Starts the app in your default web browser
- Accessible at `http://localhost:8081`
- Hot reload enabled for instant development feedback

### Using Expo Go (Easiest for Quick Testing)

1. Install the **Expo Go** app on your physical device
   - [Download on App Store](https://apps.apple.com/app/expo-go/id1223791883)
   - [Download on Google Play](https://play.google.com/store/apps/details?id=host.exp.exponent)

2. Run the development server:

   ```bash
   npm start
   ```

3. Scan the QR code displayed in terminal using Expo Go

4. The app loads on your device with hot reload enabled

### Building for Production

Build for iOS:

```bash
eas build --platform ios
```

Build for Android:

```bash
eas build --platform android
```

Build for Web:

```bash
npm run web -- --build
```

---

## Configuration

### Firestore Database Rules

Set up the following Firestore security rules to protect your data:

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Users collection
    match /users/{userId} {
      allow read: if request.auth.uid == userId;
      allow create: if request.auth.uid == userId;
      allow update: if request.auth.uid == userId;
      allow delete: if request.auth.uid == userId;
    }
    
    // Restaurants collection
    match /restaurants/{restaurantId} {
      allow read: if true;
      allow create: if request.auth != null;
      allow update: if request.auth != null;
    }
    
    // Orders collection
    match /orders/{orderId} {
      allow read: if request.auth.uid == resource.data.customerId;
      allow create: if request.auth != null;
      allow update: if request.auth.uid == resource.data.customerId;
    }
    
    // Reviews collection
    match /reviews/{reviewId} {
      allow read: if true;
      allow create: if request.auth != null;
      allow update: if request.auth.uid == resource.data.userId;
    }
    
    // Menu items
    match /menuItems/{itemId} {
      allow read: if true;
      allow write: if request.auth != null;
    }
  }
}
```

### App Configuration (app.json)

Key configuration options in `app.json`:

- **name**: Display name shown to users
- **slug**: Unique identifier for the app
- **version**: Current app version
- **icon**: App icon file path
- **scheme**: Deep linking scheme
- **plugins**: Expo plugins for native modules
- **experiments**: Experimental features (typed routes, React compiler)

---

## Scripts

The following npm scripts are available:

```bash
# Start development server with menu
npm start

# Run on iOS Simulator (macOS only)
npm run ios

# Run on Android Emulator
npm run android

# Run on Web Browser
npm run web

# Run ESLint to check code quality
npm run lint

# Reset project to clean state
npm run reset-project
```

---

## Database Structure

### Firestore Collections

#### `users` Collection

```javascript
{
  id: string,                    // Firebase UID
  username: string,              // Unique username
  email: string,                 // User email
  displayName: string,           // Full name
  avatar: string,                // Profile image URL
  preferences: {
    vegetarianOnly: boolean,     // Vegetarian filter preference
    theme: "light" | "dark",     // Theme preference
    currency: string             // Currency preference
  },
  budget: {
    monthly: number,             // Monthly budget limit
    spent: number,               // Current month spending
    currency: string             // Budget currency
  },
  createdAt: timestamp,          // Account creation time
  updatedAt: timestamp           // Last update time
}
```

#### `restaurants` Collection

```javascript
{
  id: string,                    // Restaurant identifier
  name: string,                  // Restaurant name
  description: string,           // Restaurant description
  address: string,               // Physical address
  phone: string,                 // Contact number
  cuisines: string[],            // Types of cuisine offered
  heroImage: string,             // Featured image URL
  rating: number,                // Average rating (0-5)
  reviewCount: number,           // Total reviews
  operatingHours: {
    monday: { open: string, close: string, isOpen: boolean },
    tuesday: { open: string, close: string, isOpen: boolean },
    // ... other days of week
  },
  busyness: number,              // Current busyness (0-100)
  coordinates: {
    latitude: number,
    longitude: number
  },
  createdAt: timestamp,
  updatedAt: timestamp
}
```

#### `orders` Collection

```javascript
{
  id: string,                    // Order identifier
  customerId: string,            // Firebase UID of customer
  restaurantId: string,          // Associated restaurant
  items: [
    {
      menuItemId: string,
      name: string,
      price: number,
      quantity: number,
      specialInstructions: string
    }
  ],
  totalAmount: number,           // Total order price
  tax: number,                   // Tax amount
  deliveryFee: number,           // Delivery charge
  status: string,                // "pending" | "confirmed" | "preparing" | "ready" | "completed"
  deliveryAddress: string,       // Full delivery address
  paymentMethod: string,         // Payment method used
  scheduledTime: timestamp,      // Scheduled delivery time (optional)
  notes: string,                 // Special instructions
  createdAt: timestamp,
  updatedAt: timestamp,
  deliveredAt: timestamp         // When order was delivered
}
```

#### `reviews` Collection

```javascript
{
  id: string,                    // Review identifier
  restaurantId: string,          // Associated restaurant
  orderId: string,               // Associated order
  customerId: string,            // Author's Firebase UID
  customerName: string,          // Author's display name
  rating: number,                // Rating (1-5 stars)
  comment: string,               // Review text
  itemRatings: {
    [menuItemId]: number         // Individual item ratings
  },
  createdAt: timestamp,
  updatedAt: timestamp
}
```

#### `menuItems` Collection

```javascript
{
  id: string,                    // Menu item identifier
  restaurantId: string,          // Associated restaurant
  name: string,                  // Item name
  description: string,           // Item description
  price: number,                 // Item price
  category: string,              // Category (appetizers, mains, etc)
  image: string,                 // Item image URL
  isVegetarian: boolean,         // Vegetarian indicator
  isVegan: boolean,              // Vegan indicator
  isSpicy: boolean,              // Spicy indicator
  allergens: string[],           // Allergy information
  rating: number,                // Average item rating
  reviewCount: number,           // Number of ratings
  available: boolean,            // Availability status
  createdAt: timestamp,
  updatedAt: timestamp
}
```

#### `treats` Collection (Treat Rooms)

```javascript
{
  id: string,                    // Treat room identifier
  name: string,                  // Treat room name
  creatorId: string,             // Creator's Firebase UID
  members: string[],             // Array of member Firebase UIDs
  restaurantId: string,          // Associated restaurant
  totalBudget: number,           // Group budget
  individualBudgets: {
    [userId]: number             // Individual member budgets
  },
  status: string,                // "active" | "completed"
  createdAt: timestamp,
  expiresAt: timestamp           // When treat room expires
}
```

---

## Services Overview

### Authentication Service (`services/firebase.js`)
Handles user authentication, sign up, login, and session management with Firebase Authentication.

### Firestore Service (`services/firestore.js`)
Direct Firestore database operations including CRUD operations for all collections.

### Orders Service (`services/orders.ts`)
Manages order lifecycle including creation, status updates, and retrieval of order history.

### Reviews Service (`services/reviews.ts`)
Handles review submission, retrieval, and rating system for restaurants and menu items.

### Friends Service (`services/friends.ts`)
Manages friend connections, friend lists, and social features.

### Treat Mode Service (`services/treatMode.ts`)
Manages treat rooms, group ordering, and shared expense tracking.

### Budget Service (`services/budget.ts`)
Tracks spending, calculates budget utilization, and provides spending analytics.

### Notifications Service (`services/notifications.ts`)
Manages push notifications for order updates and promotions.

### Item Ratings Service (`services/itemRatings.ts`)
Handles menu item rating system separate from restaurant reviews.

### Scheduling Service (`services/scheduling.ts`)
Manages scheduled orders and delivery time slots.

### Busyness Service (`services/busyness.ts`)
Calculates and updates restaurant busyness status based on real-time data.

### Razorpay Service (`services/razorpay.ts`)
Integrates Razorpay payment gateway for order checkout and payments.

---

## Contexts & State Management

### AuthContext
Manages user authentication state, current user data, and auth-related functions like login/logout.

```typescript
{
  user: User | null,
  loading: boolean,
  login: (email, password) => Promise<void>,
  signup: (email, password) => Promise<void>,
  logout: () => Promise<void>
}
```

### CartContext
Manages shopping cart state including items, quantities, and totals.

```typescript
{
  items: CartItem[],
  total: number,
  addItem: (item, quantity) => void,
  removeItem: (itemId) => void,
  updateQuantity: (itemId, quantity) => void,
  clearCart: () => void
}
```

### ThemeContext
Manages app theme (dark/light mode) based on user preference or system settings.

```typescript
{
  theme: "light" | "dark",
  colors: ThemeColors,
  toggleTheme: () => void
}
```

### VegFilterContext
Manages vegetarian filter state for menu browsing.

```typescript
{
  isVegOnly: boolean,
  toggleVegFilter: () => void
}
```

---

## Development Workflow

### Adding New Features

1. Create screens in the `app/` directory following file-based routing
2. Create reusable components in `components/` organized by feature
3. Add business logic in `services/`
4. Use React Context for state management
5. Add TypeScript types for type safety
6. Update Firestore rules if needed

### Code Organization Best Practices

- **Screens**: Full-page components in `app/` directory using file-based routing
- **Components**: Reusable UI components in `components/` organized by feature
- **Services**: API calls and business logic in `services/`
- **Contexts**: Global state management in `contexts/`
- **Constants**: App-wide constants in `constants/`
- **Hooks**: Custom React hooks in `hooks/`

### TypeScript Usage

```typescript
// Good: Explicitly typed function
const fetchRestaurant = async (id: string): Promise<Restaurant | null> => {
  // Implementation
};

// Avoid: Implicit any type
const fetchData = async (id) => {
  // Implementation
};
```

### Code Style

- Use meaningful variable and function names
- Add comments for complex logic
- Follow existing code conventions
- Use TypeScript for type safety
- Keep components focused and modular

---

## Troubleshooting

### Common Issues

**Issue: "Cannot find module" errors**

```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

**Issue: Expo Go app not connecting**

- Ensure your device is on the same network as your computer
- Check that the development server is running
- Restart Expo CLI with `npm start`
- Verify QR code is properly scanned

**Issue: Firebase authentication fails**

- Verify Firebase config in `services/firebase.js`
- Check Firestore rules allow proper access
- Enable Email/Password provider in Firebase Console
- Verify Firebase project ID and API key

**Issue: Android build fails**

- Ensure Android SDK is properly installed
- Run `expo prebuild --clean` to rebuild native modules
- Check Java version: `java -version` (should be 11+)
- Clear gradle cache: `rm -rf ~/.gradle`

**Issue: iOS build fails (macOS)**

- Run `pod install` in ios directory
- Clear Xcode build cache: `cmd + shift + K`
- Ensure Xcode Command Line Tools installed: `xcode-select --install`

**Issue: Payment integration not working**

- Verify Razorpay credentials are correct
- Check Razorpay test/production mode setting
- Ensure payment service is properly initialized

---

## Security Considerations

1. **Never commit credentials** - Keep Firebase keys in environment variables
2. **Firestore Rules** - Always set proper security rules in Firestore Console
3. **Authentication** - Use Firebase Authentication for user verification
4. **Storage Access** - Restrict Firebase Storage access by user ownership
5. **Environment Variables** - Use `.env.local` for sensitive data
6. **HTTPS Only** - All API communication uses HTTPS
7. **Data Encryption** - Sensitive data should be encrypted in transit

---

## Useful Resources

- [Expo Documentation](https://docs.expo.dev/) - Complete Expo development guide
- [React Native Docs](https://reactnative.dev/) - React Native reference and guides
- [Firebase Documentation](https://firebase.google.com/docs) - Firebase services documentation
- [TypeScript Handbook](https://www.typescriptlang.org/docs/) - TypeScript language reference
- [Expo Router Guide](https://docs.expo.dev/routing/introduction/) - File-based routing documentation
- [React Navigation Docs](https://reactnavigation.org/) - Navigation framework documentation

---

## Contributing

Contributions are welcome and appreciated! To contribute to Customer App:

### How to Contribute

1. **Fork the repository** on GitHub

2. **Create a feature branch** for your changes

   ```bash
   git checkout -b feature/amazing-feature
   ```

3. **Make your changes** following the code style and best practices

   ```bash
   # Make improvements to code
   # Add tests if applicable
   # Update documentation
   ```

4. **Commit your changes** with clear, descriptive messages

   ```bash
   git commit -m "Add amazing feature: description of what was added"
   ```

5. **Push to your fork**

   ```bash
   git push origin feature/amazing-feature
   ```

6. **Open a Pull Request** on the main repository

   - Provide a clear title describing the changes
   - Include description of what was changed and why
   - Link any related issues
   - Add screenshots for UI changes if applicable

### Development Guidelines

- **Code Style**: Follow existing code patterns and conventions
- **TypeScript**: Ensure proper typing for all functions and components
- **Testing**: Test changes on multiple platforms (iOS, Android, Web)
- **Performance**: Optimize for performance, especially on mobile devices
- **Accessibility**: Ensure UI is accessible to all users
- **Documentation**: Update README and comments for new features
- **Commits**: Use meaningful commit messages following conventional commits

### Before Submitting

- Run linting: `npm run lint`
- Test on multiple platforms
- Verify no console errors or warnings
- Update relevant documentation
- Add tests for new functionality

---

## License

This project is licensed under the MIT License. See the LICENSE file for complete details.

**MIT License**

Copyright (c) 2026 Customer App Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

---

For questions, suggestions, or support, please open an issue on the GitHub repository or contact the development team.

Happy coding!
