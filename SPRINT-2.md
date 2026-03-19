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

> ⚠️ *If any BQ was modified based on Sprint 1 feedback, a comment is included explaining the change.*

| # | Business Question | Type | Rationale | Implemented by | Platform |
|---|-------------------|------|-----------|----------------|----------|
| BQ1 | ... | Type 1 / Type 2 | ... | Member Name | Flutter / iOS |
| BQ2 | ... | Type 1 / Type 2 | ... | Member Name | Flutter / iOS |
| BQ3 | ... | Type 1 / Type 2 | ... | Member Name | Flutter / iOS |
| BQ4 | ... | Type 1 / Type 2 | ... | Member Name | Flutter / iOS |
| BQ5 | ... | Type 1 / Type 2 | ... | Member Name | Flutter / iOS |

---

## 2. Analytics Pipeline (AP)

> Description of the analytics stack designed to collect, process, and answer the business questions above.

### Pipeline Diagram

<!-- Insert diagram image here -->
![Analytics Pipeline](images/analytics_pipeline.png)

### Pipeline Description

**Data Sources:**  
_Describe what data is collected (e.g., ride events, user interactions, sensor readings)._

**Collection Layer:**  
_How data enters the system (e.g., mobile events, API calls)._

**Processing Layer:**  
_How data is transformed or aggregated (e.g., Firebase Functions, backend service)._

**Storage Layer:**  
_Where data is stored (e.g., Firestore, PostgreSQL, Firebase Realtime DB)._

**Visualization / Query Layer:**  
_How BQs are answered — dashboards, queries, in-app views._

### Rationale

_Justify each architectural decision in the pipeline: why this stack, why these tools, what trade-offs were made._

---

## 3. Architectural Design (AD)

> Complete architecture design including styles, patterns, and tactics. All diagrams include rationale.

### 3.1 Overall Architecture Style

_Describe the overall architectural style chosen (e.g., Client-Server, Layered, Event-Driven). Justify why it fits UniRide._

#### Diagram – Overall Architecture

<!-- Insert diagram image -->
![Overall Architecture](images/architecture_overview.png)

**Rationale:** _Explain what the diagram shows and why this structure was chosen._

---

### 3.2 Design Patterns

> X = 5 patterns must be implemented (one per member). Each pattern is documented below.

| # | Pattern | Context of Use | Implemented by | Platform |
|---|---------|---------------|----------------|----------|
| P1 | ... | ... | Member Name | Flutter / iOS |
| P2 | ... | ... | Member Name | Flutter / iOS |
| P3 | ... | ... | Member Name | Flutter / iOS |
| P4 | ... | ... | Member Name | Flutter / iOS |
| P5 | ... | ... | Member Name | Flutter / iOS |

#### Pattern Detail Template (repeat per pattern)

**Pattern: [Name]**  
- **Category:** Creational / Structural / Behavioral / Architectural  
- **Context:** _Where in the app is it used?_  
- **Problem solved:** _What issue does it address?_  
- **Diagram:**  
  ![Pattern Diagram](images/pattern_X.png)  
- **Rationale:** _Why this pattern in this context?_

---

### 3.3 Architecture Tactics

_Describe the quality-attribute tactics applied (e.g., caching for performance, retry for availability, input validation for security)._

| Tactic | Quality Attribute | Where Applied | Rationale |
|--------|-------------------|---------------|-----------|
| ... | ... | ... | ... |

---

### 3.4 Platform-Specific Architecture

#### Flutter Subgroup (Dart)

_Describe the layer/module structure used in the Flutter project (e.g., feature-first folders, BLoC, Provider, Repository pattern)._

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

> Full list of features implemented in Sprint 2. Required to enable the Viva Voce.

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

### Views Implemented

> X = number of members per subgroup. Each member implements at least one view.

#### Flutter Views (2 views minimum)

| View | Description | Implemented by |
|------|-------------|----------------|
| ... | ... | Member Name |
| ... | ... | Member Name |

#### iOS Views (3 views minimum)

| View | Description | Implemented by |
|------|-------------|----------------|
| ... | ... | Member Name |
| ... | ... | Member Name |
| ... | ... | Member Name |