<div align="center">

<img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" />
<img src="https://img.shields.io/badge/React_Native-CLI-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
<img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
<img src="https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=node.js&logoColor=white" />
<img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" />

# 🎬 CopePod

### A High-Performance Cross-Platform Movie Streaming Mobile Application

*Fast. Secure. Immersive. Built for the modern viewer.*

</div>

---

## 📲 Download & Install APK

> **Click the button below to download the latest Android APK:**

[![Download APK](https://img.shields.io/badge/⬇️%20Download%20APK-CopePod%20v1.0-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/YOUR_USERNAME/CopePod/releases/latest/download/CopePod.apk)

**How to install:**
1. Tap the button above on your Android device — the APK will download automatically
2. Open the downloaded file from your notification bar or Downloads folder
3. If prompted, tap **"Install from Unknown Sources"** and allow it
4. Tap **Install** → **Open** and enjoy CopePod!

> ⚠️ Requires Android 6.0 (API 23) or higher

---

## 📖 About CopePod

**CopePod** is a feature-rich, dark-themed Over-The-Top (OTT) movie streaming mobile platform prototype that bridges the gap between complex enterprise streaming architectures and clean, modern UI design.

Traditional streaming apps suffer from sluggish rendering due to web-view abstractions, frequent buffering, unencrypted credential handling, and zero multi-profile flexibility. CopePod was built to solve exactly these problems.

Built with a robust **React Native CLI** frontend, an event-driven **Node.js + Express** backend, and a cloud-hosted database, CopePod delivers a truly native, buffer-free, and secure streaming experience from a single codebase.

---

## ✨ Key Features

### 🔐 Secure Authentication
- Email + password registration with progressive multi-step onboarding
- Dual **JWT (Access + Refresh Token)** session management
- Persistent secure login using **AsyncStorage** — stay logged in across app launches

### 👨‍👩‍👧‍👦 Multi-Profile System
- Create and switch between up to **5 independent sub-profiles** under one account
- Each profile has its own avatar, maturity restriction settings, watchlist, and viewing history
- Complete data isolation between profiles — private and secure

### ▶️ Smart "Continue Watching"
- Stateful playback engine that **saves the exact timestamp** where you paused
- Resume from any device, any time — never lose your place again
- Background sync with the cloud database to keep progress always up-to-date

### 🔍 Fast Content Discovery
- Low-latency **full-text search** across the entire movie catalog
- Filter by genre, rating, release year, cast, and more
- Dynamic home feed with horizontal carousels, trending rows, and genre grids

### 📋 Personal Watchlists
- Add movies to your private watchlist directly from any screen
- Watchlists are profile-specific — each member of the family keeps their own list
- Manage and edit watchlists from the central dashboard

### 🎥 One-Click Streaming
- Tap a movie → video starts instantly with hardware-accelerated native rendering
- Choose resolution, load subtitles, and set maturity filters via a quick sliding menu
- Built with **react-native-video** for smooth, lag-free playback

### 🌙 Immersive Dark UI
- High-contrast, dark-themed interface optimized for low-light viewing
- Responsive layouts built for all Android screen sizes and resolutions
- Minimal taps, gesture-friendly navigation, zero visual clutter

---

## 📱 App Screens

| Screen | Description | Key Functionality |
|:---|:---|:---|
| 🚀 **Splash Screen** | Branded launch screen that appears when the app first opens | Animated logo reveal with dark cinematic background poster collage |
| 🎉 **Onboarding (x2)** | Progressive multi-step setup for genre and language preferences | Collects user interests to personalize the home feed from first launch |
| 🔑 **Login / Register** | Secure JWT-based authentication with email and password | Formik-validated inputs with dual JWT access and refresh token session |
| 🏠 **Home Screen** | Trending carousels, personalized recommended rows, and featured titles | Horizontal scroll carousels, hero banner, and dynamic genre-based content rows |
| 🗂️ **Categories Screen** | Browse all content by genre, mood, or content type | Multi-column grid layout with fast filter and full-text search pipeline |
| 🔥 **New & Hot Screen** | Latest releases, upcoming titles, and fresh additions | Chronologically sorted new arrivals with release date and rating badges |
| 👤 **Account Screen** | Multi-profile switcher and full account management | Create, edit, and switch up to 5 isolated sub-profiles under one account |
| ⚙️ **Settings Screen** | App preferences, maturity controls, and notification settings | Toggle dark mode, manage parental restrictions, and configure push alerts |
| 🚪 **Logout Screen** | Secure session termination and profile exit | Clears JWT tokens, resets AsyncStorage session, and returns to login |

---

## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|:---|:---|:---|
| **Frontend** | React Native CLI | Cross-platform Android & iOS app from single codebase |
| **Language** | JavaScript (ES6+) | Core application logic, UI rendering, and API handling |
| **Navigation** | React Navigation | Stack, Tab, and Drawer screen flow management |
| **State Management** | Redux Toolkit (RTK) | Centralized global state for auth, profiles, and content |
| **Local Storage** | AsyncStorage | Persistent JWT tokens and user session management |
| **Form Handling** | Formik + Yup | Validated login, registration, and onboarding forms |
| **Icons & Graphics** | React Native Vector Icons + SVG | Scalable UI icons and custom vector graphics |
| **Backend** | Node.js + Express | Event-driven REST API and business logic server |
| **Authentication** | JSON Web Tokens (JWT) | Secure dual access and refresh token session system |
| **IDE** | VS Code + Android SDK | Development environment and Android build toolchain |

---

## 🚀 Getting Started (Run Locally)

This is a [**React Native**](https://reactnative.dev) project, bootstrapped using [`@react-native-community/cli`](https://github.com/react-native-community/cli).

### Prerequisites

- Node.js >= 18
- React Native CLI
- Android Studio + Android SDK (API 23+)
- JDK 17

> **Note**: Make sure you have completed the [React Native - Environment Setup](https://reactnative.dev/docs/environment-setup) instructions till "Creating a new application" step, before proceeding.

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/CopePod.git
cd CopePod

# 2. Install dependencies
npm install
```

### Environment Setup

Create a `.env` file in the root directory:

```env
API_BASE_URL=your_backend_url_here
JWT_SECRET=your_jwt_secret_here
```

### Step 1: Start the Metro Server

First, start **Metro**, the JavaScript bundler that ships with React Native:

```bash
# using npm
npm start

# OR using Yarn
yarn start
```

### Step 2: Start your Application

Let Metro Bundler run in its own terminal. Open a new terminal from the root of your project and run:

#### For Android

```bash
# using npm
npm run android

# OR using Yarn
yarn android
```

#### For iOS

```bash
# using npm
npm run ios

# OR using Yarn
yarn ios
```

If everything is set up correctly, you should see CopePod running in your **Android Emulator** or **iOS Simulator** shortly. You can also run it directly from within Android Studio or Xcode.

### Step 3: Modifying the App

1. Open `App.tsx` in your text editor and edit some lines.
2. **Android**: Press <kbd>R</kbd> twice or select **"Reload"** from the **Developer Menu** (<kbd>Ctrl</kbd> + <kbd>M</kbd> on Windows/Linux, <kbd>Cmd ⌘</kbd> + <kbd>M</kbd> on macOS).
3. **iOS**: Hit <kbd>Cmd ⌘</kbd> + <kbd>R</kbd> in your iOS Simulator to reload.

### Troubleshooting

If you can't get this to work, see the [Troubleshooting](https://reactnative.dev/docs/troubleshooting) page.

### Learn More

- [React Native Website](https://reactnative.dev) — learn more about React Native
- [Getting Started](https://reactnative.dev/docs/environment-setup) — environment setup overview
- [Learn the Basics](https://reactnative.dev/docs/getting-started) — guided tour of React Native basics
- [React Native Blog](https://reactnative.dev/blog) — latest official blog posts
- [`@facebook/react-native`](https://github.com/facebook/react-native) — open source GitHub repository

---

## 📁 Project Structure

```
CopePod/
├── android/              # Native Android project files
├── ios/                  # Native iOS project files
├── screenshots/          # App showcase images
│   └── splash_screen.png
├── src/
│   ├── screens/          # All app screens (Home, Login, Player, etc.)
│   ├── components/       # Reusable UI components
│   ├── navigation/       # React Navigation configuration
│   ├── redux/            # Redux Toolkit slices and store
│   ├── services/         # API calls and backend integration
│   ├── utils/            # Helper functions and constants
│   └── assets/           # Images, icons, and fonts
├── App.js                # Root component
└── package.json
```

---

## 🔮 Future Scope

- 🎉 **Watch Party** — Synchronized group streams with live in-app chat
- 🤖 **AI Recommendations** — Smart ML-powered content suggestions based on watch history
- 🎙️ **Voice Search** — "Show me a short sci-fi movie from the 90s" → instant results
- 📱 **AR Movie Posters** — Interactive 3D poster previews via phone camera
- 🌐 **Cross-Platform Web Companion** — Browser widget for content managers

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

Made with ❤️ by Rahul | CopePod © 2026

*"Together, we can build a faster, more dependable entertainment experience — one line of code and one successful stream at a time."*

</div>
