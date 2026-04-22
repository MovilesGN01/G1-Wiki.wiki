# Sprint 3 — Connectivity, Concurrency & Data Strategies

## Team Information

| Platform | Members |
|----------|--------|
| iOS (Swift) | [Name 1], [Name 2] |
| Flutter (Dart) | [Name 3], [Name 4] |

---

## Overview

In this sprint, we implemented advanced architectural strategies required for robust mobile applications:

- Online-first data flow with local fallback  
- Eventual connectivity (offline + sync)  
- Local storage using relational databases  
- Concurrency using async/await and parallel execution  
- Caching strategies for performance optimization  
- Business Questions (BQ) connected to backend  

All features are connected to a single backend (Firestore), as required.

---

## Features Implemented

### 1. Ride Listing (Online-First)

Author: [Name]

Description:
Loads rides prioritizing Firebase, with fallback to local storage.

Swift Implementation:
- Repository implements online-first:
  - Firebase → success → update UI + CoreData  
  - Failure → fallback to CoreData  
- Uses:
  - Task {}
  - MainActor.run

Dart Implementation:
- Uses Future with async/await  
- Firebase fetch with fallback to local DB (Hive/SQLite)

Strategies Covered:
- Eventual Connectivity  
- Local Storage  
- Concurrency  

---

### 2. Offline Ride Creation + Sync

Author: [Name]

Description:
Users can create rides without internet. Rides are stored locally and synchronized later.

Swift Implementation:
- CoreData stores rides with:
  - status = pending / synced / expired
- SyncManager:
  - processes pending rides
  - sends valid ones to Firebase
  - marks expired rides

Dart Implementation:
- Local DB stores pending rides  
- Background sync service pushes data when online  

Strategies Covered:
- Eventual Connectivity (Full)  
- Local Storage  
- Concurrency  

---

### 3. Ride State Reconstruction (Requests + History)

Author: [Name]

Description:
Rebuilds user state by merging rides, requests, and history.

Swift Implementation:
- Uses async let:
  - fetch requests  
  - fetch history  
- Merges data into UI model  

Dart Implementation:
- Uses Future.wait() for parallel calls  
- Combines datasets in ViewModel  

Strategies Covered:
- Concurrency (parallel execution)  
- Eventual Consistency  

---

### 4. Session Persistence

Author: [Name]

Description:
Users remain logged in even without internet.

Swift Implementation:
- UserDefaults stores:
  - isLoggedIn  
  - userId  

Dart Implementation:
- SharedPreferences stores session state  

Strategies Covered:
- Local Storage  
- Security / Protected Views  

---

### 5. Protected Views

Author: [Name]

Description:
App restricts access to authenticated users.

Swift Implementation:
- Root view controlled by isLoggedIn  
- Navigation gated  

Dart Implementation:
- Route guards using auth state  

Strategies Covered:
- Security (5 pts per view)  

---

## Concurrency Strategy

Author: [Name]

Swift:
- Task {} for async context  
- async let for parallel calls  
- MainActor for UI updates  
- CoreData background context  

Dart:
- Future + async/await  
- Future.wait() for parallelism  

Explanation:
We parallelize independent operations (requests + history), reducing total wait time and improving performance.

---

## Local Storage Strategy

Author: [Name]

Swift:
- CoreData (relational DB)  
- UserDefaults (key-value)  

Dart:
- Hive / SQLite  
- SharedPreferences  

Explanation:
Local storage enables offline functionality and persistence across sessions.

---

## Eventual Connectivity Strategy

Author: [Name]

Scenarios:

| Scenario | Behavior |
|--------|--------|
| No internet (read) | Load from local |
| No internet (write) | Save as pending |
| Internet returns | Sync data |
| Expired data | Mark as expired |

Explanation:
Ensures data consistency between client and backend over time.

---

## Caching Strategy

Author: [Name]

Swift:
- NSCache:
  - stores frequently accessed data (e.g., users, metadata)  
  - reduces Firebase calls  

Dart:
- In-memory caching (Map / provider)  
- Optional image caching  

Explanation:
Improves performance by avoiding redundant network requests.

---

## Business Questions (BQ)

Author: [Name]

Example BQ:
What percentage of rides are created offline vs online?

Implementation:
- Data retrieved from Firestore  
- Processed in backend  
- Displayed in app/dashboard  

Requirement Compliance:
- Uses real backend data  
- Connected pipeline  
- Not manual  

---

## Testing & Validation

- Tested on real devices  
- Offline scenarios validated:
  - airplane mode  
  - network loss  
- Sync behavior verified  

---

## Important Notes

- All features implemented before deadline  
- Git flow followed  
- No manual data used  
- All data connected to Firestore  

---

## Conclusion

This sprint implements:

- Robust online-first architecture  
- Full eventual connectivity  
- Scalable concurrency  
- Reliable local persistence  

All features are fully integrated and aligned with evaluation criteria.
