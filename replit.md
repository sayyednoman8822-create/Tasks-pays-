# Tasks Pays - Android Earning Application

## Overview
A complete Android earning application where users complete daily tasks to earn coins, which can be withdrawn as real money. Built with Expo React Native + Express backend.

## Architecture
- **Frontend**: Expo React Native (Expo Router file-based routing)
- **Backend**: Express.js (TypeScript) on port 5000
- **Storage**: AsyncStorage (local device persistence)
- **Font**: Poppins (Google Fonts via @expo-google-fonts/poppins)

## Color Theme (Dark)
- Background: #0A0E1A (deep dark navy)
- Surface: #141827
- Primary: #00D4AA (teal/green)
- Gold: #FFB800
- Accent: #6C5CE7 (purple)

## Routes Structure
```
app/
  _layout.tsx          - Root layout (Auth + App providers, fonts)
  index.tsx            - Entry point (redirects based on auth state)
  (auth)/
    _layout.tsx        - Auth stack
    login.tsx          - Login screen
    signup.tsx         - Signup screen
  (main)/
    _layout.tsx        - Main tab layout (4 tabs)
    index.tsx          - Home dashboard (tasks, balance, ads)
    wallet.tsx         - Wallet, transactions, withdrawals
    referral.tsx       - Referral program
    profile.tsx        - User profile, settings
  admin/
    _layout.tsx        - Admin stack
    index.tsx          - Admin dashboard
    users.tsx          - Manage users + coin adjustments
    tasks.tsx          - Manage tasks (add/edit/toggle)
    withdrawals.tsx    - Process withdrawal requests
```

## Context
- `context/AuthContext.tsx` - User auth state (login, signup, logout, updateUser)
- `context/AppContext.tsx` - App data (tasks, transactions, withdrawals, admin actions)

## Key Features
1. **Authentication**: Email/password login & signup with referral codes
2. **Dashboard**: Live coin balance, daily task progress, withdrawal progress bar
3. **Tasks System**: 7 predefined daily tasks, each with category/coins/daily limit
4. **Ad Flow**: Interstitial ad → then Rewarded ad → coins awarded on watch
5. **Wallet**: Transaction history, withdrawal requests via UPI/Paytm/Bank
6. **Referral**: Unique code per user, 100 coins referrer + 50 coins new user
7. **Admin Panel**: Manage users/tasks/withdrawals, adjust coins

## Admin Credentials
- Email: admin@taskspays.com
- Password: admin123

## Coin System
- 1 coin = ₹0.01
- Minimum withdrawal: 1000 coins = ₹10
- Daily task limit per task type

## AdMob Configuration
- App ID: ca-app-pub-6780284704104706~6370170751
- Interstitial Unit: ca-app-pub-6780284704104706/4780563975
- Note: Real AdMob ads require EAS Build (native binary). Current implementation has simulated ad flows.

## Workflows
- `Start Backend`: `npm run server:dev` (port 5000)
- `Start Frontend`: `npm run expo:dev` (port 8081)

## Dependencies Added
- @expo-google-fonts/poppins
