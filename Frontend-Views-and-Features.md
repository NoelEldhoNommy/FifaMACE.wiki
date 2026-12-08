# Frontend Views & Features

The frontend is built as a dark-themed (`#07080a` canvas, `#0d0d0d` surface, `#242728` hairlines) single-page application in `public/index.html`, paired with standalone supporter, legal, and 404 pages.

---

## 1. Landing View (`#view-landing`)
- **Hero & Live Match Hub Preview:** Quick tournament overview and live upcoming/recent fixtures synced from `liveStats/WC`.
- **Interactive Knockout Bracket:** Pan-and-zoom tournament bracket powered by `@panzoom/panzoom`.
- **World Player Distribution Map:** Interactive `jsVectorMap` rendering 30-day country user counts fetched from `/api/ga-stats`.
- **FIFA World Cup News:** Cached RSS feed fetched via `/api/news` and stored briefly in `localStorage`.
- **Rules, Scoring & Community:** Point breakdown, WhatsApp group links, and footer legal/contact links.

---

## 2. User Dashboard (`#view-dashboard`)

<img width="1861" height="972" alt="FIFA MACE User Dashboard" src="https://github.com/user-attachments/assets/78b88032-dd98-4236-b88f-bfbab30a9460" />

- **Matches (`#tab-matches`):**
  - Submit predictions (`A`, `B`, or `Draw`) with exact scores (`scoreA`, `scoreB`).
  - For knockout matches ending in a draw, predict penalty shootout scores (`penScoreA`, `penScoreB`).
  - Pick 1st, 2nd, and 3rd priority Man of the Match (MotM) players by team & jersey number.
  - Real-time countdowns and automatic lock enforcement at `closeTime` (`+1 hour` grace for Donaters).
- **Live Hub (`#tab-livehub`):** Full fixture list, group standings tables, and top scorers synced every 10 minutes.
- **Leaderboard (`#tab-leaderboard`):**
  - Paginated global and departmental rankings with search (`loadMoreLeaderboard`).
  - Weekly Champions showcase (`liveStats/weeklyChampions`).
  - User inspection modal and shareable PNG stat card generator (`html2canvas` via `#modal-export`).
- **Feedback (`#tab-feedback`):** Submit bug reports or feature suggestions to Firestore.
- **Donater / Premium (`#tab-premium` & `public/premium.html`):**
  - `+1 hour` post-close prediction grace window.
  - One-time prediction edit (`usedOneTimeEdit`) after deadline.
  - Custom profile card gradients/badges, avatar uploads to Firebase Storage (`/avatars/{userId}`), and Web Push opt-in.
  - Standalone supporter contribution page (`public/premium.html`) with donation logging (`donations` collection) and UPI/QR payment UI.

---

## 3. Authentication & Profile Modals (`#modal-auth`, `#modal-profile`)
- Sign in / sign up with **Email & Password** or **Google Sign-In**.
- Profile management for display name, department, and semester/year.
- **Data Privacy Tools:** Export personal profile & predictions as CSV (`exportUserData`) or permanently delete account & data (`deleteUserAccount` callable).

---

## 4. Admin Console (`#view-admin`)

<img width="1862" height="980" alt="FIFA MACE Admin Console" src="https://github.com/user-attachments/assets/93e175a6-96f8-4864-8758-215ec7c39c7d" />

Visible only when `userProfiles/{uid}.isAdmin === true`:
- **Poll Management:** Create polls (with Flatpickr `closeTime` & knockout toggle), publish/unpublish, delete, or resolve results (winner, score, `FT`/`AET`/`PEN`, penalty score, MotM winner).
- **Participants & Donations:** Search users, view/edit/delete individual predictions (`#modal-admin-participant`, `#modal-admin-edit-pred`), toggle Donater status, and review donation records.
- **Announcements & Feedback:** Post/delete announcements and filter/manage feedback submissions.
- **Notifications:** Configure automated push templates (`new_poll`, `closing_poll`, `grace_period`), send instant broadcasts, or schedule custom notifications.
- **Maintenance Actions:** Trigger server-side score recalculation (`adminRecalcScores`) or selective database resets (`adminResetData`).

---

## 5. PWA & Service Worker (`public/firebase-messaging-sw.js`)
- Registers FCM background message handling (`onBackgroundMessage`) and notification click routing.
- Caches core shell assets (`CACHE_NAME = 'fifa-mace-v3'`) for same-origin `GET` requests.
- `public/ads/ad-banner.js` exposes `window.__adsLoaded = true` for client-side adblock checks.
