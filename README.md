# Delivery Rider App — Mobile application for delivery riders

> React Native (Expo) app that lets delivery riders receive orders, navigate to pickups and drop-offs, share live location and track their earnings.

## Overview

This is the rider (delivery person) side of a food delivery platform. Riders sign in with their phone account, get notified in real time when an order is cooked and ready for pickup, accept it, navigate to the restaurant and the customer, and confirm the hand-over with a verification code or QR scan. While a delivery is active the app streams the rider's position to Firebase Realtime Database so the customer and operations teams can follow it. It talks to the platform's Node.js REST API and Socket.IO server.

## Platform

- **Type:** Mobile app (React Native with Expo, Android first, iOS config included)
- **Users:** Delivery riders
- **Build and release:** EAS Build profiles in `eas.json` (production AAB, production APK, preview), Play Store submission through `eas submit`

## Tech stack

| Layer | Technology |
|---|---|
| Framework | React Native 0.81, Expo SDK 54, React 19 |
| Navigation | Expo Router (file-based, tab layout) |
| State | React Context providers with `@nkzw/create-context-hook`, TanStack Query |
| Real time | Socket.IO client, Firebase Realtime Database |
| Maps and location | `react-native-maps`, `expo-location` (foreground and background) |
| Device features | `expo-camera` (QR scanning), `expo-av` (order alert sound), `expo-keep-awake` |
| Storage | AsyncStorage |
| UI | Lucide icons, `expo-linear-gradient` |
| Build | EAS Build and EAS Submit, native Android project in `android/` |

## Integrations

- **Platform REST API:** rider login, password reset by OTP, orders by status, available cooked orders, delivery verification, balance and withdrawals
- **Socket.IO server:** live events such as `order:cooked`, `order:accepted`, `deliveryMessage` and `available-orders-count`
- **Firebase Realtime Database:** live rider location under `deliveryGuys/{userId}` with current location, online status and location history (Firebase config is loaded from the backend at start-up)
- **OSRM routing:** turn-by-turn route geometry between the rider, the restaurant and the customer
- **Google Maps / Apple Maps / OpenStreetMap:** map tiles and hand-off to external navigation apps

## Key features

- Rider sign-in, password change and OTP-based password reset
- Real-time notification of newly cooked orders, with an alert sound that riders can switch off
- Accept orders and manage the delivery status from pickup to completion
- Map screen with the route, distance and ETA to the restaurant and the customer
- Background location tracking during deliveries, synced to Firebase
- Delivery confirmation with a verification code or QR code scan
- Order history with filters, and per-order detail screens
- Earnings dashboard, balance, withdrawals and transaction history
- Broadcast messages from operations shown inside the app

## Screens / modules

| Screen | Purpose |
|---|---|
| `app/login.js` | Sign in and OTP password reset |
| `app/tabs/dashboard.js` | Online status, active order and today's summary |
| `app/tabs/orders.js` | Available and assigned orders |
| `app/tabs/history.js` | Completed deliveries |
| `app/tabs/profile.js` | Rider profile, settings and password change |
| `app/order/[orderId].js` | Order detail, status updates and verification |
| `app/map.js` | Route map with distance and ETA |
| `app/earnings.js` | Earnings analytics |
| `app/transaction-history.js` | Deposits and withdrawals |

## Project structure

```
app/          Expo Router screens (tabs, order detail, map, earnings)
components/   order modal, QR scanner, verification modal, status manager, broadcast banner
providers/    auth and delivery context (API calls, Socket.IO, order state)
services/     location tracking and balance services
utils/        logger, location helpers, notification settings
android/      native Android project
config.js     app, API and feature-flag configuration
firebase.js   Firebase initialisation from backend-provided config
```

## Getting started

**Requirements:** Node.js 18+, npm, Expo CLI, EAS CLI for builds, Android Studio or a device with a development build

```bash
npm install
npm start                 # Expo dev server
npm run android           # run on Android
npm run lint              # lint
npm run build:android     # production AAB with EAS
npm run build:android:apk # production APK with EAS
npm run submit:android    # submit latest build to Play Store
```

**Configuration:** the backend URL, socket URL and feature flags live in `config.js`; there is no `.env` file. A Google Maps key goes in `app.json` for Android maps.

## More docs

- [Previous README](docs/previous-README.md)
- [Production checklist](PRODUCTION_CHECKLIST.md)
- [Production readiness summary](PRODUCTION_READY_SUMMARY.md)
- [Build commands](BUILD_COMMANDS.md) and [APK build instructions](BUILD_APK_INSTRUCTIONS.md)
- [Play Store assets](PLAY_STORE_ASSETS.md)
- [Privacy policy template](PRIVACY_POLICY_TEMPLATE.md) and [Terms and conditions](TERMS_AND_CONDITIONS.md)

## Author

Built and maintained by **Venus Hailemeskel**, full stack developer.
