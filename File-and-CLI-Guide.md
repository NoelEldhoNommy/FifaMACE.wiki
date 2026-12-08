# File & CLI Guide

## Repository Structure

### Root Directory
| File | Purpose |
| :--- | :--- |
| `package.json` / `package-lock.json` | Root dependencies (`cheerio`, `fs-extra`, `javascript-obfuscator`, `jimp`, `tailwindcss`) and npm scripts (`test`, `build`, `build:css`, `env:staging`, `env:prod`). |
| `firebase.json` | Firebase Hosting (`dist/`), Firestore rules/indexes, Storage rules, Functions codebase, and API rewrites. |
| `.firebaserc` | Default Firebase project alias (`YOUR_FIREBASE_PROJECT_ID`). |
| `firestore.rules` / `firestore.indexes.json` | Firestore security rules and `polls` composite index. |
| `storage.rules` / `cors.json` | Storage avatar rules and GCS CORS config. |
| `tailwind.config.js` | Tailwind content paths (`./public/**/*.{html,js}`). |
| `build.js` | Copies `public/` -> `dist/` and obfuscates module `<script>` tags. |
| `switch_env.js` | Toggles `appId` (`prod` vs `staging`) across HTML and CLI scripts. |
| `DESIGN.md` | UI color/surface/typography token specification. |
| `doc.md` | Reference web push SDK setup notes. |

### `public/` (Frontend Source)
| Path | Purpose |
| :--- | :--- |
| `public/index.html` | Main SPA (Landing, Bracket, Dashboard, Live Hub, Leaderboard, Admin Console, Modals). |
| `public/premium.html` | Donater / supporter contribution page (`donations` collection + UPI/QR flow). |
| `public/legal.html` | Privacy Policy & Terms of Service. |
| `public/404.html` | Custom 404 page. |
| `public/firebase-messaging-sw.js` | FCM background push listener and PWA cache (`fifa-mace-v3`). |
| `public/manifest.json` | Web app manifest referencing `public/AppIcons/`. |
| `public/input.css` / `public/output.css` | Tailwind input and compiled CSS. |
| `public/promo-d.html` / `public/promo-m.html` | Desktop (`728x90`) and mobile (`320x50`) ad iframe pages. |
| `public/ads/ad-banner.js` | Adblock probe (`window.__adsLoaded = true`). |
| `public/googlecbada1c51626dd50.html` | Google Search Console verification file. |
| `public/AppIcons/` & media assets | Logos, sponsor images, OG images, `background.mp4`, iOS/Android icons. |

### `functions/` (Backend & Admin Tools)
| Path | Purpose |
| :--- | :--- |
| `functions/index.js` | All 14 Cloud Functions v2 exports. |
| `functions/utils/pointsCalculator.js` | Pure scoring calculation engine. |
| `functions/tests/*.test.js` | Jest unit & integration tests. |
| `functions/.env.example` | Template for `FOOTBALL_DATA_API_KEY` and `GA_PROPERTY_ID`. |
| `functions/manage_user_polls.js` | Interactive CLI for managing a user's predictions & MotM picks. |
| `functions/clone_env.js` | Copies `polls`, `predictions`, and `userProfiles` between `appId` prefixes. |
| `functions/recalc.js` | Local script to deduplicate predictions and recalculate scores. |
| `functions/cleanup_dupes.js` | Deletes duplicate `pollId_userId` prediction docs (keeps latest). |
| `functions/check_polls.js` / `check_preds.js` / `fix_poll.js` | Diagnostic/fix utilities for polls and predictions. |
| `functions/test_recalc.js` / `test_sync.js` / `run.js` | Manual CLI testers for weekly champions and `football-data.org` sync. |
| `functions/scrape_now.js` / `upload_mock.js` / `native_stats_dump.json` | Puppeteer scraper for `native-stats.org` and Firestore uploader. |
| `functions/debug_user.js` / `debug_user_stats.js` / `dump_all.js` | User score/stats audit and full collection dumpers. |
| `functions/get_top_performers.js` / `get_consistent_performers.js` | Console leaderboards by total score and hit rate. |

### Root Utility & One-Off Scripts
- **Asset scripts:** `fix-icon.js`, `resize.ps1`, `fix_banner.ps1`, `check.ps1`.
- **Historical HTML/Ad patch scripts:** `add_map_ad.js`, `cache_buster.js`, `check.js`, `fix.js`, `fix_ads.js`, `fix_banner.js`, `fix_cors.js`, `fix_errors.js`, `fix_landing_banners.js`, `fix_wrappers.js`, `merge_sw.js`, `patch_ads.js`, `patch_sandbox.js`, `remove_ad_loader.js`, `remove_cors.js`, `remove_iframes.js`, `replace_ads.js`, `update_flags.js`, `update_mobile_ad_size.js`.
- **Debug/Test helpers:** `scratch.mjs`, `scratch_test.js`, `test.js`, `test_dom.js`, `test_errors.js`, `temp_bracket.txt`.

---

## Running Local Admin CLI Scripts

1. Authenticate locally with Application Default Credentials:
   ```powershell
   gcloud auth application-default login
   ```
   *(Or set `$env:GOOGLE_APPLICATION_CREDENTIALS="path\to\service-account.json"`.)*
2. Run from inside `functions/`:
   ```powershell
   cd functions
   node manage_user_polls.js   # Interactive attendance, prediction & MotM editor
   node recalc.js              # Deduplicate predictions & recompute all scores
   node clone_env.js           # Clone data from prod to staging
   node cleanup_dupes.js       # Remove duplicate predictions only
   node dump_all.js            # Print profiles, polls, and predictions summary
   ```
   For `functions/check_polls.js` and `functions/test_recalc.js`, set `$env:FIREBASE_PROJECT_ID` (defaults to `YOUR_FIREBASE_PROJECT_ID`). For `fix.js` and `functions/debug_user.js`, set `$env:TARGET_USER_EMAIL`.
