<p align="center">
  <img src="assets/images/app_icon.png" width="100" alt="Plata app icon" />
</p>

<h1 align="center">Plata</h1>

<p align="center">
  <strong>The gamified financial education app — learn to invest in 5 minutes a day</strong>
</p>

<p align="center">
  <a href="https://apps.apple.com/app/id19088657579">
    <img src="https://developer.apple.com/assets/elements/badges/download-on-the-app-store.svg" height="40" alt="Download Plata on the App Store" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/iOS-15.1%2B-blue?logo=apple" alt="iOS 15.1+" />
  <img src="https://img.shields.io/badge/React_Native-0.81-61DAFB?logo=react" alt="React Native 0.81" />
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript" alt="TypeScript 5.9" />
  <img src="https://img.shields.io/badge/Made%20in-Brazil%20🇧🇷-009c3b" alt="Made in Brazil" />
</p>

---

## About

Most people know they should invest. Almost nobody knows where to start.

Instead of throwing you into a brokerage and hoping for the best, Plata is a **financial education app** that teaches you the concepts that actually matter — through gamified micro-lessons with streaks, XP, and a structured 52-week curriculum.

📈 How inflation erodes your money over time
💰 How interest rates actually work
🏦 Fixed income, real estate funds, and international investing
🧾 How to build a portfolio without anxiety

This is **investing for beginners** — and for people who already know a little but want to finally understand the full picture. Currently available in Portuguese 🇧🇷. English and Spanish coming soon.

---

## Features

- **Gamified learning loop** — XP, coins, levels, and daily streaks keep you building the habit
- **Streak tracking** — current streak and best streak tracked per user; breaks on missed days
- **Structured curriculum** — Categories → Tracks → Units hierarchy with prerequisite gating (content unlocks sequentially)
- **6 exercise types** — `pick_one` (multiple choice), `flashcards`, `compare`, `checklist`, `scenario_pick`, and `boss` challenge rounds
- **Personalized onboarding** — 14-question quiz with embedded micro-lessons; generates a custom 52-week learning plan
- **Paywall & subscriptions** — RevenueCat-powered Pro plan unlocks advanced tracks and the full guided plan
- **Progress tracking** — Per-category completion percentage, unit completion history, idempotent scoring (replay without double XP)
- **Google & Apple sign-in** — Native OAuth via Supabase Auth
- **Content caching** — 24h TTL via AsyncStorage so the app works offline after first load
- **PostHog analytics** — Full event tracking across onboarding, quiz, unit completion, and paywall flows

---

## Tech Stack

| | |
|---|---|
| **Platform** | iOS 15.1+ & Android |
| **Language** | TypeScript 5.9 |
| **Framework** | React Native 0.81 + Expo 54 |
| **Routing** | Expo Router 6 (file-based) |
| **Architecture** | Feature-based modules, file-based routing |
| **State** | Zustand 5 (game data) + React Context (session/UI) |
| **Backend** | Supabase (PostgreSQL + RPC functions) |
| **Payments** | RevenueCat 9 (`react-native-purchases`) |
| **Analytics** | PostHog (`posthog-react-native`) |
| **Storage** | AsyncStorage (content cache) + Expo SecureStore (auth tokens) |
| **Animations** | `react-native-reanimated` 4 |
| **Icons** | Lucide React Native |
| **Build** | EAS (Expo Application Services) |
| **Package manager** | Bun |

---

## Learning Tracks

| Track | Topics | Status |
|-------|--------|--------|
| Inflation, Interest & CDI | What is inflation, how CDI works, where your money leaks | ✅ Available |
| Tesouro Direto | Government bonds, comparing net returns, tax implications | ✅ Available |
| FIIs (Real Estate Funds) | Real estate funds, dividend income, how to evaluate | ✅ Available |
| Stocks & ETFs | How the stock market works, index investing | 🔜 Coming soon |
| International Investing | Investing abroad, currency risk, BDRs | 🔜 Coming soon |

---

## Getting Started

### Requirements

- [Node.js](https://github.com/nvm-sh/nvm) (LTS)
- [Bun](https://bun.sh/docs/installation)
- [EAS CLI](https://docs.expo.dev/get-started/installation/) — `bun i -g @expo/eas-cli`
- Xcode 15+ (for iOS Simulator)
- A Supabase project (see environment variables below)

### Setup

```bash
# 1. Clone the repo
git clone https://github.com/plata-finance/plata-finance.git
cd plata-finance

# 2. Install dependencies
bun install

# 3. Set up environment variables
cp .env.example .env.local
# Fill in EXPO_PUBLIC_SUPABASE_URL and EXPO_PUBLIC_SUPABASE_ANON_KEY

# 4. Start the dev server
bun run start

# 5. Open in simulator
# Press "i" in the terminal for iOS Simulator
# Press "a" for Android Emulator
```

> **Note:** Features like Apple Sign-In, Google Sign-In, and in-app purchases require a custom development build (not Expo Go). Run `eas build --profile development --platform ios` to create one.

### Environment Variables

```bash
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
EXPO_PUBLIC_REVENUECAT_IOS_KEY=your-rc-key
```

### Building for Production

```bash
# iOS
eas build --platform ios --profile production

# Android
eas build --platform android --profile production
```

---

## Project Structure

```
├── app/                        # Screens (Expo Router file-based routing)
│   ├── onboarding/             # Intro → Quiz → Plan → Commit
│   ├── auth/                   # Google/Apple sign-in, OAuth callback
│   └── (tabs)/                 # Home, Trilhas (tracks), Perfil (profile)
├── src/
│   ├── lib/                    # Core logic
│   │   ├── bootstrap.ts        # Data structures (Category, Track, Unit, UserStats)
│   │   ├── progress.ts         # XP, streak, unit completion
│   │   ├── unitEngine.ts       # Exercise types & parsing
│   │   ├── gating.ts           # Prerequisite unlock logic
│   │   ├── purchases.ts        # RevenueCat integration
│   │   └── analytics/          # PostHog events
│   ├── state/
│   │   └── gameStore.ts        # Zustand store
│   └── components/
│       └── exercises/          # Exercise type UI components
├── assets/images/              # App icon, splash, educational graphs
├── app.json                    # Expo config
└── eas.json                    # Build profiles
```

---

## Links

- 🌐 Website: [plata.finance](https://www.plata.finance)
- 📱 App Store: [Download Plata](https://apps.apple.com/app/id19088657579)
- 🏹 Product Hunt: [Plata on Product Hunt](https://www.producthunt.com/products/plata)
- 💼 LinkedIn: [Plata on LinkedIn](https://www.linkedin.com/company/plataapp)

---

<p align="center">
  Built with ❤️ in Brazil — <a href="https://www.plata.finance">plata.finance</a>
</p>
