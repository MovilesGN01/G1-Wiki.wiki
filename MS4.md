# MS4 – Micro Sprint 4

---

# 1. Problem Description

## 1.1 Selected Problem

### Selected Problem: Sustainable Transportation on a University Campus (Uniandes)

Universidad de los Andes has a large community of students, faculty, and staff who commute to and from campus on a daily basis. This creates two connected issues: (1) a high dependency on inefficient transportation options (mainly public transport under peak-hour congestion) and (2) low adoption of sustainable alternatives such as organized carpooling or active mobility.  

Based on our interviews focused on campus transportation, users commonly experience **stress and discomfort during public transportation**, especially due to overcrowding, unpredictable schedules, and tense interactions during peak hours. This directly affects how they arrive to campus: users report negative impacts on mood, energy levels, and readiness for classes or work. In addition, many students already attempt informal carpooling through group chats or community networks, but these methods are unreliable and require significant manual coordination, making it difficult to plan ahead or ensure availability.

Even when users are interested in adopting more sustainable modes (carpooling, biking, scooters), they face strong barriers. The most frequent ones are **lack of safety and trust**, long commuting distances, the risk of moving with valuable belongings, and the absence of a structured, campus-trusted system that reduces uncertainty. As a result, users prioritize predictability over comfort or sustainability, repeatedly choosing familiar but stressful options because they “know it will get them there.”

Overall, the problem is not simply a lack of sustainable options, but a lack of **accessible, reliable, and trusted coordination mechanisms** that allow the campus community to share rides efficiently, reduce single-occupancy trips, and improve the commuting experience.

---

## 1.2 Proposed Solution

### Proposed Solution: University-Verified Carpooling App with Transparent Pricing and Safety Features

To address the identified transportation challenges, we propose a **campus-specific carpooling platform** designed for the Uniandes community. The solution focuses on reducing uncertainty, improving safety, and making shared transportation easier than current informal alternatives, while promoting more sustainable commuting habits.

The application enables students, faculty, and staff to coordinate shared rides **to and from campus** through a structured system where drivers can publish available seats and schedules, and passengers can join based on their location and timing needs. Unlike generic ride-sharing platforms, our solution is built around the realities of university commuting: recurring schedules, predictable routes, and the need for trust inside the community.

Key elements that differentiate our solution include:

- **NFC Identity Verification using the Uniandes ID card:** Users verify membership by scanning their physical university carnet via NFC during registration. This creates a verified network where all participants belong to the university, directly addressing the trust and safety concerns raised in interviews.

- **Zone-Based Pricing for transparency:** Instead of complex dynamic pricing, the city is divided into zones (e.g., Chapinero, Usaquén, Kennedy). Rides are priced based on zone-to-zone travel, giving users predictable and understandable pricing and reducing negotiation friction.

- **Safety Features (with emphasis on women’s safety):** The app includes an emergency “purple button” that, when activated, shares the ride’s live location and driver details with university security and opens a direct contact channel. This responds to strong safety concerns identified in our commuting interviews.

- **Automated Waiting Queue and Matching:** Drivers can publish recurring schedules (e.g., Mon/Wed/Fri 7:30 AM from a zone). Passengers join a waiting queue, and when the driver confirms they are traveling that day, the system automatically matches seats with queued requests. This reduces coordination overhead and makes carpooling reliable without constant messaging.

By combining verification, predictable pricing, safety mechanisms, and automation, the proposed solution aims to:
- reduce the campus community’s dependence on single-occupancy vehicles,
- decrease stress caused by overcrowded public transportation,
- increase adoption of shared and sustainable mobility options,
- and improve daily commuting quality through a low-effort, trusted experience.

---

# 2. Analytics Persona 

## 2.1 Analytics Persona



---

# 3. PAS Diagram (Problems – Alternatives – Solutions)

## PAS 1

**Problem:**  
Users arrive late or do not show up after booking a ride, causing inefficiency and income loss for drivers.

**Alternative:**  
Keep the current booking model but send reminder notifications 10 minutes before departure.

**Solution:**  
- Require ride confirmation 30 minutes before departure for users with repeated delays.  
- Automatically cancel unconfirmed bookings.  
- Track punctuality rate per user.  
- Apply dynamic penalties (temporary booking restriction after ≥1 no-shows).


## PAS 2

**Problem:**  
Users prefer Transmilenio because it is predictable, even if uncomfortable, while carpooling feels uncertain and socially demanding.

**Alternative:**  
Promote carpooling through marketing campaigns highlighting comfort and lower cost.

**Solution:**  
- Show a departure countdown timer with a locked schedule.  
- Display driver punctuality score (e.g., “97% on-time rate”).  
- Show historical arrival accuracy (e.g., “arrives within ±5 min 92% of the time”).  
- Auto-match users without requiring chat negotiation (chat remains optional).


## PAS 3

**Problem:**  
Female students feel unsafe sharing rides with unknown drivers, especially during early morning or late-night trips, which discourages them from using carpooling services.

**Alternative:**  
They avoid carpooling and prefer public transportation or official ride-hailing apps because they perceive them as safer or more controlled environments.

**Solution:**  
- NFC-based university ID verification for both drivers and passengers.  
- In-app “purple emergency button” that alerts university security and shares live ride location.  
- Display verified university affiliation badge on user profiles.  
- Allow users to restrict ride visibility by gender preference if desired.

## PAS 4

**Problem:**  
Students avoid carpooling because coordinating rides requires social interaction (chatting, negotiating times, confirming availability), which feels time-consuming and mentally demanding for short daily trips.

**Alternative:**  
They rely on impersonal transportation systems such as Transmilenio because these options require no coordination, no negotiation, and no interaction with other users.

**Solution:**  
- Implement a fully automated matching system that does not require mandatory chat interaction.  
- Enable one-tap seat reservation based on predefined driver schedules.  
- Send automatic confirmation notifications without requiring negotiation.  
- Include a “low-interaction mode” where communication is minimized unless strictly necessary.

---

# 4. Context Canvas

[Insert Context Canvas image – clear and readable]

## 4.1 Stakeholders
- Stakeholder 1
- Stakeholder 2
- Stakeholder 3

## 4.2 Environment
[Describe institutional/technical context]

## 4.3 Constraints
- Technical
- Legal
- Organizational

## 4.4 Objectives
- Objective 1
- Objective 2
- Objective 3

## 4.5 Key Activities
- Activity 1
- Activity 2

---

# 5. Business Questions

⚠ Required distribution:
- Type 1 → 1 question  
- Type 2 → 4 questions  
- Type 3 → 3 questions  
- Type 4 → 1 question  
- Type 5 → 1 question  

---

# 🔵 TYPE 1 – App Telemetry (1 Question)

## BQ1

**Business Question:**  
What is the average time between ride request creation and successful driver-passenger match?

**Justification (Why Type 1?):**  
This question measures a core operational metric of the system using raw telemetry data (timestamps and matching logs). It evaluates system performance rather than user perception or strategic impact. Therefore, it belongs to Type 1 (App Telemetry).

**Data Sources:**  
- Ride request creation timestamps  
- Driver confirmation timestamps  
- Matching event logs  
- Backend matching service records  

---

# 🟢 TYPE 2 – User Experience Improvement (4 Questions)

## BQ2

**Business Question:**  
At which step of the ride booking flow do users most frequently abandon the process, and what is the average time spent before dropping off?

**Justification (Why Type 2?):**  
This question identifies friction points within the booking flow to improve usability and reduce drop-offs. It directly supports UX optimization.

**Data Sources:**  
- Frontend interaction logs  
- Session timestamps  
- Booking flow event tracking  

---

## BQ3

**Business Question:**  
[Write Type 2 question here]

**Justification (Why Type 2?):**  
[Must focus on improving user experience]

**Data Sources:**  
-  

---

## BQ4

**Business Question:**  
[Write Type 2 question here]

**Justification (Why Type 2?):**  
[Must focus on improving user experience]

**Data Sources:**  
-  

---

## BQ5

**Business Question:**  
[Write Type 2 question here]

**Justification (Why Type 2?):**  
[Must focus on improving user experience]

**Data Sources:**  
-  

---

# 🟡 TYPE 3 – New / Updated Features (3 Questions)

## BQ6

**Business Question:**  
[Write Type 3 question here]

**Justification (Why Type 3?):**  
[Must evaluate effectiveness of a feature]

**Data Sources:**  
-  

---

## BQ7

**Business Question:**  
[Write Type 3 question here]

**Justification (Why Type 3?):**  
[Must evaluate effectiveness of a feature]

**Data Sources:**  
-  

---

## BQ8

**Business Question:**  
[Write Type 3 question here]

**Justification (Why Type 3?):**  
[Must evaluate effectiveness of a feature]

**Data Sources:**  
-  

---

# 🟣 TYPE 4 – Benefits from Data (1 Question)

## BQ9

**Business Question:**  
[Write Type 4 question here]

**Justification (Why Type 4?):**  
[Must measure impact or value generated from data]

**Data Sources:**  
-  

---

# 🔴 TYPE 5 – Strategic / Combined (1 Question)

## BQ10

**Business Question:**  
[Write Type 5 question here]

**Justification (Why Type 5?):**  
[Must combine multiple variables to support strategic decisions]

**Data Sources:**  
-  


---

# 6. Value–Data (VD) Map

[Insert VD Map image]

---

## 6.1 Business Question – Data Mapping Table

| Business Question | Type | Data Source | Metric | Decision Supported |
|------------------|------|------------|--------|--------------------|
| BQ1 | 1 | Telemetry | Metric | Decision |
| BQ2 | 2 | Database | Metric | Decision |
| ... | ... | ... | ... | ... |

---

# 7. Formatting Checklist

- Clear images (no pixelation)
- Consistent formatting
- All 10 BQ appear in VD Map
- Minimum 10 PAS included
- Analytics persona clearly defined
