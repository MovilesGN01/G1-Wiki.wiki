# Sprint 3 — Connectivity, Concurrency & Data Strategies

---

## 1. Team Information

| Platform | Members |
|----------|--------|
| iOS (Swift) | Edward Camilo Sánchez, , |
| Flutter (Dart) | |

---

## 2. Sprint Overview

Brief description of the functionalities implemented in this sprint.

---

## 3. Features List

# iOS Features — UniRide (Swift)

### iOS (Swift)

| Feature | Description | Category | Author |
|--------|------------|----------|--------|
| Login / Sign In | Email + password authentication via Firebase Auth; validates `@uniandes.edu.co` institutional domain; shows loading state and error alert | Authentication | Camilo Sácnhez|
| User Registration | Multi-step form (name, role, gender, vehicle info); creates Firestore user document via `createUserDocument` Cloud Function | Authentication |  Camilo Sácnhez |
| Session Restoration | Persists `session_logged_in` + `session_user_id` in UserDefaults; rehydrates `UserSession` from Firestore on cold start via `SessionManager` | Authentication |  Camilo Sácnhez |
| Role-Based Navigation | `RidesView` switches between passenger and driver content based on `UserSession.shared.role`; "both" role shows a segmented picker | Authentication |  Camilo Sácnhez |
| Home Dashboard | Displays personalized greeting, weather snapshot, commute forecast text, and navigation shortcuts; loads data on first appear via `.task` | Home | Camilo Sanchez |
| Weather-Aware Commute | Calls `weatherAwareRides` Cloud Function → writes to `analytics_cache/weatherDemand` → reads weather and updates commute forecast text in `HomeView` | Analytics | Camilo Sanchez |
| Available Rides (Marketplace) | Online-first ride list (Firebase primary, CoreData fallback); excludes current user's own rides; shows offline banner when serving cached data | Rides |  Camilo Sácnhez |
| Ride Filtering | Zone picker (menu), minimum rating chips, minimum seats stepper; filters recompute in real time via `filterRides()` and `RideRankingService` | Rides |  Camilo Sácnhez |
| Quick Reserve | In-line reserve button on ride cards; checks duplicate request state from real-time listener and startup snapshot; shows per-card loading spinner | Rides |  Camilo Sácnhez |
| Ride Detail View | Full ride info card: driver name, rating, gender, price, zone, seat count, urgency label; duplicate-request check on appear | Rides |  Camilo Sácnhez |
| Ride Reservation | Calls `createRideRequest` Cloud Function; handles `.success`, `.alreadyRequested`, and `.failure` result cases | Rides |  Camilo Sácnhez |
| My Requests (Passenger) | Real-time Firestore listener for the current passenger's requests; drives "Request already sent" / "Ride completed" disabled button states | Rides |  Camilo Sácnhez |
| Create Ride (Driver) | Form with origin/destination (via `LocationSearchService`), zone, departure time, seats, and price in COP; saves coordinates to Firestore on success | Driver |  Camilo Sácnhez |
| Offline Ride Creation | Offline-first write: attempts Firebase first; on network failure saves to CoreData with `status = "pending"` and a local UUID; shows "Saved Offline" alert | Offline | Camilo Sanchez |
| Pending Ride UI | Shows orange "Pending" badge and "Will sync when online" label for unsynced rides; disables "Start Ride" and "View Requests" until synced | Driver | Camilo Sanchez |
| SyncManager (Eventual Sync) | Iterates `status = "pending"` CoreData rows on screen appear; pushes each to Firebase; deletes on success; surfaces expired rides as user alerts | Offline | Camilo Sanchez |
| Expired Ride Alerts | `RidesView` shows "Ride Not Created" alert for pending rides whose departure time passed before connectivity was restored; consumed one at a time | Offline | Camilo Sanchez |
| Finish Ride | Calls `finishRide` Cloud Function; marks passenger requests completed; triggers `updateUserAnalytics` so recommendation data is refreshed immediately | Driver | Camilo Sánchez |
| Personalized Recommendations | Calls `updateUserAnalytics` + reads `user_analytics/{userId}` from Firestore; filters active rides; served from `NSCache` on repeat visits within the same session | Analytics | Camilo Sanchez |
| AI Chatbot (Gemini) | Sends user messages to Gemini API via `chatbot` Cloud Function; renders chat bubbles in real time; floating button accessible from any tab | AI | Camilo Sanchez |
| CoreData Offline Cache | Programmatic `NSManagedObjectModel` (no `.xcdatamodeld`); caches Firebase ride list to disk; `NSBatchDeleteRequest` preserves `status = "pending"` rows | Storage | Camilo Sanchez |
| NSCache (In-Memory) | `CacheService` wraps `NSCache<NSString, NSArray>` with 100-entry / 5 MB limits; caches recommended rides per session; skips Cloud Function call on hit | Storage | Camilo Sanchez |
| Key-Value Storage (UserDefaults) | `SessionManager` persists session across app restarts; cross-validates UserDefaults flag with `Auth.auth().currentUser` to avoid stale sessions | Storage |   Camilo Sácnhez |
| Offline Banner | Animated slide-in banner in `RidesView` when `isOffline = true`; fires when CoreData fallback activates; dismissed automatically when fresh data arrives | Offline | Camilo Sanchez |


---

### Flutter (Dart)

| Feature | Description | Category | Author |
|--------|------------|----------|--------|
| | | | |

---

## 4. Business Questions (BQ)

### iOS (Swift)

#### BQ 1
- Description:
- Data Source:
- Pipeline:
- Visualization:
- Author:

#### BQ 2
- Description:
- Data Source:
- Pipeline:
- Visualization:
- Author:

---

### Flutter (Dart)

#### BQ 1
- Description:
- Data Source:
- Pipeline:
- Visualization:
- Author:

#### BQ 2
- Description:
- Data Source:
- Pipeline:
- Visualization:
- Author:

---

## 5. Multi-threading / Concurrency Strategy

### iOS (Swift)
- Tools used:
- Where applied:
- Why:
- Author:

### Flutter (Dart)
- Tools used:
- Where applied:
- Why:
- Author:

---

## 6. Local Storage Strategy

### iOS (Swift)
- Technology:
- What is stored:
- When used:
- Author:

### Flutter (Dart)
- Technology:
- What is stored:
- When used:
- Author:

---

## 7. Caching Strategy

### iOS (Swift)
- Structure:
- What is cached:
- Why:
- Author:

### Flutter (Dart)
- Structure:
- What is cached:
- Why:
- Author:

---

## 8. Eventual Connectivity Strategy (General)

- Approach (online-first / offline-first):
- Role of local storage:
- Sync mechanism:
- Author:

---

## 9. Eventual Connectivity per View

### iOS (Swift)

#### View 1 — [Name]
- Offline behavior:
- Online behavior:
- Data source:
- Sync:
- Author:

#### View 2 — [Name]
- Offline behavior:
- Online behavior:
- Data source:
- Sync:
- Author:

#### View 3 — [Name]
- Offline behavior:
- Online behavior:
- Data source:
- Sync:
- Author:

#### View 4 — [Name]
- Offline behavior:
- Online behavior:
- Data source:
- Sync:
- Author:

---

### Flutter (Dart)

#### View 1 — [Name]
- Offline behavior:
- Online behavior:
- Data source:
- Sync:
- Author:

#### View 2 — [Name]
- Offline behavior:
- Online behavior:
- Data source:
- Sync:
- Author:

#### View 3 — [Name]
- Offline behavior:
- Online behavior:
- Data source:
- Sync:
- Author:

#### View 4 — [Name]
- Offline behavior:
- Online behavior:
- Data source:
- Sync:
- Author:

---

## 10. Eventual Connectivity Scenarios

### Scenario 1 — Offline Read
- Description:
- Behavior:
- Strategy:
- Author:

### Scenario 2 — Offline Write
- Description:
- Behavior:
- Strategy:
- Author:

### Scenario 3 — Sync After Connectivity
- Description:
- Behavior:
- Strategy:
- Author:

### Scenario 4 — Expired Data
- Description:
- Behavior:
- Strategy:
- Author:

### Scenario 5 — Network Failure
- Description:
- Behavior:
- Strategy:
- Author:

---

## 11. Testing & Validation

- Devices:
- Scenarios tested:
- Results:
- Author:

---

## 12. Design Decisions

- Key decisions:
- Trade-offs:
- Limitations:
- Author:

---

## 13. Conclusion

- Summary: