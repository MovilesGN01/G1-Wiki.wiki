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

---

### Scenario 4 — Expired Data

- **Description:** A driver created a ride offline (Scenario 2) but connectivity was not restored before the ride's `departureTime` passed.
- **Behavior:** On the next `syncAndRefresh()` call, `SyncManager` checks `Date() >= ride.departureTime`. The expired ride is deleted from CoreData (`deleteRide(id:)`) and added to the returned `[Ride]` array. `DriverRidesViewModel` appends a message to `expiredRideMessages`. `RidesView` surfaces a **"Ride Not Created"** alert: `"<origin> → <destination>" could not be created — it expired while offline.` Alerts are consumed one at a time via `dismissExpiredMessage()`.
- **Strategy:** Departure-time check inside `SyncManager.syncPendingRides()`. Expired rides are cleaned up proactively rather than silently accumulating in CoreData.
- **Author:** Camilo Sanchez

---

### Scenario 5 — Network Failure Mid-Session

- **Description:** The passenger was browsing normally and the network drops while `loadFullRideState()` is running (requests or history fetch in progress).
- **Behavior:** `FirestoreService.fetchPassengerRequestsResult` and `fetchRideHistoryResult` return `Result.failure(error)`. In `PassengerRidesViewModel`, the `if case .success` branches are skipped — CoreData is not overwritten. `requestedRideIds` and `completedRideIds` remain populated from Phase 1 (the CoreData pre-load that ran before the Firebase attempt). The passenger continues to see correct button states. No alert is shown for this case — the offline banner from the ride list fetch covers the context.
- **Strategy:** Result-based Firebase calls with a 3-phase load pattern: (1) CoreData immediately, (2) Firebase in parallel, (3) CoreData update only on `.success`. Network failure at Phase 2 leaves Phase 1 data intact.
- **Author:** Camilo Sanchez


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