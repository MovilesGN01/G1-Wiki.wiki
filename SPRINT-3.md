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

---

### iOS (Swift)

---

### BD Local Relacional — CoreData (10 pts)

**Technology:** CoreData (`NSPersistentContainer`, programmatic `NSManagedObjectModel`)

**What is stored:**

| Entity | Fields | Purpose |
|--------|--------|---------|
| `RideEntity` | id, driverId, driverName, driverRating, driverGender, origin, destination, zone, departureTime, seatsAvailable, status, price, originLat, originLng, destinationLat, destinationLng, createdAt | Ride list cache (passenger read) + offline write buffer (driver, `status = "pending"`) |
| `RideRequestEntity` | id, rideId, passengerId, passengerName, driverId, status, requestTime | Passenger's active requests — drives "Reserve" button disabled state offline |
| `RideHistoryEntity` | id, rideId, passengerId, driverId, origin, destination, zone, completedAt, passengerRating, driverRating | Passenger's completed rides — drives "Ride completed" button state offline |

**When used:**

*RideEntity:*
- **Read path (passenger):** when `CloudFunctionsService.getAllAvailableRides` fails, `RideLocalDataSource.fetchRides()` serves the cached list as fallback via `RideRepository.fetchAllRides(onSuccess:onFallback:)`
- **Write path (driver, offline):** when `CloudFunctionsService.createRide` fails, `RideLocalDataSource.savePendingRide(_:)` persists the ride locally with `status = "pending"`
- **Cache refresh:** every successful Firebase fetch calls `RideLocalDataSource.saveRides(_:)`, which batch-deletes non-pending rows and inserts fresh data
- **Sync path:** `SyncManager.syncPendingRides()` reads pending rows, pushes them to Firebase, and deletes them on success

*RideRequestEntity + RideHistoryEntity:*
- **Phase 1 (instant):** on `loadFullRideState()`, `RideLocalDataSource.fetchPassengerRequests(for:)` and `fetchRideHistory(for:)` are read immediately — the "Reserve" / "Ride completed" button states are correct from the first frame, even offline
- **Phase 2 (online refresh):** Firebase is attempted in parallel via `FirestoreService.fetchPassengerRequestsResult` and `fetchRideHistoryResult` — both return `Result<[T], Error>` so network failure is distinguishable from "user has no data"
- **On `.success`:** CoreData is updated via `savePassengerRequests(for:)` / `saveRideHistory(for:)` (batch delete + re-insert filtered by `passengerId`) and the UI is updated
- **On `.failure`:** CoreData data from Phase 1 is kept; UI is unchanged

**Files:**
- `CoreData/PersistenceController.swift` — owns the `NSPersistentContainer`; model built in `makeModel()` (3 entities)
- `CoreData/RideEntity.swift` — `NSManagedObject` subclass (17 attributes)
- `CoreData/PassengerCacheEntities.swift` — `RideRequestEntity` (7 attributes) + `RideHistoryEntity` (10 attributes)
- `CoreData/RideLocalDataSource.swift` — all CRUD operations including `savePassengerRequests`, `fetchPassengerRequests`, `saveRideHistory`, `fetchRideHistory`
- `CoreData/RideRepository.swift` — orchestrates online-first load and offline-first create using `RideLocalDataSource`
- `CoreData/SyncManager.swift` — consumes pending `RideEntity` rows and pushes to Firebase
- `Services/FirestoreService.swift` — `fetchPassengerRequestsResult` + `fetchRideHistoryResult` (Result-based overloads)
- `ViewModels/PassengerRidesViewModel.swift` — 3-phase load: CoreData first → Firebase parallel → CoreData update on success

**Author:** Camilo Sanchez

---

### Preferences / UserDefaults (5 pts)

**Technology:** `UserDefaults.standard` (key-value persistence, survives app termination and restarts)

**What is stored:**

| Key | Type | Value |
|-----|------|-------|
| `session_logged_in` | `Bool` | `true` when the user has an active authenticated session |
| `session_user_id` | `String` | Firebase UID of the authenticated user |

**When used:**
- **On login:** `SessionManager.isLoggedIn.didSet` writes both keys to `UserDefaults` as soon as Firebase Auth succeeds
- **On logout:** `session_user_id` is removed; `session_logged_in` is set to `false`
- **On cold start:** `SessionManager.init()` reads both keys and cross-validates against `Auth.auth().currentUser` — if the Firebase token has expired, `shouldLogin` is `false` regardless of the stored flag, preventing stale sessions
- **Session restoration:** if `shouldLogin == true`, `SessionManager.restoreSessionIfNeeded()` uses the stored `session_user_id` to fetch the full user profile from Firestore and populate `UserSession.shared` (name, role, gender, etc.) before any view appears

**Files:**
- `Services/SessionManager.swift` — all read/write logic for `UserDefaults`; exposes `isLoggedIn` and `isRestoring` as `@Published` properties

**Author:** Camilo Sanchez

---

### BD Llave / Valor — NSCache (Caching — 10 pts rubric Caching)

> Note: `NSCache` is an **in-memory** key-value store. It does not persist to disk and is evicted on app termination or under memory pressure. It contributes to the **Caching** rubric category, not Local Storage. Documented here for completeness.

**Technology:** `NSCache<NSString, NSArray>` (thread-safe, auto-evicting in-memory dictionary)

**What is stored:**
- Filtered `[Ride]` arrays keyed by a string identifier (e.g. `"recommendations"`)
- Entries are valid for the entire session; no TTL enforced

**Configuration:**
- `countLimit = 100` — max 100 entries before the OS evicts oldest
- `totalCostLimit = 5 * 1024 * 1024` (5 MB) — total memory budget

**When used:**
- `RecommendationsViewModel.loadRecommendations()` checks the cache before issuing any Firebase call. On a **hit**, rides are returned immediately with zero network cost. On a **miss**, the full `updateUserAnalytics` → `fetchRecommendedRides` pipeline runs and the result is stored in the cache
- `refreshRecommendations()` explicitly invalidates the cache entry and forces a fresh fetch

**Files:**
- `Services/CacheService.swift` — singleton wrapping `NSCache`; exposes `rides(forKey:)`, `setRides(_:forKey:)`, `invalidate(forKey:)`, `invalidateAll()`
- `ViewModels/RecommendationsViewModel.swift` — only consumer; checks cache on every `loadRecommendations()` call

**Author:** Camilo Sanchez

---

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