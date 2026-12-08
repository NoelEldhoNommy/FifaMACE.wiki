# Architecture & Tech Stack

## Tech Stack

| Layer | Technologies & Libraries |
| :--- | :--- |
| **Frontend** | Vanilla HTML5, ES Modules JavaScript, Tailwind CSS (`^3.4.19`), Custom CSS |
| **UI & Visualization** | Google Fonts (`Inter`, `Major Mono Display`), `jsVectorMap`, `@panzoom/panzoom`, `html2canvas`, `Flatpickr` |
| **Build & Obfuscation** | Node.js, Tailwind CLI, `build.js` (`cheerio ^1.2.0`, `fs-extra ^11.3.5`, `javascript-obfuscator ^5.4.3`), `jimp ^1.6.1` |
| **Backend (Serverless)** | Firebase Cloud Functions v2 (`firebase-functions ^7.0.0`, `firebase-admin ^13.6.0`, Node.js `24`) |
| **Database & Storage** | Cloud Firestore (`asia-south2`), Firebase Storage |
| **Auth & Security** | Firebase Authentication (Email/Password + Google Sign-In), Firebase App Check (`ReCaptchaEnterpriseProvider`), Firestore & Storage Rules |
| **Notifications & PWA** | Firebase Cloud Messaging (FCM Web Push), Service Worker (`public/firebase-messaging-sw.js`), Web App Manifest (`public/manifest.json`) |
| **External APIs** | `football-data.org` v4 API, `@google-analytics/data ^6.1.0` (GA4 Data API), Google Analytics 4 (`gtag.js`), Google News RSS |
| **Testing** | Jest (`^30.4.2`), `firebase-functions-test` (`^3.4.1`) |

---

## System Architecture

```mermaid
flowchart LR
    User["Browser / Installed PWA"] --> Hosting["Firebase Hosting (dist/)"]
    User --> SDK["Firebase Client SDK\n(Auth, App Check, Firestore, Storage, FCM)"]
    Hosting -->|"SPA fallback (**)"| Index["dist/index.html"]
    Hosting -->|"/api/football"| CF1["footballDataProxy"]
    Hosting -->|"/api/ga-stats"| CF2["gaStatsProxy"]
    Hosting -->|"/api/news"| CF3["newsProxy"]
    SDK --> FS[("Cloud Firestore\n(asia-south2)")]
    SDK --> ST[("Firebase Storage\n(/avatars)")]
    FS -->|"onUpdate / onDelete / onWrite / onCreate"| Triggers["Cloud Functions Triggers\n(Scoring & FCM)"]
    Cron["Cloud Scheduler\n(10m / 15m)"] --> Sync["syncFootballDataWC &\nNotification Schedulers"]
    Sync --> FS
    CF1 --> FD["api.football-data.org/v4"]
    CF2 --> GA["Google Analytics Data API"]
    CF3 --> GN["Google News RSS"]
```

---

## Build & Obfuscation Pipeline (`build.js`)

Frontend source files live in `public/`, while Firebase Hosting serves `dist/`. Running `npm run build` executes:

1. **`npm run build:css`:** Compiles `public/input.css` into minified `public/output.css` via Tailwind CSS.
2. **`node build.js`:**
   - Empties `dist/` and copies everything from `public/` into `dist/`.
   - Parses `dist/index.html` with `cheerio`, finds the main `<script type="module">` containing `import { initializeApp }`, and obfuscates it using `javascript-obfuscator` (control-flow flattening, dead-code injection, base64-encoded string array, hex identifiers, `renameGlobals: false` to preserve `window.*` handlers).
   - Obfuscates `<script type="module">` blocks in secondary HTML files (such as `dist/premium.html`).

---

## Hosting Rewrites (`firebase.json`)

| Route | Target | Description |
| :--- | :--- | :--- |
| `/api/football` | `footballDataProxy` | Server-side proxy to `football-data.org` v4 matches API. |
| `/api/ga-stats` | `gaStatsProxy` | Returns 30-day active users by country from GA4 (1-hour CDN cache). |
| `/api/news` | `newsProxy` | Proxies Google News RSS XML for FIFA World Cup 2026 articles. |
| `**` | `/index.html` | Single-page application fallback. |
