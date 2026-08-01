# AK Academy - Security Setup Guide

## What was fixed in this version

This version includes fixes for the following security issues:

### Already Fixed (in this codebase)

1. **Firebase keys moved to .env** - No more hardcoded API keys in source code
2. **Firestore security rules added** - `firestore.rules` file created (you must deploy it)
3. **Admin data fetch gated behind auth check** - Non-admin users can no longer trigger the user list subscription
4. **Cryptographically secure session IDs** - Replaced `Math.random()` with `crypto.randomUUID()`
5. **Premium route guards added** - `PremiumGuard` component prevents direct URL bypass
6. **PII removed from source code** - Payment info, phone numbers, emails moved to `.env`
7. **Input validation on payment form** - TrxId sanitization and server-side validation
8. **Security headers added** - vercel.json now includes CSP, HSTS, X-Frame-Options, etc.
9. **Proper .gitignore** - `.env` files are now excluded from git
10. **localStorage data validation** - TestEngine now validates stored data before use

### Requires Manual Action (cannot be fixed in code alone)

#### HIGH PRIORITY - Do these FIRST:

#### 1. Deploy Firestore Security Rules

The `firestore.rules` file is included in this project. Deploy it:

```bash
npm install -g firebase-tools
firebase login
firebase init firestore  # Select your project
firebase deploy --only firestore:rules
```

**Or do it manually:** Go to Firebase Console > Firestore Database > Rules tab, and paste the contents of `firestore.rules`.

#### 2. Enable Firebase App Check

This prevents unauthorized apps from using your Firebase project:

1. Go to Firebase Console > App Check
2. Enable **reCAPTCHA v3** for your web app
3. For Android: Enable **SafetyNet** or **Play Integrity**
4. This will block requests from unofficial sources

#### 3. Restrict API Key in Google Cloud

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Select your Firebase project
3. Go to APIs & Services > Credentials
4. Find your Browser API key
5. Under "API restrictions", add only the Firebase APIs you need
6. Under "Application restrictions", add your Vercel domain and Android app package name

#### 4. Enable Firebase Auth Rate Limiting

1. Go to Firebase Console > Authentication > Settings
2. Enable "Block sign-in from suspicious IPs"
3. Set password policy: minimum 8 characters, require uppercase+lowercase+number

### MEDIUM PRIORITY:

#### 5. MCQ Content Protection (Issue #5)

Currently all MCQs (with answers) are bundled in the client-side JavaScript. This means anyone who inspects the app can extract all content.

**Recommended fix:**
- Move questions to a backend API or Cloud Functions
- Only send questions without `correctAnswer` field to the client
- Send the correct answer only after the user submits their response

**Quick mitigation (current approach):**
- The correct answers are in the bundle but require technical knowledge to extract
- For an Android WebView app, enable ProGuard/R8 minification in Android Studio

#### 6. Automated Payment Verification (Issue #7)

Currently payments are verified manually by the admin. To automate:

**Option A - JazzCash API Integration:**
- Apply for JazzCash Merchant API access
- Verify transaction IDs server-side before marking as "pending"

**Option B - Move approval to Cloud Functions:**
- Create a Firebase Cloud Function that validates the trxId format
- Calculate the payment amount server-side (never trust client-sent amount)
- Only mark as "pending" after server-side validation

### LOW PRIORITY:

#### 7. Encrypted Storage (Issue #11)

For Android WebView apps, consider using a native bridge to access EncryptedSharedPreferences instead of localStorage. This requires a Capacitor/Cordova plugin and native Android code.

---

## Deployment Checklist

- [ ] Copy `.env.example` to `.env` and fill in values
- [ ] Deploy `firestore.rules` to Firebase
- [ ] Enable Firebase App Check
- [ ] Restrict API key in Google Cloud Console
- [ ] Enable Firebase Auth rate limiting
- [ ] Set up Vercel environment variables (for production)
- [ ] Test admin dashboard still works
- [ ] Test premium access gating works
- [ ] Test payment submission flow