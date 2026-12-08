# Setup & Deployment

All API keys, Firebase project IDs, and personal identifiers are redacted in the public repository. Follow these steps to run your own instance.

---

## 1. Prerequisites
- **Node.js 24** (required by `functions/package.json`) & **npm**
- **Firebase CLI** (`npx -y firebase-tools@latest`)
- A **Firebase Project** with:
  - **Authentication** (Email/Password + Google provider)
  - **Cloud Firestore** (`asia-south2` or preferred region)
  - **Firebase Storage**
  - **Firebase App Check** (reCAPTCHA Enterprise)
  - **Firebase Cloud Messaging** (Web Push certificate / VAPID key)

---

## 2. Install Dependencies
```powershell
npm install
npm install --prefix functions
```

---

## 3. Configure Placeholders

### A. Firebase Project Alias
Update `.firebaserc` (or run `npx firebase-tools use <your-project-id>`) replacing `YOUR_FIREBASE_PROJECT_ID`.

### B. Client Config (`public/`)
Search for `YOUR_` placeholders (annotated with `// Setup:` comments) and replace them with your own Firebase Web App values:
- `public/index.html`: `firebaseConfig`, `YOUR_RECAPTCHA_ENTERPRISE_SITE_KEY`, `YOUR_FCM_VAPID_PUBLIC_KEY`, `YOUR_GA_MEASUREMENT_ID`, and optional AdSense IDs.
- `public/premium.html`: `firebaseConfig`, `YOUR_RECAPTCHA_ENTERPRISE_SITE_KEY`, `UPI_ID` (plus add your own QR image at `public/qr.jpeg`).
- `public/firebase-messaging-sw.js`: `firebase.initializeApp({...})`.
- `public/promo-d.html` & `public/promo-m.html`: optional Adsterra zone keys.

### C. Cloud Functions Environment Variables
Copy `functions/.env.example` to `functions/.env`:
```env
FOOTBALL_DATA_API_KEY=your_football_data_org_api_key
GA_PROPERTY_ID=your_ga4_numeric_property_id
```
For `gaStatsProxy`, grant your Cloud Functions service account **Viewer** access to your GA4 property in Google Analytics.

---

## 4. Test & Build

### Run Unit & Integration Tests
```powershell
npm test
```
Runs Jest across `functions/tests/pointsCalculator.test.js` and `functions/tests/index.test.js`.

### Build Static Hosting Output (`dist/`)
```powershell
npm run build
```
Compiles Tailwind CSS (`public/output.css`), copies `public/` to `dist/`, and obfuscates client `<script type="module">` blocks.

---

## 5. Staging vs Production & Deployment

### Switch Environments
```powershell
# Staging (uses 'fifa-predictions-staging'; optionally reads STAGING_TEST_EMAIL, STAGING_TEST_PASSWORD, FIREBASE_APPCHECK_DEBUG_TOKEN env vars)
npm run env:staging

# Production (uses 'fifa-predictions-app' and strips staging auto-login/debug tokens)
npm run env:prod
```

### Deploy Preview Channel (Recommended First)
```powershell
npm run env:staging
npm run build
npx -y firebase-tools hosting:channel:deploy preview_name
```

### Deploy to Production
```powershell
npm run env:prod
npm run build
npx -y firebase-tools deploy --only hosting,functions,firestore:rules,storage
```
