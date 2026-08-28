# ☕ Caffora Developer Wiki

Welcome to the **Caffora** official developer documentation and architecture guide. This wiki provides in-depth technical documentation covering the application architecture, database schemas, deep linking integrations, setup instructions, and development workflows.

---

## 🗺️ Wiki Navigation

| Section | Description |
| :--- | :--- |
| 🚀 **[Setup & Development Guide](Setup-and-Development-Guide)** | Prerequisites, local setup, Firebase configuration, and running the app |
| 🏗️ **[Architecture & Routing](Architecture-and-Routing)** | Expo Router v6 file-based navigation, layout hierarchy, and screen routing |
| 🗄️ **[Firebase & Database Schema](Firebase-and-Database-Schema)** | Cloud Firestore collections, data models, security rules, and seeding |
| 🔗 **[Services & Deep Linking](Services-and-Deep-Linking)** | Firebase service modules and Native Deep Links (Maps, WhatsApp, Phone) |
| 🎨 **[UI & Styling Guidelines](UI-and-Styling-Guidelines)** | NativeWind v4, Tailwind design tokens, typography, and responsive layouts |
| 🤝 **[Git Workflow & Contribution](Git-Workflow-and-Contribution)** | Team branch model (`main` & `work`), code standards, and PR workflows |

---

## 📱 App Highlights

- **Framework**: Expo SDK 54 with React Native 0.81 & React 19
- **Navigation**: Expo Router (Typed file-based routing)
- **Backend & Database**: Firebase (Auth, Cloud Firestore, Cloud Storage)
- **Styling**: NativeWind v4 (Tailwind CSS)
- **State Management**: TanStack React Query + Zustand
- **Forms & Validation**: React Hook Form + Zod

---

## 💡 Quick Start for Contributors

1. Clone the repository and install dependencies:
   ```bash
   git clone https://github.com/satyam-umrao/caffora.git
   cd caffora
   npm install
   ```
2. Set up your `.env` file from `.env.example`:
   ```bash
   cp .env.example .env
   ```
3. Start development server:
   ```bash
   npx expo start
   ```

For detailed setup steps, visit the **[Setup & Development Guide](Setup-and-Development-Guide)**.
