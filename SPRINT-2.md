# Sprint 2 – App Implementation

## Table of Contents
1. [Business Questions (BQ)](#1-business-questions-bq)
2. [Analytics Pipeline (AP)](#2-analytics-pipeline-ap)
3. [Architectural Design (AD)](#3-architectural-design-ad)
4. [Implemented Features (IF)](#4-implemented-features-if)

---

## 1. Business Questions (BQ)

> The following BQs were originally defined in Sprint 1 and are implemented in this sprint.  
> Each team member implements one BQ. X = 5.  
> ⚠️ *BQs marked with 🔄 were refined based on Sprint 1 feedback. A note explaining the change is included in each entry.*

| # | Business Question | Type | Implemented by |
|---|-------------------|------|----------------|
| BQ1 | What is the average response time (in milliseconds) of the ride-matching service API during peak usage hours (7:00–9:00 AM)? | Type 1 | [Member Name] | 
| BQ2 | Based on a user's last 30 days of ride history (origin zone, departure time, frequency), which available recurring ride matches their habitual commute pattern with ≥80% schedule overlap? | Type 2 | Edward Camilo Sánchez| 
| BQ3 | For a passenger's next scheduled commute, which available rides on their saved route have a driver reputation score ≥4.5 and depart within a ±15 minute window of their preferred time, considering current weather conditions? | Type 2 | Andres Felipe Garcia |
| BQ9 | What are the top 3 origin zones and their corresponding peak demand time windows (±30 min) with the highest volume of unmatched ride requests per week? | Type 4 | Juan Sebastian Ojeda Romero | 
| BQ5 | What is the estimated queue position of a passenger for a given ride, calculated from their reputation score (0–5), punctuality rate (% of on-time arrivals in last 30 days), and ride frequency (trips/month)? | Type 2 | [Member Name] | 

---

### 🔄 BQ1 — Type 1 (App Telemetry)

**Business Question:**  
What is the average response time (in milliseconds) of the ride-matching service API during peak usage hours (7:00–9:00 AM)?

**Example answer:**  
340ms — above our 200ms threshold, which triggers a backend optimization alert for the development team.

**Rationale:**  
This question measures a single, concrete operational metric: API latency during the highest-demand window of the day. The data source is internal (backend request logs). The result is not shown to the user — it is used by the development team to monitor and optimize system performance, which is the defining characteristic of Type 1 (App Telemetry).

> ⚠️ **Modified from Sprint 1:** The original BQ1 asked for both response time *and* failure rate in the same question. Per feedback, a question must focus on a single measurable concern. The failure rate was removed from this BQ — it can be tracked as a separate telemetry metric in the pipeline.

---

### BQ2 — Type 2 (Direct User Experience Improvement)

**Business Question:**  
Based on a user's last 30 days of ride history (origin zone, departure time, frequency), which available recurring ride matches their habitual commute pattern with ≥80% schedule overlap?

**Example answer:**  
"Andrés usually travels Chapinero → Campus Mon–Fri at 7:15 AM. 2 recurring rides match: driver Carlos (7:10 AM, 4.9★) and driver Laura (7:20 AM, 4.7★)."

**Rationale:**  
This question improves the user's daily experience by surfacing personalized ride recommendations directly in the app interface. The answer is derived from internal behavioral data (ride history) and presented to the user as actionable suggestions. It belongs to Type 2 because the output is consumed directly by the user during their daily interaction with the platform.

> ⚠️ **Modified from Sprint 1:** The original BQ2 combined two separate concerns in a single question: identifying commuting patterns *and* generating recommendations. Per the book's guideline of one measurable concern per question, the question was refocused on the recommendation output, using the 30-day history and ≥80% overlap threshold as concrete, measurable criteria.

---

### 🔄 BQ3 — Type 2 (Direct User Experience Improvement)

**Business Question:**  
For a passenger's next scheduled commute, which available rides on their saved route have a driver reputation score ≥4.5 and depart within a ±15 minute window of their preferred time, considering current weather conditions?

**Example answer:**  
"Rain forecasted tomorrow 7–9 AM. 3 rides match your Chapinero → Campus 7:15 AM slot with drivers rated ≥4.5 — reserve now to secure priority placement."

**Rationale:**  
This question delivers a personalized, context-aware recommendation directly to the user through a push notification or in-app dashboard. It combines internal data (saved route, preferred time, driver reputation scores) with an external data source (weather API), which is permitted for Type 2. The output is shown directly to the user to reduce daily planning friction — a core Type 2 objective.

> ⚠️ **Modified from Sprint 1:** The original BQ3 asked simultaneously about schedule, route preferences, weather forecast, and driver reputation as four separate filters. The question was consolidated around a single, measurable output (matching rides) with explicit thresholds (≥4.5 reputation, ±15 min window) to make it answerable by the analytics engine.

---

### 🔄 BQ9 — Type 4 (Benefits from Data)

**Business Question:**  
What are the top 3 origin zones and their corresponding peak demand time windows (±30 min) with the highest volume of unmatched ride requests per week?

**Example answer:**  
Chapinero → Campus: Mon/Wed/Fri 7:00–7:30 AM (avg 47 unmatched requests/week). This data is packageable as route optimization intelligence for TransMilenio's feeder bus network.

**Rationale:**  
This question extracts monetizable insight from internal demand data. The users who generate this data receive no direct benefit — the output is an aggregated, anonymized data product sold to a third party (TransMilenio) to inform public transit planning. This is the defining characteristic of Type 4 (Benefits from Data). The question uses concrete thresholds (top 3 zones, ±30 min windows, weekly volume) to ensure the answer is measurable and not subjective.

> ⚠️ **Modified from Sprint 1:** The original BQ9 ("What is the peak time for service demand, according to the area?") was too vague — "area" and "peak time" had no defined scope or unit. The question was refined with explicit constraints (top 3 zones, ±30 min window, unmatched requests as the metric) to make it answerable by the analytics pipeline.

---

### 🔄 BQ5 — Type 2 (Direct User Experience Improvement)

**Business Question:**  
What is the estimated queue position of a passenger for a given ride, calculated from their reputation score (0–5), punctuality rate (% of on-time arrivals in last 30 days), and ride frequency (trips/month)?

**Example answer:**  
"Daniel: reputation 4.8, punctuality 94%, 12 rides/month → queue position #2 out of 8 passengers."

**Rationale:**  
This question produces a concrete, user-visible output (queue position) derived from measurable internal metrics. The result is shown directly to the passenger in the app, improving perceived fairness and transparency in the ride allocation process. It belongs to Type 2 because the output directly affects the user's daily interaction experience. All three input variables have defined units and scales, making the question fully answerable by the analytics engine.

> ⚠️ **Modified from Sprint 1:** The original BQ5 was phrased as "How can we dynamically reorder the queue...?" — a possibility question, which per the book's guidelines cannot be answered by an analytics engine. The question was reformulated to ask for a specific, measurable output (q

---

## 2. Analytics Pipeline (AP)

> Description of the analytics stack designed to collect, process, and answer the five business questions implemented in this sprint: BQ1, BQ2, BQ3, BQ5, and BQ9.

---

### Pipeline Diagram

<img width="4369" height="500" alt="image" src="https://github.com/user-attachments/assets/eaf1e775-d6d9-4331-b159-0a9fd15b85bd" />

**Rationale:** The pipeline is designed around three key decisions that directly reflect the nature of each BQ.

First, the split between **Batch and Real-time processing** was driven by the type of answer each BQ requires. BQ1, BQ2, and BQ9 aggregate historical data over days or weeks — running these computations on every user request would be wasteful and slow. Instead, Cloud Functions execute them periodically and store pre-calculated results in `analytics_cache`, so the mobile apps read a fast Firestore document instead of triggering an expensive aggregation. BQ3 and BQ5, on the other hand, depend on the user's current context (what rides are available right now, what is the live queue state) — these cannot be pre-calculated and must run on demand.

Second, the **Weather API is consumed exclusively server-side** inside the Cloud Function handling BQ3, never from the mobile client directly. This decision keeps the API key off the device, centralizes the external dependency to a single point in the system, and ensures that if the provider changes, only one Cloud Function needs to be updated — zero impact on Flutter or iOS code. This is consistent with the Facade pattern defined in the AD (P5).

Third, **pre-computed results are stored in `analytics_cache`** to separate batch computation from client reads. BQ1, BQ2, and BQ9 require aggregating large volumes of historical data (all ride history grouped by zone, hour, and user patterns). Running these aggregations on every user request would be slow and expensive — Firestore charges per document read, and scanning the entire `ride_history` collection in real time is not viable at scale. Instead, a Cloud Function runs each batch computation periodically and writes the result as a single document in `analytics_cache`. When the mobile app needs that data, it reads one document instead of triggering a full aggregation — making the response fast and the cost minimal. This is the defining difference between the Batch BQs (BQ1, BQ2, BQ9) and the Real-time BQs (BQ3, BQ5): the former pre-calculate and cache, the latter compute on demand because they depend on the user's live context.

---

### Pipeline Type

UniRide's analytics pipeline combines **Batch** and **Real-time/Stream** processing:

- **Batch** → BQ1, BQ2, BQ9: aggregations over historical ride data that run periodically (e.g., nightly or on-demand). Results are pre-calculated and stored back in Firestore for fast client reads.
- **Real-time** → BQ3, BQ5: user-facing computations triggered on demand (when a user opens the ride matching screen or joins a queue). These require up-to-date data and external API calls, so they cannot be pre-calculated.

This hybrid approach balances computational efficiency (batch for aggregations) with responsiveness (real-time for direct UX features).

---

### Pipeline Description

#### Data Sources

Data enters the pipeline from two categories of sources:

- **Internal — Mobile app events:** ride creation, ride requests, check-ins, cancellations, ratings, and queue interactions generated by users on both Flutter (Android) and iOS platforms.
- **Internal — Firestore collections:** `rides` (availability, schedule, route, seats), `users` (reputation score, punctuality rate, ride frequency, saved routes), `ride_history` (completed trips with timestamps and origin/destination zones).
- **External — Weather API (OpenWeatherMap):** current and forecasted weather conditions for a given route, consumed in real-time for BQ3. This is the only external dependency in the pipeline.

---

#### Ingestion & Integration Layer

Mobile apps write events directly to Firestore via the Firebase SDK (mediated by the Repository layer defined in the AD). Cloud Functions act as the integration point for external data — specifically, the Weather API call is made server-side inside the Cloud Function that handles BQ3, preventing API key exposure on the client and centralizing external dependency management.

Data written to Firestore is validated via Security Rules before persistence, ensuring only authenticated users with valid tokens can write to their respective collections.

---

#### Storage Layer

All data is persisted in **Firestore** organized into the following collections:

| Collection | Contents | Used by |
|-----------|----------|---------|
| `rides` | rideId, driverId, route, departureTime, seatsAvailable, status | BQ3, BQ5 |
| `users` | userId, reputationScore, punctualityRate, ridesPerMonth, savedRoute | BQ2, BQ3, BQ5 |
| `ride_history` | userId, origin, destination, departureTime, timestamp, zone | BQ2, BQ9 |
| `api_logs` | endpoint, responseTimeMs, timestamp, status | BQ1 |
| `analytics_cache` | Pre-calculated BQ1, BQ2, BQ9 results | BQ1, BQ2, BQ9 |

---

#### Processing / Computation Layer

This layer lives in **Firebase Cloud Functions**. Each BQ maps to a specific computation:

| BQ | Processing type | Computation |
|----|----------------|-------------|
| BQ1 | Batch | Reads `api_logs`, calculates average `responseTimeMs` grouped by hour window (7–9 AM). Writes result to `analytics_cache`. |
| BQ2 | Batch | Reads `ride_history` per user (last 30 days), groups by origin zone + departure hour, identifies top recurring pattern with ≥80% overlap against available rides. Writes recommendations to `analytics_cache`. |
| BQ3 | Real-time | Queries `rides` filtered by user's saved route ±15 min window + driver `reputationScore ≥ 4.5`. Calls Weather API for current conditions. Merges and ranks results. Returns `List<RideMatch>` directly to client. |
| BQ5 | Real-time | Reads `users` collection for all passengers in a ride's queue. Calculates queue position score: `(reputationScore × 0.5) + (punctualityRate × 0.3) + (normalizedRideFrequency × 0.2)`. Returns ranked queue to client. |
| BQ9 | Batch | Reads `ride_history`, groups by origin zone + departure time window (±30 min), counts unmatched requests per week. Returns top 3 corridors. Writes to `analytics_cache`. |

---

#### Presentation Layer

Processed insights are delivered to users through the mobile apps in the following ways:

- **In-app UI (BQ3, BQ5):** Real-time results displayed directly in the ride matching screen (ranked ride list with weather indicator) and the queue screen (passenger's current position and score). Implemented via the Repository + MVVM pattern defined in the AD.
- **Push notifications (BQ3):** When a match is found for a user's next scheduled commute and rain is forecasted, Firebase Cloud Messaging (FCM) sends a proactive notification — *"Rain forecasted tomorrow 7–9 AM. 3 rides match your route — reserve now."*
- **Internal dashboard (BQ1, BQ9):** Batch results are readable via Firestore directly by the development team for monitoring and potential sale to third parties (BQ9 → TransMilenio).
- **Cached recommendations (BQ2):** Pre-calculated recurring ride suggestions are displayed on the home screen on next app open, without requiring a live computation.

---

## 3. Architectural Design (AD)

> Complete architecture design including styles, patterns, and tactics. All diagrams include rationale.

---

### 3.1 Architectural Style

UniRide combines two complementary architectural styles: **Client-Server** and **Layered**.

**Client-Server** was chosen because the system has two distinct types of clients (Flutter on Android and Swift on iOS) that must consume shared data and business logic from a single backend (Firebase). This style cleanly separates presentation responsibilities (the mobile apps) from data processing, persistence, and analytics (the backend), allowing both subgroups to develop their frontends independently while connecting to the same data source.

**Layered** style is applied both on the client side and the backend side. Each layer has a single, well-defined responsibility and only communicates with its immediate neighbor — the UI layer never accesses the database directly, and the data layer has no knowledge of the UI. This enforces separation of concerns and makes the system easier to maintain and test: changing the UI does not require modifying the pipeline logic, and updating a Firebase collection schema does not break the presentation layer.

#### Diagram – Overall Architecture

<!-- Insert diagram image -->
<img width="2049" height="500" alt="image" src="https://github.com/user-attachments/assets/e0f182ea-8c6f-40aa-b039-07883577188d" />

**Rationale for this diagram:** The diagram shows the Client-Server separation between the two mobile apps and the Firebase backend. Within the backend, the Service Layer (Cloud Functions + Auth) sits above the Data Layer (Firestore), enforcing the Layered style — no client ever accesses Firestore directly without going through a Cloud Function or the Firebase SDK rules. The Weather API is an external dependency consumed exclusively by the Service Layer, keeping external coupling isolated to one point in the system.

---

### 3.2 Design Patterns

> X = 5 patterns must be implemented (one per member). Each pattern is documented below.

UniRide's codebase applies the following patterns.

| # | Pattern | Category | Owner | Platform |
|---|---------|----------|-------|----------|
| P1 | MVVM (Model-View-ViewModel) | Architectural | Daniel Rudas | Flutter |
| P2 | Repository | Architectural | Andres Felipe Garcia | Flutter |
| P3 | MVC (Model-View-Controller) | Architectural | Edward Camilo Sánchez | iOS |
| P4 | Observer | Behavioral | [iOS Member 2] | iOS / Firestore |
| P5 | Facade | Structural | Juan Sebastian Ojeda Romero | Cloud Functions |
---

#### P1 – MVVM (Model-View-ViewModel)
*Owner: Daniel Rudas — Flutter*

- **Category:** Architectural  
- **Context:** In UniRide’s Flutter app, MVVM is used in the presentation layer to structure screens such as Login, Home, Available Rides, Ride Details, and NFC Access. The View is implemented by Flutter widgets/screens, the ViewModel manages UI state and user actions, and the Model layer contains domain entities plus repositories/services that provide data from Firestore, Firebase Auth, and external APIs.
- **Problem solved:** Without a clear presentation pattern, Flutter screens quickly become overloaded with UI rendering, local state handling, async calls, and business decisions all mixed in the same widget tree.
In UniRide, this would make screens like ride search, ride details, and NFC access hard to maintain, difficult to test, and tightly coupled to Firebase and service calls.
MVVM solves this by separating:

the View, which only renders the interface and forwards user actions, the ViewModel, which contains presentation logic and exposes observable state, the Model, which encapsulates domain objects and data access through repositories.

- **Diagram:**  
  https://drive.google.com/file/d/1Sk2hub2VZHV36gVot5pKrgJZiFYi3K6s/view?usp=sharing

- **Rationale:** MVVM fits UniRide’s Flutter codebase because Flutter widgets are naturally well suited to act as Views, while ChangeNotifier/Provider-style classes can act as ViewModels that expose state and commands to the UI.
In this structure, each screen depends on a dedicated ViewModel instead of directly calling Firebase SDKs or repositories from the widget tree. 

AvailableRidesScreen delegates filtering, loading, and selection logic to a RidesViewModel
RideDetailsScreen consumes state exposed by a RideDetailsViewModel
NfcAccessScreen reacts to credential states managed by an NfcAccessViewModel

Separation of concerns: UI code stays focused on rendering and interaction.
Testability: ViewModels can be unit tested without Flutter widget tests or backend dependencies.
Maintainability: changes in repositories or data sources do not force changes in the View.
Scalability: new screens and features can follow the same structure consistently across the Flutter app.

---

#### P2 – Repository
*Owner: Felipe — Flutter*
- **Category:** Structural
- **Platform:** Flutter

**Problem it solves:**  
In UniRide, the Flutter app needs to access multiple heterogeneous data sources: Firestore collections (rides, users, reputation scores), Firebase Auth (user identity), and external REST APIs (weather, future integrations). Without a defined access layer, ViewModels would be directly coupled to Firebase SDK calls and HTTP requests scattered across the codebase — making the code fragile, difficult to test, and hard to maintain as data sources evolve.

**Solution:**  
The Repository pattern introduces a dedicated class for each data domain (e.g., `RideRepository`, `UserRepository`) that acts as the single access point for all operations related to that domain. ViewModels request data from the Repository using clean, domain-language methods — the Repository internally decides how, where, and from which source to fetch or persist that data. The Repository also handles caching, error mapping, and data transformation before returning typed model objects to the ViewModel.
```dart
// ViewModel calls domain-language methods — no SDK knowledge required
class RideMatchViewModel extends ChangeNotifier {
  final RideRepository _rideRepository;

  Future<void> loadMatches(String userId) async {
    _matches = await _rideRepository.getMatchingRides(userId);
    notifyListeners();
  }
}

// Repository owns all data access logic
class RideRepository {
  final FirebaseFirestore _firestore;
  final HttpClient _httpClient;

  Future<List<RideMatch>> getMatchingRides(String userId) async {
    final rides = await _firestore.collection('rides').get();
    // transform, filter, combine — ViewModel never sees this
    return rides.map((doc) => RideMatch.fromDoc(doc)).toList();
  }
}
```

**Consequences:**  
ViewModels remain clean and focused exclusively on presentation logic. Swapping or adding a data source (e.g., replacing Firestore with a REST backend) requires changes only inside the Repository, with zero impact on the UI layer. Each Repository class is independently testable by mocking its data sources. The pattern also enforces a single source of truth per domain, preventing inconsistent data access patterns across the codebase.

- **Diagram:**  
<img width="2984" height="500" alt="image" src="https://github.com/user-attachments/assets/45ef04d9-0690-4bd7-bc23-2a2e558f95d5" />

- **Rationale:** Each ViewModel only interacts with its corresponding Repository using domain-language methods — `getMatchingRides()`, `getProfile()`. The Repository layer is the only place in the codebase that knows about Firestore collection names, Weather API endpoints, or Firebase Auth tokens. If Firestore's `rides` collection schema changes, or the Weather API provider is swapped, only the `RideRepository` needs to be updated — zero changes in the ViewModel or View layers.

---
#### P3 – MVC (Model-View-Controller)
*Owner: Edward Camilo Sánchez — iOS*
- **Category:** Architectural
- **Platform:** iOS (Swift)

**Problem it solves:**  
In UniRide’s iOS application, multiple views (e.g., HomeView, RideMatchView) must display dynamic data such as available rides and personalized recommendations while also handling user interactions and backend communication. Without a clear separation of responsibilities, UIViewControllers could directly manage networking, data parsing, and business logic, leading to tightly coupled code, poor maintainability, and difficult testing.

**Solution:**  
The MVC pattern separates the application into three components:

- **Model:** Represents the domain data (e.g., Ride, User, RideMatch). These structures encapsulate application data.

- **View:** Responsible only for rendering the UI and displaying data (e.g., UIKit Views, Storyboards, SwiftUI Views).

- **Controller (UIViewController):** Acts as the intermediary between Model and View. It handles user input, triggers backend calls, updates models, and refreshes the UI.

In this implementation, backend communication is delegated to a service layer (e.g., RideService), which encapsulates API calls and avoids overloading the controller.

```
// Model
struct Ride {
    let id: String
    let origin: String
    let destination: String
    let departureTime: String
}

// Service (backend calls)
class RideService {
    static let shared = RideService()

    func getMatchingRides(completion: @escaping ([Ride]) -> Void) {
        let url = URL(string: "https://api.uniride.com/recommendations")!

        URLSession.shared.dataTask(with: url) { data, _, _ in
            // Parse JSON → models
            let rides: [Ride] = []
            completion(rides)
        }.resume()
    }
}

// Controller
class RideMatchViewController: UIViewController {

    var rides: [Ride] = []

    override func viewDidLoad() {
        super.viewDidLoad()
        fetchRides()
    }

    func fetchRides() {
        RideService.shared.getMatchingRides { [weak self] result in
            self?.rides = result
            DispatchQueue.main.async {
                self?.updateUI()
            }
        }
    }

    func updateUI() {
        // Update UI components
    }
}

```


**Consequences:**  
MVC enforces a clear separation between UI, data, and control logic, improving maintainability and readability. Views remain simple and focused on presentation, while controllers manage interaction and data flow. However, controllers may become large (“Massive View Controllers”) if too much logic is placed inside them. This is mitigated by delegating responsibilities to service classes.

- **Diagram:**  
  
![Pipeline](https://github.com/user-attachments/assets/28c1f77e-fccc-41fa-8fbd-1f4bbace7c88)

- **Rationale:**  
MVC is the standard architectural pattern in iOS development and aligns naturally with UIKit’s structure. It enables a clear separation of concerns while keeping implementation simple. In UniRide, MVC allows us to organize UI logic and backend communication effectively, especially for features such as ride recommendations (BQ2).

---

#### P5 - Facade
*Owner: Juan Sebastian Ojeda Romero — Swift*

- **Category:** 

Structural

- **Context:** 

The Facade pattern is implemented in the backend (Firebase Cloud Functions) to encapsulate all interactions with external services, specifically the Weather API used in BQ3

- **Problem solved:** 

This pattern let the external API calls avoid being scattered across multiple Cloud functions or being exposed directly to the mobile client. 

- **Solution**

A dedicated WeatherFacade class centralizes all interactions with the Weather API. Cloud Functions call the facade instead of directly calling the external service.

```

class WeatherFacade {
  async getForecast(zone) {
    const response = await fetch(`api.weather.com/forecast?zone=${zone}`);
    const data = await response.json();
    return this.transform(data);
  }

  transform(data) {
    return {
      rainProbability: data.rain,
      temperature: data.temp
    };
  }
}

```

- **Rationale:**

The Facade isolates external dependencies in a single point of the system. If the Weather API changes, only the WeatherFacade needs to be updated, with zero impact on Cloud Functions or mobile clients. In addition, it enforces the architectural decision that external services are never consumed directly from the client.

---

### 3.3 Architectural Tactics

Tactics are design decisions that directly influence the achievement of specific quality attributes. Each tactic below is linked to a Quality Scenario defined in Sprint 1.

---

#### T1 – Authenticate Actors
- **Quality Attribute:** Security
- **Linked QS:** QS4 (NFC university ID verification during onboarding)
- **Tactic:** All users must authenticate via Firebase Auth before accessing any ride data. Firebase Security Rules on Firestore enforce that unauthenticated requests are rejected at the database level — not just at the app level. This means even if someone bypasses the app UI, they cannot read or write Firestore data without a valid Firebase token.
- **Implementation:** Firebase Auth (email/password + university email domain validation). Firestore Security Rules deny all reads/writes without `request.auth != null`.

---

#### T2 – Limit Access / Detect Anomalies
- **Quality Attribute:** Integrity & Fraud Resistance
- **Linked QS:** QS7 (GPS spoofing during pickup and ride tracking)
- **Tactic:** The app performs sensor fusion validation before accepting a check-in: it cross-checks GPS coordinates against network location and accelerometer data. If the discrepancy exceeds a defined threshold (e.g., GPS reports movement but accelerometer reports stationary), the check-in is flagged and requires manual driver confirmation instead of auto-approving.
- **Implementation:** Flutter `geolocator` package for GPS + `sensors_plus` for accelerometer. Mismatch detection logic lives in the `LocationRepository`, keeping it isolated from the UI.

---

#### T3 – Manage Sampling Rate / Reduce Overhead
- **Quality Attribute:** Performance & Battery Efficiency
- **Linked QS:** QS8 (battery-efficient tracking during active ride)
- **Tactic:** Adaptive GPS polling — the app dynamically adjusts location update frequency based on movement state. High frequency (≤5s) when the vehicle is moving, low frequency (≤15s) when stationary or in battery saver mode. Non-safety-critical features (analytics events, reputation updates) are batched and sent at intervals rather than on every state change.
- **Implementation:** `geolocator` `LocationSettings` with dynamic `distanceFilter`. Firestore writes for analytics are batched using `WriteBatch`. The panic button bypasses this and uses a priority channel regardless of battery mode.

---

#### T4 – Cache / Local Store
- **Quality Attribute:** Availability & Eventual Connectivity
- **Linked QS:** QS5 (GPS instability mid-ride / intermittent connectivity)
- **Tactic:** Firestore offline persistence is enabled on both Flutter and iOS clients. Ride data, user preferences, and queue state are cached locally. When connectivity is lost mid-ride, the app continues to display the last known state and queues any pending writes (e.g., ride status updates) for sync when connectivity is restored.
- **Implementation:** `FirebaseFirestore.instance.settings = Settings(persistenceEnabled: true)` on app initialization. Critical UI states (active ride screen) read from local cache first via `source: Source.cache` fallback.

---

#### Tactics Summary

| Tactic | Quality Attribute | Linked QS | Where implemented |
|--------|------------------|-----------|-------------------|
| T1 – Authenticate Actors | Security | QS4 | Firebase Auth + Firestore Rules |
| T2 – Detect Anomalies | Integrity / Fraud Resistance | QS7 | LocationRepository (Flutter + iOS) |
| T3 – Manage Sampling Rate | Performance / Battery | QS8 | geolocator + WriteBatch |
| T4 – Cache / Local Store | Availability | QS5 | Firestore offline persistence |

---

### 3.4 Platform-Specific Architecture

#### P1 – MVVM (Model-View-ViewModel)
*Flutter Subgroup*
- **Category:** Architectural Pattern
- **Platform:** Flutter

**Problem it solves:** In UniRide’s Flutter app, multiple screens must handle user input, navigation, asynchronous operations, and dynamic data coming from repositories or external services. Without a clear presentation architecture, widgets become overloaded with UI rendering, state handling, and business decisions at the same time. This leads to tightly coupled screens, duplicated logic, low testability, and code that is hard to scale as new features are added.
**Solution:** The Flutter subgroup adopts MVVM (Model-View-ViewModel) to separate responsibilities into three layers:

View: Flutter widgets and screens such as LoginScreen, HomeScreen, AvailableRidesScreen, RideDetailsScreen, and NfcAccessScreen. The View is responsible only for rendering the interface and forwarding user interactions.
ViewModel: Classes that manage presentation state and UI logic, exposing observable properties and commands to the View. In Flutter, these can be implemented with ChangeNotifier and consumed through Provider.
Model: Domain entities, repositories, and services that encapsulate business logic and data access, including integrations with Firebase, Firestore, device services, or external APIs.

Under this structure, Views do not directly access Firebase SDKs or raw services. Instead, they delegate actions to their corresponding ViewModel, which coordinates with the Model layer and then notifies the View when the UI state changes. 
**Consequences:** 
Improved separation of concerns: UI code remains focused on rendering and interaction, while presentation logic is moved out of widgets.
Better maintainability: changes in business rules or data sources affect the ViewModel or Model layers without forcing large changes in the UI.
Higher testability: ViewModels can be unit tested independently from Flutter widgets and backend dependencies.
Scalability: new features such as ride details, NFC access, or future booking flows can follow the same structure consistently.
Cleaner state management: screen state is centralized in ViewModels instead of being scattered across widget trees.
Slightly higher initial complexity: the architecture introduces more files and explicit layers, but this tradeoff improves clarity as the project grows.


<!-- Insert Flutter architecture diagram -->
https://drive.google.com/file/d/1Sk2hub2VZHV36gVot5pKrgJZiFYi3K6s/view?usp=sharing

**Rationale:** This structure fits Flutter well because Flutter already encourages building the UI as a tree of reusable widgets, which naturally aligns with the View layer. At the same time, ChangeNotifier and Provider offer a lightweight and practical way to implement ViewModels that expose observable state to those widgets.

For UniRide, MVVM is a good choice because the app contains multiple interactive screens with evolving state, such as ride search, ride details, and NFC-based access. These screens need to react to user actions while remaining decoupled from repositories and backend integrations. MVVM allows the Flutter subgroup to keep widgets simple, centralize presentation logic in dedicated classes, and make the app easier to test, extend, and maintain as more features are integrated.

---

#### iOS Subgroup (Swift)

UniRide’s iOS application follows a layered architecture based on MVC (Model–View–Controller), complemented by a Service Layer and reactive updates using the Observer pattern.
The following are the layers of the architecture:

- View Layer (UI)

Implemented using SwiftUI / UIKit Views. Is responsible only for rendering UI and capturing user interactions 

- Controller Layer (UIViewControllers):

Acts as the intermediary between View and Model, handles user input, lifecycle events, and UI updates, and delegates data-fetching and processing to the Service Layer

- Model Layer (Domain Entities):

Plain Swift structures representing core data like Ride, User or RideMatch.

- Service Layer (Networking & Data Access)

Encapsulates all communication with backend systems such as Firebase Firestore, Firebase Auth and Cloud Functions. It will be responsible for the API calls, JSON parsing, and data transformation into model objects

- Observer Layer (Realtime Updates)

Enables real-time UI updates when Ride availability changes, queue positions update and keeps controllers lightweight by reacting to data changes automatically.

- External Integration Layer

Includes the Weather API and firebase backend services


**Rationale:** 

This structure is chosen because MVC aligns naturally with iOS development practices, especially when working with UIKit and SwiftUI, where Views and Controllers are already well-defined.

Separating responsibilities into View, Controller, Model, and Service layers ensures that UI code remains clean and focused only on presentation, Controllers do not become overloaded, and networking and backend dependencies are centralized, thus making the system easier to maintain and evolve.

The addition of the Service Layer prevents the “Massive View Controller” problem, which is a common issue in traditional MVC implementations. Meanwhile, the Observer pattern (Firestore listeners) enables reactive, real-time updates without requiring constant polling, which is critical for features like ride matching and queue tracking.

---

## 4. Implemented Features (IF)

### Views Implemented

> X = number of members per subgroup. Each member implements at least 2 views.

#### Flutter Views (2 views minimum) 

| View | Description | Implemented by |
| :--- | :--- | :--- |
| Login View | Entry point of the app where users log in using their institutional Uniandes email. | Andres Felipe Garcia |
| Home View | Main dashboard where users can plan their commute and explore transportation options. | Andres Felipe Garcia |
| Available Rides View | Shows the list of available rides matching the user's route and filters. | Andres Felipe Garcia |

#### iOS Views (3 views minimum)

| View | Description | Implemented by |
|------|-------------|----------------|
| ChatView| Provides a chatbot interface that allows users to interact with an assistant to plan their commute. It includes a message input field, assistant responses, and a modal presentation triggered from the floating chatbot button. | Edward Sánchez|
| HomeView | Main entry point of the application where users can plan their commute, view recommended transportation options, and access contextual information such as weather and demand forecasts. It integrates multiple reusable UI components and a floating chatbot assistant. | Edward Sánchez|
| TabView| Defines the main navigation structure of the application using a tab-based layout. It connects the primary views (Home, Rides, Community, Profile) and integrates a global floating chatbot button accessible across all sections. | Edward Sánchez|
| LoginView | Is the first view that users find when downloading the application. It allows them to log into the app using their Uniandes Microsoft e-mail. | Juan Sebastian Ojeda Romero |
| RidesView | Provides the passenger users a list of possible rides near them. It functions as the center of recommendation of possible rides that match the user's preferences, so they can select which one adapts the best to them. | Juan Sebastian Ojeda Romero |
| ... | ... | Member Name |


### Implemented Features 

> Full list of features implemented in Sprint 2. Required to enable the Viva Voce.

> 🚧 Work in Progress

### Flutter Platform (Dart Subgroup – 2 members)

| # | Feature | Category | Description | Implemented by |
|---|---------|----------|-------------|----------------|
| F1 | NFC Access | Sensor | A prototype NFC-based access feature that simulates scanning a digital credential and transitions through states such as ready, scanning, and authorized. | Daniel Rudas |
| F2 | Ride Details | Type 2 BQ | A ride details screen that directly improves the user experience by giving users clear, organized, and actionable information about a selected trip, including driver, route, time, price, and seat availability. | Daniel Rudas |
| F3 | Ride Details | Context Aware | The screen adapts dynamically to the ride selected by the user, displaying contextual trip information such as driver data, badges, ETA, pricing, and remaining seats. | Daniel Rudas |
| F4 | NFC Access | Smart Feature | A smart in-app credential experience that visually validates user access and provides an interactive flow that mimics real-world campus entry or verification. | Daniel Rudas |
| F5 | NFC Access | Authentication | A digital authentication prototype that represents user identity verification inside the UniRide ecosystem through an NFC-style access flow. | Daniel Rudas |
| F6 | Ride Details | External Service | The feature is designed to be extendable to external services such as ride booking, real-time trip updates, or in-app messaging, even though the current version uses mock data. | Daniel Rudas |

### iOS Platform (Swift Subgroup – 3 members)

### iOS Platform (Swift Subgroup – 3 members)

| # | Feature | Category | Description | Implemented by |
|---|---------|----------|-------------|----------------|
| F1 | Personalized Ride Recommendations | Type 2 BQ | The system analyzes user ride history (rideHistory) to identify commuting patterns and recommends rides that match the user’s habitual zone and departure time. | Camilo Sánchez |
| F2 | Weather-Based Context Awareness | Context Aware | The app adapts its behavior based on real-time weather conditions, displaying contextual messages (e.g., rain → recommend booking early) to guide user decisions. | Camilo Sánchez |
| F3 | User Authentication | Authentication | Firebase Authentication is used for secure login and registration, managing user sessions and roles within the app. | Camilo Sánchez |
| F4 | AI Chatbot Assistant (Gemini) | Smart feature| The app integrates an external AI service (Gemini) to provide intelligent responses using system analytics such as weather, demand, and user behavior. | Camilo Sánchez |
| F5 | Firestore DB | External service | Utilizes Cloud Firestore as the primary document-oriented database for scalable data storage. | Camilo Sanchez|


## 5. Ethics video

In this video, we analyze the ethical implications and social impact of our project.

* **Video Link:** [Watch the Ethics Reflection Video](https://www.canva.com/design/DAHEfxzN_oM/kAas4gspA7c3FmtmKyn2nA/edit?utm_content=DAHEfxzN_oM&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)