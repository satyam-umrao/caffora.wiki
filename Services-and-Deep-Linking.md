# 🔗 Services & Deep Linking

This page details the application service layer, covering Firebase data access modules and native deep linking handlers.

---

## 🌐 Deep Linking Services (`src/services/deepLinks/`)

Caffora integrates directly with native operating system applications (Google Maps, Apple Maps, Phone Dialer, WhatsApp, and in-app browser).

### 1. Maps & Turn-by-Turn Navigation (`directions.ts`)
Opens the cafe's exact latitude and longitude in the user's default navigation application.

```typescript
import { openDirections } from "@/src/services/deepLinks/directions";

// Opens Apple Maps on iOS, Google Maps on Android, or web fallback
await openDirections(28.5204, 77.2001, "Blue Tokai Saket");
```

- **iOS Protocol**: `maps:0,0?q=CafeName@latitude,longitude`
- **Android Protocol**: `geo:0,0?q=latitude,longitude(CafeName)`
- **Fallback URL**: `https://www.google.com/maps/search/?api=1&query=lat,lng`

---

### 2. WhatsApp Direct Messaging (`whatsapp.ts`)
Initiates a pre-filled WhatsApp chat with the café's contact number.

```typescript
import { openWhatsApp } from "@/src/services/deepLinks/whatsapp";

// Opens WhatsApp chat with formatted phone number and pre-filled inquiry text
await openWhatsApp("+91 98211 43210", "Hi! I would like to inquire about seating availability.");
```

- **App Protocol**: `whatsapp://send?phone=<cleanedNumber>&text=<encodedMessage>`
- **Web Fallback**: `https://wa.me/<cleanedNumber>?text=<encodedMessage>`

---

### 3. Phone Call Dialer (`phone.ts`)
Initiates the device phone dialer with the café's phone number.

```typescript
import { makePhoneCall } from "@/src/services/deepLinks/phone";

await makePhoneCall("+91 98211 43210");
```

- **Protocol**: `tel:<cleanedNumber>`

---

### 4. In-App Web Browser (`website.ts`)
Opens external links using `expo-web-browser` with Safari View Controller (iOS) or Chrome Custom Tabs (Android).

```typescript
import { openWebsite } from "@/src/services/deepLinks/website";

await openWebsite("https://bluetokaicoffee.com");
```

---

## ⚡ Firebase Service Layer (`src/services/firebase/`)

All Firebase operations are abstracted into modular TypeScript services located in `src/services/firebase/`.

### Summary of Modules

| File | Purpose | Key Functions |
| :--- | :--- | :--- |
| `auth.ts` | Authentication & User Sessions | `signInWithEmail()`, `signUpWithEmail()`, `signOutUser()`, `resetPassword()`, `onAuthChange()` |
| `cafes.ts` | Café Queries & Filter Engine | `fetchCafes()`, `fetchCafeById()`, `fetchFeaturedCafes()`, `searchCafes()` |
| `bookings.ts`| Reservation Management | `createBooking()`, `fetchUserBookings()`, `cancelBooking()`, `fetchBookingById()` |
| `reviews.ts` | Ratings & Feedback | `fetchCafeReviews()`, `addReview()`, `calculateAverageRating()` |
| `favorites.ts`| Bookmark Management | `fetchUserFavorites()`, `toggleFavorite()`, `isCafeFavorited()` |
| `users.ts` | Profile Operations | `fetchUserProfile()`, `updateUserProfile()`, `updatePreferences()` |
| `notifications.ts` | Notification Ingestion | `fetchUserNotifications()`, `markAsRead()`, `createNotification()` |
| `storage.ts` | Cloud Media Storage | `uploadImageAsync()`, `deleteImageAsync()` |
| `config.ts` | Firebase Initialization | Initializes Firebase App, Auth (with AsyncStorage persistence), Firestore, & Storage |
