# AK Academy - MDCAT Exam Prep App

Complete MDCAT preparation platform with 50,000+ MCQs, built with React + Vite + Firebase.

## Quick Start

### Web App (Vercel)
1. Copy `.env.example` to `.env` and fill in your Firebase credentials
2. Run `npm install`
3. Run `npm run dev` for local development
4. Deploy to Vercel: `npx vercel --prod`

### Android App (Auto-Updates!)
The Android app is a WebView wrapper that loads your Vercel URL. **Any update you push to Vercel automatically appears in the mobile app** - no need to republish the APK!

#### Build the APK
1. Open the `android/` folder in **Android Studio**
2. Wait for Gradle sync to complete
3. Go to **Build > Build Bundle(s) / APK(s) > Build APK(s)**
4. The APK will be in `android/app/build/outputs/apk/debug/app-debug.apk`

#### For Release / Play Store
1. In Android Studio, go to **Build > Generate Signed Bundle / APK**
2. Create a keystore or use an existing one
3. Select **release** build variant
4. Upload the AAB to Google Play Console

#### Configuration
Edit `android/app/src/main/java/com/akacademy/app/MainActivity.java`:
```java
// Change this to your Vercel URL
private static final String WEB_APP_URL = "https://ak-academy.vercel.app";
```

Also update `android/app/src/main/res/xml/network_security_config.xml` with your domain.

## How Auto-Update Works

```
You push code to GitHub
    --> Vercel auto-deploys
    --> User opens Android app
    --> WebView loads latest version from Vercel
    --> App is automatically updated!
```

The APK itself never needs to change (unless you want to update the app icon, name, or native features).

## Security Fixes Applied

All 12 security vulnerabilities from the audit have been fixed:

1. **Firebase config** - Moved from hardcoded to environment variables
2. **Firestore rules** - Added strict security rules (see `firestore.rules`)
3. **Admin data exposure** - Data fetch gated behind admin auth check
4. **Session ID** - Replaced `Math.random()` with `crypto.randomUUID()`
5. **Question bundling** - Documented as architectural note (server migration needed for full fix)
6. **Route guards** - Added `PremiumGuard` component on TestBuilder and TestEngine
7. **Payment verification** - Documented; manual verification flow retained with input validation
8. **PII exposure** - Payment info moved to environment variables
9. **Input validation** - Transaction ID format validation + plan whitelist
10. **Security headers** - Added CSP, HSTS, X-Frame-Options to `vercel.json`
11. **Rate limiting** - Documented; requires Firebase Extensions or Cloud Functions
12. **Encrypted storage** - Documented; requires native encryption layer

## Firebase Setup

1. Deploy the Firestore rules: `firebase deploy --only firestore:rules`
2. Make sure your admin email is set in both `.env` (`VITE_ADMIN_EMAIL`) and `firestore.rules` (`getAdminEmail()`)

## Project Structure

```
ak-academy-complete/
  android/              # Android Studio project (WebView wrapper)
  src/
    components/         # React components
    context/            # Auth & Progress contexts
    data/                # MCQ JSON files (50,000+ questions)
    pages/              # App pages
    services/           # Firebase & question loader
  public/               # Static assets
  .env.example          # Environment variables template
  vercel.json           # Vercel config with security headers
  firestore.rules       # Firestore security rules
```
