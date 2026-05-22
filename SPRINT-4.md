# Sprint 4 — Profiling, Micro-optimizations & Data Strategies

---

# 1. Team Information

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

# 2. Value Proposition

- Description:
- Target Users:
- Revenue Model:
- Implemented Features Supporting the Value Proposition:
- Business Questions Supporting the Value Proposition:
- Collected Data:
- Justification:

---
# 3. Features List

## Sprint 2 & 3 features

### iOS (Swift)

| Feature | Description | Category | Author | Sprint |
|--------|------------|----------|--------|--------|
| Login / Sign In | Email + password authentication via Firebase Auth; validates `@uniandes.edu.co` institutional domain; shows loading state and error alert | Authentication | Camilo Sácnhez| Sprint 2|
| User Registration | Multi-step form (name, role, gender, vehicle info); creates Firestore user document via `createUserDocument` Cloud Function | Authentication |  Camilo Sácnhez | Sprint 2|
| Session Restoration | Persists `session_logged_in` + `session_user_id` in UserDefaults; rehydrates `UserSession` from Firestore on cold start via `SessionManager` | Authentication |  Camilo Sácnhez | Sprint 3|
| Role-Based Navigation | `RidesView` switches between passenger and driver content based on `UserSession.shared.role`; "both" role shows a segmented picker | Authentication |  Camilo Sácnhez | Sprint 2|
| Home Dashboard | Displays personalized greeting, weather snapshot, commute forecast text, and navigation shortcuts; loads data on first appear via `.task` | Home | Camilo Sanchez | Sprint 3|
| Weather-Aware Commute | Calls `weatherAwareRides` Cloud Function → writes to `analytics_cache/weatherDemand` → reads weather and updates commute forecast text in `HomeView` | Analytics | Camilo Sanchez | Sprint 2|
| Available Rides (Marketplace) | Online-first ride list (Firebase primary, CoreData fallback); excludes current user's own rides; shows offline banner when serving cached data | Rides |  Camilo Sácnhez | Sprint 2|
| Ride Filtering | Zone picker (menu), minimum rating chips, minimum seats stepper; filters recompute in real time via `filterRides()` and `RideRankingService` | Rides |  Camilo Sácnhez | Sprint 2|
| Quick Reserve | In-line reserve button on ride cards; checks duplicate request state from real-time listener and startup snapshot; shows per-card loading spinner | Rides |  Camilo Sácnhez | Sprint 2|
| Ride Detail View | Full ride info card: driver name, rating, gender, price, zone, seat count, urgency label; duplicate-request check on appear | Rides |  Camilo Sácnhez | Sprint 2|
| Ride Reservation | Calls `createRideRequest` Cloud Function; handles `.success`, `.alreadyRequested`, and `.failure` result cases | Rides |  Camilo Sácnhez | Sprint 2|
| My Requests (Passenger) | Real-time Firestore listener for the current passenger's requests; drives "Request already sent" / "Ride completed" disabled button states | Rides |  Camilo Sácnhez | Sprint 2|
| Create Ride (Driver) | Form with origin/destination (via `LocationSearchService`), zone, departure time, seats, and price in COP; saves coordinates to Firestore on success | Driver |  Camilo Sácnhez | Sprint 2|
| Offline Ride Creation | Offline-first write: attempts Firebase first; on network failure saves to CoreData with `status = "pending"` and a local UUID; shows "Saved Offline" alert | Offline | Camilo Sanchez | Sprint 3|
| Pending Ride UI | Shows orange "Pending" badge and "Will sync when online" label for unsynced rides; disables "Start Ride" and "View Requests" until synced | Driver | Camilo Sanchez | Sprint 3|
| SyncManager (Eventual Sync) | Iterates `status = "pending"` CoreData rows on screen appear; pushes each to Firebase; deletes on success; surfaces expired rides as user alerts | Offline | Camilo Sanchez | Sprint 3|
| Expired Ride Alerts | `RidesView` shows "Ride Not Created" alert for pending rides whose departure time passed before connectivity was restored; consumed one at a time | Offline | Camilo Sanchez | Sprint 3|
| Finish Ride | Calls `finishRide` Cloud Function; marks passenger requests completed; triggers `updateUserAnalytics` so recommendation data is refreshed immediately | Driver | Camilo Sánchez | Sprint 2|
| Personalized Recommendations | Calls `updateUserAnalytics` + reads `user_analytics/{userId}` from Firestore; filters active rides; served from `NSCache` on repeat visits within the same session | Analytics | Camilo Sanchez | Sprint 2|
| AI Chatbot (Gemini) | Sends user messages to Gemini API via `chatbot` Cloud Function; renders chat bubbles in real time; floating button accessible from any tab | AI | Camilo Sanchez | Sprint 2|
| CoreData Offline Cache | Programmatic `NSManagedObjectModel` (no `.xcdatamodeld`); caches Firebase ride list to disk; `NSBatchDeleteRequest` preserves `status = "pending"` rows | Storage | Camilo Sanchez | Sprint 3|
| NSCache (In-Memory) | `CacheService` wraps `NSCache<NSString, NSArray>` with 100-entry / 5 MB limits; caches recommended rides per session; skips Cloud Function call on hit | Storage | Camilo Sanchez | Sprint 3|
| Key-Value Storage (UserDefaults) | `SessionManager` persists session across app restarts; cross-validates UserDefaults flag with `Auth.auth().currentUser` to avoid stale sessions | Storage |   Camilo Sácnhez | Sprint 3|
| Offline Banner | Animated slide-in banner in `RidesView` when `isOffline = true`; fires when CoreData fallback activates; dismissed automatically when fresh data arrives | Offline | Camilo Sanchez | Sprint 3|
| GPS Location Service | Uses CoreLocation to obtain real-time user coordinates; manages permission handling and publishes location updates to the app | Sensors / Context-Aware | Carlos Santoyo | Sprint ?|
| MapKit Integration | Integrates Apple MapKit for real-world geolocation features including autocomplete, coordinate resolution, and route visualization | External Services | Carlos Santoyo | Sprint ?|
| Address Autocomplete | Implements MKLocalSearchCompleter to allow users to input real-world origin and destination addresses in Create Ride flow | External Services / UX | Carlos Santoyo | Sprint ?|
| Ride Route Visualization | Uses MKDirections to compute and display real routes between origin and destination in RideInProgressView | Maps / Navigation | Carlos Santoyo | Sprint ?|
| Location-Based Ride Creation | Extends ride creation to store geographic coordinates (originLat, originLng, destinationLat, destinationLng) in Firebase | Data Pipeline / Rides | Carlos Santoyo | Sprint ?|
| Context-Aware Ride Experience | Adapts app behavior based on user location, enabling dynamic route generation and personalized ride interaction | Context-Aware | Carlos Santoyo | Sprint ?|
| Smart Ride Urgency Indicator | Analyzes ride seat availability and classifies rides into urgency levels (Almost Full, Filling Fast, Available) to guide user decisions | Rides | Carlos Santoyo | Sprint ?|
| Level Progress Indicator | Calculates the gamification points of a user based on its app usage, and keeps a record of badges won | Gamification | Juan Sebastian Ojeda Romero | Sprint ?|
| Leaderboard | Calculates the top 100 users with the most points quantity in the app | Gamification | Juan Sebastian Ojeda Romero | Sprint ?|
| NSCache, UserDefault on Community View | Uses NSCache and UserDefault to save gamification data on the device to load the app without having to download files repeatedly | Gamification | Juan Sebastian Ojeda Romero| Sprint ?|
| Hash + Timestamp validation | Calculates a Hash for gamification and leaderboard data. Via timestamp, it checks if it has been changed in the last in the hour, and loads data via cache/local storage to avoid using cloud/API calls | Gamification | Juan Sebastian Ojeda Romero | Sprint ?|

---

### Flutter (Dart)
 
| Feature | Description | Category | Author | Sprint |
|--------|------------|----------|--------|--------|
| Login / Sign In | Email + password authentication via Firebase Auth; validates `@uniandes.edu.co` institutional domain; shows loading spinner and friendly error messages | Authentication | Andres Felipe Garcia | Sprint ?|
| Forgot Password | Dialog that calls `FirebaseAuth.sendPasswordResetEmail`; Firebase sends a branded reset email automatically; no backend code required | Authentication | Andres Felipe Garcia | Sprint ?|
| User Registration | Multi-step form (name, email, password, role picker, vehicle plate for drivers); calls `createUserDocument` Cloud Function after Auth account creation; rollback deletes Auth user if CF fails to keep both stores consistent | Authentication | Andres Felipe Garcia | Sprint ?|
| Session Restoration | `SharedPreferences` persists `session_user_id`; on cold start `AuthViewModel` detects the key and navigates directly to `/home` skipping LoginScreen; works fully offline | Authentication | Andres Felipe Garcia | Sprint ?|
| HomeScreen | Personalized greeting, weather chip, rain warning banner, GPS auto-fill origin via Nominatim reverse geocoding, rides carousel, recurring routes via `getRideRecommendations` CF, Explore Alternatives section | Home | Andres Felipe Garcia | Sprint ?|
| Weather Chip & Banner | Calls Open-Meteo API for current temperature, description, and precipitation probability; shows rain warning banner when `willRainSoon = true`; auto-refreshes every 15 min via `Stream` | Home / Context-Aware | Andres Felipe Garcia | Sprint ?|
| GPS Reverse Geocoding | Uses `Geolocator` to get device coordinates then calls Nominatim OpenStreetMap API to resolve a human-readable street address; falls back to hardcoded zone detection if API times out | Context-Aware | Andres Felipe Garcia | Sprint ?|
| LRU Cache (Rides) | `LRUCache<String, List<RideModel>>` backed by `LinkedHashMap`, capacity 50; serves repeated ride queries within a session with zero network calls; ~100 KB max memory footprint | Caching | Andres Felipe Garcia | Sprint ?|
| SQLite Rides Cache | `sqflite` database (`uniride.db`) with `rides` table; populated on every successful Firestore fetch via `RideDao.insertOrReplaceAll()` (batch); served as fallback when offline | Local Storage | Andres Felipe Garcia | Sprint ?|
| Ride Expiry Policies | `deleteExpiredRides()` removes rides whose `departure_time < now`; `deleteStaleRides(maxAge: 6h)` removes rides cached more than 6 hours ago; both run at app start via `addPostFrameCallback` | Local Storage | Andres Felipe Garcia | Sprint ?|
| SharedPreferences Weather | Last successful `WeatherData` persisted as JSON under key `last_weather_json`; read as fallback when Open-Meteo API fails offline; prevents weather chip from going blank | Local Storage | Andres Felipe Garcia | Sprint ?|
| ConnectivityService | Singleton wrapping `connectivity_plus`; exposes `Stream<bool> onStatusChanged` and `Future<bool> isOnline()`; used by all ViewModels to react to network changes in real time | Connectivity | Andres Felipe Garcia | Sprint ?|
| OfflineBanner | Reusable `StatelessWidget` with `AnimatedContainer` (300ms, 36px); red when `isOffline`, amber when `isFromCache`, hidden otherwise; placed as first child inside `SafeArea` on each screen | Connectivity | Andres Felipe Garcia | Sprint ?|
| SyncManager | Processes SQLite `pending_operations` table on reconnect; retries each operation up to 3 times; discards expired `create_ride` entries whose departure time has passed | Connectivity | Andres Felipe Garcia | Sprint ?|
| Firestore Persistence Disabled | `FirebaseFirestore.instance.settings = Settings(persistenceEnabled: false)` ensures our SQLite is the only offline cache, making the strategy fully demonstrable | Connectivity | Andres Felipe Garcia | Sprint ?|
| Weather Stream Auto-refresh | `WeatherViewModel.startAutoRefresh()` creates `Timer.periodic(15 min)` that calls `loadWeather()` and emits to `StreamController.broadcast()`; `_WeatherChip` consumes it via `StreamBuilder` | Concurrency | Andres Felipe Garcia | Sprint ?|
| Future + Callback Pattern | `OpenMeteoRepository.fetchCurrentWithCallback()` demonstrates the legacy `.then().catchError()` pattern alongside the modern `async/await` variant; called once at boot as fire-and-forget | Concurrency | Andres Felipe Garcia | Sprint ?|
| NFC Access Screen | Reads physical NFC tag via `nfc_manager`; calls `verifyNFC` Cloud Function for server-side audit; degrades gracefully offline showing "Verified locally" badge | Context-Aware | Daniel Alfonso Rudas | Sprint ?|
| Chatbot Sheet | Floating bottom sheet powered by `chatbot` Cloud Function (Gemini); renders chat bubbles; disables input offline with contextual message | AI | Daniel Alfonso Rudas | Sprint ?|
| Available Rides Screen | Lists rides from Firestore with search, zone/rating/seats chip filters, and weather-aware ranking; LRU + SQLite fallback offline; `requestRide` CF for reservations | Rides | Andres Felipe Garcia | Sprint ?|
| Ride Details Screen | Full ride info (driver, vehicle, meeting point, seats, price); reserve button calls `requestRide` CF; chat button navigates to driver chat | Rides | Daniel Alfonso Rudas | Sprint ?|
| My Bookings Screen | Passenger's active and past ride requests from Firestore; offline shows SQLite `bookings` table with pending badge | Rides | Daniel Alfonso Rudas | Sprint ?|
| Active Ride Screen (Passenger) | Real-time Firestore listener on `rides/{id}`; freezes on last-known state when offline; panic button uses local notification (hardware, works offline) | Rides | Daniel Alfonso Rudas | Sprint ?|
| Rate Ride Sheet | Post-trip star rating popup; calls rating Cloud Function online; queues in `pending_operations` offline with duplicate-check on sync | Rides | Daniel Alfonso Rudas | Sprint ?|

---

## Sprint 4 features

### iOS (Swift)

| Feature | Description | Category | Author |
|--------|------------|----------|--------|

### Flutter (Dart)
 
| Feature | Description | Category | Author |
|--------|------------|----------|--------|

---

# 4. Multi-threading / Concurrency Strategies

## Swift (iOS)

### Strategy 1 — Structured Concurrency with MainActor

- Description:
- Justification:
- Files:
- Code Snippets:
- Results:
- Author:

---

### Strategy 2 — Parallel Async I/O using async let

- Description:
- Justification:
- Concurrent Operations:
- Files:
- Code Snippets:
- Results:
- Author:

---

### Strategy 3 — Nested Async I/O Operations

- Description:
- Justification:
- Input/Output Dependency Flow:
- Files:
- Code Snippets:
- Results:
- Author:

---

### Strategy 4 — I/O to Main Thread Synchronization

- Description:
- Justification:
- UI Synchronization Flow:
- Files:
- Code Snippets:
- Results:
- Author:

---

## Flutter (Dart)

### Strategy 1 — Streams + Timer.periodic

- Description:
- Justification:
- Files:
- Code Snippets:
- Results:
- Author:

---

### Strategy 2 — Future-based Async Operations

- Description:
- Justification:
- Files:
- Code Snippets:
- Results:
- Author:

---

# 5. Local Storage Strategies

## Swift (iOS)

### Strategy 1 — CoreData Relational Persistence

- Description:
- Justification:
- Entities:
- Predicates / Queries:
- Background Context Usage:
- Files:
- Code Snippets:
- Author:

---

### Strategy 2 — JSON Local File Persistence

- Description:
- Justification:
- Serialization Strategy:
- FileManager Usage:
- Files:
- Code Snippets:
- Author:

---

### Strategy 3 — UserDefaults Session Persistence

- Description:
- Justification:
- Stored Keys:
- Session Restoration Flow:
- Files:
- Code Snippets:
- Author:

---

## Flutter (Dart)

### Strategy 1 — SQLite Local Persistence

- Description:
- Justification:
- Tables:
- DAO Layer:
- Files:
- Code Snippets:
- Author:

---

### Strategy 2 — SharedPreferences Key-Value Persistence

- Description:
- Justification:
- Stored Keys:
- Files:
- Code Snippets:
- Author:

---

# 6. Caching Strategies

## Swift (iOS)

### Strategy 1 — NSCache In-Memory Cache

- Description:
- Justification:
- Memory Limits:
- Cache Keys:
- Files:
- Code Snippets:
- Author:

---

### Strategy 2 — Stale-While-Revalidate (SWR)

- Description:
- Justification:
- Cache Refresh Flow:
- Cache Invalidation:
- Files:
- Code Snippets:
- Author:

---

## Flutter (Dart)

### Strategy 1 — LRU Cache

- Description:
- Justification:
- Eviction Policy:
- Capacity Limits:
- Files:
- Code Snippets:
- Author:

---

# 7. Eventual Connectivity Strategies

## Swift (iOS)

### Strategy 1 — Online-First with CoreData Fallback

- Description:
- Justification:
- Connectivity Flow:
- Fallback Strategy:
- Files:
- Code Snippets:
- Author:

---

### Strategy 2 — Pending Ride Synchronization

- Description:
- Justification:
- SyncManager Flow:
- Expiration Handling:
- Files:
- Code Snippets:
- Author:

---

## Flutter (Dart)

### Strategy 1 — SQLite Pending Operations Queue

- Description:
- Justification:
- Retry Strategy:
- Reconnection Handling:
- Files:
- Code Snippets:
- Author:

---

### Strategy 2 — Connectivity Monitoring

- Description:
- Justification:
- connectivity_plus Integration:
- Offline Banner:
- Files:
- Code Snippets:
- Author:

---

# 8. Business Questions (BQ)

- Dashboard Link:

## Sprint 4 BQs

### Swift (iOS)

#### BQ 1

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

# 9. Micro-Optimization Strategies

## Swift (iOS)

### Optimization 1

- Problem:
- Profiling Tool:
- Before Results:
- Optimization Applied:
- After Results:
- Files:
- Screenshots:
- Author:

---

## Flutter (Dart)

### Optimization 1

- Problem:
- Profiling Tool:
- Before Results:
- Optimization Applied:
- After Results:
- Files:
- Screenshots:
- Author:
