# TruPay

**A modern, mobile-first UPI payments experience with security at its core.**

TruPay is a web and Android-friendly payment app prototype that brings payments, QR scanning, transaction history, rewards, and fraud protection into one polished interface. Built with React and Firebase, it is designed to make every transaction feel fast, clear, and trustworthy.

## What you can do

- **Scan & pay** — Use a QR code to make quick UPI payments.
- **Send money** — Choose a recipient, enter an amount, and complete a protected transaction flow.
- **Track activity** — Review recent and historical transactions at a glance.
- **Stay protected** — Explore AI-inspired risk insights, transaction shields, and security alerts.
- **Unlock rewards** — Discover offers, cashback, and reward options from a dedicated store.
- **Personalize your experience** — Use theme, language, profile, PIN, and biometric settings.
- **Sign in securely** — Authenticate with Google or phone number OTP through Firebase.

## Built for

- Visitors who want to explore a clean UPI-style payment interface
- Developers testing mobile payments and authentication flows
- Hackathons and prototypes that need a polished React foundation
- Android projects using Capacitor

## Tech highlights

- React 18 + TypeScript
- Vite and Tailwind CSS
- shadcn/ui and Radix UI
- Firebase Authentication
- Capacitor for Android support
- QR code scanning and generation
- Internationalization with i18next
- Responsive, mobile-first interface

## Authentication Setup (Google + Phone OTP)

This project uses Firebase Authentication in [src/lib/firebase.ts](src/lib/firebase.ts) and [src/pages/Login.tsx](src/pages/Login.tsx).

### 1. Create local env file

Copy [.env.example](.env.example) to `.env` and fill values from Firebase project settings.

Required keys:

- `VITE_FIREBASE_API_KEY`
- `VITE_FIREBASE_AUTH_DOMAIN`
- `VITE_FIREBASE_PROJECT_ID`
- `VITE_FIREBASE_STORAGE_BUCKET`
- `VITE_FIREBASE_MESSAGING_SENDER_ID`
- `VITE_FIREBASE_APP_ID`

Optional for Analytics:

- `VITE_FIREBASE_MEASUREMENT_ID`

### 2. Enable auth providers in Firebase Console

- Enable `Google` sign-in provider.
- Enable `Phone` sign-in provider.
- Add your app domain to Authorized domains.

### 3. Session behavior

- Auth persistence is configured to browser local storage on startup.
- Protected routes require active Firebase auth and redirect to login when signed out.
- The login route is public-only and redirects signed-in users to Home.

### 4. Phone OTP notes

- Firebase Phone Auth requires reCAPTCHA and works on `localhost` during development.
- Use E.164 format in login (example: `+919876543210`).
- Add test phone numbers in Firebase Auth settings for safe development testing.

### 5. Run app

```bash
npm install
npm run dev
```
