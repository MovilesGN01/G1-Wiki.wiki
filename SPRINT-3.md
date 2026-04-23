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
  How does chatbot performance vary across different hours of the day in terms of response time and failure rate?

- Data Source:
  Raw API logs stored in Firestore (`api_logs` collection), including fields such as responseTimeMs, success, and timestamp.

- Pipeline:
  Firestore → BigQuery (via Firebase Extension "Stream Firestore to BigQuery") → SQL transformation (BigQuery View `api_logs_clean`) → Looker Studio.
  
  In BigQuery, raw JSON data is parsed and transformed into structured columns (responseTimeMs, success, hour_colombia). The timestamp is adjusted to the local timezone (America/Bogota) to ensure accurate time-based analysis.

- Visualization:
  Dashboard built in Looker Studio including:
  - Line chart: Average response time by hour
  - Line chart: Failure rate by hour
  - Bar chart: Total calls by hour
  - KPI cards: total calls, average response time, and failure rate

- Author:
  Camilo Sánchez

- Dashboard:
[View Dashboard](https://datastudio.google.com/s/uTwL1D5K3Tc)

#### BQ 2
- Description:
- Data Source:
- Pipeline:
- Visualization:
- Author:

---

### Flutter (Dart)

BQ8
Business Question:
What is the percentage of female user adoption and ride frequency after the introduction of the in-app emergency button and verified badge system during early morning and late-night hours?

Justification (Why Type 3?):
This question is type 3 because it evaluates the in-app emergency button actually changes user behavior. It measures adoption and frequency before vs after implementation, and its answer helps us to determine the relevance of the feature based on if it had a real impact on the app usage.

TYPE

#### BQ 8
- Description:
- Data Source:
- Pipeline:
- Visualization:
- Author: Andres Felipe Garcia

#### BQ 2
- Description:
- Data Source:
- Pipeline:
- Visualization:
- Author:

---

## 5. Multi-threading / Concurrency Strategy

---

### iOS (Swift)

---

**Tools used:**

| Tool | Purpose |
|------|---------|
| `async/await` + `Task {}` | Bridges callback-based Firebase services into structured concurrency; used across all data-layer calls |
| `withCheckedContinuation` | Wraps legacy completion-handler APIs (CloudFunctionsService, FirestoreService) into `async` functions without rewriting the service layer |
| `async let` | Fires multiple independent Firebase calls simultaneously and waits for all to finish in a single `await` |
| `@MainActor` / `await MainActor.run {}` | Guarantees UI-bound `@Published` properties are always mutated on the main thread from async contexts |
| `context.perform {}` | Executes CoreData reads/writes on the correct context thread (background for writes, view context for reads) |
| `DispatchQueue.main.async` | Used in Firestore real-time listener callbacks (pre-async code paths that deliver on background threads) |

---

**Where applied:**

### 1. `RideRepository.fetchAllRides` — `Task` + `withCheckedContinuation`

```swift
Task {
    let result: Result<[Ride], Error> = await withCheckedContinuation { continuation in
        cloudService.getAllAvailableRides { result in
            continuation.resume(returning: result)
        }
    }
    switch result {
    case .success(let rides):
        await localSource.saveRides(rides)          // background write
        await MainActor.run { onSuccess(rides) }    // main thread callback
    case .failure:
        let cached = await localSource.fetchRides()
        await MainActor.run { onFallback(cached) }
    }
}
```
`withCheckedContinuation` bridges the Firebase callback into async/await. The `Result` type distinguishes network failure from an empty response, enabling the CoreData fallback.

---

### 2. `RideRepository.createRideOfflineFirst` — `Task` + `withCheckedContinuation` + `await MainActor.run`

```swift
Task {
    let rideId: String? = await withCheckedContinuation { continuation in
        cloudService.createRide(...) { continuation.resume(returning: $0) }
    }
    if let rideId {
        await MainActor.run { completion(rideId, false) }
        return
    }
    await localSource.savePendingRide(localRide)    // background write
    await MainActor.run { completion(localId, true) }
}
```
The completion block is always called on the main thread via `await MainActor.run` regardless of which branch (online/offline) executes.

---

### 3. `SyncManager.syncPendingRides` — `async func` + sequential `await`

```swift
func syncPendingRides() async -> [Ride] {
    let pending = await localSource.fetchPendingRides()
    for ride in pending {
        if Date() < ride.departureTime {
            let rideId = await pushToFirebase(ride)   // withCheckedContinuation inside
            if rideId != nil { await localSource.deleteRide(id: ride.id) }
        } else {
            await localSource.deleteRide(id: ride.id)
            expired.append(ride)
        }
    }
    return expired
}
```
Each pending ride is pushed and confirmed sequentially before moving to the next, guaranteeing that a failed push leaves the ride in CoreData for the next sync attempt.

---

### 4. `PassengerRidesViewModel.loadFullRideState` — `async let` parallel execution

```swift
Task { @MainActor [weak self] in
    // Phase 1: CoreData immediately (last known state)
    let cachedRequests = await localSource.fetchPassengerRequests(for: userId)
    let cachedHistory  = await localSource.fetchRideHistory(for: userId)
    self.requestedRideIds = Set(cachedRequests.map(\.rideId))
    self.completedRideIds = Set(cachedHistory.map(\.rideId))

    // Phase 2: Firebase in parallel
    async let rqTask   = fetchRequestsResult(userId: userId)
    async let histTask = fetchHistoryResult(userId: userId)
    let (rqResult, histResult) = await (rqTask, histTask)   // both suspend simultaneously

    // Phase 3: update CoreData + UI only on success
    if case .success(let requests) = rqResult { ... }
    if case .success(let history)  = histResult { ... }
}
```
`async let` is the key concurrency primitive here: the two Firebase calls are dispatched at the same time instead of chained. The `Task { @MainActor }` annotation ensures all `@Published` mutations happen on the main thread without explicit `DispatchQueue.main.async` calls.

---

### 5. `SessionManager.restoreSessionIfNeeded` — `@MainActor` async + `withCheckedContinuation`

```swift
@MainActor
func restoreSessionIfNeeded() async {
    defer { isRestoring = false }
    await withCheckedContinuation { continuation in
        FirestoreService.shared.loadUser(userId: userId) { _ in
            continuation.resume()
        }
    }
}
```
`@MainActor` on the function declaration guarantees the `isRestoring` toggle happens on the main thread. `defer` ensures the spinner is always cleared even if the Firestore call errors.

---

### 6. `RideLocalDataSource` — `context.perform {}` on background contexts

```swift
func saveRides(_ rides: [Ride]) async {
    let context = persistence.newBackgroundContext()   // off main thread
    await context.perform {
        // NSBatchDeleteRequest + bulk insert
        try? context.save()
    }
}

func fetchRides() async -> [Ride] {
    let context = persistence.viewContext             // main thread context, but...
    return await context.perform {                    // ...perform dispatches to its queue
        let entities = (try? context.fetch(request)) ?? []
        return entities.map { Ride(entity: $0) }
    }
}
```
All CoreData writes use `newBackgroundContext()` to avoid blocking the main thread. All reads use the view context via `context.perform {}`, which dispatches to the context's own serial queue. `automaticallyMergesChangesFromParent = true` on the view context ensures background saves surface to the UI automatically.

---

**Why:**

- **`async/await` over callbacks:** eliminates callback pyramids and makes error propagation explicit. Each data-layer call reads as a straight sequence of steps.
- **`withCheckedContinuation` instead of rewriting services:** Firebase SDK uses completion handlers. Wrapping them preserves the existing service layer while making it compatible with structured concurrency.
- **`async let` for parallel Firebase calls:** requests and ride history are independent — fetching them sequentially wastes round-trip time. `async let` halves the latency of `loadFullRideState`.
- **`@MainActor` + `await MainActor.run`:** SwiftUI requires `@Published` mutations on the main thread. Using `@MainActor` at the declaration level is safer than scattering `DispatchQueue.main.async` blocks, which can be forgotten.
- **Background CoreData contexts:** CoreData's `NSPersistentContainer` is not thread-safe by default. Writes on background contexts prevent UI freezes during batch operations (e.g., `NSBatchDeleteRequest` on hundreds of cached rides).
**Author:** Camilo Sanchez
---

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

### Flutter (Dart)
- Technology:
- What is stored:
- When used:
- Author:

---

## 7. Caching Strategy

---

### iOS (Swift)

---

**Structure:**

`CacheService` is a singleton that wraps `NSCache<NSString, NSArray>`.  
`NSCache` is a thread-safe, in-memory dictionary managed by the OS — it auto-evicts entries under memory pressure without any explicit cleanup code required.

```swift
final class CacheService {
    static let shared = CacheService()

    private let rideCache = NSCache<NSString, NSArray>()

    private init() {
        rideCache.countLimit = 100           // max 100 entries
        rideCache.totalCostLimit = 5 * 1024 * 1024  // 5 MB total budget
    }

    func rides(forKey key: String) -> [Ride]? {
        rideCache.object(forKey: key as NSString) as? [Ride]
    }

    func setRides(_ rides: [Ride], forKey key: String) {
        rideCache.setObject(rides as NSArray, forKey: key as NSString)
    }

    func invalidate(forKey key: String) {
        rideCache.removeObject(forKey: key as NSString)
    }

    func invalidateAll() {
        rideCache.removeAllObjects()
    }
}
```

**Files:**
- `Services/CacheService.swift` — owns the `NSCache` instance; exposes read, write, and invalidation API
- `ViewModels/RecommendationsViewModel.swift` — only consumer; checks cache on every `loadRecommendations()` call

---

**What is cached:**

| Key | Type | Content |
|-----|------|---------|
| `"recommendations"` | `[Ride]` | Filtered list of recommended rides for the current user (excludes `completed` and `in_progress` rides) |

The cache stores the **result** of the full recommendations pipeline — not raw Firestore documents. By the time data enters the cache, it has already been filtered and is ready to render.

---

**Why:**

The recommendations pipeline is expensive:

```
loadRecommendations()
  → CloudFunctionsService.updateUserAnalytics()   ← writes to user_analytics (Cloud Function)
  → FirestoreService.fetchRecommendedRides()      ← reads user_analytics + fetches each ride doc
  → filter (exclude completed / in_progress)
  → [Ride] array published to UI
```

`updateUserAnalytics` is a callable Cloud Function that rewrites the `user_analytics/{userId}` document on every call. Invoking it on every tab visit:
- wastes Firebase quota (1 write + N reads per open)
- adds 1–3 seconds of visible latency
- is unnecessary when the user's ride history hasn't changed since the last fetch

With `NSCache`, a user who opens the Recommendations tab twice in the same session pays the Firebase cost only **once**. On the second open, `loadRecommendations()` finds the cached `[Ride]` array and returns immediately — no spinner, no network call.

```swift
func loadRecommendations() {
    guard let userId = Auth.auth().currentUser?.uid else { return }

    // Cache hit → serve immediately, skip entire pipeline
    if let cached = cache.rides(forKey: cacheKey) {
        recommendedRides = cached
        return
    }

    // Cache miss → run full pipeline, then populate cache
    isLoading = true
    CloudFunctionsService.shared.updateUserAnalytics { [weak self] in
        guard let self else { return }
        FirestoreService.shared.fetchRecommendedRides(userId: userId) { rides in
            DispatchQueue.main.async {
                let filtered = rides.filter {
                    $0.status != "completed" && $0.status != "in_progress"
                }
                self.cache.setRides(filtered, forKey: self.cacheKey)  // populate cache
                self.recommendedRides = filtered
                self.isLoading = false
            }
        }
    }
}

func refreshRecommendations() {
    cache.invalidate(forKey: cacheKey)  // force-evict → next call runs full pipeline
    loadRecommendations()
}
```
**Author:** Camilo Sácnhez
---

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

### Flutter (Dart)
 
- **Approach:** Online-first with a two-layer local fallback. Every read operation attempts Firestore first. On network failure, the app falls back to an in-session LRU cache (RAM), then to a persistent SQLite database on disk. Write operations that cannot reach Firestore are stored in a `pending_operations` table and replayed automatically when connectivity is restored.
 
- **Role of local storage:**
 
  | Layer | Technology | Scope | Purpose |
  |---|---|---|---|
  | L1 — Session cache | `LRUCache<String, List<RideModel>>` (in-memory, `LinkedHashMap`, capacity 50) | App session | Avoid redundant Firestore reads for the same query within a session |
  | L2 — Persistent cache | SQLite via `sqflite` (`rides` table) | Across sessions | Serve the last known ride list when Firestore is unreachable on cold start |
  | L3 — Session preferences | `SharedPreferences` | Across sessions | Persist session token (`userId`) and last known weather snapshot |
  | L4 — Write buffer | SQLite (`pending_operations` table) | Across sessions | Queue offline write operations (e.g., reserve ride) for later sync |
 
- **Sync mechanism:** `ConnectivityService` exposes a `Stream<bool>` backed by `connectivity_plus`. `SyncManager` listens to this stream and calls `processPending()` every time the status transitions from offline → online. Each row in `pending_operations` is executed against Firestore exactly once; on success the row is deleted; on failure the `retry_count` is incremented (max 3 attempts before the row is discarded to prevent stale data).
 
- **Key design decisions:**
  1. **Online-first over offline-first:** UniRide's ride data changes in near real-time (seats decrement per reservation). Serving stale data by default would cause more user frustration than a brief spinner. Online-first guarantees freshness when the network is available.
  2. **Two-layer cache (LRU + SQLite) over a single layer:** The LRU cache covers repeated within-session access with zero I/O overhead (~microseconds). SQLite covers cross-session cold-start access (~milliseconds). Each layer has a different cost profile; combining them is more efficient than relying on only one.
  3. **Pending operations queue over silent discard:** A ride reservation is a high-stakes action. Discarding it silently offline would destroy trust. The queue gives the user assurance that the action will be executed, and the SnackBar communicates the status explicitly.
 
- **Author:** Andres Felipe Garcia

---

---

## 9. Eventual Connectivity per View

### iOS (Swift)

---

#### View 1 — RidesView (Passenger Mode)

- **Offline behavior:** Serves the last cached ride list from CoreData (`RideLocalDataSource.fetchRides()`). An animated banner — "Viewing rides offline" — slides in from the top. The "Reserve" button shows the correct disabled state immediately because `requestedRideIds` and `completedRideIds` are pre-populated from `RideRequestEntity` and `RideHistoryEntity` in CoreData before any Firebase call is attempted.
- **Online behavior:** `RideRepository.fetchAllRides(onSuccess:onFallback:)` contacts Firebase first. On success, CoreData is refreshed (`saveRides`), the banner disappears, and the ride list updates. Requests and history are fetched in parallel via `async let` and CoreData is updated on success.
- **Data source:** Online → Firebase (`getAllAvailableRides` Cloud Function). Offline → CoreData (`RideEntity`, `RideRequestEntity`, `RideHistoryEntity`).
- **Sync:** No sync needed for the read path — data flows from Firebase to CoreData on every successful fetch. The offline banner clears automatically when connectivity returns and `onSuccess` fires.
- **Author:** Camilo Sanchez

---

#### View 2 — RidesView (Driver Mode) / DriverRidesSectionView

- **Offline behavior:** Pending rides created while offline are read immediately from CoreData (`RideLocalDataSource.fetchPendingRides()`) and displayed above the Firebase rides. Each pending ride shows an orange **"Pending"** badge and the label **"Will sync when online"** instead of action buttons. "Start Ride" and "View Requests" are disabled until the ride is confirmed in Firebase.
- **Online behavior:** A Firestore real-time listener (`listenToDriverRides`) delivers the driver's Firebase rides. `syncAndRefresh()` runs in the background: pending CoreData rides are pushed to Firebase, confirmed rides are deleted from CoreData, and the Firestore listener picks up the newly created real ride.
- **Data source:** Online → Firestore real-time listener. Offline → CoreData (`RideEntity` where `status = "pending"`).
- **Sync:** `SyncManager.syncPendingRides()` triggered by `DriverRidesViewModel.startListening()` on every screen appear. Each pending ride is pushed via `CloudFunctionsService.createRide`; deleted from CoreData only on confirmed success.
- **Author:** Camilo Sanchez

---

#### View 3 — CreateRideView

- **Offline behavior:** The driver fills the form and taps "Create". `RideRepository.createRideOfflineFirst` attempts Firebase first. If the network call returns `nil` (failure), the ride is saved to CoreData with `status = "pending"` and a local UUID as its id. A **"Saved Offline"** alert is shown, then the sheet dismisses. No data is lost.
- **Online behavior:** `CloudFunctionsService.createRide` succeeds, returns a Firebase ride id, coordinates are saved to Firestore, and the driver is navigated to `DriverRequestsView` for the new ride.
- **Data source:** Online → Firebase Cloud Function (`createRide`). Offline → CoreData (`RideEntity`, `status = "pending"`).
- **Sync:** Handled by `SyncManager` the next time the driver opens the Rides screen (see View 2).
- **Author:** Camilo Sanchez

---

#### View 4 — RecommendationsView

- **Offline behavior (with prior session):** `CacheService` serves the `[Ride]` array cached from the previous network fetch. No spinner, no Firebase call — the list appears instantly.
- **Offline behavior (first session, cold cache):** `updateUserAnalytics` Cloud Function fails silently. `isLoading` stays `true` until the call times out, then the empty state ("No recommendations yet") is shown. There is no explicit offline message — this is a known limitation.
- **Online behavior:** `updateUserAnalytics` refreshes `user_analytics/{userId}`, then `fetchRecommendedRides` reads the updated `recommendedRides[]` array and fetches each ride from `rides/`. The result is filtered and stored in `CacheService` for the session.
- **Data source:** Online → Firebase (`user_analytics` + `rides` collections). Session cache → `CacheService` (NSCache, RAM only).
- **Sync:** N/A — read-only view. Cache is invalidated explicitly via `refreshRecommendations()`.
- **Author:** Camilo Sanchez

---

## 10. Eventual Connectivity Scenarios

---
### iOS (Swift)

### Scenario 1 — Offline Read

- **Description:** The passenger opens the app with no internet connection. The app has been used before and rides are stored in CoreData.
- **Behavior:** `RideRepository.fetchAllRides` attempts `CloudFunctionsService.getAllAvailableRides`, which returns `Result.failure`. The fallback branch reads `RideLocalDataSource.fetchRides()` and calls `onFallback([Ride])`. `PassengerRidesViewModel` sets `isOffline = true`, triggering the animated offline banner in `RidesView`. The passenger sees the last known ride list. `requestedRideIds` and `completedRideIds` are populated from `RideRequestEntity` and `RideHistoryEntity` in CoreData, so button states are correct. When connectivity returns and `onSuccess` fires, the banner disappears and the list updates.
- **Strategy:** Online-first with CoreData fallback. Firebase is always tried first; CoreData is only read when Firebase fails. `Result<[Ride], Error>` distinguishes network error from an empty response.
- **Author:** Camilo Sanchez

---

### Scenario 2 — Offline Write

- **Description:** The driver has no internet and creates a new ride from `CreateRideView`.
- **Behavior:** `RideRepository.createRideOfflineFirst` calls `CloudFunctionsService.createRide`, which returns `nil` (network failure). A local `Ride` struct is built with `status = "pending"` and a UUID as `id`. `RideLocalDataSource.savePendingRide(_:)` persists it to CoreData on a background context. `CreateRideViewModel` receives `completion(localId, savedOffline: true)` on the main thread, sets `rideSavedOffline = true`, and a **"Saved Offline"** alert dismisses the form. The ride appears immediately in `DriverRidesSectionView` with a "Pending" badge.
- **Strategy:** Offline-first write buffer. The `status` field acts as a sync-state marker (`"pending"` is never used by Firebase). `saveRides(_:)` uses `NSPredicate(format: "status != %@", "pending")` so cache refreshes never delete unsynced rides.
- **Author:** Camilo Sanchez

---

### Scenario 3 — Sync After Connectivity

- **Description:** The driver created one or more rides while offline (Scenario 2). They re-open the app or navigate to the Rides screen with connectivity restored.
- **Behavior:** `DriverRidesViewModel.startListening()` calls `syncAndRefresh()`, which runs `SyncManager.shared.syncPendingRides()`. For each `status = "pending"` row in CoreData where `Date() < ride.departureTime`: `CloudFunctionsService.createRide` is called. On a non-nil response (success), `RideLocalDataSource.deleteRide(id:)` removes the local row. The Firestore real-time listener (`listenToDriverRides`) picks up the newly created ride and adds it to `myRides`. The "Pending" badge disappears and action buttons reappear.
- **Strategy:** Idempotent SyncManager triggered on screen appear. Rides are only deleted from CoreData after a confirmed Firebase success response. Failed pushes (still offline) are left in CoreData for the next attempt.
- **Author:** Camilo Sanchez


### Flutter (Dart)
 
The following screens cover the complete navigation graph of the UniRide Flutter app. Every screen has an individual `OfflineBanner` widget that slides in from the top (40px height, `AnimatedContainer` with 300ms duration); there is no global offline message at the app level.
 
---
 
#### Screen 1 — LoginScreen (`features/auth/login_screen.dart`)
 
- **Offline behavior:**
  - The "Iniciar Sesión" button is disabled (greyed out) while `ConnectivityService.isOnline()` returns `false`.
  - A `SnackBar` is displayed: *"Login requires an internet connection."*
  - The user cannot bypass this screen offline because Firebase Authentication requires a network call (`signInWithEmailAndPassword`).
  - **Exception — session already active:** if the user has a valid session stored in `SharedPreferences` (`session_user_id` key), `AuthViewModel` detects this on app start and navigates directly to `/home` without re-authenticating. In this case, `LoginScreen` is never shown, even offline.
- **Online behavior:**
  - `AuthViewModel.signIn(email, password)` calls `FirebaseAuthRepository.signIn()` → Firebase Auth → Firestore user document load → navigates to `/home`.
- **Data source:**
  - Online → Firebase Auth + Firestore `users/{uid}`.
  - Session restore → `SharedPreferences` (`session_user_id`).
- **Sync:** N/A — authentication is strictly online. The only "offline path" is session restoration from SharedPreferences, which requires no sync.
- **Author:** Andres Felipe Garcia
---
 
#### Screen 2 — HomeScreen (`features/home/home_screen.dart`)
 
The Home screen aggregates three independent data sources, each with its own offline strategy.
 
- **Offline behavior:**
  - `OfflineBanner` slides in at the top of the screen.
  - **Rides carousel ("Available Now"):** served from the SQLite `rides` table via `FirebaseRideRepository.getAvailableRidesWithFallback()`. The carousel shows the last-fetched rides. If SQLite is also empty (first-ever launch offline), the section shows an empty state: *"No rides available — check your connection."*
  - **Weather chip and banner:** `WeatherViewModel.loadWeather()` catches the network exception and returns `WeatherData.defaultData` (Sunny, 0% precipitation, `willRainSoon = false`). The weather chip shows `"-- °C"` and the rain warning banner is hidden. The last successful weather JSON is also persisted in `SharedPreferences` (`last_weather` key); if available, it is shown instead of the default.
  - **Recurring routes section:** `AuthViewModel.loadRecurringRoutes()` reads `rideHistory` from Firestore. Offline, this call fails silently and the section shows *"No recent routes"* without an error state.
  - The `_SearchCard` GPS auto-fill (`LocationUtils.detectZone()`) is hardware-based and works offline normally.
- **Online behavior:**
  - `RideViewModel.loadAvailableRides()` fetches from Firestore, updates LRU cache and SQLite in the background.
  - `WeatherViewModel.loadWeather()` calls Open-Meteo API, updates `SharedPreferences` with the new JSON.
  - `AuthViewModel.loadRecurringRoutes()` fetches `rideHistory` from Firestore.
  - All three calls are fired in parallel from `initState` via `addPostFrameCallback`.
- **Data source:**
  - Online → Firestore (`rides` collection) + Open-Meteo API + Firestore (`rideHistory`).
  - Offline → SQLite (`rides` table) + `SharedPreferences` (`last_weather`) + empty state.
- **Sync:** On reconnect, `ConnectivityService` listener triggers `RideViewModel.loadAvailableRides()` which refreshes both caches. `WeatherViewModel.startAutoRefresh()` fires at the next 15-minute interval.
- **Author:** Andres Felipe Garcia
---
 
#### Screen 3 — AvailableRidesScreen (`features/rides/available_rides_screen.dart`)
 
This is the highest-stakes screen for connectivity, as it combines reads (ride list), user interactions (search, filters, ranking), and writes (reserve).
 
- **Offline behavior — reads:**
  - `OfflineBanner` slides in (red: *"No connection — showing saved data"* if SQLite fallback, amber: *"Cached data — refreshing..."* if LRU hit).
  - `RideViewModel.loadAvailableRides()` → `getAvailableRidesWithFallback()` → LRU miss → Firestore fails → SQLite `fetchAll()` → `RideViewModel.isFromCache = true`.
  - The search (`_onSearch`) and chip filter (`_applyChipFilter`) work entirely on the in-memory `_filteredRides` list, regardless of whether it came from Firestore or SQLite. No additional network call is made.
  - The ranking algorithm (`RideRankingService.rankAndFilter()`) runs on the cached list. Results are functionally correct but may not reflect the most current seat counts or new rides posted since the last sync.
  - If SQLite is also empty (first launch offline): `_filteredRides` is empty and the empty state is shown: *"No rides found. Connect to the internet to load available rides."*
- **Offline behavior — reserve:**
  - The user taps "Reserve" on a `_RideCard`.
  - `RideViewModel.reserveRide()` catches the Firestore exception.
  - `SyncManager.enqueue('reserve_ride', jsonEncode({'rideId': id, 'userId': uid}))` inserts a row in `pending_operations`.
  - A `SnackBar` is shown: *"Reservation saved — it will be confirmed when you reconnect."*
  - The ride card visually reflects the pending state (the Reserve button shows a loading indicator briefly, then disables with label *"Pending"*).
- **Online behavior:**
  - Firestore call succeeds → LRU and SQLite updated.
  - `reserveRide()` calls the Firestore transaction (decrement `seatsAvailable`, create `passengers/{id}` sub-document).
  - On success, `loadAvailableRides()` is called to refresh the list (seat count updated).
- **Data source:**
  - Online → Firestore `rides` collection.
  - Offline → L1 LRU cache → L2 SQLite `rides` table.
  - Write offline → SQLite `pending_operations` table.
- **Sync:** `SyncManager.processPending()` is triggered by the ConnectivityService listener. Each `reserve_ride` entry calls `FirebaseRideRepository.reserveRide(rideId, userId)`. On success, the row is deleted. On failure (max 3 retries), the row is discarded and a `SnackBar` notifies the user: *"A pending reservation could not be confirmed — the ride may no longer be available."*
- **Author:** Andres Felipe Garcia
---
 
#### Screen 4 — RideDetailsScreen (`features/rides/ride_details_screen.dart`)
 
- **Offline behavior:**
  - `OfflineBanner` is shown at the top of the screen.
  - **In `develop` branch (data via `state.extra`):** The ride data is passed in-memory from `AvailableRidesScreen` via `context.go('/rides/details', extra: {...})`. Because no new Firestore call is made on screen open, this screen is **fully readable offline** as long as the user arrived from the cached ride list. All sections (driver info, trip summary, meeting points, vehicle details) render from the in-memory map.
  - **In `main` branch (data via `RideDetailsViewModel.load(rideId)`):** The ViewModel calls `FirebaseRideRepository.getRideDetails(rideId)`. If offline, this fails and the screen shows an error state: *"Cannot load ride details — check your connection."*
  - **Reserve ("Reserve seat" button):** same write-queue strategy as Screen 3. If offline, the reservation is enqueued in `pending_operations` and a SnackBar confirms.
  - **Chat button:** shows SnackBar *"Chat unavailable offline."*
- **Online behavior:**
  - `develop`: data is already in memory; no Firestore call.
  - `main`: `RideDetailsViewModel.load(rideId)` fetches the `RideDetailsModel` from Firestore.
  - `reserve()` calls the Firestore transaction; on success, navigates back or shows confirmation.
- **Data source:**
  - `develop` → in-memory `Map<String, dynamic>` from `AvailableRidesScreen`.
  - `main` → Firestore `rides/{rideId}` document.
  - Reserve offline → SQLite `pending_operations`.
- **Sync:** same as Screen 3 — `SyncManager.processPending()` handles queued reserve operations.
- **Author:** Andres Felipe Garcia
---
 
#### Screen 5 — NfcAccessScreen (`features/nfc/nfc_access_screen.dart`)
 
NFC is one of the few features in UniRide that uses local hardware rather than network data, making its offline behavior unique.
 
- **Offline behavior:**
  - `OfflineBanner` is shown.
  - **`develop` branch (simulated NFC):** The scan is a 2-second `Timer` simulation with no network dependency. The full flow (ready → scanning → authorized) completes normally offline. `_AccessPassCard` reads from `AuthViewModel.currentUser`, which is already in memory from login.
  - **`main` branch (real NFC hardware):** `NfcService.scan()` reads the physical NFC tag — this works offline because it uses the device hardware, not the network. However, `NfcVerificationService.verifyTag(tagId)` calls the Cloud Run endpoint `https://verifynfc-u4aratg3tq-uc.a.run.app` via HTTP POST. If offline, this call fails and the screen shows: *"Identity verified locally — online confirmation unavailable."* The user sees the `authorized` visual state but with a warning badge indicating the server could not confirm the tag.
  - The screen never blocks the user from navigating away.
- **Online behavior:**
  - `develop`: timer completes, status transitions to `authorized`.
  - `main`: NFC hardware reads the tag → `NfcVerificationService.verifyTag(tagId)` → `{"authorized": true}` → `authorized` state.
- **Data source:**
  - NFC scan → local device hardware (NFC Manager).
  - Verification → Online: Cloud Run HTTP endpoint. Offline: degraded (local-only).
  - User display data → in-memory (`AuthViewModel.currentUser`).
- **Sync:** N/A — NFC verification is stateless. There is no queuing for failed verifications.
- **Author:** Daniel Alfonso Rudas Bohorquez
---
 
#### Screen 6 — ProfileScreen (`features/profile/profile_screen.dart`)
 
- **Offline behavior:**
  - `OfflineBanner` is shown.
  - User data (name, email, role, `reputationScore`, `driverRating`, `verified`) is served from `AuthViewModel.currentUser`, which was loaded from Firestore at login time and is kept in memory for the duration of the session. The profile screen is **fully readable offline** — no additional Firestore call is made on screen open.
  - The "NFC Access" button navigates to `NfcAccessScreen` (Screen 5), which has its own offline behavior described above.
  - No write operations are currently implemented on `ProfileScreen`.
- **Online behavior:**
  - Same as offline — the screen reads from the in-memory `AuthViewModel.currentUser`. The data is only refreshed if the user re-logs in.
- **Data source:** In-memory (`UserModel` stored in `AuthViewModel.currentUser`).
- **Sync:** N/A — read-only from memory. A future improvement would be to refresh the profile from Firestore on screen appear; for now this is not implemented (noted as technical debt in the codebase).
- **Author:** Andres Felipe Garcia
---
 
#### Screen 7 — CommunityScreen (`features/community/community_screen.dart`)
 
- **Offline behavior:**
  - The screen currently renders a static placeholder ("Community" text). There are no Firestore calls or network dependencies.
  - The screen is fully functional offline.
  - `OfflineBanner` is shown as a consistent UI signal across all screens, even when data is not affected.
- **Online behavior:** Identical to offline — the screen has no live data yet.
- **Data source:** None (static UI).
- **Sync:** N/A.
- **Note:** Community features (e.g., posts, groups) are planned for a future sprint. When implemented, the eventual connectivity strategy will follow the same online-first + SQLite fallback pattern described in this document.
- **Author:** Andres Felipe Garcia
---
 
#### Screen 8 — Chatbot (bottom sheet — `features/chatbot/presentation/chatbot_sheet.dart`)
 
- **Offline behavior:**
  - The chatbot floating button (`Icons.smart_toy_outlined`) remains visible and tappable.
  - On open, if `ConnectivityService.isOnline()` returns `false`:
    - The message input field is disabled.
    - The send button is disabled and greyed out.
    - A static message is shown in the chat area: *"Assistant unavailable — please check your internet connection."*
  - The chat history displayed on screen (messages already in the `ChatbotController._messages` list) remains visible. Previous messages in the session are readable.
  - No messages are queued for later delivery. Chatbot interactions are inherently real-time and stateless; queuing would produce out-of-context responses.
- **Online behavior:**
  - `ChatbotController.sendMessage(text)` calls `ChatbotService` via Firebase Functions (`httpsCallable('chatbot')`) or the Cloud Run endpoint.
  - The assistant response is appended to `_messages` and the `ListView` scrolls to the bottom.
- **Data source:**
  - Online → Firebase Cloud Functions / Cloud Run (external LLM inference).
  - Offline → in-memory session history only (read-only).
- **Sync:** N/A — conversational turns are not queued.
- **Author:** Andres Felipe Garcia
---
 
## 10. Eventual Connectivity Scenarios
 
### Flutter (Dart)
 
---
 
#### Scenario 1 — Offline Read: LRU → SQLite Fallback
 
- **Description:** The passenger opens the app or navigates to `AvailableRidesScreen` with no internet connection. The app has been previously used and the SQLite `rides` table is populated.
- **Step-by-step behavior:**
  1. `RideViewModel.loadAvailableRides()` sets `isLoading = true`, calls `FirebaseRideRepository.getAvailableRidesWithFallback()`.
  2. `LRUCache.get('available_rides')` → miss (session cache empty after cold start).
  3. `FirebaseRideRepository.getAvailableRides()` throws a network exception (no connectivity).
  4. Catch block calls `RideDao.fetchAll()` → returns cached `List<RideModel>` from SQLite.
  5. `LRUCache.put('available_rides', cachedRides)` — populates session cache from SQLite.
  6. `RideViewModel.isFromCache = true`, `isLoading = false`, `notifyListeners()`.
  7. **UI:** `OfflineBanner` shows amber: *"Cached data — showing saved rides"*. Ride list renders normally. Filter chips and search work on cached data.
- **When connectivity returns:**
  - `ConnectivityService` stream emits `true`.
  - `RideViewModel.invalidateAndReload()` → LRU cleared → Firestore call succeeds → SQLite and LRU updated → banner disappears.
- **Strategy applied:** Online-first with two-layer fallback (LRU → SQLite).
---
 
#### Scenario 2 — Offline Write: Pending Reservation Queue
 
- **Description:** The passenger selects a ride in `AvailableRidesScreen` and taps "Reserve" while offline.
- **Step-by-step behavior:**
  1. `RideViewModel.reserveRide(rideId, userId)` calls `FirebaseRideRepository.reserveRide()`.
  2. Firestore transaction fails (no connectivity) → exception caught.
  3. `SyncManager.enqueue('reserve_ride', jsonEncode({'rideId': rideId, 'userId': userId, 'timestamp': now}))`.
  4. `DatabaseHelper` inserts row into `pending_operations` table: `{id: uuid, type: 'reserve_ride', payload: json, created_at: ms, retry_count: 0}`.
  5. `SnackBar` shown: *"Reservation saved — will be confirmed when you reconnect."*
  6. Reserve button disables on the card (label: *"Pending"*).
- **When connectivity returns:**
  1. `ConnectivityService` stream emits `true` → `SyncManager.processPending()` runs.
  2. Reads all rows from `pending_operations`.
  3. For each `type == 'reserve_ride'`: calls `FirebaseRideRepository.reserveRide(rideId, userId)`.
  4. **Success:** deletes row from `pending_operations`. `SnackBar`: *"Your reservation for [ride] was confirmed."*
  5. **Failure (seats no longer available or network still unstable):** increments `retry_count`. At `retry_count >= 3`, the row is deleted and `SnackBar` shown: *"A pending reservation could not be completed — the ride may no longer be available."*
- **Strategy applied:** Offline-first write buffer (write queue in SQLite `pending_operations`).
---
 
#### Scenario 3 — Cold Start Offline: Session Restoration
 
- **Description:** The user had previously logged in, closed the app, and reopens it while offline (e.g., in the TransMilenio tunnel).
- **Step-by-step behavior:**
  1. `main.dart` initializes `AuthViewModel`. `FirebaseAuthRepository` checks `SharedPreferences` for `session_user_id`.
  2. Key exists and is non-empty → `AuthViewModel` sets `currentUser` from the in-memory `UserModel` reconstructed from the stored ID.
  3. Router redirects from `/` (LoginScreen) to `/home` (HomeScreen) without showing LoginScreen.
  4. **HomeScreen `initState`:**
     - `RideViewModel.loadAvailableRides()` → Firestore fails → SQLite fallback → rides shown with `OfflineBanner`.
     - `WeatherViewModel.loadWeather()` → Open-Meteo fails → reads `SharedPreferences['last_weather']` → `WeatherData` shown from last known values (or `WeatherData.defaultData` if key absent).
     - `AuthViewModel.loadRecurringRoutes()` → Firestore fails silently → section shows empty state.
  5. The user can navigate across all tabs, view cached ride data, and use NFC without needing connectivity.
- **When connectivity returns:**
  - Background refresh fires across all three data sources. Banners disappear. SQLite and LRU updated.
- **Strategy applied:** Session persistence (SharedPreferences) + online-first with SQLite fallback on cold start.

