# 🎨 UI & Styling Guidelines

Caffora uses **NativeWind v4** (Tailwind CSS for React Native) to build responsive, aesthetically pleasing, and performant user interfaces.

---

## 🎨 Design Philosophy

- **Warm & Artisanal**: Inspired by modern specialty coffee roasteries, using creamy latte tones, rich espresso accents, and calm neutrals.
- **Touch-First Ergonomics**: Minimum 44x44pt touch targets with fluid micro-interactions and haptic feedback.
- **Adaptive Display**: Fully optimized for safe areas, notch cutouts, dynamic island, and edge-to-edge screens.

---

## 🎨 Color Palette & Theme Tokens

| Token / Color | Hex Value | Usage |
| :--- | :--- | :--- |
| **Primary (Coffee)** | `#6F4E37` / `#8B5A2B` | Primary CTAs, active tab icons, brand accents |
| **Secondary (Latte)** | `#D4A373` / `#E6CCB2` | Badge backgrounds, secondary buttons, highlights |
| **Background (Light)** | `#FAF7F2` | Main light mode screen background |
| **Card / Surface** | `#FFFFFF` | Elevated cards, bottom sheets, modals |
| **Text Primary** | `#1C1917` | Headings, café titles, strong labels |
| **Text Muted** | `#78716C` | Subheadings, location strings, secondary details |
| **Border / Divider** | `#E7E5E4` | Subtle card borders, list item separators |
| **Success** | `#16A34A` | Confirmed bookings, high ratings |
| **Danger** | `#DC2626` | Cancelled bookings, delete actions, form errors |

---

## 📐 Layout & Spacing Conventions

- Use standard Tailwind margin and padding utilities:
  - `p-4` / `px-4` / `py-3` for container padding.
  - `gap-3` / `gap-4` for flexbox spacing.
- Use `rounded-2xl` (`16px`) and `rounded-3xl` (`24px`) for card and button borders to maintain a modern, friendly aesthetic.
- Wrap screen roots with `SafeAreaView` from `react-native-safe-area-context` to handle device insets gracefully.

---

## 📳 Haptic Feedback Integration

Caffora uses `expo-haptics` to deliver tactile sensory feedback during key user actions:

```typescript
import * as Haptics from "expo-haptics";

// Light impact for button taps & filter selections
Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);

// Medium impact for saving favorites or adding to cart
Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Medium);

// Success notification on booking completion
Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success);
```

---

## 🖼️ Image Handling

- Use `expo-image` for high-performance cached image rendering with smooth blurhash placeholders.
- Always provide fallback image URLs if a café listing lacks uploaded pictures.
- Utilize consistent aspect ratios (`aspect-video`, `aspect-square`, or `aspect-[4/3]`) for café galleries.
