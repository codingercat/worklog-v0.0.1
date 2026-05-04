# WorkLog 📋

> A personal productivity tracker built with React Native — log your workdays, track breaks, monitor leaves, and stay on top of your progress.

---

## Why I Built This

I used to maintain an Excel sheet to track my daily work progress — whether I had a productive day, what I accomplished, how many leaves I had left, and how much time I lost to tea breaks and distractions. Managing that manually was tedious, so I built WorkLog as a mobile app that does all of that and more, right from my phone.

---

## Features

| Screen | What it does |
|---|---|
| 🏠 **Today** | Dashboard showing today's productivity status, active break, leave balance, and tomorrow's tasks at a glance |
| 📝 **Daily Log** | Navigate day-by-day, mark productive/unproductive, write a summary and detailed work notes, manage a to-do list for the next day |
| ⏱️ **Break Tracker** | Live timer with categories (☕ Tea, 🍽️ Lunch, 💬 Gossip, 🚶 Personal) — tracks duration and history per day |
| 📅 **Holiday Calendar** | Mark and view office holidays on a calendar |
| 🌿 **Leave Tracker** | Track full/half day leaves per month against a 2.5-day monthly allowance with a visual balance bar |

---

## Tech Stack

- **React Native** via [Expo](https://expo.dev) (SDK 52)
- **expo-sqlite** — local on-device database, no backend or cloud required
- **React Navigation** (Bottom Tabs) — v6
- **react-native-calendars** — holiday calendar view
- **AsyncStorage** → migrated to SQLite for better querying

---

## Project Structure

```
worklog/
├── App.js
├── src/
│   ├── navigation/
│   │   └── AppNavigator.js
│   ├── screens/
│   │   ├── HomeScreen.js
│   │   ├── DailyLogScreen.js
│   │   ├── BreakTimerScreen.js
│   │   ├── CalendarScreen.js
│   │   └── LeaveTrackerScreen.js
│   └── storage/
│       └── db.js                 ← all SQLite logic
├── eas.json
├── app.json
└── package.json
```

---

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org) (v18+)
- [Expo Go](https://expo.dev/go) app on your Android/iOS device
- npm

### Installation

```bash
# Clone the repo
git clone https://github.com/your-username/worklog.git
cd worklog

# Install dependencies
npm install --legacy-peer-deps

# Start the dev server
npx expo start --tunnel
```

Scan the QR code with Expo Go on your phone.

---

## Building the APK (Android)

This app uses [EAS Build](https://docs.expo.dev/build/introduction/) for generating installable APKs without needing Android Studio.

```bash
# Install EAS CLI
npm install -g eas-cli

# Login to your Expo account
eas login

# Build APK
eas build -p android --profile preview
```

Once the build completes (~10-15 min), download the `.apk` from the Expo dashboard and sideload it on your device.

---

## Data & Privacy

All data is stored **locally on your device** using SQLite. No account required, no data leaves your phone, no internet connection needed after installation.

---

## Roadmap

- [x] Daily log with productivity rating
- [x] Break timer with categories
- [x] Holiday calendar
- [x] Leave tracker with monthly balance
- [x] SQLite migration from AsyncStorage
- [ ] CSV/Excel export
- [ ] End-of-day reminder notifications
- [ ] Search and filter past logs
- [ ] Widget for home screen quick-log
- [ ] Yearly productivity heatmap

---

## Version

**v1.0.0** — First production build. Personal use.

---

## Author

Built by Shambhavi👩‍💻(https://github.com/codingercat) as a personal productivity tool.  
Ideated, designed, and shipped solo — from problem to APK.
