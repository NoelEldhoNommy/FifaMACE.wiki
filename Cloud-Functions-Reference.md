# Cloud Functions Reference

All serverless functions are implemented with **Firebase Functions v2** (Node.js 24) in `functions/index.js`.

---

## HTTP Endpoints (`onRequest` with `cors: true`)

| Function | Hosting Rewrite | Env Vars Required | Behavior |
| :--- | :--- | :--- | :--- |
| `footballDataProxy` | `/api/football` | `FOOTBALL_DATA_API_KEY` | Forwards query params to `https://api.football-data.org/v4/matches` with `X-Auth-Token`. |
| `gaStatsProxy` | `/api/ga-stats` | `GA_PROPERTY_ID` | Uses `BetaAnalyticsDataClient` (`@google-analytics/data`) to fetch 30-day `totalUsers` grouped by `country`, filters zero/`(not set)`, sorts descending, and sets `Cache-Control: public, max-age=3600, s-maxage=3600`. |
| `newsProxy` | `/api/news` | *(None)* | Fetches FIFA World Cup 2026 RSS XML from Google News (`hl=en-IN&gl=IN`). |

---

## Scheduled Jobs (`onSchedule`)

| Function | Schedule | Behavior |
| :--- | :--- | :--- |
| `syncFootballDataWC` | `every 10 minutes` | Fetches competition `2000` matches, standings, and scorers from `api.football-data.org/v4` using `FOOTBALL_DATA_API_KEY`, formats dates in `Asia/Kolkata` (`IST`), and writes to `liveStats/WC`. |
| `notifyClosingPolls` | `every 15 minutes` | Reads `notificationAutomations/closing_poll` and sends FCM push notifications for open polls within `timeBeforeCloseMinutes` (default `60m`), setting `closeNotified: true`. |
| `notifyGracePeriodPolls` | `every 15 minutes` | Reads `notificationAutomations/grace_period` and sends FCM reminders for polls inside the post-close Donater window, setting `graceNotified: true`. |
| `processScheduledNotifications` | `every 15 minutes` | Dispatches due `customNotifications` docs (`sent == false` and `scheduledTime <= now`) and marks `sent: true`, `sentAt`, `sentCount`. |

---

## Firestore Triggers

| Function | Trigger Path & Event | Behavior |
| :--- | :--- | :--- |
| `onPollUpdate` | `artifacts/{appId}/public/data/polls/{pollId}` (`onDocumentUpdated`) | Sends FCM if `draft -> published`; calculates/applies score deltas on `resolved` (and triggers `recalcWeeklyChampions`); reverts points/stats if reverted from `resolved`. |
| `onPollDelete` | `artifacts/{appId}/public/data/polls/{pollId}` (`onDocumentDeleted`) | Deletes orphaned predictions for the poll and decrements affected `userProfiles` stats/scores in batches. |
| `onPollPublished` | `artifacts/{appId}/public/data/polls/{pollId}` (`onDocumentWritten`) | Sends FCM notification using `notificationAutomations/new_poll` template variables (`{teamA}`, `{teamB}`) when newly published. |
| `onCustomNotificationCreated` | `artifacts/{appId}/public/data/customNotifications/{notifId}` (`onDocumentCreated`) | Immediately sends FCM multicast to all `pushEnabled == true` users unless `scheduledTime` is present. |

*(Stale/invalid FCM tokens returned by `sendEachForMulticast` are automatically cleaned up by deleting `fcmToken` and setting `pushEnabled: false`.)*

---

## HTTPS Callable Functions (`onCall`)

| Function | Auth Requirement | Behavior |
| :--- | :--- | :--- |
| `adminRecalcScores` | Authenticated + `isAdmin === true` | Deduplicates predictions (`pollId_userId`), recalculates all resolved poll points via `calculatePoints()`, and resets/updates every user profile's stats. |
| `adminResetData` | Authenticated + `isAdmin === true` | Supports `resetType`: `'userHistory'` (single user), `'trivia'`, `'predictions'` (clears polls/predictions and zeroes scores), or `'all'` (also deletes non-admin Auth users & profiles). |
| `deleteUserAccount` | Authenticated (self or `isAdmin === true`) | Deletes user from Firebase Auth and removes their `userProfiles`, `predictions`, and `quizResponses` documents. |
