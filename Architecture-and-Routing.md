# 🏗️ Architecture & Routing

Caffora uses **Expo Router v6**, a file-based routing convention built on top of React Navigation. Every file inside the `app/` directory automatically maps to a screen or route in the application.

---

## 📐 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                       Root Layout                           │
│                     (app/_layout.tsx)                       │
├──────────────────────────────┬──────────────────────────────┤
│       Auth Stack             │        Main Tab Stack        │
│       (app/(auth)/*)         │        (app/(tabs)/*)        │
│                              │                              │
│  • Onboarding                │  • ☕ Home / Explore         │
│  • Login                     │  • 🔍 Search & Discover     │
│  • Signup                    │  • ❤️ Saved / Favorites     │
│  • Forgot Password           │  • 👤 Profile & Settings     │
│  • Verify Email              │                              │
├──────────────────────────────┴──────────────────────────────┤
│                     Modal & Sub-routes                      │
│                                                             │
│  • Dynamic Café Details:   app/cafe/[id].tsx                │
│  • Booking Flow:           app/booking/[cafeId].tsx         │
│  • Booking Confirmation:   app/booking/confirmation.tsx     │
│  • Booking History:        app/booking/history.tsx          │
│  • Review Writer Modal:    app/modal/write-review.tsx       │
│  • Booking Details Modal:  app/modal/booking-details.tsx    │
│  • Filters Modal:          app/filters.tsx                  │
│  • Profile Sub-screens:    app/profile/*                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 🗂️ Route Structure

### 1. Root Layout (`app/_layout.tsx`)
- Configures global providers:
  - Font loading (`expo-font`)
  - Safe Area Context (`react-native-safe-area-context`)
  - Gesture Handler (`react-native-gesture-handler`)
  - Global status bar styling
  - Dynamic theme styling via NativeWind
- Sets up the root navigation `Stack` with modal presentations.

---

### 2. Authentication Group (`app/(auth)/`)
The `(auth)` group manages user onboarding and credentials. Grouping with parentheses ensures URLs do not contain `/(auth)`.

| Route | File Path | Description |
| :--- | :--- | :--- |
| `/onboarding` | `app/(auth)/onboarding.tsx` | Carousel introduction screen for first-time users |
| `/login` | `app/(auth)/login.tsx` | Email & password authentication |
| `/signup` | `app/(auth)/signup.tsx` | New account registration |
| `/forgot-password`| `app/(auth)/forgot-password.tsx`| Password reset email sender |
| `/verify-email` | `app/(auth)/verify-email.tsx` | Email verification check screen |

---

### 3. Bottom Tabs Group (`app/(tabs)/`)
The `(tabs)` group provides the core bottom navigation bar powered by `@react-navigation/bottom-tabs`.

| Route | File Path | Tab Label | Icon |
| :--- | :--- | :--- | :--- |
| `/` | `app/(tabs)/index.tsx` | **Explore** | Coffee Cup |
| `/search` | `app/(tabs)/search.tsx` | **Search** | Search Lens |
| `/saved` | `app/(tabs)/saved.tsx` | **Saved** | Heart |
| `/profile` | `app/(tabs)/profile.tsx` | **Profile** | User Avatar |

---

### 4. Dynamic & Deep Screens

- **Café Details (`app/cafe/[id].tsx`)**:
  - Route: `/cafe/:id`
  - Loads café data by Firestore document ID.
  - Displays hero gallery, specs, amenities list, atmosphere tags, operating hours, action buttons (Call, WhatsApp, Maps), and user reviews.

- **Booking Flow (`app/booking/[cafeId].tsx`)**:
  - Route: `/booking/:cafeId`
  - Step-by-step reservation: Date selection, time slot picker, guest count, seating preference (Indoor, Outdoor, Window, Quiet Corner), and special notes.

- **Booking Confirmation (`app/booking/confirmation.tsx`)**:
  - Route: `/booking/confirmation`
  - Displays booking QR/code, reservation details, and adds booking to user history.

- **Booking History (`app/booking/history.tsx`)**:
  - Route: `/booking/history`
  - Lists past, confirmed, and cancelled bookings with cancel reservation capabilities.

---

### 5. Modals & Filters

- **Filters (`app/filters.tsx`)**: Full-screen modal to configure category, price tier, min rating, distance, atmosphere, and amenities.
- **Write Review (`app/modal/write-review.tsx`)**: Modal to submit star ratings and text reviews.
- **Booking Details (`app/modal/booking-details.tsx`)**: Inspect single booking details.

---

## 🔒 Navigation & Protected Routing

Auth state is tracked via Firebase Auth state observers in `src/services/firebase/auth.ts` and React state hooks. When unauthenticated, users navigating to protected actions (such as booking a table or saving a favorite) are smoothly prompted to log in.
