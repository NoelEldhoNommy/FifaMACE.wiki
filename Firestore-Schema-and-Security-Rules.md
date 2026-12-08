# Firestore Schema & Security Rules

## Collection Hierarchy

### Top-Level Public Stats
- **`liveStats/WC`**: Updated every 10 minutes by `syncFootballDataWC` with `{ lastUpdated, nextMatches, recentMatches, standings, scorers }`.
- **`liveStats/weeklyChampions`**: Updated after poll resolution by `recalcWeeklyChampions()` with `{ champions: [{ userId, name, polls }], updatedAt }`.

### Environment-Scoped App Data
All user and match data lives under:
```
artifacts/{appId}/public/data/...
```
where `{appId}` is `fifa-predictions-app` (production) or `fifa-predictions-staging` (staging).

| Collection | Document Key | Purpose & Key Fields |
| :--- | :--- | :--- |
| `userProfiles` | `{uid}` | `displayName`, `email`, `department`, `semester`, `score`, `isAdmin`, `isPremium`, `pushEnabled`, `fcmToken`, `correctPredictions`, `perfectPredictions`, `resolvedPredictions`, `lockedPredictions`, custom card style/avatar fields. |
| `polls` | Auto ID | `teamA`, `teamB`, `closeTime`, `status` (`draft` \| `published` \| `resolved`), `isKnockout`, `result` (`A` \| `B` \| `Draw`), `finalScoreA`, `finalScoreB`, `matchEndedIn`, `penScoreA`, `penScoreB`, `motmTeam`, `motmJersey`, `newNotified`, `closeNotified`, `graceNotified`. |
| `predictions` | Auto ID | `userId`, `pollId`, `selection` (`A` \| `B` \| `Draw`), `scoreA`, `scoreB`, `penScoreA`, `penScoreB`, `motm1Team`/`Jersey`, `motm2Team`/`Jersey`, `motm3Team`/`Jersey`, `usedOneTimeEdit`, `status`, `pointsAwarded`, `isCorrect`, `isPerfect`, `timestamp`. |
| `announcements` | Auto ID | Admin broadcast announcements (`message`, timestamp). |
| `feedbacks` | Auto ID | User-submitted `category` (`Feature Suggestion` \| `Bug`), `message`, WhatsApp/contact metadata. |
| `donations` | Auto ID | Supporter submissions from `premium.html` (`name`, `email`, `phone`, `amount >= 20`, `userId`, `status`, `submittedAt`). |
| `notificationAutomations` | `new_poll`, `closing_poll`, `grace_period` | Admin-configured `enabled`, `title`, `body`, `timeBeforeCloseMinutes`, `timeAfterCloseMinutes`. |
| `customNotifications` | Auto ID | Instant or scheduled (`scheduledTime`) FCM broadcasts (`title`, `body`, `sent`, `sentAt`, `sentCount`). |
| `settings` | Config ID | Publicly readable, admin-writable app settings. |
| `quizzes` / `quizResponses` | Auto ID | Trivia data (cleared by `adminResetData` / `deleteUserAccount`). |

---

## Composite Indexes (`firestore.indexes.json`)
- Collection group `polls`: `status ASC`, `closeTime ASC` (used by `notifyGracePeriodPolls` range queries).

---

## Security Rules (`firestore.rules` & `storage.rules`)

### Firestore Rules (`firestore.rules`)
- **`liveStats`**: Public read; server/Admin SDK writes only.
- **`userProfiles`**:
  - Public read (powers leaderboards).
  - Create allowed only for `request.auth.uid == userId` with `score == 0`, `isAdmin == false`, `isPremium == false`, and zeroed prediction counters.
  - Update allowed for owner **only if** `affectedKeys()` does not touch `score`, `isAdmin`, `isPremium`, `correctPredictions`, `perfectPredictions`, or `resolvedPredictions`.
- **`polls`**: Public read; Admin-only write.
- **`predictions`**:
  - Public read.
  - Create/Update/Delete allowed for owner **only while** `isPollOpen(pollId)` is true (`status == 'published'` and `request.time < closeTime + extraTime`, where `extraTime` is `1 hour` for `isPremium == true` and `0` otherwise).
  - Updates after deadline are also allowed once for `isPremium == true` users via `isOneTimeEditValid(...)` when transitioning `usedOneTimeEdit` from `false` to `true` within the `+1 hour` window.
  - Validates `scoreA >= 0`, `scoreB >= 0`, `selection in ['A', 'B', 'Draw']`, and optional `motmTeam`/`motmJersey` types.
- **`donations`**: Authenticated create with `amount >= 20`; immutable for non-admins (read/update/delete restricted to admins).
- **`feedbacks`**: Authenticated create (`Feature Suggestion` | `Bug`); read/write restricted to admins.
- **`notificationAutomations` & `customNotifications`**: Admin-only read/write.
- **Staging Helper:** `isAdmin()` includes a staging-only bypass for `test@preview.com` when `appId == 'fifa-predictions-staging'`.

### Storage Rules (`storage.rules`)
- `/avatars/{userId}`: Public read; owner-only write limited to `< 2 MB` and `image/*` content types.
