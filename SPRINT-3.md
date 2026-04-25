# Sprint 3 — Connectivity, Concurrency & Data Strategies

---

## 1. Team Information

| Platform | Members |Repo |
|----------|--------|--------|
| iOS (Swift) | Edward Camilo Sánchez, Juan Sebastian Ojeda Romero, Carlos Santoyo |[repo ios](https://github.com/MovilesGN01/GN1-Swift.git)|
| Flutter (Dart) | Andres Felipe Garcia, Daniel Alfonso Rudas |[repo Android](https://github.com/MovilesGN01/GN1-Dart.git)|

> ### Note on iOS Delivery
> 
> Due to Apple Developer Program signing restrictions, a distributable .ipa file is not included. The project has been delivered via source code in this repository.
> 
> **How to review:**
> * The stable version is available in the [Latest Release](https://github.com/MovilesGN01/GN1-Swift/releases/tag/1.0.0).
> * The application can be executed directly from Xcode using any iOS Simulator.
> * I am available for a live demo or to provide a screen recording if a functional validation is required.

---

## 2. Sprint Overview

In this sprint, we focused on implementing connectivity, data management, and analytics capabilities for the application.

Key functionalities include:
- Integration of Firestore with BigQuery using Firebase Extensions to enable real-time data streaming.
- Implementation of an analytics pipeline based on raw API logs (`api_logs`), allowing dynamic computation of performance metrics.
- Creation of a BigQuery view (`api_logs_clean`) to transform nested JSON data into structured fields and adjust timestamps to the local timezone (America/Bogota).
- Development of a dashboard in Looker Studio to visualize chatbot performance, including response time, failure rate, and usage patterns across different hours of the day.
- Application of online-first and eventual consistency strategies to ensure data synchronization and reliability.

These features provide a complete end-to-end pipeline from data generation in the app to real-time analytics and visualization.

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
| GPS Location Service | Uses CoreLocation to obtain real-time user coordinates; manages permission handling and publishes location updates to the app | Sensors / Context-Aware | Carlos Santoyo |
| MapKit Integration | Integrates Apple MapKit for real-world geolocation features including autocomplete, coordinate resolution, and route visualization | External Services | Carlos Santoyo |
| Address Autocomplete | Implements MKLocalSearchCompleter to allow users to input real-world origin and destination addresses in Create Ride flow | External Services / UX | Carlos Santoyo |
| Ride Route Visualization | Uses MKDirections to compute and display real routes between origin and destination in RideInProgressView | Maps / Navigation | Carlos Santoyo |
| Location-Based Ride Creation | Extends ride creation to store geographic coordinates (originLat, originLng, destinationLat, destinationLng) in Firebase | Data Pipeline / Rides | Carlos Santoyo |
| Context-Aware Ride Experience | Adapts app behavior based on user location, enabling dynamic route generation and personalized ride interaction | Context-Aware | Carlos Santoyo |
| Smart Ride Urgency Indicator | Analyzes ride seat availability and classifies rides into urgency levels (Almost Full, Filling Fast, Available) to guide user decisions | Rides | Carlos Santoyo |
| Level Progress Indicator | Calculates the gamification points of a user based on its app usage, and keeps a record of badges won | Gamification | Juan Sebastian Ojeda Romero |
| Leaderboard | Calculates the top 100 users with the most points quantity in the app | Gamification | Juan Sebastian Ojeda Romero | 
| NSCache, UserDefault on Community View | Uses NSCache and UserDefault to save gamification data on the device to load the app without having to download files repeatedly | Gamification | Juan Sebastian Ojeda Romero|
| Hash + Timestamp validation | Calculates a Hash for gamification and leaderboard data. Via timestamp, it checks if it has been changed in the last in the hour, and loads data via cache/local storage to avoid using cloud/API calls | Gamification | Juan Sebastian Ojeda Romero | 

---

### Flutter (Dart)
 
| Feature | Description | Category | Author |
|--------|------------|----------|--------|
| Login / Sign In | Email + password authentication via Firebase Auth; validates `@uniandes.edu.co` institutional domain; shows loading spinner and friendly error messages | Authentication | Andres Felipe Garcia |
| Forgot Password | Dialog that calls `FirebaseAuth.sendPasswordResetEmail`; Firebase sends a branded reset email automatically; no backend code required | Authentication | Andres Felipe Garcia |
| User Registration | Multi-step form (name, email, password, role picker, vehicle plate for drivers); calls `createUserDocument` Cloud Function after Auth account creation; rollback deletes Auth user if CF fails to keep both stores consistent | Authentication | Andres Felipe Garcia |
| Session Restoration | `SharedPreferences` persists `session_user_id`; on cold start `AuthViewModel` detects the key and navigates directly to `/home` skipping LoginScreen; works fully offline | Authentication | Andres Felipe Garcia |
| HomeScreen | Personalized greeting, weather chip, rain warning banner, GPS auto-fill origin via Nominatim reverse geocoding, rides carousel, recurring routes via `getRideRecommendations` CF, Explore Alternatives section | Home | Andres Felipe Garcia |
| Weather Chip & Banner | Calls Open-Meteo API for current temperature, description, and precipitation probability; shows rain warning banner when `willRainSoon = true`; auto-refreshes every 15 min via `Stream` | Home / Context-Aware | Andres Felipe Garcia |
| GPS Reverse Geocoding | Uses `Geolocator` to get device coordinates then calls Nominatim OpenStreetMap API to resolve a human-readable street address; falls back to hardcoded zone detection if API times out | Context-Aware | Andres Felipe Garcia |
| LRU Cache (Rides) | `LRUCache<String, List<RideModel>>` backed by `LinkedHashMap`, capacity 50; serves repeated ride queries within a session with zero network calls; ~100 KB max memory footprint | Caching | Andres Felipe Garcia |
| SQLite Rides Cache | `sqflite` database (`uniride.db`) with `rides` table; populated on every successful Firestore fetch via `RideDao.insertOrReplaceAll()` (batch); served as fallback when offline | Local Storage | Andres Felipe Garcia |
| Ride Expiry Policies | `deleteExpiredRides()` removes rides whose `departure_time < now`; `deleteStaleRides(maxAge: 6h)` removes rides cached more than 6 hours ago; both run at app start via `addPostFrameCallback` | Local Storage | Andres Felipe Garcia |
| SharedPreferences Weather | Last successful `WeatherData` persisted as JSON under key `last_weather_json`; read as fallback when Open-Meteo API fails offline; prevents weather chip from going blank | Local Storage | Andres Felipe Garcia |
| ConnectivityService | Singleton wrapping `connectivity_plus`; exposes `Stream<bool> onStatusChanged` and `Future<bool> isOnline()`; used by all ViewModels to react to network changes in real time | Connectivity | Andres Felipe Garcia |
| OfflineBanner | Reusable `StatelessWidget` with `AnimatedContainer` (300ms, 36px); red when `isOffline`, amber when `isFromCache`, hidden otherwise; placed as first child inside `SafeArea` on each screen | Connectivity | Andres Felipe Garcia |
| SyncManager | Processes SQLite `pending_operations` table on reconnect; retries each operation up to 3 times; discards expired `create_ride` entries whose departure time has passed | Connectivity | Andres Felipe Garcia |
| Firestore Persistence Disabled | `FirebaseFirestore.instance.settings = Settings(persistenceEnabled: false)` ensures our SQLite is the only offline cache, making the strategy fully demonstrable | Connectivity | Andres Felipe Garcia |
| Weather Stream Auto-refresh | `WeatherViewModel.startAutoRefresh()` creates `Timer.periodic(15 min)` that calls `loadWeather()` and emits to `StreamController.broadcast()`; `_WeatherChip` consumes it via `StreamBuilder` | Concurrency | Andres Felipe Garcia |
| Future + Callback Pattern | `OpenMeteoRepository.fetchCurrentWithCallback()` demonstrates the legacy `.then().catchError()` pattern alongside the modern `async/await` variant; called once at boot as fire-and-forget | Concurrency | Andres Felipe Garcia |
| NFC Access Screen | Reads physical NFC tag via `nfc_manager`; calls `verifyNFC` Cloud Function for server-side audit; degrades gracefully offline showing "Verified locally" badge | Context-Aware | Daniel Alfonso Rudas |
| Chatbot Sheet | Floating bottom sheet powered by `chatbot` Cloud Function (Gemini); renders chat bubbles; disables input offline with contextual message | AI | Daniel Alfonso Rudas |
| Available Rides Screen | Lists rides from Firestore with search, zone/rating/seats chip filters, and weather-aware ranking; LRU + SQLite fallback offline; `requestRide` CF for reservations | Rides | Andres Felipe Garcia |
| Ride Details Screen | Full ride info (driver, vehicle, meeting point, seats, price); reserve button calls `requestRide` CF; chat button navigates to driver chat | Rides | Daniel Alfonso Rudas |
| My Bookings Screen | Passenger's active and past ride requests from Firestore; offline shows SQLite `bookings` table with pending badge | Rides | Daniel Alfonso Rudas |
| Active Ride Screen (Passenger) | Real-time Firestore listener on `rides/{id}`; freezes on last-known state when offline; panic button uses local notification (hardware, works offline) | Rides | Daniel Alfonso Rudas |
| Rate Ride Sheet | Post-trip star rating popup; calls rating Cloud Function online; queues in `pending_operations` offline with duplicate-check on sync | Rides | Daniel Alfonso Rudas |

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
How much does local caching reduce average data loading time (ms) when users open the profile view compared to fetching data from the network?

- Data Source:
User profile data from Firebase Firestore (users collection) and locally cached data using UserDefaults.

- Pipeline:
1. When Profile View loads, a timer starts.
2. If cached data exists → load from UserDefaults.
3. If not → fetch from Firebase.
4. Measure elapsed time until UI is populated.
5. Store results locally for comparison.

- Visualization:
Simple comparison displayed in Profile View:
  - Cached load time (ms)
  - Network load time (ms)
  - Percentage improvement

- Author:
Carlos Santoyo

#### BQ 3
- Description:
Among users who completed at least 1 ride in the last 30 days: What is the 30-day retention rate for users with >= 1 badge unlocked versus users with 0 badges?

- Data Source:
User registration date, userId from user collection, userGamification collection, rides collection and Firebase Authentication.

- Pipeline:
1. Firestore collections (users, rides, userGamification, user_analytics) → BigQuery via Firebase Extension
2. BigQuery SQL Views create users_active_30d and gamification_cohorts segmented by badge status
3. Compute retention rates at 30-day checkpoint per segment and calculate gap (with_badges % - without_badges %)

- Visualization:
Looker Studio dashboard displays retention curves, KPI cards, and decision threshold (gap > 15 pp = expand feature)

- Author:
Juan Sebastian Ojeda Romero

---

### Flutter (Dart)

#### BQ 13

**Business Question:**
What are the peak demand corridors (origin zones) with the highest concentration 
of ride requests per week, and which zones could be packaged as route optimization 
intelligence for TransMilenio's feeder bus network?

**Description:**
This question identifies which origin zones generate the most ride requests on 
UniRide, revealing unmet or high-demand corridors that public transit operators 
like TransMilenio could use to plan new feeder bus routes. The answer is an 
aggregated ranking of zones by request volume, updated daily via a scheduled 
Cloud Function. It belongs to Type 4 because the users who generate this data 
receive no direct benefit — the output is a data product valuable to a third 
party (TransMilenio) for infrastructure planning.

**Data Source:**
Firestore collection `analytics_cache`, document `topZones`. Fields used:
- `Zones.Chapinero` — total ride requests originating from Chapinero
- `Zones.Usaquen` — total ride requests originating from Usaquen
- `Zones.Suba` — total ride requests originating from Suba
- `mostDemandedZone` — name of the zone with highest request volume
- `leastDemandedZone` — name of the zone with lowest request volume
- `updatedAt` — timestamp of last aggregation

**Pipeline:**
- **Type:** Batch
- **Frequency:** On-demand via `calculateTopZones` callable Cloud Function
  (v2, us-central1), triggered manually or scheduled
- **Steps:**
  1. `calculateTopZones` Cloud Function reads the `rideRequests` collection 
     in Firestore, groups documents by origin zone, and counts total requests 
     per zone.
  2. Results are written to `analytics_cache/topZones` in Firestore.
  3. The Firebase Extension **Stream Firestore to BigQuery** 
     (`firestore-bigquery-export`, instance `firestore-bigquery-export-pxhe`) 
     automatically streams every write on the `analytics_cache` collection 
     to BigQuery dataset `firestore_export`, table `topZones_raw_changelog` 
     and view `topZones_raw_latest`.
  4. A BigQuery SQL view `bq13_zones_unpivot` transforms the columnar data 
     (one column per zone) into a row-per-zone structure using `UNPIVOT`, 
     making it compatible with Looker Studio chart dimensions.
  5. Looker Studio connects directly to `bq13_zones_unpivot` via the native 
     BigQuery connector and renders the dashboard in real time.

- **Why Batch:** Zone demand aggregation is a historical metric that 
  accumulates over days and weeks. Running this computation on every user 
  request would be wasteful. A batch update on demand is sufficient for 
  the intended use case (weekly report to TransMilenio).
- Visualization: [DashBoard](https://datastudio.google.com/reporting/73dd4f85-f100-45fe-9abf-ce1ea04522da)
- Author: Andres Felipe Garcia

#### BQ 2
#### BQ 2 How does booking conversion behavior evolve over time (from ride view to reservation) and what factors influence whether a user completes a booking or abandons it?
- Description: This question analyzes user behavior between viewing a ride (RideDetailsScreen) and completing a reservation (MyBookings). It helps identify friction points in the booking flow, such as low conversion rates, delays in confirmation, or abandonment patterns.
- Data Source:
    - rideViews (or analytics of RideDetailsScreen interactions)
    - rideRequests (core for MyBookings)
    - rides
- Pipeline: Hybrid
    -Firestore (rideViews, rideRequests) → BigQuery via Firebase Extension
    -BigQuery SQL View joins views and bookings to create bq14_booking_conversion
    -Compute metrics: conversion rate, drop-off rate, avg time to book, status distribution
    -Scheduled query updates results daily
- Visualization: Looker Studio dashboard displays booking funnel (views to bookings), KPI cards (conversion rate, drop-off rate, avg time to book), time series of conversion trends, and booking status distribution.
- Author: Daniel Rudas 
---

## 5. Multi-threading / Concurrency Strategy

---

### iOS (Swift)

---

**Tools used:**

| Tool | Purpose | Author |
|------|---------|---------|
| `async/await` + `Task {}` | Bridges callback-based Firebase services into structured concurrency; used across all data-layer calls | Edward Camilo Sánchez |
| `withCheckedContinuation` | Wraps legacy completion-handler APIs (CloudFunctionsService, FirestoreService) into `async` functions without rewriting the service layer | Edward Camilo Sánchez |
| `async let` | Fires multiple independent Firebase calls simultaneously and waits for all to finish in a single `await` | Edward Camilo Sánchez |
| `@MainActor` / `await MainActor.run {}` | Guarantees UI-bound `@Published` properties are always mutated on the main thread from async contexts | Edward Camilo Sánchez |
| `context.perform {}` | Executes CoreData reads/writes on the correct context thread (background for writes, view context for reads) | Edward Camilo Sánchez |
| `DispatchQueue.main.async` | Used in Firestore real-time listener callbacks (pre-async code paths that deliver on background threads) | Edward Camilo Sánchez |
| `async let` + `withTaskGroup` | Used in Community View to load the profile progress and the leaderboard's data simultaneously | Juan Sebastian Ojeda Romero |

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

### 7. `async let` + `withTaskGroup`

```swift
Task {
        isLoading = true
        defer { isLoading = false }

        guard let userId = Auth.auth().currentUser?.uid else { return }

        async let profileTask: UserGamification? = fetchProfileAsync(userId: userId)
        async let leaderboardTask: [UserGamification] = fetchLeaderboardAsync()

        let (profile, leaderboard) = await (profileTask, leaderboardTask)

        self.gamification = profile
        self.topPlayers = leaderboard
    }
```
```swift
func fetchProfileAsync(userId: String) async -> UserGamification? {
    await withCheckedContinuation { cont in
        facade.fetchGamificationProfile(userId: userId) { profile in
            cont.resume(returning: profile)
        }
    }
}

func fetchLeaderboardAsync() async -> [UserGamification] {
    await withCheckedContinuation { cont in
        facade.fetchLeaderboard { players in
            cont.resume(returning: players)
        }
    }
}
```
It runs profile and leaderboard loading in parallel, waits for both results, and then safely updates the UI state on the main thread.

---

**Why:**

- **`async/await` over callbacks:** eliminates callback pyramids and makes error propagation explicit. Each data-layer call reads as a straight sequence of steps.
- **`withCheckedContinuation` instead of rewriting services:** Firebase SDK uses completion handlers. Wrapping them preserves the existing service layer while making it compatible with structured concurrency.
- **`async let` for parallel Firebase calls:** requests and ride history are independent — fetching them sequentially wastes round-trip time. `async let` halves the latency of `loadFullRideState`.
- **`@MainActor` + `await MainActor.run`:** SwiftUI requires `@Published` mutations on the main thread. Using `@MainActor` at the declaration level is safer than scattering `DispatchQueue.main.async` blocks, which can be forgotten.
- **Background CoreData contexts:** CoreData's `NSPersistentContainer` is not thread-safe by default. Writes on background contexts prevent UI freezes during batch operations (e.g., `NSBatchDeleteRequest` on hundreds of cached rides).
**Author:** Camilo Sanchez
- **`async let` + `withTaskGroup`:** reduces perceived latency and keeps the community view responsive by fetching independent gamification data concurrently instead of sequentially.
**Author:** Juan Sebastian Ojeda Romero
---

### Flutter (Dart)
 
**Tools used:**
 
| Tool | Purpose |
|------|---------|
| `Future + callback` (`.then().catchError()`) | Legacy pattern demonstrated in `OpenMeteoRepository.fetchCurrentWithCallback()`; called at boot as fire-and-forget to show the pattern's evolution |
| `Future + async/await` | All repository and ViewModel methods: `loadWeather()`, `loadAvailableRides()`, `getAvailableRidesWithFallback()`, `signIn()`, `registerUser()`, `createRide()` |
| `StreamController.broadcast()` + `Timer.periodic` | `WeatherViewModel.weatherStream` emits a new `WeatherData` every 15 minutes without user interaction; consumed by `_WeatherChip` via `StreamBuilder` |
| `unawaited()` | SQLite background writes (`_dao.insertOrReplaceAll`) and cache cleanup (`deleteExpiredRides`, `deleteStaleRides`) run without blocking the UI thread |
 
---
 
**Where applied:**
 
### 1. `OpenMeteoRepository.fetchCurrentWithCallback` — Future + callback
 
```dart
// Demonstrates the legacy callback pattern (then/catchError)
// Called once at app boot as a fire-and-forget demo
void fetchCurrentWithCallback({
  required void Function(WeatherData data) onSuccess,
  required void Function(Object error) onError,
}) {
  getCurrentWeather()
    .then(onSuccess)
    .catchError(onError);
}
```
 
Called in `main.dart` as:
 
```dart
OpenMeteoRepository().fetchCurrentWithCallback(
  onSuccess: (data) => debugPrint('[Boot] Weather: ${data.description}'),
  onError: (e) => debugPrint('[Boot] Weather failed: $e'),
);
```
 
This call's result is intentionally discarded — it exists to demonstrate the pattern alongside the modern `async/await` variant in the same codebase.
 
---
 
### 2. `WeatherViewModel.loadWeather` + `getAvailableRidesWithFallback` — Future + async/await
 
```dart
Future<void> loadWeather() async {
  _isLoading = true;
  notifyListeners();
  try {
    _weather = await _repository.getCurrentWeather(); // awaits HTTP call
    _weatherController?.add(_weather!);              // emits to stream
    await _saveWeatherToPrefs(_weather!);             // persists to prefs
  } catch (e) {
    final saved = await _loadWeatherFromPrefs();      // offline fallback
    if (saved != null) {
      _weather = saved;
      _weatherController?.add(_weather!);
    }
  } finally {
    _isLoading = false;
    notifyListeners();
  }
}
```
 
The `async/await` pattern makes the try/catch/finally flow readable as a straight sequence. All three paths (success, prefs fallback, default) are explicit.
 
---
 
### 3. `WeatherViewModel.startAutoRefresh` — Stream via `StreamController.broadcast` + `Timer.periodic`
 
```dart
// Field
final StreamController<WeatherData>? _weatherController =
    StreamController<WeatherData>.broadcast();
 
// Getter consumed by StreamBuilder in _WeatherChip
Stream<WeatherData> get weatherStream => _weatherController!.stream;
 
// Auto-refresh — called in HomeScreen.initState
void startAutoRefresh({
  Duration interval = const Duration(minutes: 15),
}) {
  _refreshTimer?.cancel();
  _refreshTimer = Timer.periodic(interval, (_) {
    debugPrint('[Weather] auto-refresh triggered');
    loadWeather(); // emits to stream on success
  });
}
 
// Cleanup
@override
void dispose() {
  _refreshTimer?.cancel();
  _weatherController?.close();
  super.dispose();
}
```
 
`_WeatherChip` listens with:
 
```dart
StreamBuilder<WeatherData>(
  stream: context.read<WeatherViewModel>().weatherStream,
  initialData: context.read<WeatherViewModel>().weather,
  builder: (context, snapshot) {
    final weather = snapshot.data;
    // renders chip using weather.temperature, weather.description, etc.
  },
)
```
 
The widget rebuilds automatically every 15 minutes without any user interaction or explicit `notifyListeners()` call.
 
---
 
**Why:**
 
- **`Future + callback` is shown alongside `async/await`** to demonstrate the evolution of the pattern in Dart. Both exist in the codebase so the Viva Voce can show the contrast: the callback version requires nested `.then()` chains; `async/await` reads as sequential, imperative code.
- **`Stream` over repeated `notifyListeners()`:** The weather chip needs to update itself on a timer. Using `notifyListeners()` would rebuild the entire `HomeScreen` subtree. A `StreamBuilder` scoped to the chip rebuilds only the chip widget — more efficient and semantically correct.
- **`broadcast()` over single-subscription:** `broadcast()` allows multiple listeners (e.g., `StreamBuilder` in the chip plus the `ConnectivityService` listener in `RideViewModel`). A single-subscription stream would throw an error if listened to twice.
- **`unawaited()` for background writes:** SQLite cache writes and cleanup are side effects that must not block the UI response. `unawaited()` makes the intent explicit and suppresses the Dart linter warning for ignored futures.

**Author:** Andres Felipe Garcia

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

### Preferences / UserDefaults (5 pts)

**Technology:** UserDefaults + Codable (JSONEncoder/JSONDecoder), con metadata de invalidación por hash/timestamp.

**What is stored:**

| Key | Type | Value |
|-----|------|-------|
| `cachedGamificationProfile` | `JSON` | Full UserGamification object for the current user |
| `cachedLeaderboard` | `JSON` | Players List |
| `gamificationCacheTimestamp` | `Double` | Unix timestamp of last profile write |
| `gamificationCacheMetadata` | `JSON` | { profileHash, leaderboardHash, profileTimestamp, leaderboardTimestamp, version } |

**When used:**
Profile data:

- Read path (offline-first): when loading profile, if memory cache is empty or network fails, cachedGamificationProfile is used.
- Write path (online success): when Cloud Functions returns fresh profile data, it is persisted to UserDefaults.
- No-auth fallback: if no authenticated user is available, local profile cache is attempted before failing.

Leaderboard data:

- Read path (offline-first): when loading leaderboard, if memory cache is empty or network fails, cachedLeaderboard is used.
- Write path (online success): every successful leaderboard response updates UserDefaults.
- Smart invalidation (hash + timestamp):

TTL check: profileTimestamp and leaderboardTimestamp validate freshness (1 hour).
- Change detection: new SHA-256 hash is compared with stored hash to avoid unnecessary UI refreshes and writes.
- On valid cache: network call is skipped.
- On stale cache: cloud fetch is executed, then local data and metadata are updated.

**Files:**
- `GamificationCacheManager.swift` — Handles UserDefaults persistence for profile and leaderboard data.
- `GamificationCacheInvalidation.swift` — Handles SHA-256 hash calculation, metadata timestamps, and cache freshness/change validation.
- `GamificationMemoryCache.swift` — Handles in-memory NSCache for fast runtime reads.
- `GamificationViewModel.swift` — Orchestrates memory cache, local storage fallback, cloud fetch, and metadata updates.


**Author:** Juan Sebastian Ojeda Romero


---

### Flutter (Dart)
 
---
 
### BD Local Relacional — SQLite via `sqflite` (10 pts)
 
**Technology:** `sqflite` package + `path_provider` for the database file path. Singleton `DatabaseHelper` manages the connection.
 
**What is stored:**
 
| Table | Fields | Purpose |
|-------|--------|---------|
| `rides` | `id, driver_id, driver_name, driver_rating, driver_gender, origin, destination, zone, departure_time (ms), seats_available, status, price, punctuality_rate, cached_at (ms)` | Ride list cache for passenger read + offline write buffer for driver (`status = 'pending'`) |
| `pending_operations` | `id, type, payload (JSON), created_at (ms), retry_count` | Write buffer for offline actions: `reserve_ride`, `create_ride`, `submit_rating` |
 
**When used:**
 
*`rides` table:*
- **Cache write:** every successful Firestore fetch calls `RideDao.insertOrReplaceAll(rides)` via `unawaited()` in background — batch insert using `sqflite` `batch()` for performance.
- **Cache read (fallback):** when `getAvailableRides()` throws a network exception, `RideDao.fetchAll()` serves the last known list. The result is also placed in the LRU cache for session reuse.
- **Expiry — by departure time:** `deleteExpiredRides()` removes rows where `departure_time < now()` at every app start. Past rides are never useful again.
- **Expiry — by staleness:** `deleteStaleRides(maxAge: 6h)` removes rows where `cached_at < now() - 6h` at every app start. Forces a fresh Firestore fetch after extended periods, preventing outdated seat counts.
- **Driver pending path:** when `createRide` CF fails offline, a row is inserted with `status = 'pending'`. `MyRidesScreen` reads these rows and shows an orange "Pending" badge. `SyncManager.processPending()` deletes the row on confirmed Firebase success.
*`pending_operations` table:*
- **Enqueue:** `SyncManager.enqueue(type, payloadJson)` inserts a row. Called when `reserve_ride`, `create_ride`, or `submit_rating` fails while offline.
- **Process:** `SyncManager.processPending()` is triggered by `ConnectivityService.onStatusChanged` when the device goes online. Each row is executed; on success the row is deleted; on failure `retry_count` is incremented (max 3, then discarded).
- **Expiry guard for `create_ride`:** if `departureTime` in the payload has already passed at sync time, the row is discarded with a SnackBar notification.
**Files:**
- `lib/core/db/database_helper.dart` — singleton, lazy-init, schema creation, versioning
- `lib/core/db/entities/ride_entity.dart` — `RideModel ↔ Map<String,dynamic>` mapping; `hasRainForecast` always `false` from DB (runtime-only field)
- `lib/core/db/daos/ride_dao.dart` — `insertOrReplaceAll`, `fetchAll`, `count`, `deleteAll`, `deleteExpiredRides`, `deleteStaleRides`
- `lib/core/connectivity/sync_manager.dart` — `enqueue`, `processPending`, retry logic
---
 
### Preferences / SharedPreferences (5 pts)
 
**Technology:** `shared_preferences` package (key-value, survives app termination)
 
**What is stored:**
 
| Key | Type | Value |
|-----|------|-------|
| `session_user_id` | `String` | Firebase UID of authenticated user; enables cold-start session restoration |
| `last_weather_json` | `String` | Last successful `WeatherData` serialized as JSON (`temperature`, `description`, `willRainSoon`, `precipitationProbability`) |
 
**When used:**
- **`session_user_id`:** written after `signIn()` and `registerUser()` succeed. Read in `main.dart` — if present, `AuthViewModel` skips `LoginScreen` and navigates to `/home` directly. Cleared on logout.
- **`last_weather_json`:** written by `WeatherViewModel._saveWeatherToPrefs()` after every successful Open-Meteo API call. Read in the `catch` block of `loadWeather()` — if Firestore fails offline, the last known weather is shown in the chip instead of `WeatherData.defaultData` (which shows 20°C hardcoded). This ensures the chip always shows real historical data when available.
**Files:**
- `lib/features/home/weather_viewmodel.dart` — `_saveWeatherToPrefs()`, `_loadWeatherFromPrefs()`
- `main.dart` — reads `session_user_id` on cold start for session restoration

**Author:** Andres Felipe Garcia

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

### In-Memory Cache — NSCache for Recommendations

`CacheService` is a singleton that wraps `NSCache<NSString, NSArray>`.
`NSCache` is a thread-safe, in-memory dictionary managed by the OS, and it auto-evicts entries under memory pressure.

```swift
final class CacheService {
    static let shared = CacheService()

    private let rideCache = NSCache<NSString, NSArray>()

    private init() {
        rideCache.countLimit = 100
        rideCache.totalCostLimit = 5 * 1024 * 1024  // 5 MB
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
- `GN1Swift/Services/CacheService.swift` — owns the `NSCache` instance and exposes read/write/invalidation.
- `GN1Swift/ViewModels/RecommendationsViewModel.swift` — consumes the cache in `loadRecommendations()`.

---

### In-Memory Cache — NSCache for Gamification

`GamificationMemoryCache` is a singleton that keeps gamification payloads in memory for instant reads.
It uses two `NSCache` instances: one for profile objects and one for leaderboard/badges arrays.

```swift
class GamificationMemoryCache {
    static let shared = GamificationMemoryCache()

    private let cache = NSCache<NSString, CachedGamificationObject>()
    private let leaderboardCache = NSCache<NSString, NSArray>()

    init() {
        cache.totalCostLimit = 50 * 1024 * 1024
        cache.countLimit = 100

        leaderboardCache.totalCostLimit = 20 * 1024 * 1024
        leaderboardCache.countLimit = 10
    }
}
```

**Files:**
- `GN1Swift/Services/GamificationMemoryCache.swift` — memory cache API for profile, leaderboard, and badges.
- `GN1Swift/ViewModels/GamificationViewModel.swift` — first cache lookup layer in profile/leaderboard loading.

---

### Local Storage — UserDefaults for Gamification

`GamificationCacheManager` persists gamification data to disk with `UserDefaults` using `Codable`.
This provides offline fallback even after app restart.

```swift
class GamificationCacheManager {
    static let shared = GamificationCacheManager()

    private let defaults = UserDefaults.standard
    private let profileKey = "cachedGamificationProfile"
    private let leaderboardKey = "cachedLeaderboard"
    private let cacheTimestampKey = "gamificationCacheTimestamp"
}
```

**What is stored:**

| Key | Type | Content |
|-----|------|---------|
| `cachedGamificationProfile` | `Data` | Encoded `UserGamification` profile |
| `cachedLeaderboard` | `Data` | Encoded `[UserGamification]` leaderboard |
| `gamificationCacheTimestamp` | `TimeInterval` | Last write timestamp for profile cache |

**Files:**
- `GN1Swift/Services/GamificationCacheManager.swift` — UserDefaults read/write/clear for profile and leaderboard.
- `GN1Swift/ViewModels/GamificationViewModel.swift` — disk fallback when memory/network is unavailable.

---

### Smart Invalidation — Hash + Timestamp Metadata

`GamificationCacheInvalidation` tracks cache freshness and payload changes with SHA-256 hashes and timestamps.
This avoids unnecessary network requests and unnecessary UI updates when data did not change.

```swift
struct GamificationCacheMetadata: Codable {
    let profileHash: String?
    let leaderboardHash: String?
    let profileTimestamp: Double
    let leaderboardTimestamp: Double
    let version: Int = 1
}
```

```swift
func calculateHash<T: Encodable>(_ object: T) -> String {
    let data = try JSONEncoder().encode(object)
    let digest = SHA256.hash(data: data)
    return digest.map { String(format: "%02hhx", $0) }.joined()
}
```

**What is stored:**

| Key | Type | Content |
|-----|------|---------|
| `gamificationCacheMetadata` | `Data` | Encoded metadata with `profileHash`, `leaderboardHash`, `profileTimestamp`, `leaderboardTimestamp`, `version` |

**Files:**
- `GN1Swift/Services/GamificationCacheInvalidation.swift` — hash generation, metadata persistence, TTL checks, change detection.
- `GN1Swift/ViewModels/GamificationViewModel.swift` — uses `isProfileCacheValid`, `isLeaderboardCacheValid`, `hasProfileChanged`, `hasLeaderboardChanged`.

---

### Relational Local Cache — CoreData (Project-wide Offline Layer)

The project also includes a relational local cache layer with CoreData for rides and passenger state.
This is separate from gamification but part of the app caching/offline strategy.

**Files:**
- `GN1Swift/CoreData/PersistenceController.swift`
- `GN1Swift/CoreData/RideLocalDataSource.swift`
- `GN1Swift/CoreData/RideRepository.swift`
- `GN1Swift/CoreData/PassengerCacheEntities.swift`
- `GN1Swift/CoreData/RideEntity.swift`

---

### End-to-End Cache Flow for Gamification

`GamificationViewModel` uses a 3-step strategy when loading profile and leaderboard:

1. Try memory cache (`GamificationMemoryCache`) for instant UI data.
2. Fallback to local storage (`GamificationCacheManager` / UserDefaults).
3. Check invalidation metadata (`GamificationCacheInvalidation`):
   - If cache is valid, skip network.
   - If stale, fetch from cloud, compare hashes, and update all cache layers.

**Author:** Juan Sebastian Ojeda Romero

---

### Flutter (Dart)
 
---
 
**Structure:**
 
`LRUCache<K, V>` is a generic class backed by `dart:collection`'s `LinkedHashMap`. Dart's `LinkedHashMap` maintains insertion order, which is exploited to implement LRU eviction: on every `get()`, the accessed entry is removed and re-inserted at the end (most recently used). On `put()`, if size exceeds `capacity`, the first entry (least recently used) is evicted.
 
```dart
/// Thread-safe by design — Dart isolates are single-threaded; no mutex needed.
/// Capacity 50 covers ~5-10 origin/destination filter combinations per session.
/// Memory estimate: ~2 KB per entry × 50 = ~100 KB max footprint.
class LRUCache<K, V> {
  final int capacity;
  final LinkedHashMap<K, V> _map = LinkedHashMap();
  LRUCache({this.capacity = 50});
 
  V? get(K key) {
    if (!_map.containsKey(key)) return null;
    final value = _map.remove(key)!;  // remove
    _map[key] = value;                 // re-insert at end (most recent)
    return value;
  }
 
  void put(K key, V value) {
    if (_map.length >= capacity) {
      _map.remove(_map.keys.first);    // evict least recently used
    }
    _map[key] = value;
  }
 
  void invalidate(K key) => _map.remove(key);
  void invalidateAll() => _map.clear();
  int get size => _map.length;
}
```
 
**Files:**
- `lib/core/cache/lru_cache.dart` — generic implementation
- `lib/data/repositories/impl/firebase_ride_repository.dart` — only consumer; holds `LRUCache<String, List<RideModel>>(capacity: 50)` as a private field
---
 
**What is cached:**
 
| Key | Type | Content |
|-----|------|---------|
| `'available_rides'` | `List<RideModel>` | Full list of available rides as returned by Firestore `getAvailableRides()` |
 
The cache stores the **result** of the full Firestore fetch — ready to render. Each `RideModel` is already deserialized from Firestore JSON, so a cache hit requires zero parsing work.
 
---
 
**Integration in `getAvailableRidesWithFallback()`:**
 
```
1. LRUCache.get('available_rides')
   → HIT  → return immediately, no network, no disk   [log: [LRU] hit]
   → MISS → try Firestore
              → SUCCESS → LRUCache.put + unawaited SQLite write
                          onCacheStatus(false) → banner hidden
              → FAIL    → RideDao.fetchAll() → LRUCache.put
                          onCacheStatus(true) → amber banner shown
```
 
`invalidateRideCache()` is called by `ConnectivityService` listener when the device comes back online, forcing the next `getAvailableRidesWithFallback()` call to skip the cache and fetch fresh data from Firestore.
 
---
 
**Why:**
 
The LRU cache addresses a specific session pattern: the user opens `HomeScreen` (ride carousel loads), navigates to `AvailableRidesScreen`, applies a filter, then goes back to `HomeScreen`. Without the cache, each screen transition would trigger a Firestore read. With `capacity=50`, up to 50 distinct filter combinations are served from RAM (~microseconds) versus ~300–800ms for a Firestore round trip. On the second `HomeScreen` visit within the same session, the cache hit is unconditional — no network call, no disk read, instant render.
 
**Comparison with iOS approach (`NSCache`):** iOS uses `NSCache` which is OS-managed and auto-evicts under memory pressure without explicit control. The Dart `LRUCache` gives explicit, deterministic control over capacity and eviction order — better suited for a strict Viva Voce demonstration of the LRU algorithm's parameters and decisions.
 
**Author:** Andres Felipe Garcia

---

## 8. Eventual Connectivity Strategy (General)
 
- **Approach:** Online-first with a two-layer local fallback. Every read operation attempts Firestore first. On network failure the app falls back to an in-session LRU cache (RAM), then to a persistent SQLite database on disk. Write operations that cannot reach Firestore are stored in a `pending_operations` table and replayed automatically when connectivity is restored.
 
- **Role of local storage:**
 
  | Layer | Technology | Scope | Purpose |
  |---|---|---|---|
  | L1 — Session cache | `LRUCache<String, List<RideModel>>` (LinkedHashMap, capacity 50) | App session | Avoid redundant Firestore reads for the same query within a session |
  | L2 — Persistent cache | SQLite via `sqflite` (`rides` table) | Across sessions | Serve the last known ride list when Firestore is unreachable on cold start |
  | L3 — Session preferences | `SharedPreferences` | Across sessions | Persist session token, last weather snapshot, and last user profile data |
  | L4 — Write buffer | SQLite (`pending_operations` table) | Across sessions | Queue offline writes (reserve ride, create ride, ratings) for later sync |
 
- **Sync mechanism:** `ConnectivityService` exposes a `Stream<bool>` backed by `connectivity_plus`. `SyncManager` listens to this stream and calls `processPending()` every time the status transitions from offline → online. Each row in `pending_operations` is executed against Firestore exactly once; on success the row is deleted; on failure the `retry_count` is incremented (max 3 retries, then discarded).
 
- **Key design decisions:**
  1. **Online-first over offline-first:** UniRide ride data changes in near real-time (seats decrement per reservation). Serving stale data by default would cause passengers to attempt reserving rides that are already full. Online-first guarantees freshness when the network is available.
  2. **Two-layer cache (LRU + SQLite):** The LRU cache handles repeated within-session reads with zero I/O overhead. SQLite handles cross-session cold-start reads. Each layer has a different latency profile; combining them is more efficient than relying on only one.
  3. **Pending operations queue over silent discard:** A ride reservation or creation is a high-stakes action. Discarding it silently would destroy user trust. The queue gives the user assurance the action will be executed, communicated explicitly via a SnackBar.
  4. **Single `OfflineBanner` widget per view:** Rather than one global offline message at the app level, each screen shows its own contextual banner (red = no connection, amber = cached data). This gives users precise, per-screen feedback.fault would cause more user frustration than a brief spinner. Online-first guarantees freshness when the network is available.
  2. **Two-layer cache (LRU + SQLite) over a single layer:** The LRU cache covers repeated within-session access with zero I/O overhead (~microseconds). SQLite covers cross-session cold-start access (~milliseconds). Each layer has a different cost profile; combining them is more efficient than relying on only one.
  3. **Pending operations queue over silent discard:** A ride reservation is a high-stakes action. Discarding it silently offline would destroy trust. The queue gives the user assurance that the action will be executed, and the SnackBar communicates the status explicitly.
 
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

#### View 5 — CommunityView / My Profile tab

- **Offline behavior:** Gamification profile is served immediately from cache with graceful degradation. `GamificationViewModel.loadGamificationProfile()` checks `GamificationMemoryCache` first and then `UserDefaults` via `GamificationCacheManager.loadCachedProfile()`. If there is no network, the last known level, points, streak, and badges remain visible; if no cached payload exists, the empty/default state is shown.
- **Online behavior:** Community screen `onAppear` triggers profile loading. Fresh data is fetched from Cloud Functions (`getGamificationProfile`) through `AppFacade.fetchGamificationProfile`, rendered in `profileContent`, and persisted across all cache layers (memory + UserDefaults + metadata).
- **Data source:** Online -> Cloud Functions (`getGamificationProfile`). Offline -> `GamificationMemoryCache` + UserDefaults (`cachedGamificationProfile`).
- **Sync:** On each screen appear, profile load runs again; stale cache triggers cloud fetch, hash comparison prevents unnecessary UI updates, and metadata timestamps/hashes are refreshed only when data changes.
- **Author:** Juan Sebastian Ojeda Romero

---

#### View 6 — CommunityView / Leaderboard tab

- **Offline behavior:** Leaderboard tab serves cached rankings without blocking UI. `GamificationViewModel.loadTopPlayers()` checks `GamificationMemoryCache` first and then `UserDefaults` via `GamificationCacheManager.loadCachedLeaderboard()`. If network fails, cached rows remain visible; if no cache exists, the fallback message "Leaderboard coming soon" is displayed.
- **Online behavior:** Community screen `onAppear` also loads leaderboard data. Fresh ranking data is fetched from Cloud Functions (`getLeaderboard`) through `AppFacade.fetchLeaderboard`, then rendered and persisted in memory + UserDefaults + metadata.
- **Data source:** Online -> Cloud Functions (`getLeaderboard`). Offline -> `GamificationMemoryCache` + UserDefaults (`cachedLeaderboard`).
- **Sync:** On each screen appear (or after reconnect), leaderboard load runs again; stale cache triggers cloud fetch, hash comparison avoids unnecessary redraws, and metadata is updated only on real payload changes.
- **Author:** Juan Sebastian Ojeda Romero


### Flutter (Dart)
 
The following screens cover the complete MVP navigation graph of the UniRide Flutter app. Each screen has an individual `OfflineBanner` widget that slides in from the top (40px, `AnimatedContainer` 300ms). There is no global offline message at the app level. For critical screens (Available Rides and Create Ride), two features are documented; for all others, the most important feature per screen is covered.
 
---
 
### Shared screens (both roles)
 
---
 
#### Screen 1 — LoginScreen
 
- **Feature covered:** Session restoration on cold start offline.
- **Offline behavior:** The "Iniciar Sesión" button is disabled. A SnackBar shows: *"Login requires an internet connection."* However, if `SharedPreferences` contains a valid `session_user_id` from a previous session, `AuthViewModel` detects this on app start and navigates directly to `/home` without showing `LoginScreen` at all — the user is already in the app before the connectivity check.
- **Online behavior:** `FirebaseAuthRepository.signIn()` calls Firebase Auth, loads the user document from Firestore, and navigates to `/home`.
- **Data source:** Online → Firebase Auth + Firestore `users/{uid}`. Offline → `SharedPreferences` (`session_user_id`) for silent restoration.
- **Sync:** N/A — authentication is strictly online. Session restoration requires no sync.
- **Author:** Andres Felipe Garcia
---
 
#### Screen 2 — RegisterScreen
 
- **Feature covered:** Form data preservation during connection loss mid-registration.
- **Offline behavior:** The "Crear cuenta" button is disabled. All form fields remain editable so the user can continue filling in their information. When the button is tapped offline, a SnackBar shows: *"Registration requires an internet connection. Your data is saved here."* The form state is preserved in the ViewModel (`name`, `email`, `role`, `vehiclePlate`) — navigating away and returning does not reset it.
- **Online behavior:** `FirebaseAuthRepository.register()` calls `createUserWithEmailAndPassword`, then writes the user document to Firestore `users/{uid}` with fields: `name`, `email`, `role`, `reputationScore: 5.0`, `driverRating: 5.0`, `verified: false`.
- **Data source:** Online → Firebase Auth + Firestore. Offline → ViewModel in-memory state (no persistence needed, the user has not yet created an account).
- **Sync:** N/A — registration is strictly online.
- **Author:** Andres Felipe Garcia
---
 
#### Screen 3 — HomeScreen
 
- **Feature covered:** Ride suggestions carousel with SQLite fallback.
- **Offline behavior:** `OfflineBanner` slides in. `RideViewModel.loadAvailableRides()` attempts Firestore → fails → falls back to SQLite → the "Available Now" carousel renders the last-fetched rides. If SQLite is empty (first launch offline), the carousel shows an empty state: *"No rides available — connect to load the latest."* The weather chip falls back to `WeatherData.defaultData` or the last JSON stored in `SharedPreferences` (`last_weather`). GPS zone auto-fill (`LocationUtils.detectZone()`) is hardware-based and always works.
- **Online behavior:** Rides loaded from Firestore, LRU and SQLite updated. Weather fetched from Open-Meteo API, `SharedPreferences` updated.
- **Data source:** Online → Firestore `rides` + Open-Meteo. Offline → SQLite `rides` + `SharedPreferences` `last_weather`.
- **Sync:** On reconnect, `ConnectivityService` listener triggers `RideViewModel.invalidateAndReload()`.
- **Author:** Andres Felipe Garcia
---
 
#### Screen 4 — ProfileScreen
 
- **Feature covered:** Profile data display from in-memory session.
- **Offline behavior:** `OfflineBanner` is shown. `UserModel` stored in `AuthViewModel.currentUser` was loaded at login time and is held in memory for the session lifetime. The profile screen renders fully offline — name, email, role, `reputationScore`, `driverRating`, `verified` badge — with no additional Firestore call. No write operations are available on this screen.
- **Online behavior:** Identical to offline — the screen reads from `AuthViewModel.currentUser`. Data refreshes only on the next login.
- **Data source:** In-memory `UserModel` in `AuthViewModel`. No network call on screen open.
- **Sync:** N/A.
- **Author:** Daniel Rudas
---
 
#### Screen 5 — NfcAccessScreen
 
- **Feature covered:** NFC scan with degraded offline verification.
- **Offline behavior:** `OfflineBanner` is shown. The NFC hardware scan (`NfcService.scan()`) reads the physical tag — this works offline because it uses the device hardware, not the network. However, `NfcVerificationService.verifyTag(tagId)` calls the Cloud Run endpoint via HTTP POST. If offline, this call fails and the screen shows the `authorized` visual state with a warning badge: *"Verified locally — server confirmation unavailable."* The user can still pass through the gate but the server-side audit log is not updated.
- **Online behavior:** Hardware reads the tag → HTTP POST to Cloud Run → `{"authorized": true}` → `authorized` state, audit log updated.
- **Data source:** NFC scan → device hardware. Verification → Cloud Run HTTP (online) / local fallback (offline).
- **Sync:** N/A — NFC verification is stateless. Failed verifications are not queued.
- **Author:** Daniel Rudas
---
 
#### Screen 6 — ChatbotSheet (bottom sheet)
 
- **Feature covered:** Graceful degradation when inference endpoint is unreachable.
- **Offline behavior:** The chatbot floating button remains visible. On open, the message input and send button are disabled. A static message appears in the chat area: *"Assistant unavailable — please check your internet connection."* Previous messages from the current session remain visible (in-memory `_messages` list). No messages are queued for later delivery — chatbot turns are inherently real-time and stateless; a queued response would arrive out of context.
- **Online behavior:** `ChatbotController.sendMessage()` calls the Firebase Cloud Function or Cloud Run inference endpoint. The response is appended to `_messages` and the list scrolls to the bottom.
- **Data source:** Online → Firebase Cloud Functions / Cloud Run. Offline → in-memory session history (read-only).
- **Sync:** N/A.
- **Author:** Daniel Rudas
---
 
### Passenger flow
 
---
 
#### Screen 7 — AvailableRidesScreen
 
Feature A and Feature B are both covered because this is the highest-traffic screen and the only place where offline writes are initiated.
 
**Feature A — Ride list (read)**
 
- **Offline behavior:** `OfflineBanner` (red if SQLite fallback, amber if LRU hit). `getAvailableRidesWithFallback()` → LRU miss → Firestore fails → SQLite `fetchAll()` → `isFromCache = true`. Search (`_onSearch`) and chip filters (`_applyChipFilter`) work on the in-memory `_filteredRides` list regardless of data source. `RideRankingService.rankAndFilter()` runs on the cached list in an `Isolate` for lists ≥20 rides.
- **Online behavior:** Firestore call succeeds, LRU and SQLite updated in background. Ranking runs on fresh data.
- **Data source:** Online → Firestore `rides`. Offline → L1 LRU → L2 SQLite.
- **Sync:** On reconnect, `invalidateAndReload()` refreshes both cache layers.
**Feature B — Reserve ride (write)**
 
- **Offline behavior:** User taps "Reserve" on a `_RideCard`. `reserveRide()` catches the Firestore exception. `SyncManager.enqueue('reserve_ride', {'rideId': id, 'userId': uid})` inserts a row in `pending_operations`. SnackBar: *"Reservation saved — will be confirmed when you reconnect."* The card button disables with label *"Pending"*.
- **Online behavior:** Firestore transaction decrements `seatsAvailable`, creates the passenger sub-document, and `loadAvailableRides()` refreshes the list.
- **Data source:** Write online → Firestore. Write offline → SQLite `pending_operations`.
- **Sync:** `SyncManager.processPending()` on reconnect. On max retries (3): SnackBar *"Reservation could not be completed — the ride may no longer be available."*
- **Author:** Andres Felipe Garcia
---
 
#### Screen 8 — RideDetailsScreen
 
- **Feature covered:** Full ride details display from in-memory data.
- **Offline behavior:** `OfflineBanner` is shown. Ride data is passed in-memory from `AvailableRidesScreen` via `context.go('/rides/details', extra: rideMap)`. No Firestore call is made on screen open — all sections (driver info, trip summary, meeting points, vehicle details, seat count) render from the passed map. The "Reserve seat" button follows the same offline write-queue strategy as Feature B in Screen 7. The "Chat" button shows SnackBar: *"Chat unavailable offline."*
- **Online behavior:** Data is already in-memory; no additional Firestore call needed. The Reserve button calls the Firestore transaction.
- **Data source:** In-memory `Map<String, dynamic>` passed from `AvailableRidesScreen`. Reserve write → Firestore (online) or `pending_operations` (offline).
- **Sync:** Same as Screen 7 Feature B.
- **Author:** Daniel Rudas
---
 
#### Screen 9 — MyBookingsScreen
 
- **Feature covered:** Bookings list with SQLite fallback.
- **Offline behavior:** `OfflineBanner` slides in. `BookingRepository.getMyBookings(userId)` reads `rideRequests` from Firestore filtered by `passengerId == userId`. If offline, the call fails and the repository falls back to the SQLite `bookings` table (populated from the last successful fetch). Rows with `status == 'pending'` (created via the offline write queue) are shown with an orange *"Pending confirmation"* badge. If SQLite is also empty, empty state: *"No bookings yet."*
- **Online behavior:** Firestore fetch returns the up-to-date list. SQLite `bookings` table is refreshed in background. Pending rows from `pending_operations` that succeeded are replaced with confirmed Firestore documents.
- **Data source:** Online → Firestore `rideRequests`. Offline → SQLite `bookings` table.
- **Sync:** On reconnect, `SyncManager.processPending()` resolves queued reservations; `getMyBookings()` is called again to reflect their final status.
- **Author:** Daniel Rudas
---
 
#### Screen 10 — ActiveRideScreen (passenger)
 
- **Feature covered:** Live ride status display with last-known-state fallback.
- **Offline behavior:** `OfflineBanner` (red). The screen initially loaded via Firestore real-time listener (`listenToRideStatus(rideId)`). If connectivity drops mid-ride, the listener stops receiving updates but the last emitted state is held in `ActiveRideViewModel.currentStatus`. The UI freezes on that state: driver name, vehicle, meeting point, and last-known status (e.g., *"Driver en route"*) remain visible. The emergency/panic button remains enabled — it calls a local notification rather than a server endpoint, so it works offline. A label shows: *"Live updates paused — reconnecting..."*
- **Online behavior:** Real-time Firestore listener updates `currentStatus` continuously. ETA and driver location update as they change.
- **Data source:** Online → Firestore real-time listener on `rides/{rideId}`. Offline → last emitted `RideStatusModel` in `ActiveRideViewModel`.
- **Sync:** Listener re-subscribes automatically when connectivity returns; no manual sync required.
- **Author:** Daniel Rudas
---
 
#### Screen 11 — RateRideSheet (bottom sheet popup)
 
- **Feature covered:** Offline rating queue.
- **Offline behavior:** `OfflineBanner` shown. The rating sheet opens normally after a ride is marked completed. User selects stars and taps "Submit". If offline, `SyncManager.enqueue('submit_rating', {'rideId': id, 'rating': stars, 'driverId': dId, 'userId': uid})` stores the rating in `pending_operations`. SnackBar: *"Rating saved — will be submitted when you reconnect."* The sheet dismisses normally. The driver's `driverRating` is NOT updated locally to avoid showing a stale computed value.
- **Online behavior:** `FirebaseRideRepository.submitRating()` calls the `submitRating` Cloud Function, which updates `driverRating` via weighted average. The sheet dismisses on success.
- **Data source:** Online → Cloud Function + Firestore. Offline → SQLite `pending_operations`.
- **Sync:** `SyncManager.processPending()` on reconnect submits the rating. If the same ride already has a rating in Firestore (duplicate check by `rideId + userId`), the entry is discarded silently.
- **Author:** Daniel Rudas
---
 
### Driver flow
 
---
 
#### Screen 12 — CreateRideScreen
 
Feature A and Feature B are both covered because this is the most critical driver action and the primary offline-write scenario on the driver side, parallel to Reserve on the passenger side.
 
**Feature A — Create ride form (online path)**
 
- **Online behavior:** Driver fills form (origin, destination, zone, departure time, seats, price). `RideViewModel.createRide()` calls the `createRide` Cloud Function, which creates the `rides/{id}` document and returns the new `rideId`. On success, the app navigates to `MyRidesScreen` and shows a SnackBar: *"Ride published successfully."*
- **Data source:** Firestore `rides` collection (via Cloud Function).
**Feature B — Create ride offline (write queue path)**
 
- **Offline behavior:** `OfflineBanner` shown on the form. Driver fills the form and taps "Publish". `RideViewModel.createRide()` catches the Firestore exception. `SyncManager.enqueue('create_ride', {'origin': ..., 'destination': ..., 'zone': ..., 'departureTime': ms, 'seats': n, 'price': p, 'driverId': uid})` inserts a row with a local UUID as the provisional `rideId`. SQLite `rides` table receives a local copy of the ride with `status = 'pending'`. The app navigates to `MyRidesScreen` and shows a SnackBar: *"Ride saved offline — will be published when you reconnect."* On `MyRidesScreen`, the ride appears with an orange *"Pending"* badge.
- **Sync:** `SyncManager.processPending()` on reconnect calls the `createRide` Cloud Function. On success, the local SQLite row is updated with the real Firestore `rideId` and `status` is set to `'available'`. If `departureTime` has already passed when sync runs, the entry is discarded and a SnackBar notifies: *"A pending ride could not be published — its departure time has passed."*
- **Author:** Andres Felipe Garcia
---
 
#### Screen 13 — MyRidesScreen
 
- **Feature covered:** Driver's posted rides list with SQLite fallback.
- **Offline behavior:** `OfflineBanner` slides in. `RideViewModel.getDriverRides(driverId)` attempts Firestore → fails → SQLite `fetchAll()` filtered by `driverId`. Rides with `status = 'pending'` (offline-created) are shown with an orange *"Pending"* badge and label *"Will publish when online."* Published rides show their current status from the last SQLite snapshot (e.g., *"2 seats remaining"*). The "Create New Ride" button is still accessible — it navigates to `CreateRideScreen`, which handles its own offline logic.
- **Online behavior:** Firestore fetch returns all driver rides with live seat counts. SQLite refreshed in background.
- **Data source:** Online → Firestore `rides` filtered by `driverId`. Offline → SQLite `rides` table.
- **Sync:** On reconnect, `SyncManager.processPending()` resolves `create_ride` entries; `getDriverRides()` refreshes the list.
- **Author:** Andres Felipe Garcia
---
 
#### Screen 14 — RideRequestsScreen
 
- **Feature covered:** Passenger requests list with last-known-state fallback.
- **Offline behavior:** `OfflineBanner` shown. `RequestRepository.getRequestsForRide(rideId)` attempts Firestore → fails → SQLite `requests` table (populated from last successful fetch for this `rideId`). The list renders with last-known passenger names, avatars, and request statuses. The "Accept" and "Reject" buttons are disabled offline — accepting or rejecting modifies `seatsAvailable` and notifies the passenger, both of which require a live Firestore transaction. A label below each row: *"Actions unavailable offline."*
- **Online behavior:** Firestore fetch returns current pending requests. Accept/Reject buttons call `acceptRequest()` / `rejectRequest()` Cloud Functions.
- **Data source:** Online → Firestore `rideRequests` filtered by `rideId`. Offline → SQLite `requests` table.
- **Sync:** On reconnect, the screen auto-reloads via `ConnectivityService` listener. Any Accept/Reject actions the driver attempted offline are not queued — the decision requires seeing live seat availability, so it is blocked rather than buffered.
- **Author:** Andres Felipe Garcia
---
 
#### Screen 15 — AcceptRejectSheet (bottom sheet popup)
 
- **Feature covered:** Accept/Reject action with live guard.
- **Offline behavior:** The bottom sheet (`AcceptRejectSheet`) can only be opened from `RideRequestsScreen`, which already disables the trigger buttons offline (Screen 14). As a second safeguard, if `ConnectivityService.isOnline()` returns `false` at the moment the sheet tries to confirm an action, the confirm button shows a spinner briefly then displays: *"Could not process — no connection. Try again when online."* The sheet does not dismiss. No entry is added to `pending_operations` — accepting a passenger seat offline is unsafe because `seatsAvailable` may have changed since the last fetch.
- **Online behavior:** "Accept" calls `acceptRequest(requestId)` → Cloud Function decrements `seatsAvailable`, updates request `status = 'accepted'`, sends push to passenger. "Reject" calls `rejectRequest(requestId)` → updates `status = 'rejected'`. Sheet dismisses on success.
- **Data source:** Online → Cloud Functions + Firestore. Offline → blocked (no queue).
- **Sync:** N/A — the action is blocked, not queued.
- **Author:** Andres Felipe Garcia
---
 
#### Screen 16 — ActiveRideScreen (driver)
 
- **Feature covered:** Passenger list and ride control with degraded offline state.
- **Offline behavior:** `OfflineBanner` (red). Like the passenger side (Screen 10), the last emitted state from the Firestore real-time listener is preserved in `DriverRideViewModel`. The confirmed passenger list (names, check-in states) remains visible from the last snapshot. The "Finish Ride" button is disabled offline — it calls the `finishRide` Cloud Function, which triggers payment processing and rating prompts for all passengers. Disabling it prevents a partial completion where the server does not know the ride ended. A label shows: *"Finish Ride unavailable offline — please reconnect."* The driver can still see the passenger list and meeting point.
- **Online behavior:** Real-time listener updates passenger check-in states. "Finish Ride" calls `finishRide` Cloud Function → marks all requests completed → triggers rating prompts for all passengers → updates driver analytics.
- **Data source:** Online → Firestore real-time listener on `rides/{rideId}`. Offline → last emitted `DriverRideModel` in `DriverRideViewModel`.
- **Sync:** Listener re-subscribes automatically on reconnect.
- **Author:** Andres Felipe Garcia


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

### Scenario 4 — Cold start offline: gamification restoration
 
- **Description:** The user previously authenticated, closed the app, and reopens it fully offline (e.g., subway tunnel or underground parking), then opens Community/Profile.
- **Step-by-step:**
    1. `CommunityView.onAppear` triggers `GamificationViewModel.loadGamificationProfile()` and `loadTopPlayers()`.
    2. `loadGamificationProfile()` checks L1 memory cache first (`GamificationMemoryCache`). On cold start, memory is empty.
    3. It falls back to L2 local storage (`GamificationCacheManager.loadCachedProfile()` from `UserDefaults`) and renders the last known gamification profile immediately.
    4. `loadTopPlayers()` follows the same pattern: memory miss, then `loadCachedLeaderboard()` from `UserDefaults`.
    5. Smart invalidation (`GamificationCacheInvalidation`) checks hash/timestamp metadata (`isProfileCacheValid`, `isLeaderboardCacheValid`) to decide whether cloud refresh is required.
    6. Because the device is offline, cloud calls fail; UI keeps the cached profile/leaderboard without crashing.
    7. Profile widgets (level, points, streak, badges) and leaderboard remain visible using cached data.
- **On reconnect:** Fresh profile and leaderboard are fetched from Cloud Functions; hashes are compared; caches (memory + UserDefaults + metadata) are updated only when data changes.
- **Strategy:** Multi-layer cache (NSCache + UserDefaults) + hash/timestamp smart invalidation for resilient eventual connectivity in gamification.

**Author:** Juan Sebastian Ojeda Romero

### Flutter (Dart)
 
---
 
#### Scenario 1 — Offline Read: LRU → SQLite fallback
 
- **Description:** The passenger opens the app or navigates to `AvailableRidesScreen` with no internet connection. The app has been used before and the SQLite `rides` table is populated.
- **Step-by-step:**
  1. `RideViewModel.loadAvailableRides()` sets `isLoading = true`, calls `getAvailableRidesWithFallback()`.
  2. `LRUCache.get('available_rides')` → miss (cold start).
  3. `getAvailableRides()` throws network exception.
  4. Catch block: `RideDao.fetchAll()` → returns `List<RideModel>` from SQLite.
  5. `LRUCache.put('available_rides', cachedRides)` — session cache seeded from disk.
  6. `isFromCache = true`, `isLoading = false`, `notifyListeners()`.
  7. UI: amber `OfflineBanner` — *"Cached data — showing saved rides."* Ride list renders. Filters and search work on the in-memory list.
- **On reconnect:** `ConnectivityService` stream → `true` → `invalidateAndReload()` → LRU cleared → Firestore call succeeds → SQLite and LRU refreshed → banner disappears.
- **Strategy:** Online-first with two-layer fallback (LRU → SQLite).
---
 
#### Scenario 2 — Offline Write: pending operations queue
 
- **Description:** The passenger selects a ride and taps "Reserve" offline, or the driver taps "Publish" offline. Both follow the same queue mechanism.
- **Passenger reserve path:**
  1. `reserveRide()` → Firestore transaction fails → exception caught.
  2. `SyncManager.enqueue('reserve_ride', {'rideId': id, 'userId': uid})`.
  3. Row inserted into SQLite `pending_operations` with `retry_count = 0`.
  4. SnackBar: *"Reservation saved — will be confirmed when you reconnect."*
  5. Card button disables with label *"Pending."*
- **Driver create path:**
  1. `createRide()` → Cloud Function fails → exception caught.
  2. `SyncManager.enqueue('create_ride', {...})`. Local SQLite `rides` row added with `status = 'pending'`.
  3. SnackBar: *"Ride saved offline — will be published when you reconnect."*
  4. `MyRidesScreen` shows ride with orange *"Pending"* badge.
- **On reconnect (both paths):**
  1. `ConnectivityService` → `true` → `SyncManager.processPending()`.
  2. For each row: execute the corresponding Firestore/Cloud Function call.
  3. **Success:** row deleted from `pending_operations`. SnackBar confirmation shown.
  4. **Failure:** `retry_count++`. At `retry_count ≥ 3`: row discarded, SnackBar: *"Could not complete — the ride may no longer be available."*
  5. For expired `create_ride` entries (departure time passed): row discarded with notification.
- **Strategy:** Offline-first write buffer with retry logic and expiry guard.
---
 
#### Scenario 3 — Cold start offline: session restoration
 
- **Description:** The user previously logged in, closed the app, and reopens it offline (e.g., in the TransMilenio tunnel or underground parking).
- **Step-by-step:**
  1. `main.dart` initializes `AuthViewModel`. `SharedPreferences` has `session_user_id` → `currentUser` reconstructed in-memory.
  2. Router redirects directly to `/home` — `LoginScreen` is never shown.
  3. `HomeScreen initState`:
     - `loadAvailableRides()` → Firestore fails → SQLite fallback → rides shown with amber `OfflineBanner`.
     - `loadWeather()` → Open-Meteo fails → `SharedPreferences['last_weather']` read → chip shows last known values (or `WeatherData.defaultData` if absent).
  4. Passenger can browse cached rides, view details, and queue a reservation — all without connectivity.
  5. Driver can view `MyRidesScreen` from SQLite cache and create a new ride (queued in `pending_operations`).
  6. NFC access works (hardware + local fallback verification).
  7. Profile, Community, and chatbot history remain visible from in-memory or SQLite data.
- **On reconnect:** All pending operations sync. All caches refresh. Banners disappear.
- **Strategy:** Session persistence (SharedPreferences) + online-first with SQLite fallback across the full navigation graph.





## 11. Ethics video

In this video, we analyze the ethical implications and social impact of our project.

* **Video Link:** [Watch the Ethics Reflection Video](https://canva.link/npeip6r9m7zz0e6)
