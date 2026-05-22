  ---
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

  - **Description:** UniRide is a peer-to-peer carpooling platform designed exclusively for the Universidad de los Andes campus community. It connects verified students and faculty who share commutes, enabling
   cost-effective, safe, and trusted transportation within an institutional environment. The platform operates fully offline-capable, ensuring usability in low-connectivity campus zones.

  - **Target Users:** Students and faculty of Universidad de los Andes, verified by institutional `@uniandes.edu.co` email. Roles: passenger (books rides), driver (offers rides), or both.

  - **Revenue Model:** Per-ride commission as a percentage of the ride price paid through the in-app Wallet. Future roadmap includes a premium driver subscription tier with analytics insights and priority
  listing.

  - **Implemented Features Supporting the Value Proposition:**
    - **Wallet** — cashless in-app payments with full offline access; users can review balance and transactions even without connectivity
    - **Help Center** — self-service FAQ and offline-capable support ticket system; tickets created offline sync automatically on reconnect
    - **Ride Search & Filtering** — fast, debounced full-text search and multi-criteria filtering for passengers
    - **Analytics Dashboard** — demand heatmap by zone and hour so drivers know when and where to offer rides
    - **Personalized Recommendations** — AI-powered ride suggestions based on user history via `updateUserAnalytics` Cloud Function
    - **GPS & Route Visualization** — real-world MapKit routes between origin and destination
    - **Gamification** — points, badges, and leaderboard to drive retention and repeat usage
    - **AI Chatbot (Gemini)** — in-app trip assistance available from any tab

  - **Business Questions Supporting the Value Proposition:**
    - **BQ9** — *Which zones have the highest ride demand at their peak hour?* → Enables driver supply optimization and demand forecasting.
    - **BQ10** — *What percentage of support requests and wallet interactions happen while users are offline, and how does eventual connectivity improve feature usability?* → Quantifies the ROI of the
  offline-first architecture and validates the engineering investment in eventual connectivity.

  - **Collected Data:** Ride bookings and completions, wallet transactions and balance snapshots, support ticket creation timestamps and sync times, feature interactions tagged with `online`/`offline` status
  at the moment of use, cache hit rates and load times, zone and hour demand distributions, user ratings and gamification points.

  - **Justification:** The value proposition depends on reliability. A campus commute app that fails without Wi-Fi loses users permanently. By proving — through Firebase Analytics and BigQuery — that users
  successfully complete wallet and support actions offline (with automatic sync on reconnect), we demonstrate that the offline-first architecture delivers measurable usability improvements. Cache performance
  data (99.7% load time reduction on NSCache hit) further validates that engineering optimizations translate directly into user-perceived speed, supporting retention and platform adoption.

  ---

  # 3. Features List

  ## Sprint 2 & 3 features

  ### iOS (Swift)

  | Feature | Description | Category | Author | Sprint |
  |--------|------------|----------|--------|--------|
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
  |--------|------------|----------|--------|--------|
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

  ## Sprint 4 features

  ### iOS (Swift)

  | Feature | Description | Category | Author |
  |--------|------------|----------|--------|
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
  |--------|------------|----------|--------|
  | | | | |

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
  - **Description:** Full-screen wallet view accessible from Profile → `ProfileQuickLinksCard`. Displays current balance, last 10 transactions, a tap-to-select preferred payment method picker, and a connection
   state card. Never shows a blank screen — always serves from cache when offline.
  - **ViewModel:** `WalletViewModel` — 3-layer cache-first load (NSCache → JSON snapshot → Firebase); two-way concurrent `async let` Firebase fetches; `NWPathMonitor` for auto-sync on reconnect;
  `AnalyticsService` events on every interaction.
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
  - **Description:** Full-screen help center view accessible from Profile → `ProfileQuickLinksCard`. Contains four sections: an expandable FAQ list, a support ticket creation form, a pending tickets list
  (waiting to sync), and a support history section.
  - **ViewModel:** `HelpCenterViewModel` — FAQ served from `FAQCacheService` (NSCache, 10 min TTL); 3-way concurrent `async let` for FAQ + pending + history fetches; `NWPathMonitor` triggers sync on reconnect;
   ticket creation works fully offline via `pending_support.json`.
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
- **Description:** Displays the public gamification profile of another community member — avatar, level, XP progress, streaks, and unlocked badges. Renders a "Report user" button only when the viewed profile does not belong to the current authenticated user, preventing self-reports at the UI level.
- **ViewModel:** `GamificationViewModel` (shared) — profile data passed directly as a `UserGamification` parameter from the leaderboard, avoiding a redundant fetch.
- **Entry point:** `CommunityView` -> Leaderboard tab -> `NavigationLink` per row -> `UserProfileView` (current entry point; designed to support additional origins such as ride detail or post-ride rating flow)
- **Design decision:** Profile data is injected from the leaderboard payload rather than re-fetched, keeping the transition instant and cache-coherent with what the user already sees in the ranking. 
- **Author:** Juan Sebastian Ojeda

  ---

 ### ReportUserView

  - **File:** `GN1Swift/Views/ReportUserView.swift`
  - **Description:** Sheet-based report form presenting a 5-category picker (ReportCategory enum: inappropriate behavior, harassment, false information, poor vehicle condition, other) and a 300-character description field. On successful submission replaces the form with a confirmation screen containing no identifying information before dismissal. Accepts a ReportSource parameter (leaderboard, rideDetail) that records the originating context for future entry points without affecting dismissal behavior (@Environment(\.dismiss) handles navigation back regardless of source).
  - **ViewModel:** ReportViewModel — decorated with @MainActor; submission runs inside a Task bridging the Cloud Function completion handler to async/await via withCheckedContinuation. On network failure the pending report is serialized to UserDefaults and can be retried via retryPendingReportIfNeeded() on reconnect.
  - **Model:** IncidentReport — holds reportedUserId, reportedUserName, ReportCategory, and description.
  - **Entry point:** UserProfileView → "Report user" button → .sheet(isPresented:) → ReportUserView
  - **Design decision:** The application did not supported yet a feature to report users due to bad behavior.
  - **Author:** Juan Sebastian Ojeda

  ---

  # 4. Multi-threading / Concurrency Strategies

  ## Swift (iOS)

  ### Strategy 1 — Structured Concurrency with MainActor

  - **Description:** `WalletViewModel` and `HelpCenterViewModel` use Swift's structured concurrency model with explicit `MainActor` guarantees. Firebase Firestore completion handlers execute on background
  threads; `withCheckedThrowingContinuation` bridges these callback-based APIs into Swift `async/await`. All resulting UI state mutations (`balance`, `transactions`, `faqItems`, `isOffline`, `isLoading`) are
  applied inside `await MainActor.run {}` to guarantee execution on the main thread. `NWPathMonitor` callbacks, which fire on a background `DispatchQueue`, also use `Task { @MainActor in }` before touching any
   published properties.

  - **Justification:** SwiftUI's `@Published` properties must only be mutated from the main thread. Firestore completion handlers and `NWPathMonitor` callbacks both arrive on background threads. Without
  explicit `MainActor` control, mixing background callbacks with published state mutations causes undefined behavior, purple runtime warnings, and potential crashes. `MainActor` provides compile-time thread
  safety enforcement through Swift's actor isolation system.

  - **Files:** `ViewModels/WalletViewModel.swift`, `ViewModels/HelpCenterViewModel.swift`

  - **Code Snippets:**
    ```swift
    // UI updates inside MainActor.run — guaranteed main thread
    await MainActor.run {
        self.balance         = newBalance
        self.transactions    = Array(newTxns.prefix(10))
        self.isOffline       = false
        self.isLoading       = false
        self.networkLoadTime = networkMs
        self.dataSource      = "Firebase Firestore"
    }

    // NWPathMonitor fires on background queue
    // Task { @MainActor in } bridges to main thread before touching @Published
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

  - Results: Zero main thread violations. SwiftUI renders all published state changes without race conditions, dropped frames, or purple Xcode runtime warnings.
  - Author: Carlos Santoyo

  ---
  Strategy 2 — Parallel Async I/O using async let

  - Description: WalletViewModel fires two Firebase reads simultaneously using async let: balance and transactions start at declaration time and run in parallel on the Swift cooperative thread pool.
  HelpCenterViewModel extends this to three concurrent operations: FAQ fetch, pending tickets load, and ticket history fetch — all starting simultaneously. Both await only after all tasks are already in
  flight, collecting results when whichever finishes last completes.
  - Justification: Balance and transactions are independent Firestore reads with no data dependency between them. Sequential await would double the total wait time. async let starts both requests at the same
  moment, so the effective latency is max(t_balance, t_transactions) instead of t_balance + t_transactions. The three-way fetch in HelpCenterViewModel saves approximately 60% of sequential wait time.
  - Concurrent Operations:

  | ViewModel           | Parallel Operations                                           |
  |---------------------|---------------------------------------------------------------|
  | WalletViewModel     | fetchBalance(userId) + fetchTransactions(userId)              |
  | HelpCenterViewModel | fetchFAQ() + fetchPendingLocal() + fetchTicketHistory(userId) |

  - Files: ViewModels/WalletViewModel.swift, ViewModels/HelpCenterViewModel.swift
  - Code Snippets:
  // WalletViewModel — 2-way parallel fetch
  async let balanceFetch     = fetchBalance(userId: userId)      // starts immediately
  async let transactionFetch = fetchTransactions(userId: userId) // starts immediately (parallel)

  let newBalance = try await balanceFetch      // wait for result
  let newTxns    = try await transactionFetch  // likely already done (ran in parallel)

  // HelpCenterViewModel — 3-way parallel fetch
  async let faqFetch     = fetchFAQ()
  async let pendingFetch = fetchPendingLocal()
  async let historyFetch = fetchTicketHistory(userId: userId)

  let newFAQ    = try await faqFetch
  let newPending = try await pendingFetch
  let history   = try await historyFetch
  - Results: Wallet data arrives in approximately the time of the slower single request rather than both combined. Help Center loads all three data sections in one round instead of three sequential rounds,
  measurably reducing total load time.
  - Author: Carlos Santoyo

  ---
  Strategy 3 — Nested Async I/O Operations

  - Description: loadWallet() and loadHelpCenter() are synchronous functions (callable from SwiftUI .onAppear and NWPathMonitor callbacks without a wrapping await) that internally launch a Task {} background
  closure. Each Task calls an async function (refreshFromFirebase or the 3-fetch block) which itself uses withCheckedThrowingContinuation to bridge Firestore's callback-based API into Swift async/await. This
  creates a 3-level nesting: synchronous SwiftUI entry point → Task async boundary → async function → continuation-wrapped Firestore callbacks.
  - Justification: SwiftUI lifecycle modifiers (.onAppear) and NWPathMonitor path handlers cannot directly await async functions. Wrapping the async work in a Task {} allows synchronous entry points to launch
  asynchronous operations without blocking, and withCheckedThrowingContinuation is required to integrate Firestore's callback-based SDK into Swift's structured concurrency model.
  - Input/Output Dependency Flow:
  loadWallet() [sync — called from SwiftUI or NWPathMonitor]
    │
    └─▶ Task { [weak self] in
            await self?.refreshFromFirebase(userId: userId)
        }
               │
               └─▶ async let balanceFetch     = fetchBalance(userId)
                   async let transactionFetch = fetchTransactions(userId)
                         │
                         └─▶ withCheckedThrowingContinuation { cont in
                                 db.collection("wallets").document(userId)
                                   .getDocument { snap, err in
                                       cont.resume(returning: ...)  // callback → async bridge
                                   }
                             }
                                   │
                                   └─▶ await MainActor.run { /* update UI */ }
  - Files: ViewModels/WalletViewModel.swift, ViewModels/HelpCenterViewModel.swift, Services/SupportTicketService.swift
  - Code Snippets:
  // Level 1 — synchronous entry (called from .onAppear / NWPathMonitor)
  func loadWallet() {
      // ... cache checks ...
      Task { [weak self] in                         // Level 2 — async boundary
          await self?.refreshFromFirebase(userId: userId)
      }
  }

  // Level 3 — continuation bridges Firestore callback → async/await
  private func fetchBalance(userId: String) async throws -> Double {
      try await withCheckedThrowingContinuation { cont in
          db.collection("wallets").document(userId).getDocument { snap, err in
              if let err { cont.resume(throwing: err); return }
              cont.resume(returning: snap?.data()?["balance"] as? Double ?? 0.0)
          }
      }
  }
  - Results: Clean separation between synchronous SwiftUI lifecycle and asynchronous Firebase I/O. The pattern composes safely across all three nesting levels without blocking the main thread at any point.
  - Author: Carlos Santoyo

  ---
  Strategy 4 — I/O to Main Thread Synchronization

  - Description: Background ride filtering using DispatchQueue.global(qos: .userInitiated) with results published back on DispatchQueue.main. The search query pipeline uses Combine debounce + removeDuplicates
  to avoid redundant filter operations before dispatching to the background queue.
  - Justification: Filtering a potentially large list of rides against a search query on the main thread would block UI rendering. Offloading to a global queue keeps the scroll and keyboard animations smooth
  while the filter runs.
  - UI Synchronization Flow:
  User types → $query (main thread)
    → .debounce(300ms) → .removeDuplicates()
      → DispatchQueue.global(qos: .userInitiated).async {
            let filtered = allRides.filter { ... }
            DispatchQueue.main.async { self.results = filtered }
        }
  - Files: ViewModels/SearchRidesViewModel.swift
  - Code Snippets:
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
  - Results: Search response feels instant; no dropped frames on keyword input even with 50+ rides loaded.
  - Author: Camilo Sánchez

  ---
  Flutter (Dart)

  Strategy 1 — Streams + Timer.periodic

  - Description: WeatherViewModel.startAutoRefresh() creates a Timer.periodic with a 15-minute interval that calls loadWeather() on each tick. Results are emitted through a StreamController.broadcast(),
  allowing multiple widgets to subscribe simultaneously. _WeatherChip consumes the stream via StreamBuilder and rebuilds only when new data arrives, without requiring the parent widget to rebuild.
  - Justification: Weather data is not user-triggered — it must refresh continuously in the background on a fixed interval. Timer.periodic provides the scheduling mechanism, while StreamController.broadcast()
  lets multiple listeners (weather chip, rain banner) react to the same data stream with zero duplicate API calls.
  - Files: ViewModels/WeatherViewModel.dart, Widgets/WeatherChip.dart
  - Code Snippets:
  // Start 15-minute periodic refresh
  void startAutoRefresh() {
    _timer = Timer.periodic(const Duration(minutes: 15), (_) => loadWeather());
  }

  // Broadcast stream — multiple widgets can subscribe
  final _weatherController = StreamController<WeatherData>.broadcast();
  Stream<WeatherData> get weatherStream => _weatherController.stream;

  // Widget subscribes via StreamBuilder
  StreamBuilder<WeatherData>(
    stream: weatherViewModel.weatherStream,
    builder: (context, snapshot) {
      if (!snapshot.hasData) return const WeatherChipSkeleton();
      return WeatherChip(data: snapshot.data!);
    },
  )
  - Results: Weather chip auto-refreshes every 15 minutes without user interaction. Multiple widgets share the same data stream with no duplicate API calls.
  - Author: Andres Felipe Garcia

  ---
  Strategy 2 — Future-based Async Operations

  - Description: OpenMeteoRepository implements two calling conventions for the same weather fetch: a modern async/await variant used throughout the codebase and a legacy .then().catchError() Future chain
  called once at boot as a fire-and-forget operation. Both conventions coexist, demonstrating the evolution of Dart's async model. The boot call uses the callback pattern deliberately to avoid blocking the app
   initialization sequence.
  - Justification: Real-world Flutter codebases mix Future chaining (legacy) with async/await (modern). Demonstrating both patterns shows mastery of Dart's async evolution. The fire-and-forget boot call
  specifically benefits from the callback pattern since it must not block the rest of the init sequence, and no caller needs to await its result.
  - Files: Repositories/OpenMeteoRepository.dart, ViewModels/WeatherViewModel.dart
  - Code Snippets:
  // Modern async/await — used throughout
  Future<WeatherData> fetchCurrent() async {
    final response = await http.get(Uri.parse(openMeteoUrl));
    return WeatherData.fromJson(jsonDecode(response.body));
  }

  // Legacy Future chain — fire-and-forget at boot
  void fetchCurrentWithCallback() {
    fetchCurrent()
      .then((data) => _weatherController.add(data))
      .catchError((_) => _loadFromSharedPreferences());
  }
  - Results: Smooth app boot with no blocking; weather data loads asynchronously while the home screen initializes. Fallback to SharedPreferences prevents a blank weather chip on API failure.
  - Author: Andres Felipe Garcia

  ---
  5. Local Storage Strategies

  Swift (iOS)

  Strategy 1 — CoreData Relational Persistence

  - Description: A dedicated, standalone NSPersistentContainer built entirely in code (no .xcdatamodeld file) stores user favorite routes. The entity FavoriteRouteEntity holds origin, destination, zone, and a
  useCount that increments on duplicate saves. All reads and writes run on a background context.
  - Justification: Favorites are durable user data that must survive app restarts and work offline. CoreData was chosen over UserDefaults because the data is relational (each favorite is an independent record
  with its own ID and counter) and the list needs to be queried and sorted at runtime.
  - Entities:

  | Entity              | Attributes                                                                                  |
  |---------------------|---------------------------------------------------------------------------------------------|
  | FavoriteRouteEntity | id: UUID, origin: String, destination: String, zone: String, useCount: Int32, savedAt: Date |

  - Predicates / Queries:
    - Fetch all: NSSortDescriptor(key: "useCount", ascending: false)
    - Duplicate check: NSPredicate(format: "origin == %@ AND destination == %@", origin, destination)
  - Background Context Usage: container.newBackgroundContext() used for all save and delete operations to avoid blocking the main thread.
  - Files: Services/FavoritePersistenceController.swift, Services/FavoriteRouteLocalDataSource.swift, ViewModels/FavoritesViewModel.swift
  - Code Snippets:
  // Standalone stack — no .xcdatamodeld
  let model = NSManagedObjectModel()
  let entity = NSEntityDescription()
  entity.name = "FavoriteRouteEntity"
  entity.managedObjectClassName = "FavoriteRouteEntity"
  // ... attributes added programmatically
  model.entities = [entity]
  container = NSPersistentContainer(name: "FavoritesModel", managedObjectModel: model)
  - Author: Camilo Sánchez

  ---
  Strategy 2 — JSON Local File Persistence

  - Description: Two Codable structs are serialized to JSON files in the app's Documents directory using JSONEncoder/JSONDecoder. wallet_snapshot.json stores the last known wallet state (balance, last 10
  transactions, and a lastUpdate timestamp). pending_support.json stores an array of SupportTicket objects created while offline, waiting to be uploaded to Firebase. Both files use atomic writes to prevent
  partial corruption on crash.
  - Justification: JSON files survive app restarts — unlike NSCache which is in-memory and evicted on termination. They require no schema migration (unlike CoreData) and are a perfect fit for simple Codable
  structs. The wallet snapshot allows the app to show real data immediately on cold start without waiting for Firebase. The pending tickets file enables offline ticket creation that outlasts the app session.
  - Serialization Strategy:
    - WalletSnapshot: Codable — encodes balance: Double, transactions: [WalletTransaction], lastUpdate: Double
    - WalletTransaction: Codable, Identifiable — encodes id, amount, description, date, type
    - SupportTicket: Codable, Identifiable — encodes id, title, description, status, createdAt, resolvedAt?
  - FileManager Usage:
  FileManager.default
      .urls(for: .documentDirectory, in: .userDomainMask)
      .first?
      .appendingPathComponent("wallet_snapshot.json")
  - Files: Services/WalletLocalStorageService.swift, Services/SupportTicketService.swift
  - Code Snippets:
  // Save — atomic write prevents partial file on crash
  func saveWalletSnapshot(_ snapshot: WalletSnapshot) {
      guard let url = snapshotURL,
            let data = try? JSONEncoder().encode(snapshot) else { return }
      try? data.write(to: url, options: .atomic)
  }

  // Load — returns nil on first launch or decode failure
  func loadWalletSnapshot() -> WalletSnapshot? {
      guard let url = snapshotURL,
            let data = try? Data(contentsOf: url),
            let snapshot = try? JSONDecoder().decode(WalletSnapshot.self, from: data)
      else { return nil }
      return snapshot
  }

  // Pending ticket creation (SupportTicketService)
  func createTicket(title: String, description: String) -> SupportTicket {
      var pending = loadPendingTickets()
      let ticket = SupportTicket(id: UUID().uuidString, title: title,
                                 description: description, status: "pending_sync",
                                 createdAt: Date().timeIntervalSince1970)
      pending.append(ticket)
      savePending(pending)   // atomic JSON write
      return ticket
  }
  - Author: Carlos Santoyo

  ---
  Strategy 3 — UserDefaults Session Persistence

  - Description: UserDefaults provides instant key-value persistence for two categories of data. Session state (Camilo): session_logged_in flag and session_user_id are written on login and read on cold start
  to restore the authenticated session without re-authenticating. Feature preferences and usage metrics (Carlos): the user's preferred payment method and offline usage counters are persisted so they survive
  app restarts and inform the BQ10 analytics pipeline.
  - Justification: UserDefaults is appropriate for simple scalar values and small strings that need instant read access at launch. Session state (a boolean + a string) and a preferred payment method string are
   exact fits — they do not need CoreData's relational model or JSON file I/O overhead. Usage counters are write-intensive and small, making UserDefaults the correct choice over a database.
  - Stored Keys:

  | Key                           | Type   | Purpose                                               | Author         |
  |-------------------------------|--------|-------------------------------------------------------|----------------|
  | session_logged_in             | Bool   | Auth state persistence across app restarts            | Camilo Sánchez |
  | session_user_id               | String | Current authenticated user ID                         | Camilo Sánchez |
  | wallet_preferredPaymentMethod | String | Last selected payment method (default: "Credit Card") | Carlos Santoyo |
  | metric_walletOpenCount        | Int    | Total number of wallet opens                          | Carlos Santoyo |
  | metric_offlineWalletOpenCount | Int    | Wallet opens that occurred while offline              | Carlos Santoyo |
  | metric_faqOpenCount           | Int    | Total FAQ section views                               | Carlos Santoyo |
  | metric_lastTicketCreatedAt    | Double | Timestamp of the most recent support ticket           | Carlos Santoyo |

  - Session Restoration Flow (Camilo):
  App Launch → SessionManager.restore()
    → UserDefaults.bool(forKey: "session_logged_in")
      ├── false → show LoginView
      └── true  → cross-validate with Auth.auth().currentUser
                    ├── valid  → rehydrate UserSession from Firestore → navigate to HomeView
                    └── nil    → clear UserDefaults → show LoginView (avoids stale session)
  - Files: Services/SessionManager.swift, Services/WalletLocalStorageService.swift, ViewModels/WalletViewModel.swift, ViewModels/HelpCenterViewModel.swift
  - Code Snippets:
  // Carlos — preferred payment method persistence
  var preferredPaymentMethod: String {
      get { defaults.string(forKey: "wallet_preferredPaymentMethod") ?? "Credit Card" }
      set { defaults.set(newValue, forKey: "wallet_preferredPaymentMethod") }
  }

  // Carlos — offline usage metric counters
  private func recordUsage(offline: Bool) {
      let d = UserDefaults.standard
      d.set(d.integer(forKey: "metric_walletOpenCount") + 1,
            forKey: "metric_walletOpenCount")
      if offline {
          d.set(d.integer(forKey: "metric_offlineWalletOpenCount") + 1,
                forKey: "metric_offlineWalletOpenCount")
      }
  }
  - Author: Carlos Santoyo (metrics / preferences), Camilo Sánchez (session)

  ---
  Flutter (Dart)

  Strategy 1 — SQLite Local Persistence

  - Description: sqflite provides a structured local database (uniride.db) with dedicated tables for rides, bookings, and pending operations. RideDao handles all CRUD operations with batch inserts
  (insertOrReplaceAll) for efficient cache population after every successful Firestore fetch. On offline launch, SQLite is queried directly and results are displayed with an offline banner. Expiry policies run
   at app start to remove stale or expired entries.
  - Justification: Rides are structured list data with multiple fields that benefit from SQL queries (filter by zone, sort by departure time). SQLite is more appropriate than SharedPreferences for list-based
  objects. insertOrReplaceAll batch operations minimize database transaction overhead compared to individual inserts.
  - Tables:

  | Table              | Key Columns                                                                                                                                          |
  |--------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
  | rides              | id TEXT PK, driverId TEXT, origin TEXT, destination TEXT, zone TEXT, departureTime INTEGER, seats INTEGER, price REAL, rating REAL, cachedAt INTEGER |
  | bookings           | id TEXT PK, rideId TEXT, status TEXT, createdAt INTEGER                                                                                              |
  | pending_operations | id TEXT PK, type TEXT, payload TEXT, retries INTEGER, createdAt INTEGER                                                                              |

  - DAO Layer:
  class RideDao {
    Future<void> insertOrReplaceAll(List<RideModel> rides) async {
      final db = await database;
      final batch = db.batch();
      for (final ride in rides) {
        batch.insert('rides', ride.toMap(),
            conflictAlgorithm: ConflictAlgorithm.replace);
      }
      await batch.commit(noResult: true);
    }

    Future<List<RideModel>> getAllRides() async {
      final db = await database;
      final maps = await db.query('rides', orderBy: 'departureTime ASC');
      return maps.map(RideModel.fromMap).toList();
    }

    Future<void> deleteExpiredRides() async {
      final db = await database;
      await db.delete('rides',
          where: 'departureTime < ?',
          whereArgs: [DateTime.now().millisecondsSinceEpoch]);
    }
  }
  - Files: Database/AppDatabase.dart, Database/RideDao.dart, Repositories/RideRepository.dart
  - Author: Andres Felipe Garcia

  ---
  Strategy 2 — SharedPreferences Key-Value Persistence

  - Description: SharedPreferences persists two categories of lightweight data: session state (session_user_id written on login, read on cold start to restore the authenticated session) and the last successful
   weather API response (last_weather_json serialized as a JSON string, read as a fallback when the device is offline and the API is unreachable).
  - Justification: Session state and last-known weather are simple scalar/string values that must survive app restarts with instant read access. SharedPreferences is the correct Flutter tool for this — no
  schema, no migrations, synchronous read after initialization, and negligible storage footprint.
  - Stored Keys:

  | Key               | Type   | Purpose                                                  |
  |-------------------|--------|----------------------------------------------------------|
  | session_user_id   | String | Authenticated user ID for cold-start session restoration |
  | last_weather_json | String | Last successful weather response serialized as JSON      |

  - Files: Services/SessionService.dart, Repositories/WeatherRepository.dart
  - Code Snippets:
  // Session restoration on cold start
  Future<bool> restoreSession() async {
    final prefs = await SharedPreferences.getInstance();
    final userId = prefs.getString('session_user_id');
    if (userId != null) {
      UserSession.instance.userId = userId;
      return true;   // navigate to home
    }
    return false;    // navigate to login
  }

  // Weather offline fallback
  Future<WeatherData?> loadCachedWeather() async {
    final prefs = await SharedPreferences.getInstance();
    final json = prefs.getString('last_weather_json');
    if (json == null) return null;
    return WeatherData.fromJson(jsonDecode(json));
  }
  - Author: Andres Felipe Garcia

  ---
  6. Caching Strategies

  Swift (iOS)

  Strategy 1 — NSCache In-Memory Cache with TTL

  - Description: AnalyticsCacheService wraps two NSCache instances — one for zone peak hours and one for top zones — each with a 300-second TTL enforced by storing a cachedAt timestamp alongside the data. On
  cache hit within TTL the Firestore read is skipped entirely.
  - Justification: Analytics data (zonePeakHours, topZones) changes only when a new ride is created or the batch function runs. Re-fetching from Firestore on every sheet open is wasteful. A 5-minute TTL
  matches the update cadence without staling user data.
  - Memory Limits: No explicit countLimit or totalCostLimit — data volume is small (< 20 zones); OS pressure evicts if needed.
  - Cache Keys: "zonePeakHours", "topZones"
  - Files: Services/AnalyticsCacheService.swift, ViewModels/AnalyticsDashboardViewModel.swift
  - Code Snippets:
  private let ttl: TimeInterval = 300
  private var zoneCache = NSCache<NSString, NSArray>()
  private var zoneCachedAt: Date?

  func getZonePeakHours() -> [ZonePeakHour]? {
      guard let cached = zoneCache.object(forKey: "zonePeakHours"),
            let ts = zoneCachedAt, Date().timeIntervalSince(ts) < ttl
      else { return nil }
      return cached as? [ZonePeakHour]
  }
  - Author: Camilo Sánchez

  ---
  Strategy 2 — Stale-While-Revalidate (SWR)

  - Description: Both WalletViewModel and HelpCenterViewModel implement a stale-while-revalidate pattern. When the wallet or help center is opened, any available cached data — WalletCacheService (NSCache, 5
  min TTL) → wallet_snapshot.json (JSON file) → FAQCacheService (NSCache, 10 min TTL) — is served to the UI immediately without a loading spinner. Simultaneously, a background Task {} fires a Firebase refresh.
   When fresh data arrives, the UI updates silently. The user sees data instantly on every open, and data freshness is maintained by background revalidation.
  - Justification: For wallet and support data, showing a slightly stale value immediately is always better than a loading spinner. A user opening the wallet to check their balance does not want to wait 450
  ms. The SWR pattern achieves both: instant perceived performance (serve cache first) and eventual correctness (always refresh in background). It is particularly valuable on campus Wi-Fi where latency is
  variable.
  - Cache Refresh Flow:
  openWallet() / loadHelpCenter()
    │
    ├── NSCache hit + TTL valid?
    │     └── YES → serve cached data immediately → isLoading = false
    │               → Task { refreshFromFirebase() }   ← background, non-blocking
    │
    ├── JSON snapshot exists?
    │     └── YES → serve snapshot → isLoading = false
    │               → Task { refreshFromFirebase() }   ← background, non-blocking
    │
    └── No cache → show loading spinner → Task { refreshFromFirebase() }
                                                │
                                      Firebase returns fresh data
                                                │
                                   ┌────────────┴────────────┐
                              Update NSCache          Update JSON snapshot
                                                │
                                   await MainActor.run { update UI silently }
  - Cache Invalidation:
    - TTL-based: WalletCacheService evicts entries older than 300 s; FAQCacheService evicts entries older than 600 s on next access check
    - On-write: NSCache is updated immediately when fresh Firebase data arrives, ensuring the next read gets current data
    - OS pressure: NSCache automatically evicts entries when the system is under memory pressure — JSON snapshot serves as the durable fallback
  - Files: Services/WalletCacheService.swift, Services/FAQCacheService.swift, Services/WalletLocalStorageService.swift, ViewModels/WalletViewModel.swift, ViewModels/HelpCenterViewModel.swift
  - Code Snippets:
  // WalletCacheService — TTL check on read
  func transactions(forKey key: String) -> NSArray? {
      guard let ts = timestamps[key], Date().timeIntervalSince(ts) < ttl else {
          cache.removeObject(forKey: key as NSString)   // evict stale entry
          timestamps.removeValue(forKey: key)
          return nil                                     // caller fetches from Firebase
      }
      return cache.object(forKey: key as NSString)
  }

  // WalletViewModel — SWR pattern: serve stale + revalidate in background
  func loadWallet() {
      // Layer 1: NSCache → serve immediately, refresh in background
      if let cached = cache.transactions(forKey: userId) {
          transactions = buildFromCache(cached)
          isLoading    = false
          analytics.walletLoadedFromCache(cacheHit: true, loadTime: cacheLoadTime)
          Task { [weak self] in await self?.refreshFromFirebase(userId: userId) }
          return
      }
      // Layer 2: JSON snapshot → serve while Firebase loads
      if let snapshot = localStorage.loadWalletSnapshot() {
          balance      = snapshot.balance
          transactions = Array(snapshot.transactions.prefix(10))
          isLoading    = false
          analytics.walletLoadedFromCache(cacheHit: true, loadTime: cacheLoadTime)
      }
      // Always fire background refresh
      Task { [weak self] in await self?.refreshFromFirebase(userId: userId) }
  }
  - Author: Carlos Santoyo

  ---
  Flutter (Dart)

  Strategy 1 — LRU Cache

  - Description: LRUCache<String, List<RideModel>> is a generic in-memory cache backed by a LinkedHashMap with a maximum capacity of 50 entries. Cache keys are composite query strings (zone + filter
  parameters). On every cache hit, the accessed entry is moved to the front (most recently used position). When the capacity limit is exceeded, the entry at the back of the map (least recently used) is
  automatically evicted.
  - Justification: Passengers frequently switch between zone filters and repeat the same queries within a session. Without a cache, every filter change triggers a Firestore read. An LRU cache with 50 capacity
  covers all practical filter combinations (typically fewer than 10 distinct zones) with a ~100 KB maximum memory footprint and zero network calls on repeated queries.
  - Eviction Policy: Least Recently Used — the entry at the tail of the LinkedHashMap is removed when size > capacity.
  - Capacity Limits: 50 entries maximum; estimated ~100 KB peak memory usage for typical ride payload sizes.
  - Files: Cache/LRUCache.dart, Repositories/RideRepository.dart
  - Code Snippets:
  class LRUCache<K, V> {
    final int capacity;
    final _map = LinkedHashMap<K, V>();

    LRUCache(this.capacity);

    V? get(K key) {
      if (!_map.containsKey(key)) return null;
      final value = _map.remove(key)!;
      _map[key] = value;   // move to front = mark as most recently used
      return value;
    }

    void put(K key, V value) {
      _map.remove(key);
      _map[key] = value;
      if (_map.length > capacity) _map.remove(_map.keys.first);  // evict LRU
    }
  }
  - Author: Andres Felipe Garcia

  ---
  7. Eventual Connectivity Strategies

  Swift (iOS)

  Strategy 1 — Online-First with CoreData Fallback

  - Description: The Available Rides list uses an online-first strategy where Firebase Firestore is always the primary data source. Every successful fetch writes the full ride list to CoreData (RideEntity
  records) as an offline snapshot. If Firebase is unavailable — network timeout, no connectivity — the ViewModel catches the error, sets isOffline = true, and loads the most recently cached rides from
  CoreData. An animated offline banner appears to inform the user they are seeing cached data. When connectivity is restored (detected by NWPathMonitor), the view automatically re-fetches from Firebase and
  dismisses the banner.
  - Justification: Ride data is time-sensitive — new drivers post rides, seats fill, rides expire. Showing stale cached rides is only acceptable as a fallback, not the primary strategy. The online-first
  approach guarantees users always see the freshest data when connected, while the CoreData fallback ensures the app remains functional — not blank — during outages. This matches the actual usage environment
  where campus Wi-Fi can drop unexpectedly between classes.
  - Connectivity Flow:
  loadRides()
    ├── Firebase fetch attempt
    │     ├── success → NSBatchDeleteRequest (preserve status="pending") + write fresh data
    │     │             → display rides → isOffline = false → update CoreData snapshot
    │     └── error   → isOffline = true → CoreData.fetchCachedRides()
    │                   → display cached rides → show offline banner
    │
    └── NWPathMonitor detects reconnection
          └── isOffline = false → loadRides() [re-fetch from Firebase]
                                  → dismiss offline banner
  - Fallback Strategy:
    - CoreData RideEntity stores the most recent Firebase snapshot
    - NSBatchDeleteRequest clears non-pending rides before each fresh write, preventing stale data accumulation
    - status = "pending" rows (offline-created rides) are preserved during batch deletes
    - Offline banner (AnimatedContainer) slides in when CoreData fallback activates
  - Files: ViewModels/PassengerRidesViewModel.swift, Services/SyncManager.swift, Services/CoreDataStack.swift
  - Code Snippets:
  func loadRides() {
      db.collection("rides")
        .whereField("status", isEqualTo: "active")
        .getDocuments { [weak self] snap, err in
          if let err = err {
              self?.isOffline = true
              self?.rides = CoreDataStack.shared.fetchCachedRides()
              return
          }
          let fresh = snap?.documents.compactMap { RideModel(document: $0) } ?? []
          CoreDataStack.shared.cacheRides(fresh)          // write to CoreData
          DispatchQueue.main.async {
              self?.rides     = fresh
              self?.isOffline = false
          }
      }
  }
  - Author: Camilo Sánchez

  ---
  Strategy 2 — Pending Ride Synchronization

  - Description: When a driver creates a ride while offline, SyncManager saves it to CoreData with status = "pending" and a locally generated UUID. A "Pending" badge and "Will sync when online" label appear on
   the ride card in the driver's list. When NWPathMonitor detects connectivity restored, SyncManager iterates all pending CoreData rides, calls the createRide Cloud Function for each, and deletes successfully
  synced rows from CoreData. Rides whose departure time passed before they could sync are flagged as expired and surfaced as one-at-a-time user alerts rather than silently discarded.
  - Justification: Drivers post rides in advance — sometimes 30–60 minutes before departure. A network failure at creation time should never silently lose that ride. Persisting to CoreData and syncing on
  reconnect gives drivers confidence in the platform under real-world campus connectivity conditions. Expired ride alerts prevent drivers from unknowingly having old rides in a "pending" state they cannot act
  on.
  - SyncManager Flow:
  SyncManager.syncPendingRides()
    ├── fetch CoreData rows where status = "pending"
    ├── for each pending ride:
    │     ├── departureTime < now (expired)
    │     │     → append to expiredRideAlertQueue
    │     │     → CoreData.delete(ride)
    │     └── departureTime > now (valid)
    │           → call createRide Cloud Function
    │                 ├── success → CoreData.delete(ride)
    │                 └── failure → leave in CoreData (retry on next reconnect)
    └── RidesView consumes expiredRideAlertQueue one alert at a time
  - Expiration Handling:
    - departureTime compared against Date() at sync time
    - Expired rides surface "Ride Not Created" alerts in RidesView via @State var expiredRideAlertQueue: [String]
    - Alerts consumed one at a time — user acknowledges each before the next appears
    - Expired ride records removed from CoreData after alert is acknowledged
  - Files: Services/SyncManager.swift, ViewModels/DriverRidesViewModel.swift
  - Code Snippets:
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
  - Author: Camilo Sánchez

  ---
  Strategy 3 — NWPathMonitor Cache-First Fallback

  - Description: WalletViewModel and HelpCenterViewModel each independently monitor network state using Apple's NWPathMonitor (from the Network framework). When the path transitions from offline to online,
  each ViewModel automatically re-fetches from Firebase (wallet refresh) and uploads queued data (SupportTicketService.syncPendingTickets()). When offline, a 3-layer cache stack ensures the user always sees
  data: NSCache (in-memory, fastest) → JSON file snapshot (persists across restarts) → hardcoded defaults (FAQ only, last resort). The user never encounters a blank screen.
  - Four Scenarios Handled:

  | Scenario                               | Behavior                                                                                             |
  |----------------------------------------|------------------------------------------------------------------------------------------------------|
  | App opens with no connectivity         | Load wallet_snapshot.json → show balance + transactions with offline banner                          |
  | Firebase times out mid-session         | Fall back to NSCache hit (if TTL valid) or JSON snapshot                                             |
  | Internet restored after offline period | NWPathMonitor fires → loadWallet() re-fetches Firebase → syncPendingTickets() uploads queued tickets |
  | Partial data failure (one fetch fails) | Show whatever data is available — partial data is always better than blank                           |

  - Files: ViewModels/WalletViewModel.swift, ViewModels/HelpCenterViewModel.swift, Services/SupportTicketService.swift
  - Code Snippets:
  // Shared pattern in WalletViewModel and HelpCenterViewModel
  private func startNetworkMonitoring() {
      monitor.pathUpdateHandler = { [weak self] path in
          guard let self = self else { return }
          let online = path.status == .satisfied
          Task { @MainActor in
              if online && self.wasOffline {
                  self.isOffline = false
                  self.loadWallet()                       // re-fetch Firebase
                  self.ticketService.syncPendingTickets() // upload pending tickets (Help Center)
              }
              self.wasOffline = !online
          }
      }
      monitor.start(queue: DispatchQueue.global(qos: .background))
  }
  - Author: Carlos Santoyo

  ---
  Flutter (Dart)

  Strategy 1 — SQLite Pending Operations Queue

  - Description: SyncManager processes a pending_operations table in SQLite on every reconnection event. Each row stores the operation type (create_ride, rate_ride, etc.), a serialized JSON payload, and a
  retry counter. On reconnect (signaled by ConnectivityService), SyncManager iterates the queue sequentially, executes each operation against Firebase, and removes successful entries. Failed operations
  increment their retries counter; entries reaching 3 retries are discarded. Expired create_ride entries (where departureTime < now) are also discarded without a retry attempt.
  - Justification: Multiple features need offline queuing — ride creation, ride rating, bookings. A unified pending_operations table with a generic payload TEXT column is more maintainable than per-feature
  queues. The retry counter prevents infinite loops on Firebase validation failures. Firestore native offline persistence is disabled (persistenceEnabled: false) so our SQLite strategy is the sole offline
  mechanism and fully demonstrable.
  - Retry Strategy: Max 3 retries per operation. Retry on any network or Firebase error. No retry for expired rides or validation failures (discarded immediately).
  - Reconnection Handling:
  ConnectivityService.instance.onStatusChanged.listen((isOnline) {
    if (isOnline) SyncManager.instance.processQueue();
  });
  - Files: Services/SyncManager.dart, Database/PendingOperationDao.dart
  - Code Snippets:
  Future<void> processQueue() async {
    final pending = await _dao.getAllPending();
    for (final op in pending) {
      if (op.retries >= 3) { await _dao.delete(op.id); continue; }
      if (op.type == 'create_ride' && op.isExpired) {
        await _dao.delete(op.id); continue;
      }
      try {
        await _execute(op);
        await _dao.delete(op.id);
      } catch (_) {
        await _dao.incrementRetries(op.id);
      }
    }
  }
  - Author: Andres Felipe Garcia, Daniel Alfonso Rudas

  ---
  Strategy 2 — Connectivity Monitoring

  - Description: ConnectivityService is a singleton wrapping connectivity_plus that exposes a Stream<bool> onStatusChanged (reactive, fires on every connectivity change) and a Future<bool> isOnline() (one-shot
   check). All ViewModels subscribe to onStatusChanged to react to network changes in real time. The OfflineBanner widget — a reusable StatelessWidget with AnimatedContainer (300 ms transition, 36 px height) —
   is placed as the first child inside SafeArea on every screen. It turns red when fully offline and amber when serving cached data, providing consistent visual feedback across the app without per-screen
  implementation.
  - Justification: Centralizing network monitoring in a single service avoids duplicating connectivity_plus setup across ViewModels and prevents listener leaks. The reactive Stream<bool> allows all open
  screens to update simultaneously when connectivity changes. Disabling Firestore's native offline persistence ensures the OfflineBanner accurately reflects when the app is truly serving from our cache rather
  than from Firestore's hidden cache.
  - connectivity_plus Integration:
  class ConnectivityService {
    static final instance = ConnectivityService._();
    ConnectivityService._();

    final _connectivity = Connectivity();

    late final Stream<bool> onStatusChanged = _connectivity
        .onConnectivityChanged
        .map((result) => result != ConnectivityResult.none)
        .distinct()
        .asBroadcastStream();

    Future<bool> isOnline() async {
      final result = await _connectivity.checkConnectivity();
      return result != ConnectivityResult.none;
    }
  }
  - Offline Banner:
  AnimatedContainer(
    duration: const Duration(milliseconds: 300),
    height: isOffline ? 36 : 0,
    color: isFromCache ? Colors.amber[700] : Colors.red[600],
    child: Center(
      child: Text(
        isFromCache ? 'Showing cached data' : 'No internet connection',
        style: const TextStyle(color: Colors.white, fontSize: 12),
      ),
    ),
  )
  - Files: Services/ConnectivityService.dart, Widgets/OfflineBanner.dart
  - Author: Andres Felipe Garcia

  ---
  8. Business Questions (BQ)

  - Dashboard Link: [Insert Looker Studio dashboard URL after deployment]

  Sprint 4 BQs

  Swift (iOS)

  BQ9 — Zone Peak Hours

  - Description: Which geographic zones have the highest ride volume at their peak hour? Identifies when and where demand concentrates so the platform can recommend driver availability.
  - Data Source: rides Firestore collection → analytics_cache/zonePeakHours → BigQuery view firestore_export.zone_peak_hours
  - Pipeline:
    a. A Firestore trigger (calculateZonePeakHours) fires on every new ride document.
    b. The function reads all rides, normalises zone names (trim().toLowerCase()), and builds a zone × hour count matrix.
    c. For each zone it stores: peakHour (0–23), peakHourCount, totalRides.
    d. Result is written to analytics_cache/zonePeakHours as a JSON array.
    e. The Firestore → BigQuery extension syncs the document automatically.
    f. A BigQuery view unnests the array:
  SELECT
    JSON_VALUE(z, '$.zone') AS zone,
    CAST(JSON_VALUE(z, '$.peakHour') AS INT64) AS peak_hour,
    CAST(JSON_VALUE(z, '$.peakHourCount') AS INT64) AS peak_hour_count,
    CAST(JSON_VALUE(z, '$.totalRides') AS INT64) AS total_rides
  FROM `uniride-a5bd7.firestore_export.analytics_cache_raw_latest`,
  UNNEST(JSON_QUERY_ARRAY(data, '$.zones')) AS z
  WHERE document_id = 'zonePeakHours'
  - Visualization (Looker Studio):
    - Card — Zone with the highest peak_hour_count (most active in its peak hour), showing zone name + peak hour + count.
    - Horizontal bar chart — Total rides per zone sorted descending.
    - Table with data bars — Zone + peak hour + peak_hour_count (with bar) + total_rides, sorted by peak_hour_count DESC.
  - Author: Camilo Sánchez

  ---
  BQ10 — Offline Usage & Eventual Connectivity Impact

  - Description: "What percentage of support requests and wallet interactions happen while users are offline, and how does eventual connectivity improve feature usability?" This question measures whether the
  offline-first architecture delivers real usability value and validates the engineering investment in eventual connectivity strategies.
  - Data Source: Firebase Analytics custom events (wallet_opened, wallet_loaded_from_cache, wallet_transaction_viewed, wallet_offline_snapshot_loaded, help_opened, ticket_created, pending_ticket_synced,
  faq_loaded_cache) → BigQuery daily export → analytics_<APP_ID>.events_* tables → Looker Studio calculated fields and dashboard.
  - Pipeline:
    a. AnalyticsService.swift fires 8 custom events at key user interaction points in WalletViewModel, HelpCenterViewModel, and SupportTicketService
    b. Each event includes parameters tagging the online/offline state at the moment of interaction (online, createdOffline, syncSuccess, cacheHit, syncTime, loadTime)
    c. Firebase Analytics batches and exports events to BigQuery daily (events_YYYYMMDD) and intraday (events_intraday_YYYYMMDD) — no Cloud Functions required
    d. Event parameters are extracted from the nested event_params ARRAY via BigQuery UNNEST SQL
    e. Looker Studio connects via native BigQuery connector
    f. Calculated fields compute the 5 key metrics for the dashboard
  - Events and Parameters:

  | Event                          | Key Parameters            | What It Measures                                     |
  |--------------------------------|---------------------------|------------------------------------------------------|
  | wallet_opened                  | online, userId, timestamp | Offline wallet access rate                           |
  | wallet_loaded_from_cache       | cacheHit, loadTime        | Cache effectiveness and load time improvement        |
  | wallet_transaction_viewed      | online                    | Offline transaction browsing rate                    |
  | wallet_offline_snapshot_loaded | snapshotExists            | JSON snapshot availability rate                      |
  | help_opened                    | online                    | Offline help center access rate                      |
  | ticket_created                 | createdOffline, online    | Offline ticket creation rate                         |
  | pending_ticket_synced          | syncSuccess, syncTime     | Eventual connectivity success rate and recovery time |
  | faq_loaded_cache               | cacheHit                  | FAQ cache hit rate                                   |

  - BigQuery Extraction Query:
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
  - Dashboard Calculated Fields (Looker Studio):

  | Field Name                         | Formula                                                                                                                                      | Answers
                 |
  |------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------|--------------------------
  ---------------|
  | offline_wallet_percentage          | SUM(CASE WHEN online="false" AND event_name="wallet_opened" THEN 1 ELSE 0 END) / COUNT(CASE WHEN event_name="wallet_opened" THEN 1 END)      | What % of wallet opens
  happen offline?  |
  | offline_help_percentage            | SUM(CASE WHEN createdOffline="true" THEN 1 ELSE 0 END) / COUNT(CASE WHEN event_name="ticket_created" THEN 1 END)                             | What % of tickets are
  created offline?  |
  | eventual_connectivity_success_rate | SUM(CASE WHEN syncSuccess="true" THEN 1 ELSE 0 END) / COUNT(CASE WHEN event_name="pending_ticket_synced" THEN 1 END)                         | How reliably does
  eventual sync work?   |
  | avg_sync_recovery                  | AVG(syncTime)                                                                                                                                | How long does sync take
  on reconnect?   |
  | cache_usage_rate                   | SUM(CASE WHEN cacheHit="true" THEN 1 ELSE 0 END) / COUNT(CASE WHEN event_name IN ("wallet_loaded_from_cache","faq_loaded_cache") THEN 1 END) | How often does cache
  serve the request? |

  - Visualization (Looker Studio):
    - Pie Chart — Wallet offline vs online usage (dimension: online, metric: record count, filter: event_name = wallet_opened)
    - Bar Chart — Help Center ticket offline creation (dimension: createdOffline, metric: record count, filter: event_name = ticket_created)
    - Scorecard — Eventual connectivity success rate (eventual_connectivity_success_rate)
    - Time Series — Average sync recovery time over time (dimension: date, metric: AVG(syncTime))
    - Scorecard — Cache hit rate (cache_usage_rate)
  - Author: Carlos Santoyo

  ---
  Flutter (Dart)

  BQ 1

  - Description:
  - Data Source:
  - Pipeline:
  - Visualization:
  - Author:

  ---
  9. Micro-Optimization Strategies

  Swift (iOS)

  Optimization 1 — Cache-First Load for Wallet and FAQ

  - Problem: WalletView and HelpCenterView required a full Firebase round-trip (DNS resolution + TLS handshake + Firestore query + JSON deserialization) on every open. On campus Wi-Fi this averaged ~450 ms for
   the wallet and ~380 ms for the FAQ, causing a visible loading spinner on every navigation to these screens. On congested network conditions the wait could exceed 1 second, degrading the perceived
  reliability of the Profile section.
  - Profiling Tool: Custom Date() timestamp measurement built directly into WalletViewModel. cacheLoadTime and networkLoadTime are @Published properties visible in the Connection State card in WalletView
  during development. This allows real-device measurement without Instruments, providing direct before/after comparison during every test run.
  let cacheStart = Date()
  // ... read from NSCache or JSON
  cacheLoadTime = Date().timeIntervalSince(cacheStart) * 1000  // ms

  let networkStart = Date()
  // ... await Firebase
  networkLoadTime = Date().timeIntervalSince(networkStart) * 1000  // ms
  - Before Results:

  | View                    | Load Time | User Experience                          |
  |-------------------------|-----------|------------------------------------------|
  | Wallet (cold, no cache) | ~450 ms   | Visible spinner, blank state before data |
  | FAQ (cold, no cache)    | ~380 ms   | Visible spinner, empty list before data  |

  - Optimization Applied:
    - Layer 1 — WalletCacheService (NSCache, 5 min TTL): NSCache<NSString, NSArray> with countLimit = 20. Cache hit returns decoded transactions in ~1.5 ms with zero network activity. Implemented in
  Services/WalletCacheService.swift.
    - Layer 2 — wallet_snapshot.json (JSON file, survives restarts): WalletLocalStorageService reads the last-persisted WalletSnapshot from disk in ~8 ms. Available even after app termination and relaunch.
    - Stale-While-Revalidate: Both layers serve data immediately; a background Task {} always fires a Firebase refresh concurrently. The UI shows data first and updates silently when fresh data arrives — no
  second spinner.
  - After Results:

  | Metric                      | Before  | After   | Improvement  |
  |-----------------------------|---------|---------|--------------|
  | Wallet load (no cache)      | ~450 ms | —       | baseline     |
  | Wallet load (NSCache hit)   | —       | ~1.5 ms | 99.7% faster |
  | Wallet load (JSON snapshot) | —       | ~8 ms   | 98.2% faster |
  | FAQ load (no cache)         | ~380 ms | —       | baseline     |
  | FAQ load (NSCache hit)      | —       | ~1 ms   | 99.7% faster |

  - Improvement formula: ((networkLoadTime − cacheLoadTime) / networkLoadTime) × 100
  - Files: Services/WalletCacheService.swift, Services/FAQCacheService.swift, Services/WalletLocalStorageService.swift, ViewModels/WalletViewModel.swift, ViewModels/HelpCenterViewModel.swift
  - Screenshots: Load times are visible in the "Connection State" card rendered inside WalletView during development. The card shows cacheLoadTime and networkLoadTime as published properties, providing a live
  profiling display on any physical device.
  - Author: Carlos Santoyo

  ---
  Flutter (Dart)

  Optimization 1 — LRU Cache Eliminates Redundant Firestore Reads

  - Problem: Every zone filter change in the Available Rides screen triggered a new Firestore read, even when the user had already viewed that zone's results seconds earlier within the same session. This
  caused redundant network calls, unnecessary read charges, and ~300–500 ms re-load delays on repeated queries.
  - Profiling Tool: Flutter DevTools Network tab — used to observe the frequency of Firestore reads per user session and confirm that repeated queries for the same zone no longer produced network traffic after
   the LRU cache was introduced.
  - Before Results:
    - Every zone filter change → Firestore read (~300–500 ms)
    - Switching back and forth between 2 zones → 4+ Firestore reads in a single session
  - Optimization Applied: LRUCache<String, List<RideModel>> backed by LinkedHashMap with capacity 50. Cache key = composite query string (zone + filter parameters). On cache hit, results are returned from
  memory with no network call. Cache is populated on every Firestore read so subsequent identical queries are served instantly.
  - After Results:
    - First query for a zone → Firestore read (~300–500 ms) — unavoidable, populates cache
    - All subsequent queries for the same zone within the session → LRU cache hit (~0 ms)
    - Repeated zone switching: zero additional Firestore reads after first load per zone
  - Files: Cache/LRUCache.dart, Repositories/RideRepository.dart
  - Screenshots: Flutter DevTools Network panel — Firestore read count per session drops from N (one per filter interaction) to at most one per unique zone per session.
  - Author: Andres Felipe Garcia

  ---