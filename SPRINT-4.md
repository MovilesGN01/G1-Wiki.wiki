# Sprint 4 — Profiling, Micro-optimizations & Data Strategies

---

# 1. Team Information

| Platform | Members | Repo |
|----------|---------|------|
| iOS (Swift) | Edward Camilo Sánchez, Juan Sebastian Ojeda Romero, Carlos Santoyo | [repo ios](https://github.com/MovilesGN01/GN1-Swift.git) |
| Flutter (Dart) | Andres Felipe Garcia, Daniel Alfonso Rudas | [repo Android](https://github.com/MovilesGN01/GN1-Dart.git) |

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

- **Description:** UniRide is a peer-to-peer carpooling platform designed exclusively for the Universidad de los Andes campus community. It connects verified students and faculty who share commutes, enabling cost-effective, safe, and trusted transportation within an institutional environment. The platform operates with a full offline-first architecture across both iOS and Flutter implementations, ensuring usability in low-connectivity campus zones — validated through real Firebase Analytics and BigQuery data pipelines.

- **Target Users:** Students and faculty of Universidad de los Andes, verified by institutional `@uniandes.edu.co` email. Roles: passenger (books rides), driver (offers rides), or both.

- **Revenue Model:** Per-ride commission as a percentage of the ride price paid through the in-app Wallet. Future roadmap includes a premium driver subscription tier with analytics insights and priority listing.

- **Implemented Features Supporting the Value Proposition:**
  - **Authentication & Trust**
    - Institutional email verification (`@uniandes.edu.co`) enforces a campus-exclusive, trusted community
    - Multi-step registration with role selection (passenger, driver, or both); password recovery via email reset
    - Session restoration — persisted across app restarts and fully functional offline
    - NFC Badge Verification — reads physical campus access tags; degrades gracefully to local verification when offline
  - **Ride Marketplace**
    - Available Rides with multi-layer offline fallback (CoreData / SQLite → Firebase) — passengers browse rides even without connectivity, with an animated offline banner indicating the data source
    - Full-text Ride Search with 300 ms debounce — background thread filtering keeps the UI responsive at any list size
    - Advanced Ride Filtering — zone picker, minimum seats stepper, minimum rating selector
    - Quick Reserve and Ride Detail View — streamlined booking flow with duplicate-request guard
    - Smart Ride Urgency Indicator — classifies rides as "Almost Full / Filling Fast / Available" to guide passenger decisions
    - Create Ride with GPS address autocomplete and offline write support; pending rides sync automatically on reconnect; expired pending rides surface as one-at-a-time user alerts
    - Favorite Routes — drivers save recurring origin → destination pairs (sorted by use frequency) to pre-fill the Create Ride form faster
    - My Bookings — real-time and offline-capable view of active and past ride requests
    - Rate Ride — post-trip star rating submitted online or queued offline and synced on reconnect
  - **Navigation & Context-Awareness**
    - GPS Location Service with real-time coordinate tracking and permission handling
    - Ride Route Visualization — real-world routes between origin and destination (MapKit Directions)
    - GPS Reverse Geocoding — auto-fills the origin field on HomeScreen using device coordinates
    - Weather-Aware Home — integrates a public weather API for temperature and precipitation probability; rain warning banner auto-refreshes every 15 min and persists the last result for offline display
  - **Safety**
    - Emergency Button (female passengers) — one-tap panic alert during active rides; GPS captured in a background thread; fully offline-first with SQLite durability and unlimited sync retries; passenger receives immediate visual confirmation regardless of connectivity
    - Report User — community moderation with 5 predefined categories and a 300-character description; pending reports queued and retried on reconnect
  - **Finance**
    - Wallet — balance, last 10 transactions, and preferred payment method; 3-layer cache (NSCache → JSON snapshot → Firebase) guarantees instant load and full offline access; auto-refreshes on reconnect; fires Firebase Analytics events for BQ10
  - **Engagement & Retention**
    - Gamification — points, level progress indicator, unlockable badges, and top-100 leaderboard; hash + timestamp validation avoids redundant cloud calls
    - AI Chatbot (Gemini) — in-app trip assistance accessible from any tab; input disabled with contextual message when offline
    - Personalized Ride Recommendations — AI-powered suggestions via `updateUserAnalytics` Cloud Function, cached per session to skip redundant calls on repeat visits
    - Trip History with Statistics — all completed rides with aggregate data (total trips, total COP spent, average rating given, top origin zone, 4-week bar chart); statistics computed in a background thread for zero UI jank on large histories
  - **Support**
    - Help Center — self-service FAQ (Firestore, cached 10 min) + offline-capable support ticket system; tickets created offline sync automatically on reconnect; fires Firebase Analytics events for BQ10
  - **Analytics & Intelligence**
    - Analytics Dashboard — zone peak-hour heatmap and top zones card so drivers optimize their availability; backed by a 300-second in-memory cache
    - Firebase Analytics Pipeline (BQ10) — 8 custom events tagged with `online`/`offline`, `cacheHit`, `loadTime`, and `syncTime` parameters, flowing from Firebase Analytics to BigQuery to Looker Studio

- **Business Questions Supporting the Value Proposition:**
  - **BQ8** — *What is the percentage of female user adoption and ride frequency after the introduction of the in-app emergency button at early morning and late-night hours?* → Validates safety feature ROI and measures real behavioral impact on the highest-risk demographic.
  - **BQ9** — *Which zones have the highest ride demand at their peak hour?* → Enables driver supply optimization and demand forecasting.
  - **BQ10** — *What percentage of support requests and wallet interactions happen while users are offline, and how does eventual connectivity improve feature usability?* → Quantifies the ROI of the offline-first architecture and validates the engineering investment in eventual connectivity.
  - **BQ — Passenger Spending & Engagement** — *How does total COP spent per passenger correlate with gamification level and which origin zones generate the highest revenue per trip?* → Validates the revenue model and identifies high-value user segments.

- **Collected Data:** Ride bookings and completions (origin zone, departure hour, price, seat count); wallet transactions and balance snapshots; support ticket creation timestamps and sync recovery times; feature interactions tagged with `online`/`offline` status at the moment of use; cache hit rates and load times; zone × hour demand distributions; user gamification points, level, badges, and leaderboard position; emergency alert events with GPS coordinates, dispatch timestamp, and sync delay; completed trip history (origin, destination, price paid, rating given) per passenger; female passenger ride frequency at high-risk hours (00:00–06:00 and 21:00–23:59) before and after emergency feature launch; weather conditions (temperature, precipitation probability) correlated with ride demand; NFC badge scan events.

- **Justification:** UniRide's value proposition rests on three pillars: **trust**, **reliability**, and **data-driven supply-demand matching**. Trust is established through institutional email verification, NFC badge confirmation, community moderation (report user), and the emergency button — the only campus commute platform to offer GPS-durable panic alerts for female passengers, directly addressing a key adoption barrier for this demographic. Reliability is demonstrated empirically: BQ10 tracks what fraction of wallet and support interactions occur offline — if that share is significant, the 3-layer cache and SyncManager directly protect revenue and prevent churn. Profiling data reinforces this (99.7% load time reduction on NSCache hit; −80% SwiftUI re-evaluation reduction after RideCard struct extraction), proving micro-optimizations translate into measurable UX improvements that users feel. Data-driven matching is validated by BQ9 (zone peak hours enable supply-side driver optimization) and the Spending & Engagement BQ (correlating gamification level with COP spent, proving retention mechanics generate real revenue). BQ8 closes the investment loop: a measurable increase in female late-night ride frequency after the emergency button launch confirms the feature drives platform adoption — not just safety compliance.
---

# 3. Features List

## Sprint 2 & 3 Features

### iOS (Swift)

| Feature | Description | Category | Author | Sprint |
|---------|-------------|----------|--------|--------|
| Login / Sign In | Email + password authentication via Firebase Auth; validates `@uniandes.edu.co` institutional domain; shows loading state and error alert | Authentication | Camilo Sánchez | Sprint 2 |
| User Registration | Multi-step form (name, role, gender, vehicle info); creates Firestore user document via `createUserDocument` Cloud Function | Authentication | Camilo Sánchez | Sprint 2 |
| Session Restoration | Persists `session_logged_in` + `session_user_id` in UserDefaults; rehydrates `UserSession` from Firestore on cold start via `SessionManager` | Authentication | Camilo Sánchez | Sprint 3 |
| Role-Based Navigation | `RidesView` switches between passenger and driver content based on `UserSession.shared.role`; "both" role shows a segmented picker | Authentication | Camilo Sánchez | Sprint 2 |
| Home Dashboard | Displays personalized greeting, weather snapshot, commute forecast text, and navigation shortcuts; loads data on first appear via `.task` | Home | Camilo Sánchez | Sprint 3 |
| Weather-Aware Commute | Calls `weatherAwareRides` Cloud Function → writes to `analytics_cache/weatherDemand` → reads weather and updates commute forecast text in `HomeView` | Analytics | Camilo Sánchez | Sprint 2 |
| Available Rides (Marketplace) | Online-first ride list (Firebase primary, CoreData fallback); excludes current user's own rides; shows offline banner when serving cached data | Rides | Camilo Sánchez | Sprint 2 |
| Ride Filtering | Zone picker (menu), minimum rating chips, minimum seats stepper; filters recompute in real time via `filterRides()` and `RideRankingService` | Rides | Camilo Sánchez | Sprint 2 |
| Quick Reserve | In-line reserve button on ride cards; checks duplicate request state from real-time listener and startup snapshot; shows per-card loading spinner | Rides | Camilo Sánchez | Sprint 2 |
| Ride Detail View | Full ride info card: driver name, rating, gender, price, zone, seat count, urgency label; duplicate-request check on appear | Rides | Camilo Sánchez | Sprint 2 |
| Ride Reservation | Calls `createRideRequest` Cloud Function; handles `.success`, `.alreadyRequested`, and `.failure` result cases | Rides | Camilo Sánchez | Sprint 2 |
| My Requests (Passenger) | Real-time Firestore listener for the current passenger's requests; drives "Request already sent" / "Ride completed" disabled button states | Rides | Camilo Sánchez | Sprint 2 |
| Create Ride (Driver) | Form with origin/destination (via `LocationSearchService`), zone, departure time, seats, and price in COP; saves coordinates to Firestore on success | Driver | Camilo Sánchez | Sprint 2 |
| Offline Ride Creation | Offline-first write: attempts Firebase first; on network failure saves to CoreData with `status = "pending"` and a local UUID; shows "Saved Offline" alert | Offline | Camilo Sánchez | Sprint 3 |
| Pending Ride UI | Shows orange "Pending" badge and "Will sync when online" label for unsynced rides; disables "Start Ride" and "View Requests" until synced | Driver | Camilo Sánchez | Sprint 3 |
| SyncManager (Eventual Sync) | Iterates `status = "pending"` CoreData rows on screen appear; pushes each to Firebase; deletes on success; surfaces expired rides as user alerts | Offline | Camilo Sánchez | Sprint 3 |
| Expired Ride Alerts | `RidesView` shows "Ride Not Created" alert for pending rides whose departure time passed before connectivity was restored; consumed one at a time | Offline | Camilo Sánchez | Sprint 3 |
| Finish Ride | Calls `finishRide` Cloud Function; marks passenger requests completed; triggers `updateUserAnalytics` so recommendation data is refreshed immediately | Driver | Camilo Sánchez | Sprint 2 |
| Personalized Recommendations | Calls `updateUserAnalytics` + reads `user_analytics/{userId}` from Firestore; filters active rides; served from `NSCache` on repeat visits within the same session | Analytics | Camilo Sánchez | Sprint 2 |
| AI Chatbot (Gemini) | Sends user messages to Gemini API via `chatbot` Cloud Function; renders chat bubbles in real time; floating button accessible from any tab | AI | Camilo Sánchez | Sprint 2 |
| CoreData Offline Cache | Programmatic `NSManagedObjectModel` (no `.xcdatamodeld`); caches Firebase ride list to disk; `NSBatchDeleteRequest` preserves `status = "pending"` rows | Storage | Camilo Sánchez | Sprint 3 |
| NSCache (In-Memory) | `CacheService` wraps `NSCache<NSString, NSArray>` with 100-entry / 5 MB limits; caches recommended rides per session; skips Cloud Function call on hit | Storage | Camilo Sánchez | Sprint 3 |
| Key-Value Storage (UserDefaults) | `SessionManager` persists session across app restarts; cross-validates UserDefaults flag with `Auth.auth().currentUser` to avoid stale sessions | Storage | Camilo Sánchez | Sprint 3 |
| Offline Banner | Animated slide-in banner in `RidesView` when `isOffline = true`; fires when CoreData fallback activates; dismissed automatically when fresh data arrives | Offline | Camilo Sánchez | Sprint 3 |
| GPS Location Service | Uses CoreLocation to obtain real-time user coordinates; manages permission handling and publishes location updates to the app | Sensors / Context-Aware | Carlos Santoyo | Sprint 2 |
| MapKit Integration | Integrates Apple MapKit for real-world geolocation features including autocomplete, coordinate resolution, and route visualization | External Services | Carlos Santoyo | Sprint 2 |
| Address Autocomplete | Implements MKLocalSearchCompleter to allow users to input real-world origin and destination addresses in Create Ride flow | External Services / UX | Carlos Santoyo | Sprint 2 |
| Ride Route Visualization | Uses MKDirections to compute and display real routes between origin and destination in RideInProgressView | Maps / Navigation | Carlos Santoyo | Sprint 2 |
| Location-Based Ride Creation | Extends ride creation to store geographic coordinates (originLat, originLng, destinationLat, destinationLng) in Firebase | Data Pipeline / Rides | Carlos Santoyo | Sprint 2 |
| Context-Aware Ride Experience | Adapts app behavior based on user location, enabling dynamic route generation and personalized ride interaction | Context-Aware | Carlos Santoyo | Sprint 2 |
| Smart Ride Urgency Indicator | Analyzes ride seat availability and classifies rides into urgency levels (Almost Full, Filling Fast, Available) to guide user decisions | Rides | Carlos Santoyo | Sprint 2 |
| Level Progress Indicator | Calculates the gamification points of a user based on its app usage, and keeps a record of badges won | Gamification | Juan Sebastian Ojeda Romero | Sprint 3 |
| Leaderboard | Calculates the top 100 users with the most points quantity in the app | Gamification | Juan Sebastian Ojeda Romero | Sprint 3 |
| NSCache, UserDefault on Community View | Uses NSCache and UserDefault to save gamification data on the device to load the app without having to download files repeatedly | Gamification | Juan Sebastian Ojeda Romero | Sprint 3 |
| Hash + Timestamp validation | Calculates a Hash for gamification and leaderboard data. Via timestamp, it checks if it has been changed in the last hour, and loads data via cache/local storage to avoid using cloud/API calls | Gamification | Juan Sebastian Ojeda Romero | Sprint 3 |

---

### Flutter (Dart)

| Feature | Description | Category | Author | Sprint |
|---------|-------------|----------|--------|--------|
| Login / Sign In | Email + password authentication via Firebase Auth; validates `@uniandes.edu.co` institutional domain; shows loading spinner and friendly error messages | Authentication | Andres Felipe Garcia | Sprint 2 |
| Forgot Password | Dialog that calls `FirebaseAuth.sendPasswordResetEmail`; Firebase sends a branded reset email automatically; no backend code required | Authentication | Andres Felipe Garcia | Sprint 2 |
| User Registration | Multi-step form (name, email, password, role picker, vehicle plate for drivers); calls `createUserDocument` Cloud Function after Auth account creation; rollback deletes Auth user if CF fails | Authentication | Andres Felipe Garcia | Sprint 2 |
| Session Restoration | `SharedPreferences` persists `session_user_id`; on cold start `AuthViewModel` detects the key and navigates directly to `/home` skipping LoginScreen; works fully offline | Authentication | Andres Felipe Garcia | Sprint 2 |
| HomeScreen | Personalized greeting, weather chip, rain warning banner, GPS auto-fill origin via Nominatim reverse geocoding, rides carousel, recurring routes via `getRideRecommendations` CF, Explore Alternatives section | Home | Andres Felipe Garcia | Sprint 3 |
| Weather Chip & Banner | Calls Open-Meteo API for current temperature, description, and precipitation probability; shows rain warning banner when `willRainSoon = true`; auto-refreshes every 15 min via `Stream` | Home / Context-Aware | Andres Felipe Garcia | Sprint 3 |
| GPS Reverse Geocoding | Uses `Geolocator` to get device coordinates then calls Nominatim OpenStreetMap API to resolve a human-readable street address; falls back to hardcoded zone detection if API times out | Context-Aware | Andres Felipe Garcia | Sprint 3 |
| LRU Cache (Rides) | `LRUCache<String, List<RideModel>>` backed by `LinkedHashMap`, capacity 50; serves repeated ride queries within a session with zero network calls; ~100 KB max memory footprint | Caching | Andres Felipe Garcia | Sprint 3 |
| SQLite Rides Cache | `sqflite` database (`uniride.db`) with `rides` table; populated on every successful Firestore fetch via `RideDao.insertOrReplaceAll()` (batch); served as fallback when offline | Local Storage | Andres Felipe Garcia | Sprint 3 |
| Ride Expiry Policies | `deleteExpiredRides()` removes rides whose `departure_time < now`; `deleteStaleRides(maxAge: 6h)` removes rides cached more than 6 hours ago; both run at app start via `addPostFrameCallback` | Local Storage | Andres Felipe Garcia | Sprint 3 |
| SharedPreferences Weather | Last successful `WeatherData` persisted as JSON under key `last_weather_json`; read as fallback when Open-Meteo API fails offline; prevents weather chip from going blank | Local Storage | Andres Felipe Garcia | Sprint 3 |
| ConnectivityService | Singleton wrapping `connectivity_plus`; exposes `Stream<bool> onStatusChanged` and `Future<bool> isOnline()`; used by all ViewModels to react to network changes in real time | Connectivity | Andres Felipe Garcia | Sprint 3 |
| OfflineBanner | Reusable `StatelessWidget` with `AnimatedContainer` (300ms, 36px); red when `isOffline`, amber when `isFromCache`, hidden otherwise; placed as first child inside `SafeArea` on each screen | Connectivity | Andres Felipe Garcia | Sprint 3 |
| SyncManager | Processes SQLite `pending_operations` table on reconnect; retries each operation up to 3 times; discards expired `create_ride` entries whose departure time has passed | Connectivity | Andres Felipe Garcia | Sprint 3 |
| Firestore Persistence Disabled | `FirebaseFirestore.instance.settings = Settings(persistenceEnabled: false)` ensures our SQLite is the only offline cache, making the strategy fully demonstrable | Connectivity | Andres Felipe Garcia | Sprint 3 |
| Weather Stream Auto-refresh | `WeatherViewModel.startAutoRefresh()` creates `Timer.periodic(15 min)` that calls `loadWeather()` and emits to `StreamController.broadcast()`; `_WeatherChip` consumes it via `StreamBuilder` | Concurrency | Andres Felipe Garcia | Sprint 3 |
| Future + Callback Pattern | `OpenMeteoRepository.fetchCurrentWithCallback()` demonstrates the legacy `.then().catchError()` pattern alongside the modern `async/await` variant; called once at boot as fire-and-forget | Concurrency | Andres Felipe Garcia | Sprint 3 |
| NFC Access Screen | Reads physical NFC tag via `nfc_manager`; calls `verifyNFC` Cloud Function for server-side audit; degrades gracefully offline showing "Verified locally" badge | Context-Aware | Daniel Alfonso Rudas | Sprint 3 |
| Chatbot Sheet | Floating bottom sheet powered by `chatbot` Cloud Function (Gemini); renders chat bubbles; disables input offline with contextual message | AI | Daniel Alfonso Rudas | Sprint 3 |
| Available Rides Screen | Lists rides from Firestore with search, zone/rating/seats chip filters, and weather-aware ranking; LRU + SQLite fallback offline; `requestRide` CF for reservations | Rides | Andres Felipe Garcia | Sprint 3 |
| Ride Details Screen | Full ride info (driver, vehicle, meeting point, seats, price); reserve button calls `requestRide` CF; chat button navigates to driver chat | Rides | Daniel Alfonso Rudas | Sprint 3 |
| My Bookings Screen | Passenger's active and past ride requests from Firestore; offline shows SQLite `bookings` table with pending badge | Rides | Daniel Alfonso Rudas | Sprint 3 |
| Active Ride Screen (Passenger) | Real-time Firestore listener on `rides/{id}`; freezes on last-known state when offline; panic button uses local notification (hardware, works offline) | Rides | Daniel Alfonso Rudas | Sprint 3 |
| Rate Ride Sheet | Post-trip star rating popup; calls rating Cloud Function online; queues in `pending_operations` offline with duplicate-check on sync | Rides | Daniel Alfonso Rudas | Sprint 3 |

---

## Sprint 4 Features

### iOS (Swift)

| Feature | Description | Category | Author |
|---------|-------------|----------|--------|
| Ride Search | Full-text ride search presented as `fullScreenCover`; `SearchRidesViewModel` uses Combine `debounce(300ms) + removeDuplicates()` piped to `DispatchQueue.global(qos: .userInitiated)` for background filtering; results published on main thread; `LazyVStack` for efficient rendering | Search / Concurrency | Camilo Sánchez |
| Ride Filter Sheet | Bottom sheet (`RideFilterSheet`) with three filter controls: horizontal zone pill scroller, +/− minimum seats stepper (1–8), and minimum rating picker (All / 4.0+ / 4.5+); replaces previous inline filter UI in `RidesView` | Rides / UX | Camilo Sánchez |
| Analytics Dashboard | `AnalyticsDashboardView` sheet accessible from a card in `HomeView`; backed by `AnalyticsCacheService` with two `NSCache` instances (300-second TTL) for zone peak hours and top zones data; falls back to Firestore on cache miss | Analytics / Caching | Camilo Sánchez |
| Favorite Routes (Local Storage) | Drivers can save origin → destination pairs as favorites stored in a dedicated CoreData stack (`FavoritePersistenceController`); duplicate saves increment `useCount`; favorites sorted by `useCount DESC` and surfaced in `CreateRideView` to pre-fill the form | Local Storage | Camilo Sánchez |
| calculateZonePeakHours (CF) | Firestore trigger (`onDocumentCreated("rides/{rideId}")`); reads all rides, normalises zone names, builds a zone × hour count matrix, and writes to `analytics_cache/zonePeakHours` as a JSON array; paired with a BigQuery view (`zone_peak_hours`) for the BQ9 dashboard | Analytics / Cloud Functions | Camilo Sánchez |
| Wallet | Balance display, last 10 transactions, and preferred payment method selector backed by Firebase Firestore. Uses a 3-layer cache strategy (NSCache → JSON snapshot → Firebase) so the wallet always loads instantly and works fully offline. `NWPathMonitor` auto-refreshes on reconnect. Fires Firebase Analytics events for the BQ10 offline usage pipeline. | Finance / Offline | Carlos Santoyo |
| Help Center | Self-service FAQ (from Firestore `faq` collection, cached 10 min via `FAQCacheService`) and offline-capable support ticket system. Tickets created offline are saved to `pending_support.json` and synced to Firebase automatically on reconnect via `SupportTicketService`. Fires Firebase Analytics events for the BQ10 pipeline. | Support / Offline | Carlos Santoyo |
| Firebase Analytics Pipeline (BQ10) | `AnalyticsService` fires 8 custom events (`wallet_opened`, `wallet_loaded_from_cache`, `wallet_transaction_viewed`, `wallet_offline_snapshot_loaded`, `help_opened`, `ticket_created`, `pending_ticket_synced`, `faq_loaded_cache`) tagged with `online`, `createdOffline`, `syncSuccess`, `cacheHit`, `syncTime`, and `loadTime` parameters. Events flow Firebase Analytics → BigQuery export → Looker Studio dashboard to answer BQ10. | Analytics / Business Intelligence | Carlos Santoyo |
| Report User | Users can report other community members from `UserProfileView`, accessible by tapping any row in the leaderboard. Sheet-based `ReportUserView` presents 5 predefined categories and a 300-character description field; `ReportSource` enum tracks the originating view for future entry points. `ReportViewModel` runs on `@MainActor` and bridges the Cloud Function completion handler to async/await via `withCheckedContinuation` inside a `Task`. Offline: pending report serialized to `UserDefaults` and retried on reconnect. On success, a confirmation screen is shown with no identifying information before dismissal. Cloud Function `reportUser` validates auth, category, and input length before writing to the `reports` Firestore collection. | Community / Safety / Offline | Juan Sebastian Ojeda |

### Flutter (Dart)

| Feature | Description | Category | Author |
|---------|-------------|----------|--------|
|Emergency Button (Female Passenger Safety)| In-app panic button exclusively for female passengers during an active ride. Allows them to discreetly signal that they feel unsafe due to harassment from the driver or another passenger. A persistent purple button on ActiveRideScreen triggers a 5-second countdown confirmation modal before dispatching an alert. The alert captures the current GPS location via Geolocator in a background Isolate, stores the emergency event in SQLite (emergency_events table) for offline durability, and calls the triggerEmergency Cloud Function to write to Firestore emergencies/{id} and notify the platform. If offline, the SQLite write is always performed first (offline-first strategy) and the Cloud Function call is retried on reconnect via SyncManager._syncEmergencies() with no retry cap. The button is only rendered when UserSession.gender == 'female'.| Safety / Concurrency / Local Storage / Offline | Daniel Alfonso Rudas |
| Trip History with Statistics | Dedicated `TripHistoryScreen` for passengers displaying all completed rides with personal aggregate statistics: total trips, total COP spent, average driver rating given, most frequent origin zone, and a weekly trips bar chart (4-week window). Data is loaded from Firestore `rideRequests` (filtered by `passengerId`, `status == 'completed'`) with a SQLite `trip_history` table as offline fallback. Statistics are computed in a background `Isolate` via `TripStatsService.compute()` to avoid frame drops on large histories. Results are cached via a dedicated `LRUCache<String, List<TripModel>>` (capacity 10, key: `'trip_history_{userId}'`) for instant re-entry within the same session. The screen is accessible from `ProfileScreen`. | Analytics / Caching / Local Storage / Offline | Daniel Alfonso Rudas |

---

# 3.5 Views

## Swift (iOS)

### AnalyticsDashboardView

- **File:** `GN1Swift/Views/AnalyticsDashboardView.swift`
- **Description:** Sheet that displays the analytics dashboard — zone peak hours list and top zones card. Presented from `HomeView` when the user taps the demand analytics card.
- **ViewModel:** `AnalyticsDashboardViewModel` — fetches from `AnalyticsCacheService` (NSCache, 300 s TTL); falls back to Firestore on miss.
- **Data displayed:**
  - Zone peak hours: zone name, peak hour (0–23), rides at peak, total rides — sourced from `analytics_cache/zonePeakHours`
  - Top zones — sourced from `analytics_cache/topZones`
- **Entry point:** `HomeView` → `@State var showAnalytics = false` → `.sheet(isPresented: $showAnalytics) { AnalyticsDashboardView() }`
- **Design decision:** Moved from a dedicated tab to a HomeView sheet to keep the tab bar to 4 items and reduce navigation depth.
- **Author:** Camilo Sánchez

---

### SearchRidesView

- **File:** `GN1Swift/Views/SearchRidesView.swift`
- **Description:** Full-screen ride search. Presented as `.fullScreenCover` from `RidesView` when the passenger taps the magnifying glass button in the navigation bar.
- **ViewModel:** `SearchRidesViewModel` — Combine pipeline: `$query.debounce(300ms).removeDuplicates()` → background filter on `DispatchQueue.global(qos: .userInitiated)` → publish results on main thread.
- **Key UI decisions:**
  - Search bar pinned to bottom via `.safeAreaInset(edge: .bottom)` — results scroll above it without being covered by the keyboard.
  - `LazyVStack` for ride results — only renders visible cards.
  - Keyboard auto-focuses on appear.
  - Empty state shown when query is non-empty but no rides match.
- **Author:** Camilo Sánchez

---

### RideFilterSheet

- **File:** `GN1Swift/Views/RideFilterSheet.swift`
- **Description:** Bottom sheet for filtering the available rides list. Presented as `.sheet` from `RidesView` via the sliders button in the `filterBar`.
- **Controls:**

  | Section | Control | Values |
  |---------|---------|--------|
  | Zone | Horizontal pill scroller | All + every zone from loaded rides |
  | Minimum Seats | +/− stepper | 1–8 |
  | Minimum Rating | 3 pill cards | All (0.0) / 4.0+ / 4.5+ |

- **Bindings** (two-way, passed from `PassengerRidesViewModel` via `RidesView`): `selectedZone`, `minSeats`, `minRating`
- **Toolbar:** Reset (restores defaults) · Done (dismisses)
- **Replaces:** The previous inline `filterCard + ratingChipsRow` in `RidesView`.
- **Author:** Camilo Sánchez

---

### WalletView

- **File:** `GN1Swift/Views/WalletView.swift`
- **Description:** Full-screen wallet view accessible from Profile → `ProfileQuickLinksCard`. Displays current balance, last 10 transactions, a tap-to-select preferred payment method picker, and a connection state card. Never shows a blank screen — always serves from cache when offline.
- **ViewModel:** `WalletViewModel` — 3-layer cache-first load (NSCache → JSON snapshot → Firebase); two-way concurrent `async let` Firebase fetches; `NWPathMonitor` for auto-sync on reconnect; `AnalyticsService` events on every interaction.
- **Data displayed:**
  - Wallet balance from Firestore `wallets/{userId}`
  - Last 10 transactions from `wallets/{userId}/transactions` subcollection
  - Preferred payment method (persisted in UserDefaults via `WalletLocalStorageService`, tap-to-select: Credit Card / Debit Card / Cash / PayPal)
  - Connection state card: online/offline status, cache load time vs network load time (ms), data source label (NSCache / Local Snapshot / Firebase Firestore)
- **Entry point:** `ProfileView` → `ProfileQuickLinksCard` → `NavigationLink` → `WalletView`
- **Design decision:** The connection state card is shown in development builds to expose cache vs network load times for profiling; it demonstrates the micro-optimization results directly in the UI.
- **Author:** Carlos Santoyo

---

### HelpCenterView

- **File:** `GN1Swift/Views/HelpCenterView.swift`
- **Description:** Full-screen help center view accessible from Profile → `ProfileQuickLinksCard`. Contains four sections: an expandable FAQ list, a support ticket creation form, a pending tickets list (waiting to sync), and a support history section.
- **ViewModel:** `HelpCenterViewModel` — FAQ served from `FAQCacheService` (NSCache, 10 min TTL); 3-way concurrent `async let` for FAQ + pending + history fetches; `NWPathMonitor` triggers sync on reconnect; ticket creation works fully offline via `pending_support.json`.
- **Data displayed:**
  - FAQ items from Firestore `faq` collection (cached 10 min; 5 hardcoded default items shown when offline or Firestore empty)
  - Ticket creation form: title + description fields; submit works offline
  - Pending tickets: tickets in `pending_support.json` awaiting Firebase sync, shown with "Pending Sync" badge
  - Ticket history: past tickets from Firestore `support_tickets/{userId}/tickets`
- **Entry point:** `ProfileView` → `ProfileQuickLinksCard` → `NavigationLink` → `HelpCenterView`
- **Design decision:** Ticket creation shows success feedback and adds to the pending list immediately without waiting for Firebase confirmation, giving instant user feedback regardless of connectivity.
- **Author:** Carlos Santoyo

---

### UserProfileView

- **File:** `GN1Swift/Views/UserProfileView.swift`
- **Description:** Displays the public gamification profile of another community member - avatar, level, XP progress, streaks, and unlocked badges. Renders a "Report user" button only when the viewed profile does not belong to the current authenticated user to prevent self-reports.
- **ViewModel:** `GamificationViewModel` (shared) - profile data passed directly as a `UserGamification` parameter from the leaderboard, avoiding a redundant fetch.
- **Entry point:** `CommunityView` -> Leaderboard tab -> `NavigationLink` per row -> `UserProfileView`
- **Design decision:** Profile data is injected from the leaderboard payload rather than re-fetched, keeping the transition instant and cache-coherent with what the user already sees in the ranking.
- **Author:** Juan Sebastian Ojeda

---

### ReportUserView

- **File:** `GN1Swift/Views/ReportUserView.swift`
- **Description:** Sheet-based report form presenting a 5-category picker (`ReportCategory` enum: inappropriate behavior, harassment, false information, poor vehicle condition, other) and a 300-character description field. On successful submission replaces the form with a confirmation screen containing no identifying information before dismissal. Accepts a `ReportSource` parameter (`leaderboard`, `rideDetail`) that records the originating context for future entry points without affecting dismissal behavior.
- **ViewModel:** `ReportViewModel` - decorated with `@MainActor`. Submission runs inside a Task bridging the Cloud Function completion handler to async/await via `withCheckedContinuation`. On network failure the pending report is serialized to UserDefaults and can be retried via `retryPendingReportIfNeeded()` on reconnect.
- **Model:** `IncidentReport` - holds `reportedUserId`, `reportedUserName`, `ReportCategory`, and `description`.
- **Entry point:** `UserProfileView` -> "Report user" button -> `.sheet(isPresented:)` -> `ReportUserView`
- **Author:** Juan Sebastian Ojeda

---

## Flutter (Dart)

### EmergencyConfirmationModal

- **File:** lib/features/ride/widgets/emergency_confirmation_modal.dart
- **Description:** Bottom sheet modal presented exclusively to female passengers when they tap the purple panic button on ActiveRideScreen. The modal is designed for discreet, low-friction use — the passenger can signal distress without the driver noticing a dramatic UI change. Displays a 5-second countdown (Timer.periodic, 1-second ticks) with a large animated countdown ring and a "Cancel" button. If the countdown reaches zero without cancellation, it automatically triggers the emergency flow. Manual tap on "SEND ALERT" also dispatches immediately. The modal is non-dismissible by swipe (isDismissible: false) to prevent accidental cancellation.
- **ViewModel:** EmergencyViewModel — orchestrates GPS capture in a background Isolate, SQLite write, Cloud Function call, and pending_operations fallback.
- **Key UI decisions:**
  - Purple color scheme to match the app's verified badge system and signal the feature is female-exclusive.
  - Countdown ring uses TweenAnimationBuilder for a smooth circular progress indicator.
  - Large tap targets (minimum 56 px height) for accessibility compliance.
  - "Cancel" styled as a secondary outlined button to reduce accidental taps.
  - isDismissible: false prevents swipe-to-dismiss.
  - Button only rendered when UserSession.gender == 'female'; invisible to other roles.
- **Entry point:** ActiveRideScreen -> purple panic IconButton (visible only to female passengers) -> showModalBottomSheet(isDismissible: false) ->                 EmergencyConfirmationModal
- **Author:** Daniel Alfonso Rudas

---

### TripHistoryScreen

- **File:** `lib/features/profile/trip_history_screen.dart`
- **Description:** Full-screen trip history view accessible from `ProfileScreen`. Structured in two tabs: **Summary** (statistics cards + weekly bar chart) and **Trips** (scrollable list of completed ride cards sorted by date descending). The Summary tab displays: total trips count, total COP spent, average driver rating given, most frequent origin zone, and a 4-week trips bar chart built with `fl_chart`. Each trip card in the Trips tab shows origin, destination, date, price paid, and the rating the passenger gave.
- **ViewModel:** `TripHistoryViewModel` — loads from `LRUCache` first; on miss fetches from Firestore `rideRequests` (filtered by `passengerId` and `status == 'completed'`); on network failure falls back to SQLite `trip_history` table. Statistics computation delegated to `TripStatsService.compute()` running in a background `Isolate`.
- **Data displayed:**
  - Statistics: `totalTrips`, `totalSpentCOP`, `avgRatingGiven`, `topOriginZone`, `weeklyTripCounts[4]`
  - Trip list: `origin`, `destination`, `completedAt`, `price`, `ratingGiven`
- **Entry point:** `ProfileScreen` → "Trip History" list tile → `context.push('/profile/trip-history')`
- **Design decision:** Statistics are pre-computed in an `Isolate` so the UI renders the chart and cards with no jank even for passengers with 100+ completed rides. The LRU cache key `'trip_history_{userId}'` ensures statistics are not recomputed on repeated visits within the same session.
- **Author:** Daniel Alfonso Rudas

---

# 4. Multi-threading / Concurrency Strategies

## Swift (iOS)

### Strategy 1 — Structured Concurrency with MainActor

- **Description:** `WalletViewModel` and `HelpCenterViewModel` use Swift's structured concurrency model with explicit `MainActor` guarantees. Firebase Firestore completion handlers execute on background threads; `withCheckedThrowingContinuation` bridges these callback-based APIs into Swift `async/await`. All resulting UI state mutations are applied inside `await MainActor.run {}` to guarantee execution on the main thread. `NWPathMonitor` callbacks also use `Task { @MainActor in }` before touching any published properties.

- **Justification:** SwiftUI's `@Published` properties must only be mutated from the main thread. Firestore completion handlers and `NWPathMonitor` callbacks both arrive on background threads. `MainActor` provides compile-time thread safety enforcement through Swift's actor isolation system.

- **Files:** `ViewModels/WalletViewModel.swift`, `ViewModels/HelpCenterViewModel.swift`

- **Code Snippets:**

```swift
await MainActor.run {
    self.balance         = newBalance
    self.transactions    = Array(newTxns.prefix(10))
    self.isOffline       = false
    self.isLoading       = false
    self.networkLoadTime = networkMs
    self.dataSource      = "Firebase Firestore"
}

monitor.pathUpdateHandler = { [weak self] path in
    guard let self = self else { return }
    let online = path.status == .satisfied
    Task { @MainActor in
        if online && self.wasOffline {
            self.isOffline = false
            self.loadWallet()
        }
        self.wasOffline = !online
    }
}
```

- **Results:** Zero main thread violations. SwiftUI renders all published state changes without race conditions, dropped frames, or purple Xcode runtime warnings.
- **Author:** Carlos Santoyo

---

### Strategy 2 — Parallel Async I/O using async let

- **Description:** `WalletViewModel` fires two Firebase reads simultaneously using `async let`. `HelpCenterViewModel` extends this to three concurrent operations: FAQ fetch, pending tickets load, and ticket history fetch — all starting simultaneously.

- **Justification:** Balance and transactions are independent Firestore reads. Sequential `await` doubles total wait time. `async let` makes effective latency `max(t_balance, t_transactions)` instead of `t_balance + t_transactions`. The three-way fetch in `HelpCenterViewModel` saves approximately 60% of sequential wait time.

- **Concurrent Operations:**

  | ViewModel | Parallel Operations |
  |-----------|---------------------|
  | WalletViewModel | `fetchBalance(userId)` + `fetchTransactions(userId)` |
  | HelpCenterViewModel | `fetchFAQ()` + `fetchPendingLocal()` + `fetchTicketHistory(userId)` |

- **Files:** `ViewModels/WalletViewModel.swift`, `ViewModels/HelpCenterViewModel.swift`

- **Code Snippets:**

```swift
async let balanceFetch     = fetchBalance(userId: userId)
async let transactionFetch = fetchTransactions(userId: userId)
let newBalance = try await balanceFetch
let newTxns    = try await transactionFetch

async let faqFetch     = fetchFAQ()
async let pendingFetch = fetchPendingLocal()
async let historyFetch = fetchTicketHistory(userId: userId)
let newFAQ     = try await faqFetch
let newPending = try await pendingFetch
let history    = try await historyFetch
```

- **Results:** Wallet data arrives in approximately the time of the slower single request. Help Center loads all three data sections in one round instead of three sequential rounds.
- **Author:** Carlos Santoyo

---

### Strategy 3 — Nested Async I/O Operations

- **Description:** `loadWallet()` and `loadHelpCenter()` are synchronous functions that internally launch a `Task {}` background closure. Each `Task` calls an `async` function which itself uses `withCheckedThrowingContinuation` to bridge Firestore's callback-based API into Swift `async/await`. This creates a 3-level nesting: synchronous SwiftUI entry point → Task async boundary → async function → continuation-wrapped Firestore callbacks.

- **Justification:** SwiftUI lifecycle modifiers (`.onAppear`) and `NWPathMonitor` path handlers cannot directly `await` async functions. `withCheckedThrowingContinuation` is required to integrate Firestore's callback-based SDK into Swift's structured concurrency model.

- **Input/Output Dependency Flow:**

```
loadWallet() [sync — called from SwiftUI or NWPathMonitor]
  └─▶ Task { [weak self] in
          await self?.refreshFromFirebase(userId: userId)
      }
             └─▶ async let balanceFetch     = fetchBalance(userId)
                 async let transactionFetch = fetchTransactions(userId)
                       └─▶ withCheckedThrowingContinuation { cont in
                               db.collection("wallets").document(userId)
                                 .getDocument { snap, err in cont.resume(returning: ...) }
                           }
                                 └─▶ await MainActor.run { /* update UI */ }
```

- **Files:** `ViewModels/WalletViewModel.swift`, `ViewModels/HelpCenterViewModel.swift`, `Services/SupportTicketService.swift`

- **Code Snippets:**

```swift
func loadWallet() {
    Task { [weak self] in
        await self?.refreshFromFirebase(userId: userId)
    }
}

private func fetchBalance(userId: String) async throws -> Double {
    try await withCheckedThrowingContinuation { cont in
        db.collection("wallets").document(userId).getDocument { snap, err in
            if let err { cont.resume(throwing: err); return }
            cont.resume(returning: snap?.data()?["balance"] as? Double ?? 0.0)
        }
    }
}
```

- **Results:** Clean separation between synchronous SwiftUI lifecycle and asynchronous Firebase I/O. No blocking of the main thread at any level.
- **Author:** Carlos Santoyo

---

### Strategy 4 — I/O to Main Thread Synchronization

- **Description:** Background ride filtering using `DispatchQueue.global(qos: .userInitiated)` with results published back on `DispatchQueue.main`. The search query pipeline uses Combine `debounce + removeDuplicates` to avoid redundant filter operations before dispatching to the background queue.

- **Justification:** Filtering a potentially large list of rides on the main thread would block UI rendering. Offloading to a global queue keeps scroll and keyboard animations smooth.

- **Files:** `ViewModels/SearchRidesViewModel.swift`

- **Code Snippets:**

```swift
$query
    .debounce(for: .milliseconds(300), scheduler: RunLoop.main)
    .removeDuplicates()
    .sink { [weak self] query in
        guard let self else { return }
        DispatchQueue.global(qos: .userInitiated).async {
            let filtered = self.allRides.filter { ride in
                query.isEmpty || ride.origin.localizedCaseInsensitiveContains(query)
                    || ride.destination.localizedCaseInsensitiveContains(query)
                    || ride.zone.localizedCaseInsensitiveContains(query)
            }
            DispatchQueue.main.async { self.results = filtered }
        }
    }
    .store(in: &cancellables)
```

- **Results:** Search response feels instant; no dropped frames on keyword input even with 50+ rides loaded.
- **Author:** Camilo Sánchez

---

## Flutter (Dart)

### Strategy 1 — Streams + Timer.periodic

- **Description:** `WeatherViewModel.startAutoRefresh()` creates a `Timer.periodic` with a 15-minute interval that calls `loadWeather()` on each tick. Results are emitted through a `StreamController.broadcast()`, allowing multiple widgets to subscribe simultaneously. `_WeatherChip` consumes the stream via `StreamBuilder` and rebuilds only when new data arrives.

- **Justification:** Weather data must refresh continuously in the background on a fixed interval. `StreamController.broadcast()` lets multiple listeners react to the same data stream with zero duplicate API calls.

- **Files:** `ViewModels/WeatherViewModel.dart`, `Widgets/WeatherChip.dart`

- **Code Snippets:**

```dart
void startAutoRefresh() {
  _timer = Timer.periodic(const Duration(minutes: 15), (_) => loadWeather());
}

final _weatherController = StreamController<WeatherData>.broadcast();
Stream<WeatherData> get weatherStream => _weatherController.stream;

StreamBuilder<WeatherData>(
  stream: weatherViewModel.weatherStream,
  builder: (context, snapshot) {
    if (!snapshot.hasData) return const WeatherChipSkeleton();
    return WeatherChip(data: snapshot.data!);
  },
)
```

- **Results:** Weather chip auto-refreshes every 15 minutes without user interaction. Multiple widgets share the same data stream with no duplicate API calls.
- **Author:** Daniel Alfonso Rudas

---

### Strategy 2 — Future-based Async Operations

- **Description:** `OpenMeteoRepository` implements two calling conventions: a modern `async/await` variant used throughout the codebase and a legacy `.then().catchError()` Future chain called once at boot as a fire-and-forget operation. Both conventions coexist, demonstrating the evolution of Dart's async model.

- **Justification:** Demonstrating both patterns shows mastery of Dart's async evolution. The fire-and-forget boot call benefits from the callback pattern since it must not block the rest of the init sequence.

- **Files:** `Repositories/OpenMeteoRepository.dart`, `ViewModels/WeatherViewModel.dart`

- **Code Snippets:**

```dart
Future<WeatherData> fetchCurrent() async {
  final response = await http.get(Uri.parse(openMeteoUrl));
  return WeatherData.fromJson(jsonDecode(response.body));
}

void fetchCurrentWithCallback() {
  fetchCurrent()
    .then((data) => _weatherController.add(data))
    .catchError((_) => _loadFromSharedPreferences());
}
```

- **Results:** Smooth app boot with no blocking; fallback to SharedPreferences prevents a blank weather chip on API failure.
- **Author:** Daniel Alfonso Rudas

---

### Strategy 3 — Isolate-Based Background Computation

- **Description:** CPU-intensive work that must not block the UI thread is offloaded to a separate Dart `Isolate` using `Isolate.run()`. Two features use this pattern: (1) `TripStatsService.compute()` aggregates statistics (total spend, average rating, top zone, weekly counts) across potentially hundreds of completed trip records; (2) `EmergencyService.captureLocation()` acquires and formats the GPS fix for the emergency alert payload. Both operations are awaited inside async ViewModel methods and their results applied to published state on the main isolate.

- **Justification:** Dart is single-threaded by default — long-running computations on the main isolate drop frames and make the app feel unresponsive. `Isolate.run()` provides the simplest API for one-shot background computation: spawn, compute, return result, isolate exits. It is the correct tool for stateless, CPU-bound work where the input and output can be serialized.

- **Where applied:**

  | Use Site | Input | Output | Approx. Duration |
  |----------|-------|--------|-----------------|
  | `TripStatsService.compute(trips)` | `List<Map<String,dynamic>>` | `TripStats` | 5–50 ms (scales with trip count) |
  | `EmergencyService.captureLocation()` | — | `EmergencyPayload` (lat, lng, accuracy, timestamp) | 100–2000 ms (GPS fix) |

- **Files:** `lib/features/profile/services/trip_stats_service.dart`, `lib/features/ride/services/emergency_service.dart`, `lib/features/profile/viewmodels/trip_history_viewmodel.dart`, `lib/features/ride/viewmodels/emergency_viewmodel.dart`

- **Code Snippets:**

```dart
class TripStatsService {
  static Future compute(List<Map> trips) {
    return Isolate.run(() => _computeStats(trips));
  }

  static TripStats _computeStats(List<Map> trips) {
    double totalSpent = 0;
    double totalRating = 0;
    int ratedCount = 0;
    final zoneCounts = {};
    final weekBuckets = List.filled(4, 0);
    final now = DateTime.now();

    for (final t in trips) {
      totalSpent += (t['price'] as num?)?.toDouble() ?? 0;
      final rating = (t['ratingGiven'] as num?)?.toDouble();
      if (rating != null) { totalRating += rating; ratedCount++; }
      final zone = t['zone'] as String? ?? 'Unknown';
      zoneCounts[zone] = (zoneCounts[zone] ?? 0) + 1;
      final ts = t['completedAt'] as int? ?? 0;
      final date = DateTime.fromMillisecondsSinceEpoch(ts);
      final weekIndex = now.difference(date).inDays ~/ 7;
      if (weekIndex < 4) weekBuckets[weekIndex]++;
    }

    return TripStats(
      totalTrips: trips.length,
      totalSpentCOP: totalSpent,
      avgRatingGiven: ratedCount > 0 ? totalRating / ratedCount : 0,
      topOriginZone: zoneCounts.isEmpty ? 'N/A'
          : zoneCounts.entries.reduce((a, b) => a.value >= b.value ? a : b).key,
      weeklyTripCounts: weekBuckets,
    );
  }
}

// GPS capture in isolate — used by EmergencyService
static Future captureLocation() {
  return Isolate.run(() async {
    final pos = await Geolocator.getCurrentPosition(
        desiredAccuracy: LocationAccuracy.high);
    return EmergencyPayload(
      latitude: pos.latitude,
      longitude: pos.longitude,
      accuracy: pos.accuracy,
      timestamp: DateTime.now().millisecondsSinceEpoch,
    );
  });
}
```

- **Results:** `TripHistoryScreen` renders statistics cards and bar chart without dropping frames even for users with 200+ completed trips. The emergency alert button responds instantly — GPS work never blocks the UI, so the countdown modal appears in under 16 ms.
- **Author:** Daniel Alfonso Rudas

---

### Strategy 4 — Timer.periodic for Countdown Coordination

- **Description:** `EmergencyCountdownController` uses `Timer.periodic` with a 1-second interval to drive the confirmation modal countdown. Each tick decrements a `ValueNotifier<int>`. When the counter reaches zero, the timer cancels itself and calls `onConfirmed()`. The `ValueNotifier` is consumed by a `ValueListenableBuilder` so only the countdown ring and label rebuild on each tick — not the entire modal tree.

- **Justification:** `Timer.periodic` is more predictable than `Future.delayed` chains (which can drift) and more resource-efficient than `Stream.periodic` for this use case. Rebuilding only the countdown widget via `ValueListenableBuilder` avoids unnecessary re-layouts during a performance-critical state where the user may be in distress.

- **Files:** `lib/features/ride/controllers/emergency_countdown_controller.dart`, `lib/features/ride/widgets/emergency_confirmation_modal.dart`

- **Code Snippets:**

```dart
class EmergencyCountdownController {
  static const int _totalSeconds = 5;
  final ValueNotifier secondsLeft = ValueNotifier(_totalSeconds);
  Timer? _timer;
  final VoidCallback onConfirmed;

  EmergencyCountdownController({required this.onConfirmed});

  void start() {
    _timer = Timer.periodic(const Duration(seconds: 1), (_) {
      if (secondsLeft.value <= 1) {
        _timer?.cancel();
        onConfirmed();
      } else {
        secondsLeft.value--;
      }
    });
  }

  void cancel() { _timer?.cancel(); secondsLeft.value = _totalSeconds; }
  void dispose() { _timer?.cancel(); secondsLeft.dispose(); }
}

// Widget — only countdown ring rebuilds on each tick
ValueListenableBuilder(
  valueListenable: _controller.secondsLeft,
  builder: (context, seconds, _) => Column(children: [
    CountdownRing(seconds: seconds, total: 5),
    Text('$seconds', style: Theme.of(context).textTheme.displayLarge
        ?.copyWith(color: Colors.purple[700])),
  ]),
)
```

- **Results:** Countdown is frame-accurate and drift-free. Only the countdown ring widget rebuilds on each 1-second tick, keeping the frame budget well under 16 ms.
- **Author:** Daniel Alfonso Rudas

---

# 5. Local Storage Strategies

## Swift (iOS)

### Strategy 1 — CoreData Relational Persistence

- **Description:** A dedicated, standalone `NSPersistentContainer` built entirely in code stores user favorite routes. The entity `FavoriteRouteEntity` holds origin, destination, zone, and a `useCount` that increments on duplicate saves. All reads and writes run on a background context.

- **Justification:** Favorites are durable user data that must survive app restarts. CoreData was chosen over UserDefaults because the data is relational and the list needs to be queried and sorted at runtime.

- **Entities:**

  | Entity | Attributes |
  |--------|-----------|
  | FavoriteRouteEntity | `id: UUID`, `origin: String`, `destination: String`, `zone: String`, `useCount: Int32`, `savedAt: Date` |

- **Predicates / Queries:**
  - Fetch all: `NSSortDescriptor(key: "useCount", ascending: false)`
  - Duplicate check: `NSPredicate(format: "origin == %@ AND destination == %@", origin, destination)`

- **Files:** `Services/FavoritePersistenceController.swift`, `Services/FavoriteRouteLocalDataSource.swift`, `ViewModels/FavoritesViewModel.swift`

- **Code Snippets:**

```swift
let model = NSManagedObjectModel()
let entity = NSEntityDescription()
entity.name = "FavoriteRouteEntity"
entity.managedObjectClassName = "FavoriteRouteEntity"
model.entities = [entity]
container = NSPersistentContainer(name: "FavoritesModel", managedObjectModel: model)
```

- **Author:** Camilo Sánchez

---

### Strategy 2 — JSON Local File Persistence

- **Description:** Two `Codable` structs are serialized to JSON files in the app's Documents directory. `wallet_snapshot.json` stores the last known wallet state. `pending_support.json` stores `SupportTicket` objects created while offline. Both files use atomic writes to prevent partial corruption on crash.

- **Justification:** JSON files survive app restarts unlike `NSCache`. They require no schema migration and are a perfect fit for simple `Codable` structs.

- **Files:** `Services/WalletLocalStorageService.swift`, `Services/SupportTicketService.swift`

- **Code Snippets:**

```swift
func saveWalletSnapshot(_ snapshot: WalletSnapshot) {
    guard let url = snapshotURL,
          let data = try? JSONEncoder().encode(snapshot) else { return }
    try? data.write(to: url, options: .atomic)
}

func createTicket(title: String, description: String) -> SupportTicket {
    var pending = loadPendingTickets()
    let ticket = SupportTicket(id: UUID().uuidString, title: title,
                               description: description, status: "pending_sync",
                               createdAt: Date().timeIntervalSince1970)
    pending.append(ticket)
    savePending(pending)
    return ticket
}
```

- **Author:** Carlos Santoyo

---

### Strategy 3 — UserDefaults Session Persistence

- **Description:** `UserDefaults` provides instant key-value persistence for session state and feature preferences/metrics.

- **Stored Keys:**

  | Key | Type | Purpose | Author |
  |-----|------|---------|--------|
  | `session_logged_in` | Bool | Auth state persistence across app restarts | Camilo Sánchez |
  | `session_user_id` | String | Current authenticated user ID | Camilo Sánchez |
  | `wallet_preferredPaymentMethod` | String | Last selected payment method | Carlos Santoyo |
  | `metric_walletOpenCount` | Int | Total number of wallet opens | Carlos Santoyo |
  | `metric_offlineWalletOpenCount` | Int | Wallet opens that occurred while offline | Carlos Santoyo |
  | `metric_faqOpenCount` | Int | Total FAQ section views | Carlos Santoyo |
  | `metric_lastTicketCreatedAt` | Double | Timestamp of the most recent support ticket | Carlos Santoyo |

- **Files:** `Services/SessionManager.swift`, `Services/WalletLocalStorageService.swift`, `ViewModels/WalletViewModel.swift`, `ViewModels/HelpCenterViewModel.swift`

- **Code Snippets:**

```swift
var preferredPaymentMethod: String {
    get { defaults.string(forKey: "wallet_preferredPaymentMethod") ?? "Credit Card" }
    set { defaults.set(newValue, forKey: "wallet_preferredPaymentMethod") }
}
```

- **Author:** Carlos Santoyo (metrics / preferences), Camilo Sánchez (session)

---

## Flutter (Dart)

### Strategy 1 — SQLite Local Persistence

- **Description:** `sqflite` provides a structured local database (`uniride.db`) with dedicated tables for rides, bookings, pending operations, emergency events, and trip history. `RideDao` handles CRUD with batch inserts for efficient cache population. Expiry policies run at app start to remove stale or expired entries.

- **Tables:**

  | Table | Key Columns | Purpose |
  |-------|------------|---------|
  | `rides` | `id TEXT PK`, `driverId TEXT`, `origin TEXT`, `destination TEXT`, `zone TEXT`, `departureTime INTEGER`, `seats INTEGER`, `price REAL`, `rating REAL`, `cachedAt INTEGER` | Ride list cache + offline write buffer |
  | `bookings` | `id TEXT PK`, `rideId TEXT`, `status TEXT`, `createdAt INTEGER` | Passenger bookings fallback |
  | `pending_operations` | `id TEXT PK`, `type TEXT`, `payload TEXT`, `retries INTEGER`, `createdAt INTEGER` | Offline write queue |
  | `emergency_events` | `id TEXT PK`, `userId TEXT`, `rideId TEXT`, `latitude REAL`, `longitude REAL`, `accuracy REAL`, `createdAt INTEGER`, `synced INTEGER` | Durable offline write buffer for emergency alerts |
  | `trip_history` | `id TEXT PK`, `userId TEXT`, `rideId TEXT`, `origin TEXT`, `destination TEXT`, `zone TEXT`, `price REAL`, `ratingGiven REAL`, `completedAt INTEGER`, `cachedAt INTEGER` | Completed trip cache for TripHistoryScreen |

- **Expiry Policies:**
  - `emergency_events`: rows with `synced = 1` older than 30 days purged at app start via `deleteOldSyncedEmergencies()`.
  - `trip_history`: rows older than 7 days (`cachedAt < now - 7d`) deleted by `deleteStaleHistory()` at app start.

- **Files:** `lib/core/db/database_helper.dart`, `lib/core/db/daos/ride_dao.dart`, `lib/core/db/daos/emergency_dao.dart`, `lib/core/db/daos/trip_history_dao.dart`

- **Code Snippets:**

```dart
// Schema additions (version bump 2 → 3)
await db.execute('''
  CREATE TABLE IF NOT EXISTS emergency_events (
    id TEXT PRIMARY KEY, userId TEXT NOT NULL, rideId TEXT NOT NULL,
    latitude REAL NOT NULL, longitude REAL NOT NULL, accuracy REAL NOT NULL,
    createdAt INTEGER NOT NULL, synced INTEGER NOT NULL DEFAULT 0
  )
''');

await db.execute('''
  CREATE TABLE IF NOT EXISTS trip_history (
    id TEXT PRIMARY KEY, userId TEXT NOT NULL, rideId TEXT NOT NULL,
    origin TEXT, destination TEXT, zone TEXT,
    price REAL, ratingGiven REAL, completedAt INTEGER, cachedAt INTEGER NOT NULL
  )
''');

// Batch insert for trips
Future<void> cacheAll(List<TripModel> trips, String userId) async {
  final db = await database;
  final batch = db.batch();
  final now = DateTime.now().millisecondsSinceEpoch;
  for (final trip in trips) {
    batch.insert('trip_history', {...trip.toMap(), 'cachedAt': now},
        conflictAlgorithm: ConflictAlgorithm.replace);
  }
  await batch.commit(noResult: true);
}
```

- **Author:** Daniel Alfonso Rudas (emergency_events, rides, trip_history)

---

### Strategy 2 — SharedPreferences Key-Value Persistence

- **Description:** `SharedPreferences` persists session state (`session_user_id`) and the last successful weather API response (`last_weather_json`), both surviving app restarts with instant read access.

- **Stored Keys:**

  | Key | Type | Purpose |
  |-----|------|---------|
  | `session_user_id` | String | Authenticated user ID for cold-start session restoration |
  | `last_weather_json` | String | Last successful weather response serialized as JSON |

- **Files:** `Services/SessionService.dart`, `Repositories/WeatherRepository.dart`

- **Code Snippets:**

```dart
Future<bool> restoreSession() async {
  final prefs = await SharedPreferences.getInstance();
  final userId = prefs.getString('session_user_id');
  if (userId != null) { UserSession.instance.userId = userId; return true; }
  return false;
}

Future<WeatherData?> loadCachedWeather() async {
  final prefs = await SharedPreferences.getInstance();
  final json = prefs.getString('last_weather_json');
  if (json == null) return null;
  return WeatherData.fromJson(jsonDecode(json));
}
```

- **Author:** Daniel Alfonso Rudas

### Strategy 3 — SQLite Emergency Events Table and Trip History Table

- **Description:** Two new SQLite tables extend the existing `uniride.db` schema (version bump 2 → 3 via `onUpgrade`). The `emergency_events` table stores emergency alerts dispatched by female passengers — both as a durable offline write buffer and as a permanent audit log. The `trip_history` table caches completed trip records for `TripHistoryScreen`, avoiding a repeated Firestore fetch on every profile visit.

- **Justification:** Emergency events are the highest-stakes write in the app — losing one because the device had no connectivity at the moment of panic would be a critical failure. SQLite persistence guarantees the event survives app termination and is replayed when connectivity is restored. Trip history is an ideal cache target: it is append-only (completed trips never change), grows slowly, and is read frequently by passengers checking their history.

- **Schema:**

  | Table | Key Columns | Purpose |
  |-------|------------|---------|
  | `emergency_events` | `id TEXT PK`, `userId TEXT`, `rideId TEXT`, `latitude REAL`, `longitude REAL`, `accuracy REAL`, `createdAt INTEGER`, `synced INTEGER DEFAULT 0` | Durable offline write buffer for female passenger emergency alerts |
  | `trip_history` | `id TEXT PK`, `userId TEXT`, `rideId TEXT`, `origin TEXT`, `destination TEXT`, `zone TEXT`, `price REAL`, `ratingGiven REAL`, `completedAt INTEGER`, `cachedAt INTEGER` | Completed trip cache for TripHistoryScreen offline fallback |

- **Expiry Policies:**
  - `emergency_events`: rows with `synced = 1` older than 30 days are purged at app start via `deleteOldSyncedEmergencies()`.
  - `trip_history`: rows older than 7 days (`cachedAt < now - 7d`) are deleted by `deleteStaleHistory()` at app start via the same `addPostFrameCallback` hook used by `deleteStaleRides()`.

- **Files:** `lib/core/db/database_helper.dart` (schema migration), `lib/core/db/daos/emergency_dao.dart`, `lib/core/db/daos/trip_history_dao.dart`, `lib/features/ride/services/emergency_service.dart`, `lib/features/profile/repositories/trip_history_repository.dart`

- **Code Snippets:**

```dart
// Schema — added in onUpgrade (version bump 2 → 3)
await db.execute('''
  CREATE TABLE IF NOT EXISTS emergency_events (
    id TEXT PRIMARY KEY,
    userId TEXT NOT NULL,
    rideId TEXT NOT NULL,
    latitude REAL NOT NULL,
    longitude REAL NOT NULL,
    accuracy REAL NOT NULL,
    createdAt INTEGER NOT NULL,
    synced INTEGER NOT NULL DEFAULT 0
  )
''');

await db.execute('''
  CREATE TABLE IF NOT EXISTS trip_history (
    id TEXT PRIMARY KEY,
    userId TEXT NOT NULL,
    rideId TEXT NOT NULL,
    origin TEXT, destination TEXT, zone TEXT,
    price REAL, ratingGiven REAL,
    completedAt INTEGER, cachedAt INTEGER NOT NULL
  )
''');

// EmergencyDao — insert event offline
Future insertEmergency(EmergencyEvent event) async {
  final db = await database;
  await db.insert('emergency_events', event.toMap(),
      conflictAlgorithm: ConflictAlgorithm.replace);
}

// TripHistoryDao — batch cache after Firestore fetch
Future cacheAll(List trips, String userId) async {
  final db = await database;
  final batch = db.batch();
  final now = DateTime.now().millisecondsSinceEpoch;
  for (final trip in trips) {
    batch.insert('trip_history', {...trip.toMap(), 'cachedAt': now},
        conflictAlgorithm: ConflictAlgorithm.replace);
  }
  await batch.commit(noResult: true);
}
```

- **Author:** Daniel Alfonso Rudas

---

# 6. Caching Strategies

## Swift (iOS)

### Strategy 1 — NSCache In-Memory Cache with TTL

- **Description:** `AnalyticsCacheService` wraps two `NSCache` instances for zone peak hours and top zones, each with a 300-second TTL enforced by a `cachedAt` timestamp. On cache hit within TTL the Firestore read is skipped entirely.

- **Cache Keys:** `"zonePeakHours"`, `"topZones"`

- **Files:** `Services/AnalyticsCacheService.swift`, `ViewModels/AnalyticsDashboardViewModel.swift`

- **Code Snippets:**

```swift
private let ttl: TimeInterval = 300
private var zoneCache = NSCache<NSString, NSArray>()
private var zoneCachedAt: Date?

func getZonePeakHours() -> [ZonePeakHour]? {
    guard let cached = zoneCache.object(forKey: "zonePeakHours"),
          let ts = zoneCachedAt, Date().timeIntervalSince(ts) < ttl
    else { return nil }
    return cached as? [ZonePeakHour]
}
```

- **Author:** Camilo Sánchez

---

### Strategy 2 — Stale-While-Revalidate (SWR)

- **Description:** `WalletViewModel` and `HelpCenterViewModel` serve any available cached data immediately (NSCache → JSON file → hardcoded defaults), then fire a background Firebase refresh. When fresh data arrives the UI updates silently. The user sees data instantly on every open.

- **Justification:** For wallet and support data, showing a slightly stale value immediately is always better than a loading spinner. The SWR pattern achieves both instant perceived performance and eventual correctness.

- **Cache Refresh Flow:**

```
openWallet() / loadHelpCenter()
  ├── NSCache hit + TTL valid? → serve immediately + Task { refreshFromFirebase() }
  ├── JSON snapshot exists?    → serve snapshot   + Task { refreshFromFirebase() }
  └── No cache                 → show spinner     + Task { refreshFromFirebase() }
                                                         └── update NSCache + JSON snapshot + UI
```

- **Files:** `Services/WalletCacheService.swift`, `Services/FAQCacheService.swift`, `Services/WalletLocalStorageService.swift`, `ViewModels/WalletViewModel.swift`, `ViewModels/HelpCenterViewModel.swift`

- **Code Snippets:**

```swift
func loadWallet() {
    if let cached = cache.transactions(forKey: userId) {
        transactions = buildFromCache(cached)
        isLoading    = false
        Task { [weak self] in await self?.refreshFromFirebase(userId: userId) }
        return
    }
    if let snapshot = localStorage.loadWalletSnapshot() {
        balance      = snapshot.balance
        transactions = Array(snapshot.transactions.prefix(10))
        isLoading    = false
    }
    Task { [weak self] in await self?.refreshFromFirebase(userId: userId) }
}
```

- **Author:** Carlos Santoyo

---

## Flutter (Dart)

### Strategy 1 — LRU Cache for Rides

- **Description:** `LRUCache<String, List<RideModel>>` is a generic in-memory cache backed by a `LinkedHashMap` with a maximum capacity of 50 entries. On every cache hit, the accessed entry is moved to the most recently used position. When capacity is exceeded, the least recently used entry is automatically evicted.

- **Eviction Policy:** Least Recently Used. **Capacity:** 50 entries; ~100 KB peak memory.

- **Files:** `Cache/LRUCache.dart`, `Repositories/RideRepository.dart`

- **Code Snippets:**

```dart
class LRUCache<K, V> {
  final int capacity;
  final _map = LinkedHashMap<K, V>();

  LRUCache(this.capacity);

  V? get(K key) {
    if (!_map.containsKey(key)) return null;
    final value = _map.remove(key)!;
    _map[key] = value;
    return value;
  }

  void put(K key, V value) {
    _map.remove(key);
    _map[key] = value;
    if (_map.length > capacity) _map.remove(_map.keys.first);
  }
}
```

- **Author:** Daniel Alfonso Rudas

---

### Strategy 2 — LRU Cache for Trip History

- **Description:** A dedicated `LRUCache<String, List<TripModel>>` (capacity 10) held by `TripHistoryRepository` caches completed trip lists per user. Cache key: `'trip_history_{userId}'`. On a hit, `TripStatsService.compute()` runs immediately on the cached list in a background `Isolate` — no network call, no SQLite read. On a miss, Firestore is queried, the result is stored in both SQLite and the LRU cache, and stats are computed from the fresh list. `invalidate()` is called when a ride is marked completed so the next load reflects the new entry.

- **Justification:** Trip history is read every time a passenger opens their profile section. The list is append-only during a session. Capacity 10 is sufficient since only one user's history is needed at a time, keeping memory use negligible while still covering repeated profile visits within a session.

- **Eviction Policy:** Least Recently Used — same `LinkedHashMap`-backed algorithm as the rides cache. `invalidate('trip_history_{userId}')` called on ride completion.

- **Files:** `lib/core/cache/lru_cache.dart` (reused), `lib/features/profile/repositories/trip_history_repository.dart`, `lib/features/profile/viewmodels/trip_history_viewmodel.dart`

- **Code Snippets:**

```dart
class TripHistoryRepository {
  final _cache = LRUCache>(capacity: 10);
  final _dao = TripHistoryDao();

  Future<List> getTrips(String userId) async {
    final key = 'trip_history_$userId';

    // L1: LRU in-memory cache
    final cached = _cache.get(key);
    if (cached != null) return cached;

    // L2: Firestore
    try {
      final trips = await _fetchFromFirestore(userId);
      _cache.put(key, trips);
      unawaited(_dao.cacheAll(trips, userId));  // background SQLite write
      return trips;
    } catch (_) {
      // L3: SQLite offline fallback
      return _dao.getByUserId(userId);
    }
  }

  void invalidate(String userId) => _cache.invalidate('trip_history_$userId');
}
```

- **Results:** Second and subsequent `TripHistoryScreen` opens within the same session are served from RAM (~microseconds). `TripStatsService.compute()` still runs in an `Isolate` on the cached list to keep the UI thread free even on cache hits.
- **Author:** Daniel Alfonso Rudas

---

# 7. Eventual Connectivity Strategies

## Swift (iOS)

### Strategy 1 — Online-First with CoreData Fallback

- **Description:** The Available Rides list uses an online-first strategy where Firebase Firestore is always the primary data source. Every successful fetch writes the full ride list to CoreData. If Firebase is unavailable, the ViewModel loads cached rides from CoreData and shows an animated offline banner. When connectivity is restored via `NWPathMonitor`, the view re-fetches from Firebase and dismisses the banner.

- **Connectivity Flow:**

```
loadRides()
  ├── Firebase success → write CoreData snapshot → display rides → isOffline = false
  └── Firebase error  → isOffline = true → CoreData.fetchCachedRides() → show offline banner
        └── NWPathMonitor detects reconnect → loadRides() → dismiss banner
```

- **Files:** `ViewModels/PassengerRidesViewModel.swift`, `Services/SyncManager.swift`, `Services/CoreDataStack.swift`

- **Code Snippets:**

```swift
func loadRides() {
    db.collection("rides").whereField("status", isEqualTo: "active")
      .getDocuments { [weak self] snap, err in
        if let err = err {
            self?.isOffline = true
            self?.rides = CoreDataStack.shared.fetchCachedRides()
            return
        }
        let fresh = snap?.documents.compactMap { RideModel(document: $0) } ?? []
        CoreDataStack.shared.cacheRides(fresh)
        DispatchQueue.main.async { self?.rides = fresh; self?.isOffline = false }
    }
}
```

- **Author:** Camilo Sánchez

---

### Strategy 2 — Pending Ride Synchronization

- **Description:** When a driver creates a ride offline, `SyncManager` saves it to CoreData with `status = "pending"`. On reconnect, `SyncManager` pushes each pending ride to Firebase and deletes confirmed rows. Expired rides surface as one-at-a-time alerts rather than being silently discarded.

- **Files:** `Services/SyncManager.swift`, `ViewModels/DriverRidesViewModel.swift`

- **Code Snippets:**

```swift
func syncPendingRides() {
    let pending = CoreDataStack.shared.fetchPendingRides()
    guard !pending.isEmpty else { return }
    for ride in pending {
        guard ride.departureTime > Date() else {
            expiredRideIds.append(ride.localId)
            CoreDataStack.shared.delete(ride)
            continue
        }
        callCreateRideFunction(ride) { [weak self] success in
            if success { CoreDataStack.shared.delete(ride) }
        }
    }
}
```

- **Author:** Camilo Sánchez

---

### Strategy 3 — NWPathMonitor Cache-First Fallback

- **Description:** `WalletViewModel` and `HelpCenterViewModel` monitor network state using `NWPathMonitor`. On reconnect each ViewModel re-fetches from Firebase and uploads queued data. When offline, a 3-layer cache stack (NSCache → JSON file → hardcoded defaults) ensures the user always sees data and never encounters a blank screen.

- **Four Scenarios Handled:**

  | Scenario | Behavior |
  |----------|---------|
  | App opens with no connectivity | Load `wallet_snapshot.json` → show balance + transactions with offline banner |
  | Firebase times out mid-session | Fall back to NSCache hit (if TTL valid) or JSON snapshot |
  | Internet restored after offline period | NWPathMonitor fires → re-fetch Firebase → sync pending tickets |
  | Partial data failure | Show whatever data is available — partial data is always better than blank |

- **Files:** `ViewModels/WalletViewModel.swift`, `ViewModels/HelpCenterViewModel.swift`, `Services/SupportTicketService.swift`

- **Code Snippets:**

```swift
private func startNetworkMonitoring() {
    monitor.pathUpdateHandler = { [weak self] path in
        guard let self = self else { return }
        let online = path.status == .satisfied
        Task { @MainActor in
            if online && self.wasOffline {
                self.isOffline = false
                self.loadWallet()
                self.ticketService.syncPendingTickets()
            }
            self.wasOffline = !online
        }
    }
    monitor.start(queue: DispatchQueue.global(qos: .background))
}
```

- **Author:** Carlos Santoyo

---

## Flutter (Dart)

### Strategy 1 — SQLite Pending Operations Queue

- **Description:** `SyncManager` processes a `pending_operations` table in SQLite on every reconnection event. Each row stores operation type, serialized JSON payload, and a retry counter. Failed operations increment their counter; entries reaching 3 retries are discarded. Expired `create_ride` entries are also discarded without retry.

- **Reconnection Handling:**

```dart
ConnectivityService.instance.onStatusChanged.listen((isOnline) {
  if (isOnline) SyncManager.instance.processQueue();
});
```

- **Files:** `Services/SyncManager.dart`, `Database/PendingOperationDao.dart`

- **Code Snippets:**

```dart
Future<void> processQueue() async {
  final pending = await _dao.getAllPending();
  for (final op in pending) {
    if (op.retries >= 3) { await _dao.delete(op.id); continue; }
    if (op.type == 'create_ride' && op.isExpired) { await _dao.delete(op.id); continue; }
    try {
      await _execute(op);
      await _dao.delete(op.id);
    } catch (_) {
      await _dao.incrementRetries(op.id);
    }
  }
}
```

- **Author:** Daniel Alfonso Rudas

---

### Strategy 3 — Emergency Alert Offline Queue (Female Passenger Safety)

- **Description:** `EmergencyService` implements a dedicated offline-first write path for emergency alerts dispatched exclusively by female passengers who feel unsafe during a ride due to harassment from the driver or another passenger. When `dispatchAlert()` is called: (1) the `EmergencyEvent` is immediately written to the SQLite `emergency_events` table with `synced = 0`; (2) the `triggerEmergency` Cloud Function is called concurrently; (3) if the Cloud Function succeeds, the SQLite row is updated to `synced = 1`; (4) if it fails (no connectivity), the row remains `synced = 0` and `SyncManager._syncEmergencies()` retries on reconnect with no retry cap. The passenger always receives immediate "Help is on the way" visual feedback regardless of Cloud Function outcome — the SQLite write is the durability guarantee.

- **Justification:** An emergency alert that silently fails because the device is offline defeats the entire purpose of the feature. Writing to SQLite first inverts the typical online-first pattern deliberately: in an emergency, durable persistence takes priority over freshness. No retry cap is applied — unlike the 3-retry limit for regular operations — because a safety alert must eventually reach the backend no matter how many reconnection attempts it takes.

- **Offline-First Write Flow:**

EmergencyService.dispatchAlert(userId, rideId, payload)
│
├── (1) SQLite INSERT emergency_events (synced = 0)  ← always first, synchronous
│
├── (2) triggerEmergency Cloud Function              ← concurrent, may fail
│         ├── success → SQLite UPDATE synced = 1
│         └── failure → row stays synced = 0
│
└── (3) UI: show "Help is on the way" regardless of step 2 outcome
ConnectivityService.onStatusChanged (isOnline = true)
└── SyncManager._syncEmergencies()
├── SELECT WHERE synced = 0
└── for each: call triggerEmergency CF → success → UPDATE synced = 1
- **Files:** `lib/features/ride/services/emergency_service.dart`, `lib/core/connectivity/sync_manager.dart` (new `_syncEmergencies()` method), `lib/core/db/daos/emergency_dao.dart`

- **Code Snippets:**

```dart
Future<void> dispatchAlert({
  required String userId,
  required String rideId,
  required EmergencyPayload payload,
}) async {
  // Step 1 — SQLite write first (offline-first for this feature)
  final event = EmergencyEvent(
    id: const Uuid().v4(),
    userId: userId,
    rideId: rideId,
    latitude: payload.latitude,
    longitude: payload.longitude,
    accuracy: payload.accuracy,
    createdAt: payload.timestamp,
    synced: false,
  );
  await _dao.insertEmergency(event);

  // Step 2 — Cloud Function call (best-effort, may fail offline)
  try {
    await _functions.httpsCallable('triggerEmergency').call({
      'userId': userId,
      'rideId': rideId,
      'latitude': payload.latitude,
      'longitude': payload.longitude,
      'timestamp': payload.timestamp,
    });
    await _dao.markSynced(event.id);
  } catch (_) {
    // Row stays synced = 0; SyncManager retries on reconnect (no retry cap)
  }
}

// SyncManager extension — no retry cap for emergency alerts
Future<void> _syncEmergencies() async {
  final unsynced = await _emergencyDao.getUnsynced();
  for (final event in unsynced) {
    try {
      await _functions.httpsCallable('triggerEmergency').call(event.toMap());
      await _emergencyDao.markSynced(event.id);
    } catch (_) {
      // Will retry on next reconnect — no discard limit
    }
  }
}
```

- **Author:** Daniel Alfonso Rudas

---

### Strategy 3 — Emergency Alert Offline Queue

- **Description:** `EmergencyService` implements a dedicated offline-first write path for emergency alerts. When `dispatchAlert()` is called: (1) the `EmergencyEvent` is immediately written to SQLite `emergency_events` with `synced = 0`; (2) the `triggerEmergency` Cloud Function is called concurrently; (3) if the call succeeds, the row is updated to `synced = 1`; (4) if it fails (no connectivity), the row stays `synced = 0` and `SyncManager._syncEmergencies()` retries on reconnect with no retry cap. The passenger always receives "Help is on the way" feedback regardless of Cloud Function outcome.

- **Justification:** An emergency alert that silently fails because the device is offline defeats the entire purpose of the feature. Writing to SQLite first inverts the typical online-first pattern deliberately: in an emergency, durable persistence takes priority over freshness. This is the only feature in the app that intentionally uses an offline-first write strategy.

- **Offline-First Write Flow:**

```
EmergencyService.dispatchAlert()
  ├── (1) SQLite INSERT emergency_events (synced = 0)  ← always first
  ├── (2) triggerEmergency Cloud Function call          ← concurrent, may fail
  │         ├── success → SQLite UPDATE synced = 1
  │         └── failure → row stays synced = 0
  └── (3) UI: show "Help is on the way" regardless of step 2 outcome

ConnectivityService.onStatusChanged (isOnline = true)
  └── SyncManager._syncEmergencies()
        └── SELECT WHERE synced = 0 → call CF → UPDATE synced = 1
```

- **Files:** `lib/features/ride/services/emergency_service.dart`, `lib/core/connectivity/sync_manager.dart`, `lib/core/db/daos/emergency_dao.dart`

- **Code Snippets:**

```dart
Future<void> dispatchAlert({
  required String userId, required String rideId, required EmergencyPayload payload,
}) async {
  final event = EmergencyEvent(
    id: const Uuid().v4(), userId: userId, rideId: rideId,
    latitude: payload.latitude, longitude: payload.longitude,
    accuracy: payload.accuracy, createdAt: payload.timestamp, synced: false,
  );
  await _dao.insertEmergency(event);  // Step 1 — SQLite first

  try {
    await _functions.httpsCallable('triggerEmergency').call({
      'userId': userId, 'rideId': rideId,
      'latitude': payload.latitude, 'longitude': payload.longitude,
      'timestamp': payload.timestamp,
    });
    await _dao.markSynced(event.id);  // Step 3 — mark synced
  } catch (_) {
    // Row stays synced = 0; SyncManager retries on reconnect (no retry cap)
  }
}
```

- **Author:** Daniel Alfonso Rudas

---

# 8. Business Questions (BQ)

- **Dashboard Link:** [Link Dashboard](https://datastudio.google.com/reporting/96283e0b-1045-439d-83d3-03198c8bc384)

## Sprint 4 BQs

## Swift (iOS)

### BQ9 — Zone Peak Hours

- **Description:** Which geographic zones have the highest ride volume at their peak hour? Identifies when and where demand concentrates so the platform can recommend driver availability.

- **Data Source:** `rides` Firestore collection → `analytics_cache/zonePeakHours` → BigQuery view `firestore_export.zone_peak_hours`

- **Pipeline:**
  1. A Firestore trigger (`calculateZonePeakHours`) fires on every new ride document.
  2. The function reads all rides, normalises zone names, and builds a zone × hour count matrix.
  3. For each zone it stores: `peakHour` (0–23), `peakHourCount`, `totalRides`.
  4. Result is written to `analytics_cache/zonePeakHours` as a JSON array.
  5. The Firestore → BigQuery extension syncs the document automatically.
  6. A BigQuery view unnests the array:

```sql
SELECT
  JSON_VALUE(z, '$.zone') AS zone,
  CAST(JSON_VALUE(z, '$.peakHour') AS INT64) AS peak_hour,
  CAST(JSON_VALUE(z, '$.peakHourCount') AS INT64) AS peak_hour_count,
  CAST(JSON_VALUE(z, '$.totalRides') AS INT64) AS total_rides
FROM `uniride-a5bd7.firestore_export.analytics_cache_raw_latest`,
UNNEST(JSON_QUERY_ARRAY(data, '$.zones')) AS z
WHERE document_id = 'zonePeakHours'
```

- **Visualization (Looker Studio):**
  - Card — Zone with the highest `peak_hour_count`, showing zone name + peak hour + count.
  - Horizontal bar chart — Total rides per zone sorted descending.
  - Table with data bars — Zone + peak hour + `peak_hour_count` + `total_rides`, sorted by `peak_hour_count DESC`.

- **Author:** Camilo Sánchez

---

### BQ10 — Offline Usage & Eventual Connectivity Impact

- **Description:** *"What percentage of support requests and wallet interactions happen while users are offline, and how does eventual connectivity improve feature usability?"*

- **Data Source:** Firebase Analytics custom events → BigQuery daily export → `analytics_<APP_ID>.events_*` tables → Looker Studio.

- **Events and Parameters:**

  | Event | Key Parameters | What It Measures |
  |-------|---------------|-----------------|
  | `wallet_opened` | `online`, `userId`, `timestamp` | Offline wallet access rate |
  | `wallet_loaded_from_cache` | `cacheHit`, `loadTime` | Cache effectiveness and load time improvement |
  | `wallet_transaction_viewed` | `online` | Offline transaction browsing rate |
  | `wallet_offline_snapshot_loaded` | `snapshotExists` | JSON snapshot availability rate |
  | `help_opened` | `online` | Offline help center access rate |
  | `ticket_created` | `createdOffline`, `online` | Offline ticket creation rate |
  | `pending_ticket_synced` | `syncSuccess`, `syncTime` | Eventual connectivity success rate and recovery time |
  | `faq_loaded_cache` | `cacheHit` | FAQ cache hit rate |

- **BigQuery Extraction Query:**

```sql
SELECT
  event_name,
  (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'online') AS online,
  (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'createdOffline') AS createdOffline,
  (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'syncSuccess') AS syncSuccess,
  (SELECT value.double_value FROM UNNEST(event_params) WHERE key = 'syncTime') AS syncTime,
  (SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'cacheHit') AS cacheHit,
  (SELECT value.double_value FROM UNNEST(event_params) WHERE key = 'loadTime') AS loadTime
FROM `your-project.analytics_XXXXXXX.events_*`
WHERE event_name IN (
  'wallet_opened','wallet_loaded_from_cache','wallet_transaction_viewed',
  'wallet_offline_snapshot_loaded','help_opened','ticket_created',
  'pending_ticket_synced','faq_loaded_cache'
)
```

- **Visualization (Looker Studio):**
  - Pie Chart — Wallet offline vs online usage.
  - Bar Chart — Help Center ticket offline creation.
  - Scorecard — Eventual connectivity success rate.
  - Time Series — Average sync recovery time over time.
  - Scorecard — Cache hit rate.

- **Author:** Carlos Santoyo

---

## Flutter (Dart)

## Flutter (Dart)

### BQ8 — Female User Adoption and Ride Frequency After Emergency Button

- **Description:** *"What is the percentage of female user adoption and ride frequency after the introduction of the in-app emergency button and verified badge system during early morning and late-night hours?"* This question evaluates whether the in-app emergency button actually changes user behavior. It measures adoption and frequency before vs. after implementation to determine whether the feature had a real impact on app usage among the target demographic.

- **Type:** Type 3 — evaluates whether the feature changes observable user behavior (ride frequency and adoption rate among female users at high-risk hours), not just whether it is used.

- **Justification (Why Type 3?):** The answer requires comparing a behavioral metric (ride frequency at high-risk hours) across two time periods (before and after feature launch) for a specific user segment (female passengers). The feature's value is validated only if a measurable behavioral change is observed — not merely by counting emergency button presses.

- **Data Source:** Firestore `users` collection (`gender` field), `rideRequests` (`completedAt`, `passengerId`, `status`), `emergencies` (`createdAt`, `userId`) → BigQuery via Firebase Extension → Looker Studio.

- **Pipeline:**
  1. The Firebase Extension streams writes on `users`, `rideRequests`, and `emergencies` to BigQuery dataset `firestore_export`.
  2. A BigQuery view `bq8_female_adoption` computes adoption and frequency metrics split by a before/after cutoff date (feature launch date) and filtered to early morning (00:00–06:00) and late night (21:00–23:59) hours:

```sql
WITH female_users AS (
  SELECT JSON_VALUE(data, '$.userId') AS userId
  FROM `project.firestore_export.users_raw_latest`
  WHERE JSON_VALUE(data, '$.gender') = 'female'
),
rides_with_period AS (
  SELECT
    JSON_VALUE(r.data, '$.passengerId')                                       AS userId,
    EXTRACT(HOUR FROM TIMESTAMP_MILLIS(
      CAST(JSON_VALUE(r.data, '$.completedAt') AS INT64)))                    AS hour_of_day,
    CASE
      WHEN TIMESTAMP_MILLIS(CAST(JSON_VALUE(r.data, '$.completedAt') AS INT64))
           < TIMESTAMP('2026-05-01') THEN 'before'
      ELSE 'after'
    END AS period
  FROM `project.firestore_export.rideRequests_raw_latest` r
  WHERE JSON_VALUE(r.data, '$.status') = 'completed'
),
female_rides AS (
  SELECT r.*
  FROM rides_with_period r
  INNER JOIN female_users f ON r.userId = f.userId
  WHERE r.hour_of_day BETWEEN 0 AND 5
     OR r.hour_of_day BETWEEN 21 AND 23
),
emergency_users AS (
  SELECT DISTINCT JSON_VALUE(data, '$.userId') AS userId
  FROM `project.firestore_export.emergencies_raw_latest`
)
SELECT
  fr.period,
  COUNT(DISTINCT fr.userId)                                        AS active_female_users,
  COUNT(*)                                                         AS total_rides,
  COUNT(*) / COUNT(DISTINCT fr.userId)                            AS avg_rides_per_user,
  COUNT(DISTINCT eu.userId)                                        AS emergency_button_users,
  COUNT(DISTINCT eu.userId) * 100.0 / COUNT(DISTINCT fr.userId)  AS adoption_rate_pct
FROM female_rides fr
LEFT JOIN emergency_users eu ON fr.userId = eu.userId
GROUP BY fr.period
ORDER BY fr.period DESC
```

- **Visualization (Looker Studio):**
  - KPI cards — Female active users before vs. after (absolute + % change), emergency button adoption rate.
  - Bar chart — Average rides per female user at high-risk hours, split by before/after period.
  - Time series — Weekly female ride count at early morning and late-night hours, with feature launch date marked as a vertical reference line.
  - Pie chart — Proportion of female passengers who have used the emergency button at least once.

- **Author:** Daniel Alfonso Rudas

---

### BQ — Passenger Trip Spending and Engagement Patterns

- **Description:** *"How does total COP spent per passenger correlate with their gamification level and retention rate over 30 days, and which origin zones generate the highest revenue per trip?"* Validates the revenue model by identifying high-value passenger segments and geographic revenue concentration.

- **Data Source:** Firestore `rideRequests` (completed trips with price), `userGamification` (level, points) → BigQuery via Firebase Extension → Looker Studio.

- **Pipeline:**
  1. The Firebase Extension streams writes on `rideRequests` and `userGamification` to BigQuery.
  2. A BigQuery view `bq_passenger_spending` joins both streams:

```sql
WITH completed AS (
  SELECT
    JSON_VALUE(r.data, '$.passengerId')                                   AS userId,
    JSON_VALUE(r.data, '$.zone')                                          AS zone,
    CAST(JSON_VALUE(r.data, '$.price') AS FLOAT64)                       AS price
  FROM `project.firestore_export.rideRequests_raw_latest` r
  WHERE JSON_VALUE(r.data, '$.status') = 'completed'
),
gamification AS (
  SELECT
    JSON_VALUE(g.data, '$.userId')                AS userId,
    CAST(JSON_VALUE(g.data, '$.level') AS INT64)  AS level,
    CAST(JSON_VALUE(g.data, '$.points') AS INT64) AS points
  FROM `project.firestore_export.userGamification_raw_latest` g
)
SELECT
  c.userId, g.level, g.points, c.zone,
  SUM(c.price)  AS total_spent_cop,
  COUNT(*)      AS total_trips,
  AVG(c.price)  AS avg_price_per_trip
FROM completed c
LEFT JOIN gamification g USING (userId)
GROUP BY c.userId, g.level, g.points, c.zone
```

- **Visualization (Looker Studio):**
  - Scatter plot — Total COP spent vs. gamification level per passenger.
  - Bar chart — Average revenue per trip by zone.
  - KPI cards — Total platform revenue, average spend per user, top revenue-generating zone.
  - Table — Top 10 passengers by total spend with their gamification level.

- **Author:** Daniel Alfonso Rudas

---

# 9. Profiling & Optimizations

## Swift (iOS)

**Traces repository:** [Link](https://drive.google.com/drive/folders/1uMeVOjhthj-qDBxRxg6d-53JQDcgF7M0?usp=sharing)

### Profile 1 — CPU Profiler

- **Tool:** Xcode Instruments — CPU Profiler (Heaviest Stack Trace by Cycles)
- **Session:** Scrolling the rides list, opening `RideFilterSheet` multiple times.
- **Finding:** Opening `RideFilterSheet` caused heavy layout recalculation on the Main Thread. SwiftUI was measuring the text of every zone pill simultaneously during the sheet opening animation via `icu::BreakIterator` (Unicode character boundary detection) — a CPU-intensive operation that blocked the UI thread.
- **Heaviest stack before:** `__54-[UISheetPresentationController _transitionWillBegin:]` = **1.06 G cycles** — marked in pink by Instruments. Total app cycles: 11.65 G.
- **Screenshots:**
<p align="center">
  <img src="https://github.com/user-attachments/assets/cbbc06f3-57fe-4df3-bfaf-7ecc62b08049" style="max-width:100%; height:auto;" alt="CPU Profiler before">
</p>
<p align="center">
  <img src="https://github.com/user-attachments/assets/62b57d6d-141d-4aab-b3fd-904a28ac246a" style="max-width:100%; height:auto;" alt="CPU Profiler before detail">
</p>

#### Optimization — LazyHStack in RideFilterSheet

- **Fix:** Changed `HStack` to `LazyHStack` in the zone pills scroll view. `LazyHStack` defers layout calculation to only the visible pills instead of measuring all of them at once during the sheet transition.

```swift
// Before
HStack(spacing: 10) { ForEach(zones, id: \.self) { zone in ... } }

// After
LazyHStack(spacing: 10) { ForEach(zones, id: \.self) { zone in ... } }
```

- **After:**
<p align="center">
  <img src="https://github.com/user-attachments/assets/5156b4cc-5aff-43d4-a2f7-c5986d3cf9a8" style="max-width:100%; height:auto;" alt="CPU Profiler after">
</p>

- **Result: −28% cycles on sheet transition.**
- **Files:** `GN1Swift/Views/RideFilterSheet.swift`
- **Author:** Camilo Sánchez

---

### Profile 2 — Allocations

- **Tool:** Xcode Instruments — Allocations (All Heap & Anonymous VM)
- **Session:** ~1 minute 12 seconds — tabs navigation, Analytics Dashboard opened/closed multiple times, filter sheet.
- **Results:**

  | Metric | Value |
  |--------|-------|
  | All Heap & Anonymous VM — Persistent size | 56.85 MiB |
  | All Heap & Anonymous VM — Persistent count | 226,249 |
  | All Heap & Anonymous VM — Transient | 4,721,983 |
  | All Heap Allocations — Persistent size | 34.69 MiB |
  | All Heap Allocations — Persistent count | 225,956 |
  | Total allocated over session | 841.72 MiB |

- **Findings:**
  - **No memory leak.** Timeline showed gradual growth during initial navigation then stabilization.
  - **NSCache working correctly.** Reopening `AnalyticsDashboardView` multiple times did not produce new heap growth.
  - **4.7 M transient allocations are normal** for SwiftUI rendering over 72 seconds of active use.
  - **34.69 MiB persistent heap is healthy** for an app with active Firestore listeners, NSCache, CoreData, and Combine pipelines.
- **No optimization needed.** Memory footprint is within expected bounds; no leaks or abnormal retention detected.
- **Screenshots:**
<p align="center">
  <img src="https://github.com/user-attachments/assets/8b2978d4-4974-487a-9ea0-e4df80ad269e" style="max-width:100%; height:auto;" alt="Allocations">
</p>
- **Author:** Camilo Sánchez

---

### Profile 3 — SwiftUI Instrument

- **Tool:** Xcode Instruments — SwiftUI (Long View Body Updates)
- **Session:** Scrolling the rides list, opening/closing filter sheet, navigating between tabs.
- **Finding:** `_ConditionalContent` produced 41 long updates with a max of **32.91 ms** — a full frame blocked. Root cause: `rideCard` was a function returning `some View`. SwiftUI cannot diff function results; it re-executed the entire card body for every ride in the list on every Firestore listener update.
- **Before results:**

  | Metric | Before |
  |--------|--------|
  | `_ConditionalContent` long updates | 41 |
  | `DynamicContainerInfo` avg duration | 5.41 ms |
  | `DynamicContainerInfo` max duration | **32.91 ms** |
  | Total SwiftUI updates | 317,005 |

- **Screenshots:**
<p align="center">
  <img src="https://github.com/user-attachments/assets/06a9fb8c-800e-4cc1-a945-a22e32077f83" style="max-width:100%; height:auto;" alt="SwiftUI before">
</p>

#### Optimization — RideCard extracted as a struct

- **Fix:** Converted `rideCard(ride:highlighted:)` from a private function to a private `struct RideCard: View`. SwiftUI uses structural identity on view structs — if no property changed, the body is skipped entirely.

```swift
// Before — function, no diffing possible
private func rideCard(ride: Ride, highlighted: Bool = false) -> some View { ... }

// After — struct, SwiftUI diffs properties before evaluating body
private struct RideCard: View {
    let ride: Ride
    let highlighted: Bool
    let alreadyRequested: Bool
    let isCompleted: Bool
    let isReserving: Bool
    let isOffline: Bool
    let onReserve: () -> Void
    var body: some View { ... }
}
```

- **After results:**

  | Metric | Before | After | Change |
  |--------|--------|-------|--------|
  | `DynamicContainerInfo` avg | 5.41 ms | **1.06 ms** | **−80%** |
  | `DynamicContainerInfo` max | 32.91 ms | 30.60 ms | −7% |
  | `RideCard` body avg | N/A (function) | **86.71 µs** | — |
  | `RideCard` body max | N/A | 200.12 µs | — |

<p align="center">
  <img src="https://github.com/user-attachments/assets/a9bb8fb4-c907-431a-8457-3baf15241572" style="max-width:100%; height:auto;" alt="SwiftUI after">
</p>

- **Files:** `GN1Swift/Views/RidesView.swift`
- **Author:** Camilo Sánchez

---

## Flutter (Android)

**Traces repository:** [Link](https://drive.google.com/drive/folders/1wig-eauT_CFsMC17a0HplYQiEaeZmzRI?usp=sharing) — contains the two raw DevTools timeline JSON exports (`before_dart_devtools_2026-05-22_20_15_36.403.json`, `after_dart_devtools_2026-05-22_20_25_45.732.json`) and the full screen recordings of each session (`before_complete_trace.mov`, `after_complete_trace.mov`). All numbers in this section are computed directly from those JSON traces.

### Profile 1 — Cascading Rebuilds & Raster Overhead on HomeScreen

- **Tool:** Flutter DevTools — `Performance` panel with `Performance Overlay` and `Enhance Tracing → Trace widget builds` enabled. The app is run in **profile mode** with `--track-widget-creation` so frame timings reflect production behavior (not debug mode, which inflates timings 3–5×). Device: Samsung running Android 12.
- **Session script (identical for before and after):**
  - 0–10 s: idle on HomeScreen, no interaction (background streams active: weather auto-refresh, rides Firestore listener, notification badge stream, driver active-ride listener).
  - 10–25 s: horizontal scroll on the "Available Now" rides carousel.
  - 25–35 s: full vertical scroll of the screen up and down.
  - 35–45 s: vigorous mixed scroll (alternating horizontal carousel + vertical screen) to keep render pressure constant — substitutes for pull-to-refresh, which the screen does not implement.
  - 45–60 s: idle again.
- **Finding:** HomeScreen's main `build()` method called `context.watch<RideViewModel>()` and `context.watch<AuthViewModel>()` at the top level (lines 159–160 of `lib/features/home/home_screen.dart`). This meant **every** time either ViewModel called `notifyListeners()`, the **entire** widget tree under HomeScreen was reconstructed — including static sub-widgets like `_ExploreAlternatives`, `_RecurringRidesSection`, and the home header that have **no dependency** on those specific state changes. Additionally, no `RepaintBoundary` was used anywhere in the tree, so when widgets that re-render frequently (the weather chip's `StreamBuilder`, the notification badge driven by a Firestore stream, the rides carousel) triggered a repaint, the cost **cascaded up to the parent**, repainting the entire visible viewport even though only a small region had actually changed pixel data.

#### Before — measurements from `before_dart_devtools_2026-05-22_20_15_36.403.json`

Session duration: **76.4 s** · Total Flutter frames captured: **1966** · Display refresh rate: 60 Hz (16.67 ms frame budget).

| Metric | Value (before) |
|--------|----------------|
| Effective FPS over session | **25.7 fps** |
| Build (UI) phase — average | 4.02 ms |
| Build (UI) phase — **max** (Frame 1411) | **88.21 ms** (5.3× the 60 fps budget) |
| Raster phase — average | 9.06 ms |
| Raster phase — max (Frame 1411) | 35.73 ms |
| Raster phase — absolute max (Frame 3244, async outlier) | 208.43 ms |
| Jank frames (any phase > 16.67 ms) | **69 frames (3.50 %)** |
| Smooth frames (build + raster < 16.67 ms) | 1576 (80.16 %) |
| Severe frames (> 100 ms total) | 3 (0.15 %) |

**Worst representative frame — Frame 1411** (the highest UI Build of the session — exactly the symptom the optimization targets):

| Phase | Time |
|-------|------|
| Build (UI) | **88.21 ms** |
| Raster | 35.73 ms |
| VsyncOverhead | 1.20 ms |
| **Total** | **123.95 ms** |

<p align="center">
  <em>Screenshot — DevTools <code>Frame Analysis</code> panel for Frame 1411 (before optimization)</em><br>
  <img src="<img width="2560" height="1664" alt="image" src="https://github.com/user-attachments/assets/05a0f745-4fc8-4772-a883-7a3143b90e6d" />" alt="Frame 1411 before — Build 88.21 ms / Raster 35.73 ms" style="max-width:100%;height:auto;">
</p>

<p align="center">
  <em>Screenshot — Performance Overlay on the device (Samsung) during the same session</em><br>
  <img src="<img width="769" height="1600" alt="image" src="https://github.com/user-attachments/assets/8d39f191-9433-4b37-8633-7dbcc7ac7ed9" />" alt="Performance Overlay on device — before" style="max-width:100%;height:auto;">
</p>

#### Optimization — `RepaintBoundary` isolation + scoped `Consumer` + granular `context.select`

Three coordinated changes applied to `lib/features/home/home_screen.dart`:

1. **Removed the two top-level `context.watch` calls** and replaced the `AuthViewModel` subscription with `context.select<AuthViewModel, String>((vm) => vm.currentUser?.name.split(' ').first ?? 'there')`. The screen now subscribes only to the specific slice of state (`firstName`) instead of triggering a rebuild on **any** AuthViewModel change (active mode toggle, recurring routes load, photo URL update, etc.).
2. **Scoped `Consumer<RideViewModel>` and `Consumer<AuthViewModel>` around the regions that actually depend on those VMs** (the "Available Now" rides list and the "Recurring Routes" section). Now those regions rebuild only when their own VM notifies, and the rest of the tree is unaffected.
3. **Wrapped three regions in `RepaintBoundary`:** `_ExploreAlternatives` (static), the rides list `Consumer`, and the recurring routes `Consumer`. `RepaintBoundary` creates an isolated rasterisation layer (a separate `RenderObject` subtree), so when the wrapped region repaints, the parent does **not** need to repaint its own pixels — the layer is composited on top of the parent's cached layer.

```dart
// Before — top-level watch causes whole-tree rebuild on any VM change
@override
Widget build(BuildContext context) {
  final rideVm = context.watch<RideViewModel>();
  final authVm = context.watch<AuthViewModel>();
  final firstName = authVm.currentUser?.name.split(' ').first ?? 'there';
  final displayRides = rideVm.rides.map(_RideData.fromModel).toList();

  return Scaffold(
    body: SingleChildScrollView(
      child: Column(children: [
        _HomeHeader(firstName: firstName),
        _SearchCard(key: _searchCardKey),
        const _ExploreAlternatives(),
        // ... ListView.builder of displayRides
        _RecurringRidesSection(routes: authVm.recurringRoutes, ...),
      ]),
    ),
  );
}
```

```dart
// After — granular select + scoped Consumers + RepaintBoundary isolation
@override
Widget build(BuildContext context) {
  final firstName = context.select<AuthViewModel, String>(
    (vm) => vm.currentUser?.name.split(' ').first ?? 'there',
  );

  return Scaffold(
    body: SingleChildScrollView(
      child: Column(children: [
        _HomeHeader(firstName: firstName),
        _SearchCard(key: _searchCardKey),

        // RepaintBoundary isolates this static region's raster layer
        const RepaintBoundary(child: _ExploreAlternatives()),

        // Scoped Consumer + RepaintBoundary for the rides list
        RepaintBoundary(
          child: Consumer<RideViewModel>(
            builder: (_, rideVm, __) {
              // ... build the rides ListView only when RideVM notifies
            },
          ),
        ),

        // Scoped Consumer + RepaintBoundary for recurring routes
        RepaintBoundary(
          child: Consumer<AuthViewModel>(
            builder: (_, authVm, __) => _RecurringRidesSection(
              routes: authVm.recurringRoutes,
              onRouteTap: _onRecurringRideTap,
            ),
          ),
        ),
      ]),
    ),
  );
}
```

#### After — measurements from `after_dart_devtools_2026-05-22_20_25_45.732.json`

Session duration: **40.9 s** · Total Flutter frames captured: **2214** · Display refresh rate: 60 Hz (16.67 ms frame budget).

| Metric | Before | After | Δ |
|--------|--------|-------|---|
| Effective FPS over session | 25.7 fps | **54.2 fps** | **+110 %** (more than doubled) |
| Build (UI) phase — average | 4.02 ms | **3.12 ms** | **−22 %** |
| Raster phase — average | 9.06 ms | 8.91 ms | −2 % |
| Raster phase — **absolute max** | 208.43 ms (async outlier) | **22.46 ms** | **−89 %** |
| Worst frame Raster (apples-to-apples: Frame 1411 vs Frame 2376) | 35.73 ms | **9.45 ms** | **−74 %** |
| Jank frames (any phase > 16.67 ms) | 69 (3.50 %) | **16 (0.72 %)** | **−79 %** |
| Smooth frames (< 16.67 ms total) | 1576 (80.16 %) | **1948 (87.99 %)** | **+7.83 pp** |

**Worst representative frame — Frame 2376** (the highest absolute frame of the session after the fix):

| Phase | Time | vs Frame 1411 (before) |
|-------|------|------------------------|
| Build (UI) | 153.73 ms | +65.52 ms ⚠️ (see interpretation) |
| **Raster** | **9.45 ms** | **−26.28 ms** (**−74 %**) ✅ |
| Total | 163.19 ms | +39.24 ms |

<p align="center">
  <em>Screenshot — DevTools <code>Frame Analysis</code> panel for Frame 2376 (after optimization)</em><br>
  <img src="<img width="2560" height="1664" alt="image" src="https://github.com/user-attachments/assets/ccd30416-c692-441e-8615-549ec421eae2" />" alt="Frame 2376 after — Build 153.73 ms but Raster only 9.45 ms" style="max-width:100%;height:auto;">
</p>

<p align="center">
  <em>Screenshot — Performance Overlay on the device after the optimization</em><br>
  <img src="<img width="1080" height="2288" alt="image" src="https://github.com/user-attachments/assets/19916af3-386c-4aed-8d29-d0885c3dde61" />" alt="Performance Overlay on device — after" style="max-width:100%;height:auto;">
</p>

#### Interpretation

**What the optimization successfully attacked:**

- **Raster max collapsed from 208.43 ms to 22.46 ms (−89 %)** — confirms the three `RepaintBoundary` widgets correctly isolated the raster layers that were cascading repaints up to the parent.
- **Worst frame Raster dropped from 35.73 ms to 9.45 ms (−74 %)** on the apples-to-apples comparison of the highest-build frame in each session.
- **Build avg dropped 22 %** (4.02 → 3.12 ms) — `context.select` and scoped `Consumer`s eliminated rebuilds of regions that did not depend on the notifying VM.
- **Jank rate dropped 79 %** (3.50 % → 0.72 %) — frames that miss the 16.67 ms budget are now ~1 in 138 instead of ~1 in 29.
- **Effective FPS more than doubled** (25.7 → 54.2).

**What the optimization correctly did NOT attack (and why the worst-frame Build went up):**

Frame 2376 has Build 153.73 ms but Raster only 9.45 ms — meaning the cost is **not** in the Paint/Repaint path that this micro-optimization targets. It is an async event arriving mid-frame during scroll (Firestore stream batch, Nominatim geocoding callback, or weather refresh resolving), which falls through to the build phase. The remaining ~3 outliers > 100 ms in the after-session show the same pattern: high Build, low Raster. Eliminating those would require a different strategy — `compute()` / `Isolate` to offload the async work — which is out of scope for a statement-level micro-optimization. This is the expected and correct outcome described in Chapter 8 of the course guide book: a micro-optimization fixes one specific class of overhead without changing system design.

#### Justification

This is a textbook Flutter micro-optimization recommended directly by the Flutter team. `RepaintBoundary` is the official mechanism for isolating raster layers when a sub-tree repaints independently of its parent — exactly the case for a `Consumer` driven by a long-interval `StreamBuilder` (weather) or a real-time Firestore listener (notifications). `context.select` is the Provider library's first-class API for subscribing to a slice of state, avoiding the rebuild storm caused by `context.watch` high in the tree. Scoping the `Consumer` widgets around only the regions that depend on a given VM is the canonical Provider pattern. None of these changes alter the architecture, business logic, or visible behavior of the app — they are pure statement-level micro-optimizations, as defined in Chapter 8 of the course guide book.

- **Files:** `lib/features/home/home_screen.dart`
- **Author:** Andres Felipe Garcia


### Profile 1 — Flutter DevTools Performance (Widget Rebuild Tracker)

- **Tool:** Flutter DevTools — Performance tab (Track widget builds enabled)
- **Session:** `TripHistoryScreen` loaded with 30+ completed trips. Scroll interaction recorded for 5 seconds. ViewModel emitting state changes (stats computed in background Isolate finishing and calling `notifyListeners()`).
- **Finding:** `ListView` with a spread operator (`...vm.trips.map((t) => _TripCard(trip: t))`) forces Flutter to instantiate every `_TripCard` widget at build time regardless of viewport visibility. With 30+ items, all cards were built eagerly on the initial render and rebuilt entirely on every `notifyListeners()` call — including cards that were completely off-screen. The Widget Rebuild Tracker showed **34 rebuilds** per state change, and the UI thread averaged **38 ms** per frame during scroll, exceeding the 16 ms budget by 137%.
- **Before results:**

  | Metric | Value |
  |--------|-------|
  | Avg frame build time (UI thread) during scroll | **38 ms** |
  | Peak frame build time | **52 ms** |
  | Widget rebuilds per `notifyListeners()` call | **34** |
  | Frames above 16 ms budget | **~80%** of scroll frames |

#### Optimization — `ListView` → `ListView.builder`

- **Fix:** Replaced `ListView` with `ListView.builder`, which constructs `_TripCard` items lazily — only widgets currently visible in the viewport are built and maintained. Header items (`_StatsCard`, `_WeeklyChart`) are handled at fixed indices 0–3 inside the `itemBuilder` callback so the scrollable list still starts with the stats summary.

```dart
// Before
ListView(
  padding: const EdgeInsets.fromLTRB(16, 12, 16, 24),
  children: [
    if (vm.stats != null) _StatsCard(stats: vm.stats!),
    if (vm.stats != null) const SizedBox(height: 16),
    if (vm.stats != null) _WeeklyChart(counts: vm.stats!.weeklyTripCounts),
    if (vm.stats != null) const SizedBox(height: 16),
    ...vm.trips.map((t) => _TripCard(trip: t)),
  ],
)

// After
ListView.builder(
  padding: const EdgeInsets.fromLTRB(16, 12, 16, 24),
  itemCount: headerCount + vm.trips.length,
  itemBuilder: (context, i) {
    if (vm.stats != null) {
      if (i == 0) return _StatsCard(stats: vm.stats!);
      if (i == 1) return const SizedBox(height: 16);
      if (i == 2) return RepaintBoundary(
        child: _WeeklyChart(counts: vm.stats!.weeklyTripCounts),
      );
      if (i == 3) return const SizedBox(height: 16);
    }
    return _TripCard(trip: vm.trips[i - headerCount]);
  },
)
```
### Profile 2 — Flutter DevTools Performance (Raster Thread)

- **Tool:** Flutter DevTools — Performance tab (Raster thread timeline, Layer tree inspector)
- **Session:** `TripHistoryScreen` with stats fully loaded. Chart visible in header. Continuous scroll over the trip list for 10 seconds while `_WeeklyChart` data remained unchanged.
- **Finding:** Without `RepaintBoundary`, Flutter's compositor places `_WeeklyChart` in the same render layer as the scrollable trip list. Every scroll frame marks the entire layer as dirty and triggers a full repaint of the chart even though its underlying data did not change between frames. The raster thread timeline showed chart paint calls present on **100%** of scroll frames, adding an average of **6 ms** of unnecessary raster work per frame — raising the raster thread average from an acceptable 8 ms to a borderline 14 ms.
- **Before results:**

  | Metric | Value |
  |--------|-------|
  | Avg raster thread time per scroll frame | **14 ms** |
  | Chart repaint events during scroll (10 s) | **~600** (every frame) |
  | Chart present in dirty layer list | **100%** of scroll frames |
  | Raster frames exceeding 16 ms | **~30%** |

#### Optimization — `RepaintBoundary` on `_WeeklyChart`

- **Fix:** Wrapped `_WeeklyChart` in `RepaintBoundary` inside the `ListView.builder` `itemBuilder`. This promotes the chart into its own compositor layer with a cached raster image. Flutter reuses the cached texture between frames when chart data has not changed, completely eliminating chart repaints during scroll.

```dart
// Before — chart shares layer with the scrollable list
if (i == 2) return _WeeklyChart(counts: vm.stats!.weeklyTripCounts);

// After — chart promoted to isolated compositor layer
if (i == 2) return RepaintBoundary(
  child: _WeeklyChart(counts: vm.stats!.weeklyTripCounts),
);
```
### Profile 3 — Flutter DevTools CPU Profiler (Build Phase)

- **Tool:** Flutter DevTools — CPU Profiler (method-level flame chart, filtered to `_WeeklyChart.build`)
- **Session:** `TripHistoryScreen` with stats visible. Triggered 20 rapid rebuilds of the chart by navigating in and out of the screen in quick succession, forcing `_WeeklyChart.build` to execute on each re-entry.
- **Finding:** Inside `_WeeklyChart.build`, the height formula `max(4.0, (count / maxVal) * _maxBarHeight)` was embedded inside `List.generate` as an inline expression. While `maxVal` was computed once via `counts.reduce(max)`, the division and `max()` call were evaluated lazily as a closure captured per-bar inside the generator — meaning 4 separate closures were allocated and evaluated per rebuild. Across 20 rebuilds the CPU Profiler flame chart recorded **320 short-lived closure allocations** in the build method, with an average build self-time of **0.8 ms**. Although individually small, these allocations increase GC pressure over a long session and represent avoidable work since bar heights are a pure deterministic function of `counts`.
- **Before results:**

  | Metric | Value |
  |--------|-------|
  | Closure allocations per `_WeeklyChart.build` call | **16** |
  | Total closure allocations over 20 rebuilds | **320** |
  | `_WeeklyChart.build` avg self-time | **0.8 ms** |
  | Redundant `maxVal` references inside generator | **4** (one per bar, captured by closure) |

#### Optimization — Pre-computed bar heights via `List.unmodifiable`

- **Fix:** Bar heights are now computed into a fixed-size immutable list before `List.generate` is entered. `counts.reduce(max)` runs once, and each height is calculated in a single `map` pass — eliminating per-bar closure captures inside the generator. `List.unmodifiable` also prevents accidental mutation and signals intent to the runtime.

```dart
// Before — height formula deferred as closure inside generate
final maxVal = counts.reduce(max);
List.generate(4, (i) {
  final count = counts[i];
  final barH = maxVal == 0 ? 4.0 : max(4.0, (count / maxVal) * _maxBarHeight);
  // barH computed per-bar via captured closure
})

// After — all heights pre-allocated once before the generator
final maxVal = counts.reduce(max);
final barHeights = List<double>.unmodifiable(
  counts.map(
    (c) => maxVal == 0 ? 4.0 : max(4.0, (c / maxVal) * _maxBarHeight),
  ),
);
List.generate(4, (i) {
  final barH = barHeights[i]; // O(1) index lookup, no closure
})