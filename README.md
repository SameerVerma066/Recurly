# Recurly

A cross-platform subscription manager built with **Expo** and **React Native**. Track upcoming renewals, browse spending insights, and manage subscriptions from a tab-based home experience, with **Clerk** for authentication and **PostHog** for product analytics.

## Tech stack

| Layer | Choices |
|--------|---------|
| **Runtime** | [React](https://react.dev/) 19 · [React Native](https://reactnative.dev/) 0.81 (New Architecture enabled) |
| **Framework** | [Expo SDK 54](https://docs.expo.dev/) · [Expo Router](https://docs.expo.dev/router/introduction/) (file-based routes, typed routes) |
| **Language** | TypeScript |
| **Styling** | [NativeWind](https://www.nativewind.dev/) v5 (preview) · [Tailwind CSS](https://tailwindcss.com/) v4 · PostCSS |
| **Auth** | [Clerk](https://clerk.com/) (`@clerk/expo`, Secure Store) |
| **Analytics** | [PostHog](https://posthog.com/) (`posthog-react-native`) |
| **State** | [Zustand](https://zustand-demo.pmnd.rs/) |
| **Utilities** | [dayjs](https://day.js.org/) · [clsx](https://github.com/lukeed/clsx) |
| **Tooling** | ESLint (`eslint-config-expo`) · Metro |

Optional / platform: **React Native Web** for web builds, **Reanimated**, **Gesture Handler**, **Safe Area Context**.

## Features (high level)

- **Tabs**: Home, subscriptions list, insights, settings  
- **Auth**: Sign-in / sign-up flows under `app/(auth)/`  
- **Subscription detail**: Dynamic route `app/subscriptions/[id].tsx`  
- **Onboarding** entry at `app/onboarding.tsx`  

## Project layout

```
app/                 # Routes (Expo Router)
  (auth)/            # Auth stack
  (tabs)/            # Main tab screens
  subscriptions/   # Subscription detail
components/          # Shared UI
constants/           # Theme, icons, sample data
lib/                 # Stores, helpers
src/config/          # PostHog and other service config
assets/              # Fonts, images, icons
```

Reference-only starter code may live under `app-example/`; the active app lives under `app/`.

## Prerequisites

- **Node.js** (LTS recommended)  
- **iOS**: Xcode / Simulator (macOS) · **Android**: Android Studio / emulator  
- Accounts and keys as needed: **Clerk** (publishable key in env), **PostHog** (project token + host)

## Environment

Configure analytics (and any Clerk keys your app reads from env) before running. Example for PostHog (see `app.config.js`):

```bash
export POSTHOG_PROJECT_TOKEN="your-token"
export POSTHOG_HOST="https://us.i.posthog.com"   # or your region
```

Set `EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY` for Clerk (see [Clerk Expo quickstart](https://clerk.com/docs/quickstarts/expo)).

## Scripts

| Command | Description |
|---------|-------------|
| `npm install` | Install dependencies |
| `npm run start` | Start the Expo dev server (`expo start`) |
| `npm run android` | Open on Android |
| `npm run ios` | Open on iOS |
| `npm run web` | Open in the browser |
| `npm run lint` | Run ESLint |

## Getting started

1. Install dependencies: `npm install`
2. Set environment variables for Clerk / PostHog as required.
3. Start the dev server: `npm run start`
4. Press `a` / `i` / `w` in the terminal or scan the QR code with Expo Go (where supported).

## Learn more

- [Expo documentation](https://docs.expo.dev/)  
- [Expo Router](https://docs.expo.dev/router/introduction/)  
- [NativeWind](https://www.nativewind.dev/)  
