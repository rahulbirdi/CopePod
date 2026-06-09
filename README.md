<div align="center">

<img src="https://img.shields.io/badge/Platform-Android-3DDC84?style=for-the-badge&logo=android&logoColor=white" />
<img src="https://img.shields.io/badge/React_Native-CLI-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
<img src="https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
<img src="https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=node.js&logoColor=white" />
<img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" />

# 🎬 CopePod

### A High-Performance Android Movie Streaming Mobile Application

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

Built with a robust **React Native CLI** frontend, an event-driven **Node.js + Express** backend, and a cloud-hosted database, CopePod delivers a truly native, buffer-free, and secure streaming experience.

---

## ✨ Key Features

### 🔐 Secure Authentication

* JWT-based login and registration
* Secure user sessions with AsyncStorage

### 👨‍👩‍👧‍👦 Multi-Profile Support

* Create up to 5 user profiles
* Individual watchlists and viewing history

### ▶️ Continue Watching

* Resume content from the last watched position
* Automatic progress tracking

### 🔍 Smart Discovery

* Fast movie search
* Browse by genres and trending content

### 📋 Watchlist Management

* Save movies for later
* Manage favorites easily

### 🎥 Smooth Streaming

* High-performance video playback
* Subtitle and quality selection support

### 🌙 Modern User Interface

* Clean dark-themed design
* Responsive and intuitive navigation

---

## 📱 App Screens

| Screen              | Purpose                             |
| ------------------- | ----------------------------------- |
| 🚀 Splash Screen    | App launch screen                   |
| 🎉 Onboarding       | User preference setup               |
| 🔑 Login / Register | User authentication                 |
| 🏠 Home Screen      | Browse featured and trending movies |
| 🗂️ Categories      | Explore content by genre            |
| 🔥 New & Hot        | View latest releases                |
| 👤 Account          | Manage profiles and account         |
| ⚙️ Settings         | Configure app preferences           |
| 🚪 Logout           | Secure sign out                     |


## 🛠️ Tech Stack

| Layer | Technology | Purpose |
|:---|:---|:---|
| **Frontend** | React Native CLI | Android app development |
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

```bash
# using npm
npm run android

# OR using Yarn
yarn android
```

If everything is set up correctly, you should see CopePod running in your **Android Emulator** shortly. You can also run it directly from within Android Studio.

### Step 3: Modifying the App

1. Open `App.tsx` in your text editor and edit some lines.
2. Press <kbd>R</kbd> twice or select **"Reload"** from the **Developer Menu** (<kbd>Ctrl</kbd> + <kbd>M</kbd> on Windows/Linux, <kbd>Cmd ⌘</kbd> + <kbd>M</kbd> on macOS) to reload.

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
