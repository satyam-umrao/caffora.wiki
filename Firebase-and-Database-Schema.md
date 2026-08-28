# 🗄️ Firebase & Database Schema

Caffora uses **Google Cloud Firestore** (NoSQL Document Database) for real-time synchronization, offline support, and scalable query performance.

---

## 📊 Collections Overview

```
Firestore Root
├── 📁 cafes/              # All café listings & metadata
├── 📁 users/              # User profiles & preferences
├── 📁 bookings/           # Table reservation records
├── 📁 reviews/            # Café reviews and star ratings
├── 📁 favorites/          # User-saved café bookmarks
├── 📁 notifications/      # User push & in-app notifications
└── 📁 support_tickets/    # User support requests
```

---

## 📑 Collection Schemas & Data Models

### 1. `cafes` Collection
Stores details, photos, locations, operating hours, and features of each café.

```typescript
type Cafe = {
  id: string;                      // Document ID
  name: string;                    // e.g. "Blue Tokai Coffee Roasters"
  description: string;             // Detailed description
  location: string;                // Neighborhood, e.g. "Champa Gali, Saket"
  address: string;                 // Full street address
  city: string;                    // e.g. "New Delhi"
  latitude: number;                // 28.5204
  longitude: number;               // 77.2001
  rating: number;                  // e.g. 4.8
  reviewCount: number;             // e.g. 482
  priceRange: string;              // e.g. "₹750 for two" or "₹₹"
  category: string;                // "Specialty Coffee", "Bakery", "Brunch"
  image: string;                   // Main hero image URL
  images: string[];                // Gallery image URLs
  phone: string;                   // Contact phone number (+91...)
  website?: string;                // Optional website URL
  openingHours: {
    monday?: string;               // "7:30 AM - 10:30 PM"
    tuesday?: string;
    wednesday?: string;
    thursday?: string;
    friday?: string;
    saturday?: string;
    sunday?: string;
  };
  amenities: string[];             // ["High-Speed Wi-Fi", "Outdoor Garden", "Power Outlets", "Pet Friendly"]
  atmosphere: string[];            // ["Aesthetic", "Work Friendly", "Cozy & Quiet"]
  featured: boolean;               // true if showcased on home screen
  createdAt?: Timestamp;
};
```

---

### 2. `users` Collection
Stores user account profiles, contact details, and app preferences.

```typescript
type UserProfile = {
  uid: string;                     // Matches Firebase Auth UID
  displayName: string;             // User's full name
  email: string;                   // User's email address
  phoneNumber?: string;            // Contact number
  photoURL?: string;               // Avatar URL (Firestore Storage or external)
  bio?: string;                    // Short user biography
  city?: string;                   // User's default city
  preferences?: {
    notifications: boolean;        // In-app notifications toggle
    bookingReminders: boolean;     // Reservation reminders
    promotions: boolean;           // Marketing & special offers
    locationServices: boolean;     // Geolocation permissions
    hapticFeedback: boolean;       // Device vibration feedback
  };
  createdAt?: Timestamp;
  updatedAt?: Timestamp;
};
```

---

### 3. `bookings` Collection
Stores table reservation records.

```typescript
type Booking = {
  id: string;                      // Document ID
  bookingCode: string;             // Short confirmation code (e.g. "CAF-9482")
  cafeId: string;                  // Referenced cafe document ID
  cafeName: string;                // Redundant for quick display
  cafeImage?: string;              // Thumbnail image URL
  cafeLocation?: string;           // Cafe neighborhood / address
  cafeCity?: string;               // City name
  userId: string;                  // Customer Auth UID
  userName: string;                // Customer name
  userEmail: string;               // Customer email
  userPhone?: string;              // Contact number
  date: string;                    // "YYYY-MM-DD"
  time: string;                    // "07:30 PM"
  guests: number;                  // Party size (1-20)
  seatingPreference?: "Indoor" | "Outdoor" | "Window" | "Quiet Corner" | "No Preference";
  specialRequests?: string;        // Optional customer notes
  status: "confirmed" | "completed" | "cancelled";
  cancellationReason?: string;     // Recorded on cancellation
  cancelledAt?: Timestamp;
  createdAt?: Timestamp;
};
```

---

### 4. `reviews` Collection
Stores user reviews and ratings for individual cafés.

```typescript
type Review = {
  id: string;                      // Document ID
  cafeId: string;                  // Referenced cafe document ID
  userId: string;                  // Reviewer Auth UID
  userName: string;                // Reviewer display name
  userAvatar?: string;             // Reviewer avatar URL
  rating: number;                  // Rating from 1 to 5
  comment: string;                 // User feedback text
  images?: string[];               // Optional attached photo URLs
  createdAt?: Timestamp;
};
```

---

### 5. `favorites` Collection
Stores bookmarked/saved cafés per user.

```typescript
type Favorite = {
  id?: string;
  userId: string;                  // User Auth UID
  cafeId: string;                  // Saved cafe document ID
  createdAt: Timestamp;
};
```

---

### 6. `notifications` Collection
Stores push and in-app notifications.

```typescript
type AppNotification = {
  id: string;
  userId: string;
  title: string;
  message: string;
  type: "booking" | "reminder" | "promo" | "account";
  read: boolean;
  data?: Record<string, any>;
  createdAt: Timestamp;
};
```

---

## 🛡️ Recommended Firestore Security Rules

```javascript
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    
    // Cafés: Publicly readable by anyone, writable only by admins
    match /cafes/{cafeId} {
      allow read: if true;
      allow write: if request.auth != null && request.auth.token.admin == true;
    }
    
    // Users: Users can read and write only their own profile
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }
    
    // Bookings: Users can manage only their own bookings
    match /bookings/{bookingId} {
      allow read, create: if request.auth != null && request.auth.uid == request.resource.data.userId;
      allow update, delete: if request.auth != null && request.auth.uid == resource.data.userId;
    }
    
    // Reviews: Anyone can read; authenticated users can write reviews
    match /reviews/{reviewId} {
      allow read: if true;
      allow create: if request.auth != null && request.auth.uid == request.resource.data.userId;
      allow update, delete: if request.auth != null && request.auth.uid == resource.data.userId;
    }
    
    // Favorites: Users can manage only their own favorites
    match /favorites/{favoriteId} {
      allow read, write: if request.auth != null && request.auth.uid == resource.data.userId;
    }
    
    // Notifications: Users can read and update their own notifications
    match /notifications/{notificationId} {
      allow read, update: if request.auth != null && request.auth.uid == resource.data.userId;
    }
  }
}
```
