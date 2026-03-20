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
| BQ9 | What are the top 3 origin zones and their corresponding peak demand time windows (±30 min) with the highest volume of unmatched ride requests per week? | Type 4 | [Member Name] | 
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

> Description of the analytics stack designed to collect, process, and answer the business questions above.

### Pipeline Diagram

![Pipeline](https://github.com/user-attachments/assets/33c62767-eb23-4b44-9cfa-1cb147f3e371)

### Pipeline Description

**Data Sources:**  
Data is generated from user interactions within the mobile applications (iOS and Android), including ride creation, ride requests, and user activity history. Additionally, external data sources such as a weather API provide contextual information that can influence ride availability and recommendations.

**Ingestion & Integration Layer:**  
Data is collected through the backend REST API, which acts as the entry point to the system. This layer receives requests from the mobile applications and external services, validates the data, and transforms it into a standardized format (e.g., JSON) suitable for storage and further processing.

**Storage Layer:**  
All data is stored in Firebase, a NoSQL document database. The system organizes information into collections such as users, rides, and ride_history. This layer ensures persistent storage and enables the accumulation of historical data required for analytics.

**Processing / Computation Layer:**  
This layer is responsible for transforming stored data into meaningful insights. It includes the analytics engine, which performs data aggregation, combines multiple data sources, and pre-calculates results. In this system, it is used to implement business questions by identifying user behavior patterns and matching them with available rides to generate recommendations.

**Presentation Layer:**

The processed insights are delivered to users through the mobile applications (iOS and Android). This includes features such as personalized ride recommendations and contextual information displayed in the user interface, ensuring that analytics results are accessible and actionable.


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
| P1 | MVVM (Model-View-ViewModel) | Architectural | [Flutter Member 1] | Flutter |
| P2 | Repository | Architectural | Andres Felipe Garcia | Flutter |
| P3 | MVC (Model-View-Controller) | Architectural | Edward Camilo Sánchez | iOS |
| P4 | Observer | Behavioral | [iOS Member 2] | iOS / Firestore |
| P5 | Facade | Structural | [iOS Member 3] | Cloud Functions |
---

#### P1 – MVVM (Model-View-ViewModel)
*Owner: [Flutter Member 1] — Flutter*

- **Category:** Creational / Structural / Behavioral / Architectural  
- **Context:** _Where in the app is it used?_  
- **Problem solved:** _What issue does it address?_  
- **Diagram:**  
  ![Pattern Diagram](images/pattern_X.png)  
- **Rationale:** _Why this pattern in this context?_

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

**Problem it solves:**  
**Solution:**  
**Consequences:**  


<!-- Insert Flutter architecture diagram -->
![Flutter Architecture](images/flutter_architecture.png)

**Rationale:** _Why this structure for Flutter?_

---

#### iOS Subgroup (Swift)

_Describe the layer/module structure used in the iOS project (e.g., MVVM, Coordinator pattern, Swift Concurrency)._

<!-- Insert iOS architecture diagram -->
![iOS Architecture](images/ios_architecture.png)

**Rationale:** _Why this structure for iOS?_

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
| ... | ... | Member Name |
| ... | ... | Member Name |
| ... | ... | Member Name |


### Implemented Features 

> Full list of features implemented in Sprint 2. Required to enable the Viva Voce.

> 🚧 Work in Progress

### Flutter Platform (Dart Subgroup – 2 members)

| # | Feature | Category | Description | Implemented by |
|---|---------|----------|-------------|----------------|
| F1 | ... | Sensor | ... | Member Name |
| F2 | ... | Type 2 BQ | ... | Member Name |
| F3 | ... | Context Aware | ... | Member Name |
| F4 | ... | Smart Feature | ... | Member Name |
| F5 | ... | Authentication | ... | Member Name |
| F6 | ... | External Service | ... | Member Name |

### iOS Platform (Swift Subgroup – 3 members)

| # | Feature | Category | Description | Implemented by |
|---|---------|----------|-------------|----------------|
| F1 | ... | Sensor | ... | Member Name |
| F2 | ... | Type 2 BQ | ... | Member Name |
| F3 | ... | Context Aware | ... | Member Name |
| F4 | ... | Smart Feature | ... | Member Name |
| F5 | ... | Authentication | ... | Member Name |
| F6 | ... | External Service | ... | Member Name |