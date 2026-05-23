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
> * The stable version is available in the [Latest Release](https://github.com/MovilesGN01/GN1-Swift/releases/tag/4.0).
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
    - Favorite Routes — drivers save recurring origin → destination pairs (sorted by use frequency) to pre-fill the Create Ride form faster; fully offline-first (SQLite local source of truth) with a best-effort Firestore mirror for multi-device sync; available on both iOS and Flutter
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
    - Driver Analytics & Earnings — driver-side aggregate stats (total rides, total COP earned, avg per ride, top destination, weekly bar chart, pickup-zones revenue breakdown); 3-layer caching (LRU → SQLite stale-while-revalidate → Firestore) with aggregation in a background Dart Isolate; correctly sums revenue across passenger seats while deduping ride counts
    - Firebase Analytics Pipeline (BQ10) — 8 custom events tagged with `online`/`offline`, `cacheHit`, `loadTime`, and `syncTime` parameters, flowing from Firebase Analytics to BigQuery to Looker Studio

- **Business Questions Supporting the Value Proposition:**
  - **BQ8** — *What is the percentage of female user adoption and ride frequency after the introduction of the in-app emergency button at early morning and late-night hours?* → Validates safety feature ROI and measures real behavioral impact on the highest-risk demographic.
  - **BQ9** — *Which zones have the highest ride demand at their peak hour?* → Enables driver supply optimization and demand forecasting.
  - **BQ10** — *What percentage of support requests and wallet interactions happen while users are offline, and how does eventual connectivity improve feature usability?* → Quantifies the ROI of the offline-first architecture and validates the engineering investment in eventual connectivity.
  - **BQ11** — *Which origin → destination route pairs are most frequently published by drivers, and what is the average price and time-of-day distribution of those recurring routes?* → Validates the supply-side hypothesis behind Favorite Routes and surfaces popular pairs back to drivers in-app for re-use.
  - **BQ12** — *What is the average weekly earnings and ride-completion rate per driver per zone, and which zones yield the highest revenue per ride?* → Complements BQ9 with the supply-side view; lets drivers optimise where they operate and lets the platform identify under-served high-revenue zones.
  - **BQ — Passenger Spending & Engagement** — *How does total COP spent per passenger correlate with gamification level and which origin zones generate the highest revenue per trip?* → Validates the revenue model and identifies high-value user segments.

- **Collected Data:** Ride bookings and completions (origin zone, departure hour, price, seat count); wallet transactions and balance snapshots; support ticket creation timestamps and sync recovery times; feature interactions tagged with `online`/`offline` status at the moment of use; cache hit rates and load times; zone × hour demand distributions; user gamification points, level, badges, and leaderboard position; emergency alert events with GPS coordinates, dispatch timestamp, and sync delay; completed trip history (origin, destination, price paid, rating given) per passenger; female passenger ride frequency at high-risk hours (00:00–06:00 and 21:00–23:59) before and after emergency feature launch; weather conditions (temperature, precipitation probability) correlated with ride demand; NFC badge scan events; driver-side ride publications and completions (driverId, origin, destination, zone, price, departure hour) for BQ11 / BQ12 with locally maintained `useCount` on saved favorite routes.

- **Justification:** UniRide's value proposition rests on three pillars: **trust**, **reliability**, and **data-driven supply-demand matching**. Trust is established through institutional email verification, NFC badge confirmation, community moderation (report user), and the emergency button — the only campus commute platform to offer GPS-durable panic alerts for female passengers, directly addressing a key adoption barrier for this demographic. Reliability is demonstrated empirically: BQ10 tracks what fraction of wallet and support interactions occur offline — if that share is significant, the 3-layer cache and SyncManager directly protect revenue and prevent churn. Profiling data reinforces this (99.7% load time reduction on NSCache hit; −80% SwiftUI re-evaluation reduction after RideCard struct extraction), proving micro-optimizations translate into measurable UX improvements that users feel. Data-driven matching is validated from both sides of the marketplace: BQ9 surfaces passenger-demand zone peak hours, and BQ12 closes the loop with driver-side earnings and zone profitability so the platform can match supply to demand instead of guessing. BQ11 underwrites the Favorite Routes investment by quantifying how much of driver activity is genuinely repetitive — turning a productivity feature into a recommendation pipeline. The Spending & Engagement BQ correlates gamification level with COP spent, proving retention mechanics generate real revenue. BQ8 closes the investment loop: a measurable increase in female late-night ride frequency after the emergency button launch confirms the feature drives platform adoption — not just safety compliance.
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
| Create Ride (Driver) | `CreateRideScreen` form to publish a ride: Nominatim autocomplete on origin/destination with debounce, native date+time picker, seats stepper (1–6), price in COP. On submit calls the `createRide` Cloud Function with full lat/lng + zone resolved via `LocationUtils.zoneFromLatLon`. Navigates to `/driver/my-rides` on success. | Driver | Andres Felipe Garcia | Sprint 2 |
| Offline Ride Creation | When `CreateRideViewModel.isOffline` is true at submit time, the ride payload is enqueued via `SyncManager().enqueue('create_ride', jsonEncode(payload))` instead of calling the Cloud Function. A SnackBar reads "Ride saved offline — will publish when you reconnect" and the user still navigates to `/driver/my-rides`. The queued operation is replayed by `SyncManager.processPending()` on the next online event, with the 3-retry-and-discard policy + expired-departure-time guard. | Driver / Offline | Andres Felipe Garcia | Sprint 3 |
| My Rides (Driver) | `MyRidesScreen` real-time list of the driver's rides via a Firestore stream filtered by `driverId`. Auto-expires `available / active / full` rides past a 15-minute grace window by calling the `autoExpireRide` Cloud Function (one CF call per ride, guarded against duplicates). Falls back to the SQLite `rides` table on stream error, exposing `isFromCache`. Each card shows pending-request counter from a second `rideRequests` stream (whereIn up to 30 ride IDs). AppBar exposes entry points to Create Ride, Favorite Routes and Driver Earnings. | Driver / Rides | Andres Felipe Garcia | Sprint 2 |
| Ride Requests (Driver) | `RideRequestsScreen` lists incoming passenger requests for a given ride. `RideRequestsViewModel` reads `rideRequests` filtered by `rideId` + joins each requester's user document. Accept / reject flow lives in `AcceptRejectSheet`: tapping Accept calls the `acceptRide` Cloud Function (transactional seat decrement, status flip to `full` when seats reach 0); tapping Reject calls the `rejectRide` CF. Both surface `FirebaseFunctionsException.message` to the UI on failure. | Driver / Rides | Andres Felipe Garcia | Sprint 2 |
| Active Ride (Driver) | `ActiveRideScreen` for a ride in progress. Subscribes to the `rides/{rideId}` document via a Firestore snapshot stream so the UI reflects passenger acceptance / rejection in real time. A nested `StreamBuilder` over the `rideRequests` subcollection shows the accepted passenger list live. The "Finish ride" button calls the `finishRide` Cloud Function (passing optional driver lat/lng so the CF can enforce the 500 m geofence), which writes one `rideHistory` doc per accepted passenger and marks the ride `completed`. Disabled while offline; surfaces CF errors via SnackBar. | Driver / Rides | Andres Felipe Garcia | Sprint 2 |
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
| Available Rides Screen | Lists rides from Firestore with search, zone/rating/seats chip filters, and weather-aware ranking; LRU + SQLite fallback offline; `requestRide` CF for reservations | Rides | Daniel Alfonso Rudas | Sprint 3 |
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
| Emergency Button (Female Passenger Safety) | In-app panic button exclusively for female passengers during an active booking. Allows them to discreetly signal that they feel unsafe due to harassment from the driver or another passenger. A persistent purple `Emergency button` card on `BookingDetailsScreen` opens a 5-second countdown dialog (`_EmergencyCountdownDialog` inline in `booking_details_screen.dart`, presented with `showDialog`, non-dismissible) before dispatching an alert. `EmergencyViewModel.triggerEmergency` captures the current GPS location via Geolocator in a background Isolate, stores the event in SQLite (`emergency_events` table) for offline durability via `EmergencyDao.insert`, then fires `_dispatchToFirebase` to write to the Firestore `emergency_events` collection. If the Firebase write fails or the device is offline, the SQLite row is the source of truth and the dispatch retries every 30 s in a fire-and-forget loop until success, then calls `EmergencyDao.markSynced`. The button is only rendered when `UserSession.gender == 'female'`. | Safety / Concurrency / Local Storage / Offline | Daniel Alfonso Rudas |
| Trip History with Statistics | Dedicated `TripHistoryScreen` for passengers displaying all completed rides with personal aggregate statistics: total trips, total COP spent, average driver rating given, most frequent origin zone, and a weekly trips bar chart (4-week window). Data is loaded from Firestore `rideHistory` (filtered by `passengerId`) with a SQLite `trip_history` table as offline fallback. Statistics are computed in a background Isolate via `TripStatsService.computeStats()` (uses `compute()` to avoid frame drops on large histories). Results are cached via `LRUCache<String, List<TripHistoryModel>>` (capacity 10, key: `'trip_history_{userId}'`) for instant re-entry within the same session. The screen is accessible from `ProfileScreen`. | Analytics / Caching / Local Storage / Offline | Daniel Alfonso Rudas |
| Favorite Routes (Driver) | Drivers can mark an origin → destination pair as a favorite from `CreateRideScreen` via a heart icon in the AppBar. Saved routes are stored in the new SQLite table `favorite_routes` (DB v3 → v4) with a unique `(driver_id, origin, destination)` constraint and an index on `(driver_id, use_count DESC)`. Each time the driver publishes a ride whose pair is already in favorites, `FavoriteRoutesViewModel.recordUse` increments `useCount` via `FavoriteRoutesDao.upsertAndIncrement`; publishing a non-favorite route does **not** create a new entry — saving is opt-in via the heart only. A horizontal chip carousel inside `CreateRideScreen` surfaces the top favorites and pre-fills the form on tap. Fully offline-first: every read/write hits SQLite directly; a fire-and-forget Firestore mirror under `users/{uid}/favoriteRoutes` keeps multi-device state in sync but never blocks the UI. | Local Storage / Offline | Andrés Felipe García |
| Driver Analytics & Earnings | Dedicated `DriverEarningsScreen` for drivers displaying aggregate statistics over completed rides: total rides driven, total COP earned, average earnings per ride (`price × accepted passengers`), top destination, a 4-week rides-per-week bar chart, and a pickup-zones breakdown sorted by revenue per ride. Data is loaded from Firestore `rideHistory` (filtered by `driverId`) with the new SQLite `driver_stats_cache` table as offline fallback (TTL 1 h). Aggregation runs in a background Isolate via `DriverStatsService.computeStats()` (uses `compute()`); the service dedupes by `rideId` so weekly counts and ride totals reflect rides (not passenger seats) while `price` is summed across passenger docs so revenue equals `price × passengers`. 3-layer caching: `LRUCache<String, DriverStats>` (capacity 10) → SQLite snapshot with stale-while-revalidate semantics → Firestore. Offline-safe: falls back to the SQLite snapshot with an explanatory banner and reloads automatically on reconnect. Entry points: `MyRidesScreen` AppBar `bar_chart` icon, `ProfileScreen` tile (visible only when role is `driver` or `both`). | Analytics / Caching / Concurrency / Local Storage / Offline | Andrés Felipe García |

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

### EmergencyCountdownDialog

- **File:** `lib/features/bookings/booking_details_screen.dart` (private widget `_EmergencyCountdownDialog`)
- **Description:** 5-second countdown dialog presented exclusively to female passengers when they tap the purple `Emergency button` card on `BookingDetailsScreen`. The dialog is designed for discreet, low-friction use — the passenger can signal distress without the driver noticing a dramatic UI change. Displays a circular badge with the live `_seconds` counter and a `Cancel` button. If the countdown reaches zero without cancellation, `_confirm()` is called automatically and `EmergencyViewModel.triggerEmergency` dispatches the alert. The dialog is non-dismissible (`PopScope(canPop: false)`) to prevent accidental cancellation via back-gesture or barrier tap.
- **ViewModel:** `EmergencyViewModel` — orchestrates GPS capture in a background Isolate, SQLite write to `emergency_events`, fire-and-forget Firestore dispatch with retry-every-30s until success.
- **Key UI decisions:**
  - Purple color scheme (`#7C3AED`) signals the feature is female-exclusive and matches the app's verified badge palette.
  - Live countdown text inside a 72×72 circle for high glanceability.
  - `Cancel` styled as a secondary text button to reduce accidental taps versus the implicit auto-confirm.
  - `PopScope(canPop: false)` blocks back-gesture and barrier-tap dismissal.
  - The parent `Emergency button` card is only rendered when `UserSession.gender == 'female'`; invisible to other roles.
- **Entry point:** `BookingDetailsScreen` → purple `Emergency button` `Consumer<EmergencyViewModel>` card (visible only to female passengers during a confirmed/accepted booking) → `showDialog(barrierDismissible: false)` → `_EmergencyCountdownDialog`.
- **Design decision:** The dialog is implemented as a private widget inline in `booking_details_screen.dart` (rather than a separate modal file) because it is tightly coupled to the booking confirmation flow and shares the same `EmergencyViewModel` instance provided by the route. `showDialog` was chosen over `showModalBottomSheet` to keep the countdown centered and visually distinct from regular sheets used elsewhere in the app.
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

### FavoriteRoutesScreen

- **File:** `lib/features/driver/favorite_routes/favorite_routes_screen.dart`
- **Description:** Full-screen view that lists the driver's saved origin → destination routes sorted by `use_count DESC`. Each row is a `Dismissible` card showing the origin (truncated), an arrow-down icon, the destination (truncated), and a "Used N times" counter. Swiping right-to-left deletes the favorite (local SQLite delete + fire-and-forget Firestore mirror delete). Tapping a card navigates back to `CreateRideScreen` with the route pre-filled via `GoRouter` extra. An empty state with a "Publish a ride" CTA appears when the driver has no favorites yet. The screen displays the standard `OfflineBanner` when the device is offline (favorites still load from SQLite).
- **ViewModel:** `FavoriteRoutesViewModel` — wraps `FavoriteRoutesDao`, listens to `ConnectivityService.onStatusChanged`, and exposes `routes`, `isLoading`, `isOffline`, plus `load`, `saveCurrent`, `recordUse`, `remove`, `isFavorite` actions.
- **Data displayed:**
  - For each favorite: `origin`, `destination`, `useCount`, `lastUsedAt` — sourced from SQLite `favorite_routes` table (DB v4)
- **Entry point:** `CreateRideScreen` AppBar bookmark icon → `context.push('/driver/favorite-routes')` · `MyRidesScreen` AppBar heart icon → same route · `ProfileScreen` "Favorite routes" tile (driver / both roles only).
- **Design decision:** Saving is opt-in only — the heart icon in `CreateRideScreen` is the single entry point that creates a new favorite. Publishing a ride only auto-increments `useCount` when the pair already exists, preventing accidental favorite spam. The carousel inside `CreateRideScreen` is a Sprint-4 affordance that lets the driver tap a favorite to pre-fill the form without navigating away.
- **Author:** Andrés Felipe García

---

### DriverEarningsScreen

- **File:** `lib/features/driver/earnings/driver_earnings_screen.dart`
- **Description:** Full-screen analytics view that mirrors `TripHistoryScreen` from the driver perspective. Top card displays gradient stats (`Rides`, `Earned`, `Avg / ride`, `Top destination`); below it, a `RepaintBoundary`-isolated `_WeeklyChart` shows rides-per-week for the last 4 weeks; finally `_ZoneBreakdownCard` lists the top 5 pickup zones sorted by `avgPerRide DESC` (revenue per ride). Pull-to-refresh forces revalidation. Empty state distinguishes between "no completed rides yet" and "could not load earnings".
- **ViewModel:** `DriverEarningsViewModel` — 3-layer caching: `LRUCache<String, DriverStats>` (capacity 10) → SQLite `driver_stats_cache` (TTL 1 h, stale-while-revalidate) → Firestore `rideHistory` filtered by `driverId`. Aggregation delegated to `DriverStatsService.computeStats()` running in a background Isolate (`compute()`). Listens to `ConnectivityService.onStatusChanged` and auto-reloads with `force: true` on reconnect.
- **Data displayed:**
  - Aggregated stats: `totalRides`, `totalEarnings`, `avgPricePerRide`, `topDestination`, `weeklyRideCounts[4]`, `zoneBreakdown[ZoneRevenue]`
  - Each `ZoneRevenue`: `zone`, `rides`, `totalRevenue`, `avgPerRide`
- **Entry point:** `MyRidesScreen` AppBar `bar_chart` icon → `context.push('/driver/earnings')` · `ProfileScreen` "Driver earnings" tile (driver / both roles only).
- **Design decision:** The Isolate aggregation dedupes by `rideId` while still summing `price` across passenger docs — `finishRide` writes one `rideHistory` document per accepted passenger, so naive counting would multiply ride totals by the average passenger count. This split keeps `totalEarnings = price × passengers` (correct revenue) while `totalRides` reflects actual rides driven. The `RepaintBoundary` around the chart isolates its raster cache from the stats card so scroll/refresh doesn't repaint the chart unnecessarily.
- **Author:** Andrés Felipe García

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

### Strategy 5 — Structured Concurrency with MainActor on ReportViewModel

- **Description:** `ReportViewModel` uses Swift's structured concurrency model with explicit `MainActor` guarantees. `CloudFunctionsService.reportUser()` executes its completion handler on a background thread; `withCheckedContinuation` bridges this callback-based API into Swift `async/await` inside `sendReport()`. The `submit()` function launches a `Task` to avoid blocking the main thread during the Firebase call, and all resulting state mutations on `@Published var state` are automatically dispatched on the main thread through `@MainActor` class isolation.

- **Justification:** SwiftUI's `@Published` properties must only be mutated from the main thread. Firebase Cloud Functions completion handlers arrive on background threads. Marking `ReportViewModel` as `@MainActor` provides compile-time thread safety enforcement through Swift's actor isolation system, eliminating the need for manual `DispatchQueue.main.async` calls.

- **Files:** `ViewModels/ReportViewModel.swift`

- **Code Snippets:**

```swift
@MainActor
final class ReportViewModel: ObservableObject {
    @Published var state: ReportSubmissionState = .idle

    func submit(reportedUserId: String, reportedUserName: String) {
        state = .loading
        Task {
            let success = await sendReport(report)
            state = success ? .success : .failure("No connection. Your report was saved and will be sent when you reconnect.")
        }
    }

    private func sendReport(_ report: IncidentReport) async -> Bool {
        await withCheckedContinuation { continuation in
            CloudFunctionsService.shared.reportUser(report: report) { result in
                continuation.resume(returning: result)
            }
        }
    }
}
```

- **Results:** Zero main thread violations. All `ReportSubmissionState` transitions (idle → loading → success/failure) render without race conditions or Xcode runtime warnings.
- **Author:** Sebastian Ojeda

---

### Strategy 2 — Offline Persistence with UserDefaults

- **Description:** If `sendReport()` returns `false` due to a network failure, `ReportViewModel` serializes the pending report as `[String: String]` and persists it in `UserDefaults` under the key `"uniride_pending_report"`. On recovery, `retryPendingReportIfNeeded()` reads the stored entry, reconstructs the `IncidentReport`, re-attempts the Firebase call, and removes the entry on success. No report is lost if the user submits while offline.

- **Justification:** Firebase Cloud Functions require an active network connection. UserDefaults provides a lightweight, zero-dependency persistence layer suitable for a single pending report — CoreData would be over-engineered for this use case.

- **Files:** `ViewModels/ReportViewModel.swift`

- **Code Snippets:**

```swift
private func savePendingReport(_ report: IncidentReport) {
    let data: [String: String] = [
        "reportedUserId": report.reportedUserId,
        "reportedUserName": report.reportedUserName,
        "category": report.category.rawValue,
        "description": report.description
    ]
    UserDefaults.standard.set(data, forKey: pendingReportKey)
}

func retryPendingReportIfNeeded() {
    guard let report = loadPendingReport() else { return }
    Task {
        let success = await sendReport(report)
        if success { clearPendingReport() }
    }
}
```

- **Results:** Reports submitted without connectivity are persisted locally and recoverable on the next session, preventing silent data loss for the user.
- **Author:** Juan Sebastian Ojeda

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

- **Description:** `_EmergencyCountdownDialog` uses `Timer.periodic` with a 1-second interval to drive the emergency confirmation countdown. Each tick decrements an `int _seconds` field via `setState`. When the counter reaches zero, the timer cancels itself and calls `_confirm()`, which pops the dialog and triggers `EmergencyViewModel.triggerEmergency`. The widget is wrapped in `PopScope(canPop: false)` so neither back-gesture nor barrier-tap can abort the countdown.

- **Justification:** `Timer.periodic` is more predictable than chained `Future.delayed` calls (which can drift) and more resource-efficient than `Stream.periodic` for a one-shot 5-tick countdown. The dialog is small enough that calling `setState` on each tick rebuilds only the dialog's content — keeping the bookings screen behind it untouched.

- **Files:** `lib/features/bookings/booking_details_screen.dart` (private `_EmergencyCountdownDialog` widget)

- **Code Snippets:**

```dart
class _EmergencyCountdownDialogState extends State<_EmergencyCountdownDialog> {
  Timer? _timer;
  int _seconds = 5;

  @override
  void initState() {
    super.initState();
    _timer = Timer.periodic(const Duration(seconds: 1), (t) {
      if (!mounted) return;
      setState(() => _seconds--);
      if (_seconds <= 0) {
        t.cancel();
        _confirm();
      }
    });
  }

  void _confirm() {
    final vm = context.read<EmergencyViewModel>();
    Navigator.of(context).pop();
    vm.triggerEmergency(
      bookingId: widget.bookingId,
      passengerId: widget.passengerId,
    );
  }

  @override
  void dispose() { _timer?.cancel(); super.dispose(); }
}
```

- **Results:** Countdown is frame-accurate and drift-free. The dialog appears in under 16 ms because the parent `BookingDetailsScreen` is unaffected and the dialog itself has minimal widget tree.
- **Author:** Daniel Alfonso Rudas

---

### Strategy 5 — Isolate Aggregation for Driver Earnings

- **Description:** `DriverStatsService.computeStats(List<TripHistoryModel> trips)` offloads the per-driver aggregation to a background Isolate via Flutter's `compute()` helper. The Isolate dedupes ride documents by `rideId` (because `finishRide` writes one `rideHistory` doc per accepted passenger), sums `price` across all docs to get revenue (`price × accepted passengers`), computes the top destination, builds a 4-week histogram, and produces a `ZoneRevenue` list sorted by average revenue per ride. Results are awaited by `DriverEarningsViewModel.load` and applied to published state on the main isolate.

- **Justification:** `compute()` (which is a thin wrapper around `Isolate.spawn`) is the minimum-friction way to offload pure CPU work. Aggregating across hundreds of `rideHistory` docs with `Set` lookups, map insertions, and sort calls can spike well past one frame on the main isolate. Running it in a separate Isolate keeps the `DriverEarningsScreen` interactive (pull-to-refresh stays smooth) and lets the LRU + SQLite layers serve the previous result instantly while the new computation finishes in parallel.

- **Where applied:**

  | Use Site | Input | Output | Approx. Duration |
  |----------|-------|--------|-----------------|
  | `DriverStatsService.computeStats(trips)` | `List<Map<String,dynamic>>` (serialized `TripHistoryModel`s) | `DriverStats` | 3–40 ms (scales with rideHistory size) |

- **Files:** `lib/features/driver/earnings/data/driver_stats_service.dart`, `lib/features/driver/earnings/driver_earnings_viewmodel.dart`

- **Code Snippets:**

```dart
class DriverStatsService {
  static Future<DriverStats> computeStats(List<TripHistoryModel> trips) {
    final raw = trips.map((t) => t.toMap()).toList();
    return compute(_runCompute, raw);
  }
}

DriverStats _runCompute(List<Map<String, dynamic>> raw) {
  final trips = raw.map(TripHistoryModel.fromMap).toList();
  if (trips.isEmpty) return DriverStats.empty;

  final seenRideIds = <String>{};
  final destinationCountsByRide = <String, int>{};
  final zoneAgg = <String, _ZoneAgg>{};
  double totalEarnings = 0;
  final now = DateTime.now();
  final weekCounts = List<int>.filled(4, 0);

  for (final t in trips) {
    totalEarnings += t.price;
    final zoneKey = t.zone.isNotEmpty ? t.zone : 'Unknown';
    zoneAgg.putIfAbsent(zoneKey, () => _ZoneAgg(zoneKey)).revenue += t.price;

    if (seenRideIds.add(t.rideId)) {
      final destKey = t.destination.split(',').first.trim();
      destinationCountsByRide[destKey] =
          (destinationCountsByRide[destKey] ?? 0) + 1;
      zoneAgg[zoneKey]!.rides++;
      final weekIndex = 3 - (now.difference(t.completedAt).inDays ~/ 7);
      if (weekIndex >= 0 && weekIndex < 4) weekCounts[weekIndex]++;
    }
  }
  // ... topDestination, breakdown sort, return DriverStats(...)
}
```

- **Results:** `DriverEarningsScreen` renders the stats card, weekly bar chart and zone-revenue breakdown without dropping frames even when the driver has many completed rides. Pull-to-refresh recomputes in the background while the previous stats remain on screen (stale-while-revalidate via the LRU + SQLite layers), so the UI never blanks out.
- **Author:** Andrés Felipe García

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

### Strategy 4 — Offline Persistence with UserDefaults

- **Description:** If `sendReport()` returns `false` due to a network failure, `ReportViewModel` serializes the pending report as `[String: String]` and persists it in `UserDefaults` under the key `"uniride_pending_report"`. On recovery, `retryPendingReportIfNeeded()` reads the stored entry, reconstructs the `IncidentReport`, re-attempts the Firebase call, and removes the entry on success. No report is lost if the user submits while offline.

- **Justification:** Firebase Cloud Functions require an active network connection. UserDefaults provides a lightweight, zero-dependency persistence layer suitable for a single pending report — CoreData would be over-engineered for this use case since the data is non-relational, has no query requirements, and holds at most one entry at a time.

- **Stored Keys:**

  | Key | Type | Description |
  |-----|------|-------------|
  | `uniride_pending_report` | `[String: String]` | Serialized `IncidentReport` with fields `reportedUserId`, `reportedUserName`, `category`, `description` |

- **Read / Write Operations:**
  - Write: `UserDefaults.standard.set([String: String], forKey: "uniride_pending_report")` — called on network failure
  - Read: `UserDefaults.standard.dictionary(forKey:)` cast to `[String: String]` — called on next app session
  - Delete: `UserDefaults.standard.removeObject(forKey:)` — called after successful retry

- **Files:** `ViewModels/ReportViewModel.swift`

- **Code Snippets:**

```swift
private func savePendingReport(_ report: IncidentReport) {
    let data: [String: String] = [
        "reportedUserId": report.reportedUserId,
        "reportedUserName": report.reportedUserName,
        "category": report.category.rawValue,
        "description": report.description
    ]
    UserDefaults.standard.set(data, forKey: pendingReportKey)
}

func retryPendingReportIfNeeded() {
    guard let report = loadPendingReport() else { return }
    Task {
        let success = await sendReport(report)
        if success { clearPendingReport() }
    }
}
```

- **Author:** Juan Sebastian Ojeda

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

### Strategy 4 — SQLite Favorite Routes and Driver Stats Cache

- **Description:** Two new SQLite tables extend `uniride.db` (schema bump 3 → 4 via `onUpgrade`). `favorite_routes` stores driver-curated origin → destination pairs with a usage counter; it is the source of truth for the Favorite Routes feature, hit on every read and write by `FavoriteRoutesDao`. `driver_stats_cache` is a single-row-per-driver JSON blob cache that backs the SQLite layer of the `DriverEarningsViewModel` stale-while-revalidate strategy — it survives app restarts and serves the previous aggregation instantly while the LRU re-warms.

- **Justification:** Favorite routes need to work fully offline (the driver may save / re-use a route on the road) and the dataset is small, so a relational SQLite table is the right fit — duplicates are blocked by a `UNIQUE(driver_id, origin, destination)` constraint and the `(driver_id, use_count DESC)` index keeps the top-N query O(log n). The driver-stats cache is stored as serialized JSON because the aggregated `DriverStats` payload (stats + zone breakdown + weekly counts) is a compact, opaque blob that is only consumed as a whole; using a single column avoids schema churn each time the aggregation shape evolves.

- **Schema:**

  | Table | Key Columns | Purpose |
  |-------|------------|---------|
  | `favorite_routes` | `id TEXT PK`, `driver_id TEXT`, `origin TEXT`, `destination TEXT`, `use_count INTEGER DEFAULT 1`, `last_used_at INTEGER`, `created_at INTEGER`, `UNIQUE(driver_id, origin, destination)` | Driver-curated origin → destination pairs; powers chip carousel + `FavoriteRoutesScreen`. Indexed on `(driver_id, use_count DESC)` for the top-N query. |
  | `driver_stats_cache` | `driver_id TEXT PK`, `payload TEXT`, `cached_at INTEGER` | Serialized `DriverStats` JSON per driver; TTL 1 h enforced at read time by `CachedDriverStats.isFresh`. |

- **Files:** `lib/core/db/database_helper.dart` (schema migration v3 → v4), `lib/features/driver/favorite_routes/data/favorite_routes_dao.dart`, `lib/features/driver/favorite_routes/models/favorite_route_model.dart`, `lib/features/driver/earnings/data/driver_earnings_dao.dart`, `lib/features/driver/earnings/models/driver_stats_model.dart`

- **Code Snippets:**

```dart
// Schema — added in onUpgrade (version bump 3 → 4)
await db.execute('''
  CREATE TABLE IF NOT EXISTS favorite_routes (
    id TEXT PRIMARY KEY,
    driver_id TEXT NOT NULL,
    origin TEXT NOT NULL,
    destination TEXT NOT NULL,
    use_count INTEGER NOT NULL DEFAULT 1,
    last_used_at INTEGER NOT NULL,
    created_at INTEGER NOT NULL,
    UNIQUE(driver_id, origin, destination)
  )
''');
await db.execute(
  'CREATE INDEX IF NOT EXISTS idx_favorite_routes_driver_count '
  'ON favorite_routes(driver_id, use_count DESC)',
);
await db.execute('''
  CREATE TABLE IF NOT EXISTS driver_stats_cache (
    driver_id TEXT PRIMARY KEY,
    payload TEXT NOT NULL,
    cached_at INTEGER NOT NULL
  )
''');

// FavoriteRoutesDao — opt-in upsert with use_count increment
Future<FavoriteRouteModel> upsertAndIncrement({
  required String id, required String driverId,
  required String origin, required String destination,
}) async {
  final db = await _db.database;
  final existing = await findByRoute(
      driverId: driverId, origin: origin, destination: destination);
  final now = DateTime.now();
  if (existing == null) {
    final model = FavoriteRouteModel(/* ... useCount: 1 ... */);
    await db.insert('favorite_routes', model.toSqliteRow(),
        conflictAlgorithm: ConflictAlgorithm.replace);
    return model;
  }
  await db.update('favorite_routes', {
    'use_count': existing.useCount + 1,
    'last_used_at': now.millisecondsSinceEpoch,
  }, where: 'id = ?', whereArgs: [existing.id]);
  return /* updated model */;
}

// DriverEarningsDao — JSON blob read with TTL freshness check
Future<CachedDriverStats?> read(String driverId) async {
  final rows = await (await _db.database).query(
      'driver_stats_cache', where: 'driver_id = ?', whereArgs: [driverId], limit: 1);
  if (rows.isEmpty) return null;
  return CachedDriverStats(
    stats: DriverStats.fromJson(jsonDecode(rows.first['payload'] as String)),
    cachedAt: DateTime.fromMillisecondsSinceEpoch(rows.first['cached_at'] as int),
  );
}
```

- **Author:** Andrés Felipe García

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

### Strategy 3 — Three-Layer LRU + SQLite Stale-While-Revalidate for Driver Earnings

- **Description:** `DriverEarningsViewModel` reads aggregated driver stats through three cache layers, each with different semantics: (1) `LRUCache<String, DriverStats>` keyed by `driverId` for instant in-session hits; (2) a SQLite `driver_stats_cache` row with a 1-hour TTL — fresh hits return immediately *and* trigger a background revalidation (stale-while-revalidate); (3) Firestore `rideHistory` filtered by `driverId`, with aggregation computed in a background Isolate via `DriverStatsService.computeStats`. The SQLite layer survives app restarts; the LRU layer is wiped on cold start but populated again on the first SQLite read.

- **Justification:** Earnings is a "check often, change rarely" surface — drivers open it multiple times per session but new data only appears when they finish a ride. A pure LRU loses everything on cold start; a pure SQLite read costs a JSON decode every time; going straight to Firestore costs the network round-trip plus the Isolate cost. Layering them gives instant feedback (LRU hit ≈ 0 ms) on the common path, near-instant feedback on cold start (SQLite hit a few ms) with no UI blanking, and correct freshness via the background revalidation that fires regardless of which layer answered first. The TTL keeps the SQLite copy from going arbitrarily stale even if the user spends days offline.

- **Capacities and Policies:**

  | Layer | Capacity | Eviction | Freshness |
  |-------|----------|----------|-----------|
  | LRU in-memory | 10 entries (one per driver) | LinkedHashMap LRU | until app process exits |
  | SQLite snapshot | one row per `driver_id` | overwritten on every revalidation | TTL 1 h enforced at read |
  | Firestore | n/a | n/a | source of truth |

- **Files:** `lib/core/cache/lru_cache.dart` (reused), `lib/features/driver/earnings/driver_earnings_viewmodel.dart`, `lib/features/driver/earnings/data/driver_earnings_dao.dart`, `lib/features/driver/earnings/data/driver_stats_service.dart`

- **Code Snippets:**

```dart
class DriverEarningsViewModel extends ChangeNotifier {
  static final _cache = LRUCache<String, DriverStats>(capacity: 10);

  Future<void> load({bool force = false}) async {
    final uid = _uid;
    if (uid == null) return;

    // L1 — LRU in-memory
    if (!force) {
      final cached = _cache.get(uid);
      if (cached != null) {
        _stats = cached;
        notifyListeners();
        unawaited(_revalidate(uid));   // SWR background refresh
        return;
      }
    }

    // L2 — SQLite snapshot
    final snapshot = await _dao.read(uid);
    if (snapshot != null) {
      _stats = snapshot.stats;
      _cache.put(uid, snapshot.stats);
      _isFromCache = !snapshot.isFresh();
      notifyListeners();
      if (snapshot.isFresh() && !force) {
        unawaited(_revalidate(uid));   // SWR background refresh
        return;
      }
    }

    // L3 — Firestore (only path that awaits)
    await _revalidate(uid);
  }

  Future<void> _revalidate(String uid) async {
    if (!await ConnectivityService().isOnline()) {
      _isOffline = true; notifyListeners(); return;
    }
    final snap = await FirebaseFirestore.instance
        .collection('rideHistory')
        .where('driverId', isEqualTo: uid)
        .get();
    final trips = snap.docs.map(TripHistoryModel.fromDoc).toList();
    final computed = await DriverStatsService.computeStats(trips); // Isolate
    _stats = computed;
    _cache.put(uid, computed);
    unawaited(_dao.write(uid, computed));   // refresh SQLite snapshot
    notifyListeners();
  }
}
```

- **Results:** Second and subsequent opens of `DriverEarningsScreen` within a session are served instantly from RAM. Cold starts hit the SQLite snapshot first (no UI blanking) while a background revalidation keeps the stats current. Pull-to-refresh forces a full Firestore round-trip but still shows the previous stats while the new ones compute in the Isolate.
- **Author:** Andrés Felipe García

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

### Strategy 4 — Submit-with-Offline-Fallback and Retry on Reconnect

- **Description:** Report submission uses a fire-and-forget strategy where Firebase Cloud Functions is always the primary target. If the call fails due to no connectivity, `ReportViewModel` persists the pending report in UserDefaults and surfaces an error message to the user. `retryPendingReportIfNeeded()` is designed to be triggered by an `NWPathMonitor` callback when connectivity is restored, re-attempting the Firebase call and clearing the local entry on success. The retry hook exists but is not yet wired to a monitor - it is called manually and is ready for integration.

- **Connectivity Flow:**

```
submit()
  ├── Firebase success -> clearPendingReport() -> state = .success
  └── Firebase failure -> savePendingReport() -> state = .failure (offline message)
        └── NWPathMonitor detects reconnect -> retryPendingReportIfNeeded()
              ├── Firebase success -> clearPendingReport()
              └── Firebase failure -> pending report remains in UserDefaults
```

- **Files:** `ViewModels/ReportViewModel.swift`

- **Code Snippets:**

```swift
func submit(reportedUserId: String, reportedUserName: String) {
    state = .loading
    Task {
        let success = await sendReport(report)
        if success {
            clearPendingReport()
            state = .success
        } else {
            savePendingReport(report)
            state = .failure("No connection. Your report was saved and will be sent when you reconnect.")
        }
    }
}

func retryPendingReportIfNeeded() {
    guard let report = loadPendingReport() else { return }
    Task {
        let success = await sendReport(report)
        if success { clearPendingReport() }
    }
}
```

- **Author:** Juan Sebastian Ojeda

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

### Strategy 2 — Emergency Alert Offline Queue (Female Passenger Safety)

- **Description:** `EmergencyViewModel` implements a dedicated offline-first write path for emergency alerts dispatched exclusively by female passengers from `BookingDetailsScreen`. When `triggerEmergency(bookingId, passengerId)` is called: (1) GPS is captured in a background Isolate; (2) the `EmergencyEventModel` is immediately persisted to SQLite `emergency_events` with `synced = 0` via `EmergencyDao.insert` — the synchronous write is the durability guarantee; (3) `_dispatchToFirebase` is launched as fire-and-forget (it writes directly to the Firestore `emergency_events` collection — there is no `triggerEmergency` Cloud Function); (4) if the Firestore write fails (offline or any other error), the retry loop kicks in inside the same ViewModel — it sleeps 30 s and retries indefinitely until success, then calls `EmergencyDao.markSynced`. The passenger sees "Emergency alert sent. Help is on the way." immediately once `sent = true` is set, regardless of Firestore outcome.

- **Justification:** An emergency alert that silently fails because the device is offline defeats the entire purpose of the feature. Writing to SQLite first inverts the typical online-first pattern deliberately: in an emergency, durable persistence takes priority over freshness. No retry cap is applied — unlike the 3-retry limit for regular operations — because a safety alert must eventually reach the backend no matter how many reconnection attempts it takes. The retry loop lives inside `EmergencyViewModel` (not in the generic `SyncManager` queue) because the policy is special-cased: unbounded retries, fixed 30-second interval, no exponential backoff.

- **Offline-First Write Flow:**

```
EmergencyViewModel.triggerEmergency(bookingId, passengerId)
  │
  ├── (1) GPS capture in background Isolate (LocationUtils.getCurrentPosition)
  │
  ├── (2) EmergencyDao.insert (synced = 0)            ← always first, awaited
  │
  ├── (3) Fire-and-forget _dispatchToFirebase()       ← Firestore write
  │         ├── success → EmergencyDao.markSynced(id)
  │         └── failure → sleep 30 s, retry indefinitely
  │
  └── (4) UI: sent = true → "Emergency alert sent. Help is on the way."
```

- **Files:** `lib/features/emergency/emergency_viewmodel.dart`, `lib/features/emergency/data/emergency_dao.dart`, `lib/features/emergency/models/emergency_event_model.dart`, `lib/features/bookings/booking_details_screen.dart` (entry point + `_EmergencyCountdownDialog`)

- **Code Snippets:**

```dart
// EmergencyViewModel — SQLite first, Firestore best-effort with retry loop
Future<void> triggerEmergency({
  required String bookingId,
  required String passengerId,
}) async {
  _isSending = true;
  notifyListeners();

  final pos = await LocationUtils.getCurrentPosition();
  final event = EmergencyEventModel(
    id: const Uuid().v4(),
    bookingId: bookingId,
    passengerId: passengerId,
    lat: pos.latitude,
    lng: pos.longitude,
    accuracy: pos.accuracy,
    triggeredAt: DateTime.now(),
  );

  await _dao.insert(event);          // Step 2 — SQLite first, awaited
  _sent = true;                       // Step 4 — instant UI feedback
  _isSending = false;
  notifyListeners();

  unawaited(_dispatchToFirebase(event)); // Step 3 — fire-and-forget
}

Future<void> _dispatchToFirebase(EmergencyEventModel e) async {
  while (true) {
    try {
      await FirebaseFirestore.instance
          .collection('emergency_events')
          .doc(e.id)
          .set(e.toFirestore());
      await _dao.markSynced(e.id);
      return;
    } catch (_) {
      await Future.delayed(const Duration(seconds: 30));
    }
  }
}
```

- **Author:** Daniel Alfonso Rudas

---

### Strategy 3 — Offline-First Favorite Routes with Best-Effort Firestore Mirror

- **Description:** `FavoriteRoutesViewModel` treats SQLite as the source of truth: every list query, insert, increment and delete hits `FavoriteRoutesDao` synchronously and the UI updates from local state. A second, optional Firestore write is fired-and-forgotten under `users/{uid}/favoriteRoutes/{routeId}` so the same favorites appear on the driver's other devices, but the UI never waits for it and never surfaces its failures. When the device is offline, `_pushToFirestore` is skipped outright (guarded by the `isOffline` flag tracked through `ConnectivityService.onStatusChanged`); when it is online but the write fails for any reason, the failure is logged via `debugPrint` and ignored. The result is that the feature behaves identically online and offline — only the multi-device sync is degraded silently when there is no connectivity.

- **Justification:** Favorite routes are intrinsically a per-device productivity feature: a driver should be able to save, browse and re-use routes mid-trip in a tunnel with zero network. The "online queue + replay" pattern from `SyncManager` would be overkill here because there is no remote action whose failure matters — Firestore is just a backup. Skipping the network call entirely when offline avoids piling up doomed requests; logging failures without retry avoids hammering Firebase when the user is in a flaky network.

- **Files:** `lib/features/driver/favorite_routes/favorite_routes_viewmodel.dart`, `lib/features/driver/favorite_routes/data/favorite_routes_dao.dart`, `lib/core/connectivity/connectivity_service.dart`

- **Code Snippets:**

```dart
class FavoriteRoutesViewModel extends ChangeNotifier {
  FavoriteRoutesViewModel({FavoriteRoutesDao? dao})
      : _dao = dao ?? FavoriteRoutesDao(DatabaseHelper()) {
    _connSub = ConnectivityService().onStatusChanged.listen((online) {
      _isOffline = !online;
      notifyListeners();
    });
  }

  Future<FavoriteRouteModel?> saveCurrent({
    required String origin, required String destination,
  }) async {
    final uid = _uid;
    if (uid == null) return null;
    final route = await _dao.insertOrIgnore(/* ... */);  // SQLite first
    _routes = await _dao.getTopByDriver(uid);
    notifyListeners();
    _pushToFirestore(uid, route);                         // best-effort mirror
    return route;
  }

  /// Fire-and-forget — fully optional. Failure does not affect UI state.
  void _pushToFirestore(String uid, FavoriteRouteModel route) {
    if (_isOffline) return;
    FirebaseFirestore.instance
        .collection('users').doc(uid)
        .collection('favoriteRoutes').doc(route.id)
        .set(route.toFirestore(), SetOptions(merge: true))
        .catchError((e) => debugPrint('[FavoriteRoutes] firestore push failed: $e'));
  }
}
```

- **Author:** Andrés Felipe García

---

### Strategy 4 — Stale-While-Revalidate Cache Fallback for Driver Earnings

- **Description:** `DriverEarningsViewModel` keeps the screen functional offline by combining the SQLite `driver_stats_cache` snapshot with reactive connectivity handling. On open, the ViewModel always serves the LRU → SQLite layers first (see Caching Strategy 3), so the user sees stats immediately. The Firestore revalidation runs in the background: it checks `ConnectivityService.isOnline()` before attempting the query and, if offline, sets `_isOffline = true` and surfaces the orange "Sin conexión" banner over whatever the cache served. When the connectivity stream emits `true` again, `_connSub` calls `load(force: true)`, which bypasses the LRU and re-hits Firestore, refreshes both the SQLite snapshot and the LRU, and clears the banner — all without user input.

- **Justification:** Earnings is a read-mostly surface — there is no mutation to enqueue and replay. The eventual-connectivity guarantee the driver needs is "I can always see the last numbers, even with no network, and they refresh on their own when I come back". The two halves of that guarantee are split intentionally: the cache layers (Strategy 3 in Caching) own *what to show*, and the connectivity listener owns *when to refresh*. Forcing `load(force: true)` on reconnect (instead of the default LRU-hit path) prevents the screen from getting stuck on a possibly-stale snapshot when the network has just returned and the source of truth might have moved.

- **Files:** `lib/features/driver/earnings/driver_earnings_viewmodel.dart`, `lib/core/connectivity/connectivity_service.dart`, `lib/shared/widgets/offline_banner.dart`

- **Code Snippets:**

```dart
class DriverEarningsViewModel extends ChangeNotifier {
  DriverEarningsViewModel({DriverEarningsDao? dao})
      : _dao = dao ?? DriverEarningsDao(DatabaseHelper()) {
    _connSub = ConnectivityService().onStatusChanged.listen((online) {
      final wasOffline = _isOffline;
      _isOffline = !online;
      if (online && wasOffline) load(force: true);   // auto-revalidate
      notifyListeners();
    });
  }

  Future<void> _revalidate(String uid) async {
    final online = await ConnectivityService().isOnline();
    if (!online) {
      _isOffline = true;
      _isFromCache = _stats != null;
      if (_stats == null) {
        _errorMessage =
            'You are offline and no cached earnings are available.';
      }
      notifyListeners();
      return;
    }
    // ... Firestore query + Isolate aggregation + LRU + SQLite refresh
  }
}

// UI — banner picks up isOffline / isFromCache from the VM
OfflineBanner(
  isOffline: vm.isOffline,
  isFromCache: vm.isFromCache && !vm.isOffline,
)
```

- **Author:** Andrés Felipe García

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

### BQ11 — Recurring Driver Routes

- **Description:** *"Which origin → destination route pairs are most frequently published by drivers, and what is the average price and time-of-day distribution of those recurring routes?"* Validates the hypothesis behind the Favorite Routes feature — if drivers really repeat routes, the local-storage investment pays off and opens the door to driver-suggested routes for passengers.

- **Data Source:** `rides` Firestore collection → `analytics_cache/popularRoutes` → BigQuery view `firestore_export.popular_routes`

- **Pipeline:**
  1. A scheduled Cloud Function (`scheduledCalculatePopularRoutes`, daily 03:00 America/Bogotá) wraps the on-call `calculatePopularRoutes` and reads `rides` from the last 30 days.
  2. The function normalises `origin` and `destination` (first-comma segment, lower-cased) and groups by `(origin, destination)`.
  3. For each pair it computes `count`, `avgPrice`, `hourHistogram[24]` and `topDrivers` (up to 3 driverIds sorted by publication count).
  4. The top 30 pairs by `count` are written to `analytics_cache/popularRoutes` as a JSON array with `updatedAt`.
  5. The Firestore → BigQuery extension syncs the document automatically.
  6. A BigQuery view unnests the array:

```sql
SELECT
  JSON_VALUE(r, '$.origin')                              AS origin,
  JSON_VALUE(r, '$.destination')                         AS destination,
  CAST(JSON_VALUE(r, '$.count')    AS INT64)             AS publications,
  CAST(JSON_VALUE(r, '$.avgPrice') AS FLOAT64)           AS avg_price_cop,
  JSON_QUERY_ARRAY(r, '$.hourHistogram')                 AS hour_histogram,
  JSON_QUERY_ARRAY(r, '$.topDrivers')                    AS top_drivers
FROM `uniride-a5bd7.firestore_export.analytics_cache_raw_latest`,
UNNEST(JSON_QUERY_ARRAY(data, '$.routes')) AS r
WHERE document_id = 'popularRoutes'
```

- **Visualization (Looker Studio):**
  - Table with data bars — `origin → destination`, publications, avg price, sorted by publications DESC.
  - Heatmap — hour-of-day demand across the top 10 routes (24-column matrix from `hour_histogram`).
  - Scorecard — total recurring pairs (count of rows) and median publications per pair.
  - Card — top pair of the period with its avg price and most active driver.

- **Surface in app:** The same `popularRoutes` document is read by `FavoriteRoutesScreen` to render a "Most popular routes in your zone" suggestion section under the user's own favorites.

- **Author:** Andrés Felipe García

---

### BQ12 — Driver Earnings & Zone Profitability

- **Description:** *"What is the average weekly earnings and ride-completion rate per driver per zone, and which zones yield the highest revenue per ride?"* Complements BQ9 (passenger-side zone peak hours) with the supply-side view — drivers learn where each completed ride pays the most, and the platform identifies under-served high-revenue zones.

- **Data Source:** `rideHistory` + `rides` Firestore collections → `analytics_cache/driverEarnings/drivers/{driverId}` and `analytics_cache/zoneProfitability` → BigQuery views `firestore_export.driver_earnings_v` and `firestore_export.zone_profitability_v`

- **Pipeline:**
  1. A scheduled Cloud Function (`scheduledCalculateDriverEarnings`, daily 03:00 America/Bogotá) wraps the on-call `calculateDriverEarnings`.
  2. It reads `rideHistory` from the last 30 days and aggregates per `(driverId, zone)`: `totalEarnings`, `ridesCompleted`, `avgPricePerRide`.
  3. It cross-references against the `rides` collection in the same window to count `ridesPublished` per driver, then derives `completionRate = ridesCompleted / ridesPublished`.
  4. A second pass aggregates per zone (across all drivers): `totalRevenue`, `ridesCompleted`, `uniqueDrivers`, `avgPricePerRide`.
  5. The per-driver document is written to `analytics_cache/driverEarnings/drivers/{driverId}` so the in-app `DriverEarningsScreen` can read a single document for the current driver. The cross-driver aggregate is written to `analytics_cache/zoneProfitability` with the full `zones` array.
  6. The Firestore → BigQuery extension syncs both documents.
  7. BigQuery views expose the data for Looker:

```sql
-- driver_earnings_v
SELECT
  document_id                                                            AS driver_id,
  CAST(JSON_VALUE(data, '$.totalEarnings')   AS FLOAT64)                 AS total_earnings_cop,
  CAST(JSON_VALUE(data, '$.ridesCompleted')  AS INT64)                   AS rides_completed,
  CAST(JSON_VALUE(data, '$.ridesPublished')  AS INT64)                   AS rides_published,
  CAST(JSON_VALUE(data, '$.completionRate')  AS FLOAT64)                 AS completion_rate,
  CAST(JSON_VALUE(data, '$.avgPricePerRide') AS FLOAT64)                 AS avg_price_per_ride
FROM `uniride-a5bd7.firestore_export.analytics_cache_driverEarnings_drivers_raw_latest`;

-- zone_profitability_v
SELECT
  JSON_VALUE(z, '$.zone')                                  AS zone,
  CAST(JSON_VALUE(z, '$.totalRevenue')     AS FLOAT64)     AS total_revenue_cop,
  CAST(JSON_VALUE(z, '$.ridesCompleted')   AS INT64)       AS rides_completed,
  CAST(JSON_VALUE(z, '$.uniqueDrivers')    AS INT64)       AS unique_drivers,
  CAST(JSON_VALUE(z, '$.avgPricePerRide')  AS FLOAT64)     AS avg_price_per_ride
FROM `uniride-a5bd7.firestore_export.analytics_cache_raw_latest`,
UNNEST(JSON_QUERY_ARRAY(data, '$.zones')) AS z
WHERE document_id = 'zoneProfitability'
```

- **Visualization (Looker Studio):**
  - Scorecard — platform-wide total revenue (sum of `total_revenue_cop` from `zone_profitability_v`).
  - Bar chart with data labels — avg revenue per ride by zone, sorted descending (supply optimisation signal).
  - Bubble chart — driver completion rate vs. total earnings, bubble size = rides published (identifies high-volume / high-conversion drivers).
  - Table — top 10 drivers by total earnings with completion rate and busiest zone.
  - Heatmap — uniqueDrivers vs. avg revenue per ride per zone (highlights under-served high-revenue zones).

- **Surface in app:** `DriverEarningsScreen` shows the personal slice (`analytics_cache/driverEarnings/drivers/{currentDriverId}`) at the top and the cross-driver `zoneProfitability` breakdown below.

- **Author:** Andrés Felipe García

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

### Profile 4 — Time Profiler (LazyVStack)

- **Tool:** Xcode Instruments — Time Profiler (Main Thread Weight)
- **Session:** Tapping the "Leaderboard" segment in CommunityView with 8 registered players in the leaderboard.
- **Finding:** With `VStack`, all 8 `LeaderboardRowView` instances were instantiated and laid out simultaneously on the main thread at the moment the segment was tapped, producing a 53 ms spike. Switching to `LazyVStack` showed a higher spike of 59 ms on the same dataset, indicating that the overhead of lazy visibility management exceeds the benefit of deferred instantiation at small list sizes.
- **Main thread weight before (VStack):** 53 ms
- **Main thread weight after (LazyVStack):** 59 ms — **+11% overhead on 8 rows**
- **Screenshots:**

<img width="800" alt="image" src="https://github.com/user-attachments/assets/7353ab4b-b3fb-4008-b1bb-eb1b997fe248" />

<p align="center">
  <!-- Before screenshot -->
</p>
<p align="center">
  <!-- After screenshot -->
</p>

#### Optimization — LazyVStack in leaderboardContent

- **Fix:** Replaced `VStack` with `LazyVStack` in the leaderboard `ForEach` container.

```swift
// Before
VStack(spacing: 16) {
    ForEach(...) { LeaderboardRowView(...) }
}

// After
LazyVStack(spacing: 16) {
    ForEach(...) { LeaderboardRowView(...) }
}
```

- **Result:** At 8 rows, `LazyVStack` introduces overhead and is measurably slower than `VStack`. However, `LazyVStack` only instantiates views for visible rows — as the leaderboard grows, the cost of upfront instantiation in `VStack` grows linearly while `LazyVStack` remains bounded by the viewport. The improvement is expected to appear beyond approximately 20 simultaneous rows.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/fee972e0-2d94-4980-9872-1b335485e8a1" />


- **Files:** `GN1Swift/Views/CommunityView.swift`
- **Author:** Juan Sebastian Ojeda

---

### Profile 5 — Color Blended Layers (lineWidth: 0)

- **Tool:** Xcode Simulator — Debug > Color Blended Layers
- **Session:** Leaderboard tab with mixed current-user and other-user rows visible simultaneously.
- **Finding:** `LeaderboardRowView` applied a 1 pt `Color.clear` stroke on every non-current-user row via `.stroke(isCurrentUser ? Color.primaryBrand : Color.clear, lineWidth: 1)`. While visually invisible, this stroke forces the GPU to process a transparent draw call per row on every frame. The Color Blended Layers overlay did not show a visually distinguishable difference at 8 rows, confirming that the impact at current scale is sub-perceptual.
- **Screenshots:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/424735b9-f7b9-45b3-a1e8-9f53ac7994ac" />

<p align="center">
  <!-- Before screenshot -->
</p>
<p align="center">
  <!-- After screenshot -->
</p>

#### Optimization — lineWidth: 0 on non-current-user rows

- **Fix:** Eliminated the transparent draw call by passing `lineWidth: 0` instead of drawing with `Color.clear`.

```swift
// Before
.stroke(isCurrentUser ? Color.primaryBrand : Color.clear, lineWidth: 1)

// After
.stroke(Color.primaryBrand, lineWidth: isCurrentUser ? 1 : 0)
```

- **Result:** No quantifiable improvement was measured at the current list size. The optimization follows the course principle of avoiding overdraw — removing unnecessary GPU draw calls improves rendering budget even when the individual impact is sub-perceptual. The benefit scales linearly with the number of rows rendered per frame.
- **Files:** `GN1Swift/Components/LeaderboardRowView.swift`
- **Author:** Juan Sebastian Ojeda

---

### Profile 6 — SwiftUI Instrument (drawingGroup)

- **Tool:** Xcode Instruments — SwiftUI (View Body)
- **Session:** Navigating to "My Profile" tab with badges visible.
- **Finding:** Each `BadgeView` renders a `ZStack` with multiple transparent and semi-transparent layers (background circle, stroke circle, SF Symbol icon, optional progress arc). Without pre-compositing, the GPU processes each layer independently on every frame. The SwiftUI instrument did not show a measurable reduction in body evaluation time at the current badge count, as the compositing cost per badge is below the instrument's resolution threshold.
- **Screenshots:**

<img width="400" alt="image" src="https://github.com/user-attachments/assets/a1ca34be-5a4f-4e88-9689-f231271e65ff" />

<p align="center">
  <!-- Before screenshot -->
</p>
<p align="center">
  <!-- After screenshot -->
</p>

#### Optimization — drawingGroup() on BadgeView ZStack

- **Fix:** Added `.drawingGroup()` after the outer `ZStack` to pre-composite all transparent layers into a single opaque texture before sending it to the GPU.

```swift
// After
ZStack {
    Circle().fill(...)
    Image(systemName: badge.icon)
    // progress arc layers...
}
.drawingGroup()
```

- **Result:** No quantifiable improvement was measured at the current badge count. The optimization follows the course principle of improving rendering quality by reducing overdraw — `drawingGroup()` collapses N transparent layers into one opaque texture, reducing the number of GPU compositing operations per badge. The benefit scales with the number of badges and the complexity of each badge's layer stack.
- **Files:** `GN1Swift/Components/BadgeView.swift`
- **Author:** Juan Sebastian Ojeda

---

### Profile 7 — SwiftUI Instrument (Equatable views)

- **Tool:** Xcode Instruments — SwiftUI (View Body)
- **Session:** Navigating away from CommunityView and returning 5 times with the same leaderboard and badge data loaded in cache.
- **Finding:** Without `Equatable` conformance, every return to CommunityView triggered a full re-evaluation of all `LeaderboardRowView` and `BadgeView` bodies, even when the underlying data had not changed. With 8 leaderboard players and 5 return trips, the instrument recorded **40 body evaluations** for `LeaderboardRowView`. Root cause: `isLoading = true` on every `loadTopPlayers()` call destroyed and recreated the view hierarchy, and `lastGamificationUpdate` used `Date()` as a fallback producing a different timestamp on each fetch, breaking structural equality.
- **Before results:**

  | View | Refreshes | Body evaluations |
  |------|-----------|-----------------|
  | `LeaderboardRowView` | 5 | 40 (8 per refresh) |
  | `BadgeView` | 6 | 12 (proportional to badge count, which in this case was 2) |

- **Screenshots:**

<img width="800" alt="image" src="https://github.com/user-attachments/assets/e145342e-c2ae-44e8-9cb6-4a4ccdc6de62" />

<p align="center">
  <!-- Before screenshot -->
</p>
<p align="center">
  <!-- After screenshot -->
</p>

#### Optimization — Equatable conformance + isLoading guard + stable Date fallback

- **Fix 1:** `Badge`, `StreakInfo`, `UserGamification`, `LeaderboardRowView` and `BadgeView` conform to `Equatable`. `.equatable()` applied at call sites tells SwiftUI to skip body evaluation when inputs are equal.
- **Fix 2:** `isLoading` spinner only shown when no data exists yet, keeping views in the hierarchy on subsequent refreshes so `Equatable` diffing can take effect.
- **Fix 3:** `lastGamificationUpdate` fallback changed from `Date()` to `Date(timeIntervalSince1970: 0)` to ensure stable equality across fetches.

```swift
// Equatable conformance
struct LeaderboardRowView: View, Equatable { ... }
struct BadgeView: View, Equatable { ... }

// Call site
LeaderboardRowView(...).equatable()
BadgeView(...).equatable()

// isLoading guard
if viewModel.isLoading && viewModel.gamification == nil && viewModel.topPlayers.isEmpty {
    ProgressView()
}

// Stable fallback
self.lastGamificationUpdate = Self.parseDate(dict["lastGamificationUpdate"]) ?? Date(timeIntervalSince1970: 0)
```

- **After results:**

<img width="800" alt="image" src="https://github.com/user-attachments/assets/0b8a6433-adc5-4e96-86c8-2e17b2484f84" />

<img width="800" alt="image" src="https://github.com/user-attachments/assets/cd1ed367-c27b-4bbd-b570-6ff80f58fd31" />


  | View | Refreshes | Body evaluations | Change |
  |------|-----------|-----------------|--------|
  | `LeaderboardRowView` | 4 | **0** | **−100%** |
  | `BadgeView` | 5 | **0** | **−100%** |

- **Why this result is optimal:** The first load always evaluates every body. SwiftUI has no previous state to compare against, so all views must be instantiated. On every subsequent return, `.equatable()` compares the new view against the cached one. Since the leaderboard data has not changed, all comparisons return `true` and SwiftUI skips re-evaluation entirely. The count of 8 (LeaderboardRowView) and 2 (BadgeView) represents only the unavoidable initial render. Without this optimization, every return trip would produce 8 and 2 additional evaluations respectively, which would grow linearly with the number of visits.
- **Files:** `GN1Swift/Components/LeaderboardRowView.swift`, `GN1Swift/Components/BadgeView.swift`, `GN1Swift/Views/CommunityView.swift`, `GN1Swift/Model/UserGamification.swift`
- **Author:** Juan Sebastian Ojeda

---

## Flutter (Dart)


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
  <img src="https://github.com/user-attachments/assets/05a0f745-4fc8-4772-a883-7a3143b90e6d" alt="Frame 1411 before — Build 88.21 ms / Raster 35.73 ms" style="max-width:100%;height:auto;">
</p>

<p align="center">
  <em>Screenshot — Performance Overlay on the device (Samsung) during the same session</em><br>
  <img src="https://github.com/user-attachments/assets/8d39f191-9433-4b37-8633-7dbcc7ac7ed9" alt="Performance Overlay on device — before" style="max-width:100%;height:auto;">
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
| Build (UI) | 153.73 ms | +65.52 ms (see interpretation) |
| **Raster** | **9.45 ms** | **−26.28 ms** (**−74 %**) |
| Total | 163.19 ms | +39.24 ms |

<p align="center">
  <em>Screenshot — DevTools <code>Frame Analysis</code> panel for Frame 2376 (after optimization)</em><br>
  <img src="https://github.com/user-attachments/assets/ccd30416-c692-441e-8615-549ec421eae2" alt="Frame 2376 after — Build 153.73 ms but Raster only 9.45 ms" style="max-width:100%;height:auto;">
</p>

<p align="center">
  <em>Screenshot — Performance Overlay on the device after the optimization</em><br>
  <img src="https://github.com/user-attachments/assets/19916af3-386c-4aed-8d29-d0885c3dde61" alt="Performance Overlay on device — after" style="max-width:100%;height:auto;">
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

````

---

# 10. Ethics video

In this video, we analyze the ethical implications and social impact of our project.

* **Video Link:** [Watch the Ethics Reflection Video](https://youtu.be/2BnDfIOooU0)