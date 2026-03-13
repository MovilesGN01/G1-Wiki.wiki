# Sprint 1

---

## 1. Problem Description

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
## 1.3 Revenue Model

### Revenue Model: Commission for a Service

The platform adopts a **Commission for a Service** revenue model.

For every completed ride, the app charges a small percentage-based commission on the total ride price. This commission is automatically included in the final amount paid by the passenger and transparently displayed before confirming the ride.

This fee covers:

- Platform development and maintenance
- Payment processing infrastructure
- Safety system integration (emergency features and identity verification)
- Customer support and moderation
- Server and operational costs

Because commuting is a recurring activity (daily or weekly), the platform benefits from repeated transactions, generating sustainable revenue without requiring high margins per ride.

This model is appropriate because:

- It scales with usage.
- It aligns the platform’s revenue with successful matches.
- It avoids subscription barriers for students.
- It maintains accessibility while ensuring financial sustainability.

---
## 1.4 Value Proposition

### Value Proposition

The proposed solution creates value for three key stakeholders:

### For Students and Staff

- A trusted and university-verified commuting network.
- Reduced stress compared to overcrowded public transportation.
- Predictable, transparent pricing.
- Improved safety through identity verification and emergency tools.
- Easier coordination than informal chat-based carpooling.

**Core Value:**  
A safe, reliable, and structured way to commute within the university community.

---

### For Drivers

- Cost-sharing for fuel and vehicle expenses.
- Verified passengers from the Uniandes community.
- Automated recurring ride coordination.
- Reduced coordination friction.

**Core Value:**  
Safely monetize unused vehicle capacity within a trusted network.

---

### For the University

- Reduced congestion around campus.
- Promotion of sustainable mobility practices.
- Improved student wellbeing and punctuality.
- Potential access to anonymized commuting insights.

**Core Value:**  
A structured mobility solution aligned with sustainability and community wellbeing objectives.

---

## 2. PAS Diagram (Problems – Alternatives – Solutions)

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


## PAS 5

**Problem:**
Students cannot plan transportation in advance because they don't know if weather conditions tomorrow will make their usual option (walking, biking, TransMilenio) impractical, and checking informal carpooling groups the night before rarely shows available rides, forcing last-minute scrambling when rain starts.

**Alternative:**
They check weather forecasts manually each evening and hope to find rides in WhatsApp groups, but drivers rarely post availability more than a few hours in advance. When rain arrives unexpectedly, they either pay surge pricing on Uber/DiDi or endure overcrowded public transportation while trying to protect their laptops and belongings.

**Solution:**

- Integrate real-time weather API (OpenWeatherMap) to forecast Bogotá conditions 24-48 hours ahead.
- Send proactive evening notifications: "Rain forecasted tomorrow 12-3 PM. Ride demand will increase 40%. 3 drivers already scheduled on your route. Reserve now?"
- Display weather-adjusted wait time predictions in the app.
- Encourage drivers to post availability earlier during forecasted bad weather with incentive messaging: "Rain tomorrow morning—high demand expected. Post your schedule now for premium requests."
- Allow users to pre-book rides the night before with automatic matching when weather triggers high demand.


## PAS 6

**Problem:**
Drivers and passengers face awkward, unsafe, and unreliable payment exchanges because informal carpooling relies on cash or manual bank transfers after rides, leading to delayed payments, non-payment incidents, and uncomfortable money conversations that create social friction and trust issues.

**Alternative:**
Passengers manually transfer money via Nequi, Daviplata, or cash immediately after arrival or promise to "send it later," which drivers must then track and follow up on. Some drivers avoid offering rides altogether because chasing payments is too much hassle. Passengers feel uncomfortable carrying exact cash or worry about making transfers while rushed to get to class.

**Solution:**

- Integrate digital payment platforms (Nequi, Daviplata, PSE) directly into the app.
- Implement automatic payment hold when user confirms ride (funds reserved but not charged yet).
- Process payment automatically when ride completes via geofencing detection at campus arrival.
- Send balance reminder notifications: "Your ride tomorrow costs $12,000. Current balance: $8,000. Tap to recharge $4,000."
- Provide instant payment confirmation to both driver and passenger with digital receipts.
- Enable one-tap wallet recharge with recommended amounts based on weekly ride patterns: "You take ~8 rides/week. Recommended recharge: $100,000 for next week."
- Display transaction history and monthly spending summaries for budget tracking.

## PAS 7

**Problem:**
Drivers experience inefficient seat allocation because last-minute cancellations leave empty seats that could have been filled by other interested passengers, reducing ride optimization and potential cost-sharing benefits.

**Alternative:**
Drivers informally overbook through WhatsApp groups or accept backup passengers “just in case,” which often creates confusion, duplicated reservations, and frustration when more passengers show up than available seats.

**Solution:**

- Implement a smart standby list that automatically fills canceled seats based on queue priority and compatibility score.
- Send instant notifications to standby passengers: "A seat just became available for your 7:00 AM ride. Confirm within 3 minutes."
- Allow drivers to enable controlled overbooking with automatic reassignment logic managed by the system.
- Track historical cancellation timing patterns to predict high-risk rides and proactively recommend standby activation.
- Display a “seat stability indicator” (e.g., "Low cancellation risk" or "High volatility ride") to improve transparency.

## PAS 8

**Problem:**
Students do not perceive long-term value in consistently using the carpooling platform, leading to irregular usage patterns and difficulty building stable ride communities.

**Alternative:**
Users treat carpooling as a last-minute backup option instead of a habitual transportation solution, switching between TransMilenio, Uber, DiDi, or informal groups depending on convenience.

**Solution:**

- Introduce a tier-based loyalty system linked to reputation score (e.g., Bronze, Silver, Gold Rider levels).
- Unlock progressive benefits such as priority matching, early booking access, or reduced service fees.
- Display a monthly reliability summary: "You completed 18 rides this month with 100% punctuality."
- Provide milestone achievements (e.g., 50 successful rides badge, 100 rides recognition).
- Enable recurring ride subscriptions with automatic weekly booking for stable users.

## PAS 9
**Problem:**
Students do not trust new or unknown drivers because they lack social reference points, which reduces adoption of the carpooling platform, especially during the early stages of deployment.

**Alternative:**
Students rely only on close friends or known classmates for rides and ignore new driver offers, which limits the growth of the community of the application.

**Solution:**
- Display mutual connections like shared classes, same major, same faculty, mutual friends, etc.
- Show number of completed rides and cumulative rating (e.g., “32 completed rides – 4.9★”).
- Highlight “New but Verified” badge for recently joined users with completed ID validation.
- Include short user bio section.

## PAS 10
**Problem:**
There is an imbalance between ride supply and demand at specific time windows (e.g., 6:30–8:00 AM and 6:00–8:00 PM). This causes ride scarcity during peak hours and idle capacity during off-peak hours.

**Alternative:**
Students compete for limited rides during peak hours and default to alternative transportation (like Ube or TransMilenio), while drivers struggle to fill seats during low-demand periods.

**Solution:**
- Implement dynamic incentive nudging for drivers during predicted high-demand windows.
- Offer time-based bonus points or reduced service fees for off-peak rides.
- Display demand forecast indicators (e.g., “High demand expected tomorrow 7 AM”).
- Suggest optimal posting times for drivers based on historical demand patterns.
- Use demand prediction models to proactively notify potential drivers.

---

## 3. Context Canvas

PDF : [Context Canvas](https://uniandes-my.sharepoint.com/:b:/g/personal/af_garciag1_uniandes_edu_co/IQAwCu2ZW2s3QIXI_VFJCz2BAXvOsB_DHKDyAjZkTsEZzxQ?e=qneVVE)

---

## 4. YX Personas

> Personas are derived from the empathy maps, following the **C2 workshop template**.

### 4.1 Persona 1 – Student Passenger

This persona represents a Uniandes undergraduate student who relies mainly on public transportation to commute to campus. She values predictability and simplicity in her daily routine, as frequent delays, overcrowding, and route disruptions directly affect her academic schedule and stress levels. Although she is open to alternative transportation options, she tends to avoid solutions that require excessive coordination or uncertainty, preferring reliable and low-effort ways to move within the university context.

> [Persona 1](https://drive.google.com/file/d/1YTnrqfEaitaC7qmrAyI4AXhviKyojS1u/view?usp=sharing)

---

### 4.2 Persona 2 – Student Driver

This persona represents a Uniandes undergraduate student who commutes daily to campus using his own car. He is motivated to reduce commuting costs and avoid driving alone, but is cautious about offering carpooling due to the lack of structured coordination and fear of losing control over his schedule. Reliability and clear expectations are essential for him, as any delay can impact his academic responsibilities. A trusted, university-based environment would make carpooling a more viable and attractive option for this profile.

> [Persona 2](https://uniandes-my.sharepoint.com/:b:/g/personal/af_garciag1_uniandes_edu_co/IQDbW6JkuSVnRrciEvG_2HrUASxyYbcHrHGk7DUFaAmgkoA?e=Pgvf1U)


---

### 4.3 Persona 3 (Analytic) Sustainability Coordinator

Carlos López is the University Mobility & Sustainability Coordinator at Uniandes, with over 12 years of experience in institutional planning and a Master’s degree in Environmental Engineering. He is responsible for measuring, analyzing, and improving the efficiency of campus mobility systems while aligning transportation strategies with the university’s sustainability goals. Carlos relies on structured mobility data and quantitative indicators to support evidence-based decisions, optimize transportation resources, and demonstrate measurable impact. However, he faces challenges due to the lack of centralized mobility data and limited behavioral insights about student transportation choices, which makes long-term planning and policy adjustments more complex.

> [Persona 3](https://drive.google.com/file/d/1g1GcxUORR5ZyJgHpXa1hP0fsGJHUulEs/view?usp=sharing)
---

## 5. XY Empathy Maps

> Each empathy map corresponds to a **different prospective user** and follows the **official course template**.

### 5.1 Empathy Map 1 – Daniel Alfonso Rudas Bohorquez

- **User: Naomy Moreno**

**Situation description**

This empathy map describes Naomi’s **daily commuting routine** to and from University under normal conditions. It focuses on her usual experience using Transmilenio, including overcrowding, discomfort, and the strategies she has developed over time to adapt to an unreliable transportation system. The map captures how she navigates her routine commute despite these challenges.


> **Empathy Map:** [Empathy Map 1](https://www.canva.com/design/DAHAa02bkCM/xeWmX4--4ih1UaxPa-IjHg/edit)

---

### 5.2 Empathy Map 2 – Edward Camilo Sánchez Novoa

- **User: Naomy Moreno**

**Situation description**

This empathy map represents a **different situation**, where Naomi reflects on whether her current commuting strategy is sustainable after repeatedly experiencing transportation uncertainty. Instead of focusing on a specific trip, this map explores her thoughts, emotions, and behaviors when considering whether to change her commuting habits or continue adapting to an unreliable system.


> **Empathy Map:** [Empathy Map 2](https://www.canva.com/design/DAHAlJ_iiVU/h8oXYVelZrWJEVBsBnas5A/edit?utm_content=DAHAlJ_iiVU&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)


---

### 5.3 Empathy Map 3 – Carlos Daniel Santoyo Sanchez

- **User: Daniel Cardozo**

**Situation description**

This empathy map represents the situation of a university student at Universidad de los Andes who reflects on his daily commuting experience after repeatedly facing overcrowded public transportation, safety concerns, and uncertainty in ride availability. Rather than focusing on a single trip, the map captures his thoughts, emotions, and behaviors as he evaluates whether to continue relying on informal carpooling and public transportation or switch to a more structured and secure carpooling solution within the university community.

The situation highlights how recurring stress, lack of predictability, and safety considerations influence his motivation to seek a more comfortable and reliable transportation alternative, even if sustainability is a secondary concern compared to practicality and security.

> **Empathy Map:** [Empathy Map 3](https://www.canva.com/design/DAHAkkSjoDQ/qE0pbaLSKqNLHLDAr29CPw/edit?utm_content=DAHAkkSjoDQ&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

### 5.4 Empathy Map 4 – Andres Felipe Garcia

- **User: Daniel Cardozo**

**Situation description**

This empathy map represents the planning moment that occurs the evening before Daniel Cardozo's afternoon commute to Universidad de los Andes. It is Monday evening at 9 PM, and he needs to attend classes Tuesday afternoon starting at 2 PM. He opens the informal carpooling WhatsApp group to check if anyone is offering rides for Tuesday afternoon from his neighborhood to campus. After scrolling through recent messages, he realizes there are no available seats for the time window he needs (around 12:30 PM - 1:30 PM departure). He now faces the decision of what to do: should he keep checking the group periodically hoping someone posts availability, or should he accept that he'll need to use public transportation and start planning that route instead?
Unlike empathy map 3 which captures post-experience reflection about whether to change his overall transportation approach, this map captures Daniel Cardozo's pre-commute planning anxiety and decision-making process—the mental and emotional load that happens every single evening as he tries to coordinate the next day's transportation. This situation highlights how the lack of structured, predictable carpooling creates ongoing cognitive stress and forces daily logistical problem-solving, even during personal time that should be used for rest or study.

> **Empathy Map:** [Empathy Map 4](https://www.canva.com/design/DAHAmNjzHUM/fH2XEkhI783OX0B1pXXABA/edit?utm_content=DAHAmNjzHUM&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

### 5.5 Empathy Map 5 – Juan Sebastian Ojeda Romero 

- **User: Darwin Torres**

**Situation description**

This empathy map represents a typical day in the life of Darwin, a student who mainly uses carpooling services via WhatsApp groups to commute to campus, but also uses public transport only when is really necessary (because he does not like it). This map shows his gratification on using a service that adapts to his budget that also is secure, but also shows his dissatisfaction with the discomfort of using WhatsApp groups to ask for carpooling services, and some difficulties on the process itself.

> **Empathy Map:** [Empathy Map 5](https://www.canva.com/design/DAHAjHsq8rs/np8rMKWD6F3NeCSruX2CnQ/edit?utm_content=DAHAjHsq8rs&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)


---
## 6. Business Questions

- Type 1 → 1 question  
- Type 2 → 4 questions  
- Type 3 → 3 questions  
- Type 4 → 1 question  
- Type 5 → 1 question  

---

## TYPE 1 – App Telemetry (1 Question)

### BQ1

**Business Question:**  
What is the average API response time and failure rate of the ride-matching service during peak usage hours?

**Justification (Why Type 1?):**  
This question focuses on technical telemetry metrics of the application, specifically backend performance and system reliability. It evaluates response latency and failure rates rather than user perception or feature effectiveness. Since it measures raw operational system performance data, it belongs to Type 1 (App Telemetry).
 

---

##  TYPE 2 – User Experience Improvement (4 Questions)

### BQ2

**Business Question:**  
What are the users’ commuting patterns (origin zones, preferred departure times, and frequency per week), and which recurring ride options should be recommended to them based on those patterns?

**Justification (Why Type 2?):**  
This question identifies user behavior patterns (when and from where they commute) so the app can improve the experience through personalized ride recommendations (e.g., suggested recurring rides, preferred zones/times). Since the primary goal is to enhance the user experience via recommendations derived from usage patterns, it belongs to Type 2.

### BQ3: 

**Business Question:**
Which available rides tomorrow match the user's schedule and route preferences based on weather forecast and driver reputation?

**Justification (Why Type 2?):**
This question focuses on improving the daily user experience by providing personalized, proactive ride recommendations. The answer is presented directly to the user through push notifications or dashboard displays (e.g., "3 high-reputation drivers available tomorrow 7 AM on your Chapinero→Campus route. Rain forecasted afternoon - reserve now"). It uses internal data (user schedule, ride availability, driver reputation scores) combined with external data (weather API) to help guide the user's transportation planning. This directly addresses the pain point identified in our interviews where Daniel Cardozo expressed anxiety about not knowing if rides would be available the next day. The information empowers users to make informed decisions and reduces the daily cognitive burden of transportation coordination, which is a core Type 2 objective: improving direct user interaction and experience.

### BQ4:

**Business Question:**
Which passengers in the waiting queue have the highest compatibility scores and reliability history for a driver's recurring weekly schedule?

**Justification (Why Type 2?):**
This question enhances the driver's daily experience by providing smart matching suggestions that reduce coordination friction. The answer is displayed directly in the driver interface (e.g., "María (96% match - same program, punctual) and Carlos (91% match - mutual friends) requested Mon/Wed rides for 3 weeks. Create recurring schedule?"). It analyzes internal data (compatibility algorithm scores, past ride history, "no-show" tracking, ratings) to help drivers identify reliable passengers for recurring arrangements. This addresses Andrés' pain points about unpredictable demand and unreliable passengers from informal WhatsApp coordination. By presenting actionable intelligence within the app, it guides drivers toward building stable, recurring ride partnerships that optimize their weekly schedules. The focus is on improving the individual driver's interaction with the platform through personalized, helpful suggestions—a hallmark of Type 2 questions.

---

### BQ5

**Business Question:**  
How can we dynamically reorder the waiting queue based on user reputation score, punctuality history, and ride frequency to reduce average pickup waiting time for reliable users?

**Justification (Why Type 2?):**  
This question focuses on improving the passenger’s direct experience inside the app by optimizing how the waiting queue operates. Instead of a static first-come, first-served model, the system would prioritize users with strong reliability indicators (high reputation score, consistent punctuality, frequent participation). The outcome is directly reflected in the interface (e.g., improved queue position or visible priority status), rewarding responsible behavior and reducing uncertainty. Since the purpose of the question is to enhance fairness, transparency, and perceived efficiency in the ride allocation process, it clearly belongs to Type 2 (Direct User Experience Improvement).


---

## TYPE 3 – New / Updated Features (3 Questions)

### BQ6

**Business Question:**  
What percentage of users who receive the notification 30 minutes before the service cancel the service, compared to those who do not receive the notification?

**Justification (Why Type 3?):**  
This question is Type 3 because it evaluates the effectiveness of the 30-minute notification feature, by comparing cancellation rates between users who receive it and those who do not. The results are used internally by us to guide feature improvement or roadmap decisions, rather than being presented directly to users or focused on monetizing data.


### BQ7

**Business Question:**  
What is the impact of introducing a reputation-based priority queue on ride confirmation rates and weekly active user retention compared to the previous first-come, first-served system?

**Justification (Why Type 3?):**  
This question evaluates the effectiveness of a newly introduced feature: the reputation-based priority queue. It compares key performance indicators before and after the feature’s implementation to determine whether it increases ride confirmations and improves user retention. The results are not shown directly to users but are instead used internally to validate the feature, adjust the scoring logic, or refine the product roadmap. Since it assesses whether a specific feature generates measurable improvement in platform performance, it belongs to Type 3 (New / Updated Features).


---

### BQ8

**Business Question:**  
What is the percentage of female user adoption and ride frequency after the introduction of the in-app emergency button and verified badge system during early morning and late-night hours?

**Justification (Why Type 3?):**  
This question is type 3 because it evaluates the in-app emergency button actually changes user behavior. It measures adoption and frequency before vs after implementation, and its answer helps us to determine the relevance of the feature based on if it had a real impact on the app usage.

---

##  TYPE 4 – Benefits from Data (1 Question)

### BQ9

**Business Question:**  
What is the peak time for service demand, according to the area?

**Justification (Why Type 4?):**  
We can sell this information to the the University for their "bus service", knowing the peak time for service demand would help them to know if a route would be profitable on certain areas, this is information of value to them and this question is number 4 because the user does not get a benefit directly, we would get benefit from the user's data and other third-party companies, in this case Uniandes.


##  TYPE 5 – Strategic / Combined (1 Question)

### BQ10

**Business Question:**  
Which combination of reputation incentives, weather-based demand prediction, and dynamic queue prioritization generates the highest increase in weekly active users and ride completion rate without negatively affecting perceived fairness?

**Justification (Why Type 5?):**  
This question is type 5 because it combines multiple platform mechanisms to evaluate their collective strategic impact on growth, retention, and system balance. It does not focus on a single feature but instead analyzes how multiple components interact to influence core business KPIs such as weekly active users, ride completion rate, and fairness perception. The results guide high-level strategic decisions regarding product direction, incentive structure, and platform governance.

## Aditional BQ

### BQ11

**Business Question:** 
What is the average GPS tracking polling frequency, battery consumption rate, and network bandwidth usage during active rides when the emergency panic button system is activated versus normal ride tracking mode?

**Justification (Why Type 1?):**
This question focuses on measuring raw technical performance metrics of the emergency system infrastructure. It evaluates system telemetry data: how often the app polls GPS coordinates (from standard 10-second intervals to emergency mode's 2-second intervals as documented in QS2), the resulting impact on device battery drain, and network data consumption during critical safety incidents. This is pure app telemetry analysis measuring operational system performance under different states (normal vs. emergency mode), rather than user behavior, feature adoption, or business outcomes. The data helps the development team optimize the emergency response system's technical implementation—for example, determining if 2-second GPS polling is sustainable or if it drains batteries too quickly, potentially leaving users without phone power during emergencies. Since this measures backend infrastructure performance and resource consumption patterns, it belongs to Type 1 (App Telemetry).

### BQ12

**Business Question:** 
What is the adoption rate and completion success rate of the NFC university ID verification feature during onboarding in the first 8 weeks post-launch, comparing students who attempt NFC verification versus those who choose the manual document upload alternative?

**Justification (Why Type 3?):** 
This question evaluates the effectiveness of the NFC-based identity verification feature introduced as UniRide's primary onboarding mechanism (documented in QS4 and personas). It measures two critical performance indicators for this specific feature: (1) adoption rate—what percentage of new users choose NFC verification when presented with the option, and (2) completion success rate—of those who attempt NFC verification, how many successfully complete the process versus abandoning it due to technical difficulties (incompatible devices, scanning errors, university database connection issues). The comparison against the manual upload alternative reveals whether the NFC feature actually improves onboarding efficiency or creates friction. The 8-week timeframe allows the team to track initial adoption trends and identify technical issues requiring fixes. These results are used internally by the product team to decide whether to: maintain NFC as the primary method, improve the scanning UX based on failure patterns, or promote the manual alternative for users with incompatible devices. The insights directly inform the product roadmap for onboarding optimization. Since this assesses a newly implemented feature's real-world performance and guides future feature investment decisions, it belongs to Type 3 (New / Updated Features).

### BQ13

**Business Question:**
What are the peak demand corridors (origin-destination pairs) and time windows with the highest concentration of unmatched ride requests (passengers in queue without driver assignment) that could be packaged and sold to TransMilenio as route optimization intelligence for their feeder bus network?

**Justification (Why Type 4?):**
This question extracts monetizable insights from user behavioral data to generate revenue from a third-party buyer (TransMilenio, Bogotá's public transportation authority). It analyzes UniRide's internal demand data—specifically, ride requests that go unfulfilled because no drivers are available on certain routes at certain times. This "unmet demand" data has direct commercial value to TransMilenio: knowing that 150+ students need rides from Chapinero to Campus every Monday/Wednesday at 7 AM but UniRide drivers can't cover the demand reveals a gap in the public transportation network where TransMilenio could deploy new feeder bus routes or increase frequency on existing routes. The question identifies which geographic corridors and time slots have the most consistent unmet demand, creating a data product that UniRide can sell as a quarterly report or API subscription. The users (students requesting rides) receive no direct benefit—they don't get better ride availability from UniRide; instead, their behavioral data is aggregated and anonymized to inform TransMilenio's infrastructure planning decisions. This represents a classic data monetization strategy where user-generated demand patterns become a revenue stream through third-party sales, which is the defining characteristic of Type 4 (Benefits from Data).

### BQ14
**Business Question:** 
How does the combination of weather-triggered push notifications (rain forecast alerts 2 hours before expected downpour), reputation-based queue prioritization (higher scores = faster matching), and surge pricing incentives for drivers (1.3x payment during rain) collectively impact weekly active user retention, average wait time reduction, and platform revenue per rainy day compared to baseline performance during non-rainy periods?

**Justification (Why Type 5?):** 
This question is Type 5 because it evaluates the strategic interaction of multiple interconnected platform mechanisms rather than measuring a single feature in isolation. It combines three distinct systems documented in the wiki: (1) weather-based proactive notifications (mentioned in QS3 and BQ3—the app detects rain forecasts and alerts users to reserve rides early), (2) reputation-driven queue prioritization (mentioned in BQ5 and empathy maps—reliable users get matched faster), and (3) dynamic pricing incentives (implied in the business model—drivers earn more during high-demand weather events to increase supply). The question measures their collective strategic impact on three high-level business KPIs: user retention (do students keep using UniRide when they know rain notifications help them plan ahead?), operational efficiency (does the combination reduce average wait times by balancing supply and demand?), and monetization (does surge pricing during rain generate significantly more revenue without hurting user satisfaction due to prioritization and advance warnings?). This is not about evaluating whether the notification feature works or whether surge pricing attracts drivers—it's about understanding how these features work together as a cohesive strategy to make the platform resilient and profitable during predictable demand spikes (rainy days in Bogotá). The results guide executive-level decisions about resource allocation: should UniRide invest more in weather prediction APIs, refine the reputation algorithm, or adjust surge multipliers? Since it analyzes cross-feature synergies to inform strategic product direction and business model optimization, it belongs to Type 5 (Strategic / Combined).


---


## 7. Value–Data (VD) Map

**PDF Link:** [VD MAP PDF](https://drive.google.com/file/d/121BHGIWKaV0v7Cu8QVF0QwWnbQhfX-iz/view?usp=drive_link)


**Lucid Link:**[VD MAP Project](https://lucid.app/lucidchart/dc0ea81e-7d3f-4cd9-b42f-7ab9b8dfd3ab/edit?viewport_loc=-1931%2C-1259%2C7793%2C3531%2C0_0&invitationId=inv_f20d685f-3359-4692-86f1-e0a745637443)

---

## 8. FUNCTIONAL SCENARIOS

### FS1: Passenger reserves weather-aware ride
**Context:** Daniel Cardozo is at home Monday evening at 9 PM studying for his Tuesday exam. He opens UniRide to check if rides are available for his 2 PM class tomorrow.

**Interaction Flow:**
* Daniel receives a proactive push notification: "Heavy rain forecasted tomorrow 12-3 PM. Ride demand will increase 40%. 3 drivers available on your Chapinero/Campus route at 12:30 PM. Reserve now?"
* He taps the notification and the app opens to a list of available drivers, all displaying Gold-tier badges with 95%+ on-time ratings and weather-awareness indicators.
* Daniel selects María (98% compatibility - Systems Engineering classmate, prefers indie music) from the list.
* He reviews the ride details: $12,000 flat rate, pickup at Calle 67 #7-35 at 12:30 PM, estimated arrival 1:45 PM.
* Daniel taps "Reserve Ride" button.
* Payment screen displays: "Select payment method: [Wallet Balance] [Nequi] [Daviplata] [Credit Card]"
* Daniel selects "Wallet Balance" and confirms. App places a payment hold of $12,000 (funds reserved but not charged until ride completes)
* Confirmation screen displays: "Ride reserved with María tomorrow 12:30 PM. Payment method: Wallet ($12,000 will be charged after ride). You'll receive a reminder 30 minutes before departure."


**Outcome:** Daniel goes to bed without transportation anxiety, knowing his ride is secured despite tomorrow's rain forecast. No need to check WhatsApp groups or wake up early to coordinate rides.

---

### FS2: Driver creates recurring weekly schedule with smart match suggestions
**Context:** Andrés (driver) is planning his weekly driving schedule on Sunday evening. He commutes to campus Monday, Wednesday, and Friday at 7:30 AM and returns home at 5 PM those same days.

**Interaction Flow:**
* Andrés opens UniRide and navigates to "My Schedule" tab.
* He taps "Create Weekly Schedule" button.
* App displays a weekly calendar interface where he selects: Monday 7:30 AM (3 seats), Wednesday 7:30 AM (3 seats), Friday 7:30 AM (3 seats).
* He confirms his route: Chicó Norte/Campus.
* App analyzes his ride history and waiting queue, then displays smart suggestion notification: "4 passengers have requested Mon/Wed/Fri rides matching your schedule. High compatibility matches available".
* Andrés taps notification and sees ranked list:
    * María (96% match - Engineering, indie music, punctual 100%, 3 past rides 5★)
    * Carlos (91% match - mutual friends, on-time 98%, morning person)
    * Sofia (88% match - same program, quiet ride preference)
* Andrés selects María and Carlos with one tap each: "Add to Recurring Schedule".
* App sends automatic invitations: "Andrés invited you to recurring Mon/Wed/Fri rides 7:30 AM. Accept to reserve all 12 rides this month?"
* María and Carlos accept within minutes.
* Confirmation screen shows: "Recurring schedule created. 2/3 seats filled. Automatic payment after each ride. $12,000 × 12 rides = $144,000 guaranteed monthly income".

**Outcome:** Andrés has a reliable, predictable weekly schedule with high-reputation passengers he's compatible with. No more daily WhatsApp coordination or last-minute cancellations. His commuting costs are optimized and income is guaranteed.

---
### FS3: Passenger joins automated waiting queue for recurring ride

**Context:**  
Sofía has classes every Tuesday and Thursday at 10 AM. She prefers not to coordinate daily rides manually and wants a consistent driver from her zone (Usaquén).

### Interaction Flow:

1. Sofía opens UniRide and navigates to "Find Recurring Ride".
2. She selects:
   - Route: Usaquén → Campus
   - Days: Tuesday & Thursday
   - Time window: 8:30 AM – 9:00 AM
3. The app displays:
   - “No confirmed recurring schedules available yet.”
   - Button: **Join Waiting Queue**
4. Sofía taps "Join Waiting Queue".
5. App confirms:
   > "You are #2 in queue for Usaquén → Campus (Tue/Thu 8:30–9:00 AM). You'll be notified when a driver publishes a matching schedule."
6. Two days later, Andrés creates a matching recurring schedule.
7. The system automatically detects queue matches.
8. Sofía receives notification:
   > "Great news! A driver matching your recurring ride is available. Reserve your seat for 8 rides this month?"
9. She reviews:
   - Driver: Andrés (Gold Tier, 97% on-time)
   - Compatibility: 92%
   - Price: $12,000 per ride
   - Total for 8 rides: $96,000
10. She taps **Confirm Recurring Reservation**.
11. Payment hold placed for first ride only (future rides charged after completion).

**Outcome:**  
Sofía secures predictable bi-weekly transportation without daily coordination.  
The waiting queue system increases ride fill rate and reduces friction in schedule alignment.

---

### FS4: Driver cancels ride — automated reassignment with minimal disruption

**Context:**  
Carlos has reserved a 5 PM ride home with María. At 3:30 PM, María’s car battery fails unexpectedly.

### Interaction Flow:

1. María opens UniRide and taps "Cancel Ride".
2. App prompts:
   - “Select reason: [Vehicle Issue] [Personal Emergency] [Traffic Delay]”
3. She selects **Vehicle Issue**.
4. System confirms cancellation and:
   - Automatically notifies affected passengers.
   - Immediately triggers smart reallocation engine.
5. Carlos receives notification:
   > "Your 5 PM ride was canceled due to vehicle issue. We found 2 alternative rides departing within 15 minutes of your original time."
6. Alternatives displayed ranked by:
   - Route similarity
   - Compatibility score
   - Reputation
   - On-time history
7. Carlos selects new driver within 30 seconds.
8. Original payment hold released.
9. New hold placed automatically.

**Outcome:**  
Carlos secures an alternative ride within 2 minutes.  
No manual searching, no WhatsApp panic, minimal stress.  
Platform demonstrates reliability even in failure scenarios.

---

### FS5: Passenger splits recurring ride cost automatically

**Context:**  
Valentina shares a recurring Monday 8 AM ride from Cedritos to campus with Camila and Laura. They want to split the monthly cost evenly without manually transferring money after each ride.

### Interaction Flow:

1. Valentina opens UniRide and navigates to "My Recurring Rides".
2. She selects the Monday 8 AM recurring ride with driver Andrés.
3. She taps "Split Cost with Friends".
4. App displays:
   - “Select passengers to split this recurring ride.”
5. Valentina selects Camila and Laura.
6. System calculates automatically:
   - “$12,000 per ride ÷ 3 passengers = $4,000 per person.”
   - “Monthly total per passenger: $4,000 × 8 rides = $32,000.”
7. She taps "Confirm Split".
8. Camila and Laura receive notification:
   > "Valentina proposes splitting the recurring ride cost equally. Accept automatic split payments?"
9. Both tap "Accept".
10. System updates payment configuration:
    - Each passenger charged individually after each completed ride.
    - Driver still receives full $12,000 per ride.

**Outcome:**  
No manual transfers, no reminders, no social friction.  
Driver receives full payment automatically.  
Group coordination is simplified and fully automated.

### FS6: Driver updates price based on demand recommendation

**Context:**  
Andrés notices that heavy rain is forecasted for Wednesday morning. He wants to adjust his recurring ride price fairly while staying competitive.

### Interaction Flow:

1. Andrés opens UniRide and navigates to "My Published Rides".
2. He selects his Wednesday 7:30 AM ride.
3. App displays demand indicator:
   - “High demand expected (Rain forecast). +35% ride search increase predicted.”
4. System suggests:
   - “Recommended price range: $13,000 – $14,500.”
5. Current price displayed: $12,000.
6. Andrés taps "Update Price".
7. He sets new price to $13,500.
8. App shows projected impact:
   - “Estimated seat fill rate: 92%.”
   - “Projected revenue: $40,500 (3 seats).”
9. Andrés taps "Confirm Update".
10. Passengers with existing reservations receive notification:
    > "Price updated due to weather-adjusted demand. Review or cancel within 2 hours without penalty."

**Outcome:**  
Dynamic pricing remains transparent and fair.  
Drivers can respond to demand responsibly.  
Passengers are informed and protected from unexpected changes.


---
### FS7: Pickup check-in + no-show handling + standby auto-fill

**Context:**  
Andrés (driver) arrives at the agreed pickup point in Chicó at 7:25 AM for his 7:30 AM recurring ride to campus. He has 3 reserved passengers and 2 users in standby.

### Interaction Flow:

1. Andrés taps “I’m at pickup”.
2. App starts a pickup window timer (e.g., 5 minutes) and sends passengers a push:
   - “Your driver has arrived. Check in within 5 minutes to keep your seat.”
3. Passenger must Check in using:
   - Geofence validation (within 150m of pickup), and
   - One-tap “I’m here”, plus optional QR scan shown on Andrés’ phone (fast anti-fraud).
4. One passenger does not check in after 5 minutes:
   - App marks seat as at risk at minute 4 (gentle warning).
   - At minute 5, app releases the seat, flags as no-show, and triggers a penalty rule (e.g., temporary booking restriction or punctuality score impact).
5. System automatically offers the freed seat to the top standby passenger:
   - “Seat available now for Chicó → Campus departing in 4 minutes. Confirm in 60 seconds.”
6. If standby accepts:
   - App places a payment hold (or confirms payment method),
   - Updates driver’s passenger list instantly.

**Outcome:**  
Drivers lose fewer trips to late/no-show passengers; passengers learn a predictable “airport-style” check-in flow; overall fill rate improves without WhatsApp coordination.

---
### FS8: Driver updates price based on demand recommendation

**Context:**  
María (driver) and Daniel (passenger) arrive on campus at 1:46 PM. The ride was reserved with a payment hold

### Interaction Flow:

1. Driver taps “End ride” (enabled only when near destination geofence).
2. Passenger receives confirmation prompt:
   - “Ride completed?” [Yes] [Report Issue]
3. If passenger taps Yes:
   - System captures the payment (converts hold → charge).
   - Generates a digital receipt showing: route, time, price, commission, and total.
4. App prompts a 2-step rating:
   - Safety/comfort rating (1–5)
   - Punctuality rating (on-time / late / early)
5. If passenger taps Report Issue:
   - App opens a lightweight flow: Late arrival / Unsafe behavior / Wrong route / Other
   - Creates a ticket and places the charge in “pending review” if needed (policy-defined).

**Outcome:**  
Payment integrity becomes end-to-end (reserve -> complete -> capture), reputation data improves, and support burden is reduced with structured disputes.

---

### FS9: New user completes secure onboarding with NFC verification

**Context:**  
Valentina is a first-year Uniandes student who just downloaded UniRide after hearing about it from classmates. She wants to register as a passenger.

### Interaction Flow:
1. Valentina opens the app and taps “Create Account.”
2. She enters her Uniandes email and password.
3. The system sends verification email.
4. After confirming email, the app prompts “Verify your Uniandes membership using your physical university ID”.
5. Valentina taps “Scan ID via NFC.”
6. She places her carnet behind her phone.
7. The app reads the NFC token and sends encrypted verification request to Uniandes database.
8. Within 3 seconds, the app shows the following message: “Verification successful. Welcome to UniRide”.
9. The app requests:
   - Emergency contact.
   - Preferred commuting zone.
   - Grant access to GPS
10. Valentina completes profile and lands on home dashboard.

**Outcome:**  
Valentina is fully registered, and now she can browse and reserve rides as a verified student.

---

### FS10: Loyalty Milestone unlock

**Context:** 
Daniel has been consistently using UniRide throughout the semester. One day, after arriving on campus at 7:42 AM and completing his ride, he reaches his 50th completed ride milestone. Reaching this milestone unlocks priority-based and visibility-related benefits within the platform.

### Interaction Flow:
1. The driver taps “End Ride” when arriving at the campus geofence.
2. Daniel receives a confirmation prompt: “Ride completed?” [Yes] [Report Issue]
3. Daniel taps “Yes”.
4. The payment hold is converted into a completed charge.
5. The system increments Daniel’s completed ride counter from 49 to 50.
6. The loyalty service detects that Daniel has reached the 50-ride threshold.
7. The system automatically recalculates his tier status.
8. Daniel receives an in-app notification: "Congratulations, you have completed 50 rides and unlocked a Gold Rider Status".
9. A summary screen displays the unlocked benefits:
   - Priority matching during peak hours
   - Early access to recurring ride reservations
   - Gold badge visible on profile
   - Increased queue priority weight

**Outcome:**  
Daniel feels gratification, he perceives tangible value from consistent platform usage. The system reinforces reliable behavior by granting functional advantages rather than cosmetic rewards. Queue efficiency improves, and long-term user retention is strengthened through structured incentive design.

## 9. QUALITY SCENARIOS

### QS1: Loss of internet connectivity during ride request
**Scenario name:** Network disconnection while browsing and requesting rides
**Quality attributes involved:** Eventual Connectivity, Resilience, Availability, User Experience

**App status and context:**
* Daniel Cardozo is browsing available drivers at 7:30 AM.
* He's at home with intermittent WiFi connection.
* Last successful data sync was 2 minutes ago (7:28 AM).
* He's reviewing driver profiles and attempting to request a ride for 5 PM today.

**Changes in the context:**
* WiFi connection drops while Daniel is reading María's profile.
* He continues browsing (unaware connection is lost).
* He taps "Request Ride" button for María's 5 PM departure.
* Connection remains unavailable for 3 minutes.
* WiFi reconnects at 7:33 AM.

**System reaction:**
* **Immediate detection (<500ms):** App displays subtle banner at top: "Offline - Using cached data from 7:28 AM".
* Switches offline mode icon in navigation bar (WiFi symbol with slash).
* **During offline period:** Allows continued browsing of previously cached driver profiles, schedules, and ride history.
* Disables real-time features: weather updates, live wait times, instant match suggestions.
* Shows "(cached)" label next to potentially stale information.
* **When user taps "Request Ride":** App queues the request locally with visual confirmation: "Request saved. Will submit when connection restored."
* Displays pending indicator badge on navigation bar.
* Prevents multiple duplicate requests with disabled button state.
* **Upon connection restoration:** Auto-syncs queued ride request to backend within 2 seconds.
* Fetches fresh driver availability data.
* If María's 5 PM ride still available: Shows success "Ride requested successfully. María confirmed for 5 PM pickup. Confirmation sent."
* If ride filled during offline: Shows alternatives "That ride filled while offline. Here are 3 similar options: [List]".
* Updates all cached data (schedules, reputation scores, weather forecast).
* Removes offline banner with subtle animation.

**Success criteria:** User experiences minimal disruption. Ride request succeeds despite connectivity issues. No data loss or duplicate requests.

---

### QS2: Female user activates purple panic button during active ride
**Scenario name:** Emergency safety alert during active ride
**Quality attributes involved:** Security, Safety, Responsiveness, Reliability, Privacy

**App status and context:**
* Aida (female passenger) is in active ride with male driver at 6:30 AM.
* Current location: Carrera 7 with Calle 45, heading toward campus.
* Ride is 5 minutes from campus arrival (ETA: 6:35 AM).
* GPS tracking active, payment hold placed ($12,000).
* Aida feels uncomfortable due to driver's inappropriate comments and route deviation.

**Changes in the context:**
* Aida discreetly long-presses the purple panic button on her screen for 3 seconds (button remains visible but inconspicuous on ride tracking screen).
* Button provides haptic feedback (vibration) confirming activation.
* Aida releases button - alert is triggered.

**System reaction:**

**Immediate response (<1 second):**
* Silent notification sent to UniRide emergency monitoring center with full ride details for coordination with authorities
* Emergency call automatically initiated to local police with pre-recorded message: "Emergency alert from UniRide app. Female passenger in distress. Live GPS location transmitted. Driver details: Juan Pérez, Vehicle ABC-123. Passenger: Aida Rodríguez. Current location: Carrera 7 with Calle 45, Bogotá."
* SMS + push notification sent to Aida's pre-registered emergency contact (her mother): "Aida activated emergency alert in UniRide. Live location: [tracking link]. Driver: Juan Pérez, Vehicle: ABC-123. Uniandes Security notified."
* Begins encrypted audio recording from device microphone (stored locally, only accessible by security with Aida's permission).
* Aida's screen displays: "Alert sent to local police and emergency contact. Help is on the way. Audio recording active. Stay calm."

**Within 30 seconds:**
* Police dispatch receives GPS coordinates with continuous 5-second updates
* Nearest police patrol is notified and dispatched to intercept route
* UniRide monitoring center calls Aida's phone to assess situation and relay information to police (call appears as "UniRide Emergency")
* Driver receives generic notification (does NOT reveal panic activated): "Traffic incident reported on your route. Please proceed to nearest main avenue and follow traffic authority instructions."
* App increases GPS polling to maximum frequency (every 2 seconds) despite battery concerns
* Live location link sent to police enables real-time tracking on their dispatch system

**Ride completion:**
* If Aida arrives safely at campus, app prompts: "You activated emergency alert. Are you safe now? [Yes, I'm Safe] [No - I Need Help]".
* If "Yes": "Thank you. An incident report has been generated. UniRide security will follow up within 2 hours. Would you like to speak to a counselor? [Yes] [No]".
* If "No": Immediately maintains open line to police dispatch and shares Aida's current location
* **Automatic actions regardless of response:** Driver's account temporarily suspended pending investigation. Incident report generated with full GPS history, audio recording, timestamps, driver/passenger details.
* Email sent to Aida within 10 minutes with incident report number, counseling resources, and next steps.
* Driver receives notification: "Your account is under review due to a safety concern. You will be contacted by authorities. Contact: emergencias@uniride.com"

**Post-incident (within 24 hours):**
If Aida files formal complaint: UniRide legal team coordinates with police investigation, provides all ride data, audio evidence, and GPS logs
If police investigation confirms misconduct: Driver permanently banned from platform, information shared with other ride-sharing services, Aida receives full refund and compensation
Aida receives follow-up email: "Your safety is our priority. Case status: [Police Investigation #12345]. Support resources: [Legal Aid] [Counseling Services] [Victim Support Hotline]. UniRide Legal Team: legal@uniride.com"
If driver cleared by investigation: Account reactivated only after mandatory safety training and background recheck
University transportation office receives anonymized safety incident report for campus awareness (no personal details shared without consent)

**Success criteria:** Alert triggered within 1 second. Police and emergency contacts notified immediately. Live GPS tracking maintained throughout incident. No visible indication to driver that panic button was pressed until safe resolution. Ada feels supported by immediate authority response. Complete audit trail maintained for legal proceedings.


---

### QS3: High demand surge during heavy rain (Scalability & Performance)

**Scenario name:** Demand spike due to weather event  
**Quality attributes involved:** Scalability, Performance, Availability, Elasticity

### App status and context:

- Time: Tuesday 11:45 AM
- Weather API detects heavy rain forecast 12–3 PM.
- 40% expected increase in ride demand.
- Normally 120 concurrent users; spike expected to 600+.

### Changes in context:

- Push notifications sent to 2,000 users.
- 500+ simultaneous ride searches within 2 minutes.
- Drivers publishing last-minute availability.

### System reaction:

- Backend auto-scales server instances within 10 seconds.
- Ride matching service shifts to high-priority queue mode.
- Response time maintained under 1.5 seconds per request.
- Weather-aware pricing suggestions calculated asynchronously.
- Real-time dashboard alerts operations team: "Demand surge active".

If load exceeds safe threshold:
- Non-critical UI animations temporarily disabled.
- Core functionality (search, reserve, payment hold) remains fully operational.

**Success criteria:**

- 95% of ride search requests processed in <2 seconds.
- No downtime.
- No lost ride requests.
- Payment integrity maintained.

---

### QS4: Data privacy compliance and secure identity verification

**Scenario name:** Protection of personal and ride data  
**Quality attributes involved:** Security, Privacy, Compliance, Data Integrity

### App status and context:

María registers using NFC university ID verification.

### Changes in context:

- NFC card scanned.
- University ID validated against institutional database.
- Personal information retrieved.

### System reaction:

- NFC data encrypted in transit using TLS 1.3.
- Only verification token stored (not raw university ID number).
- Sensitive data (GPS history, emergency logs, audio recordings) encrypted at rest (AES-256).
- Access control enforced:
  - Drivers cannot see passenger phone numbers.
  - Passengers cannot see driver personal address.
- GPS ride history anonymized after 30 days for analytics use.
- Audio emergency recordings accessible only with explicit legal authorization.
- All data access events logged in audit trail.

If suspicious login detected:
- Multi-factor authentication triggered.
- Account temporarily locked pending verification.

**Success criteria:**

- No raw university ID data stored.
- Zero unauthorized data exposure.
- All sensitive ride data encrypted.
- Compliance with Colombian data protection regulations.
---
### QS5: GPS location drift during active ride

**Scenario name:** GPS signal instability in dense urban area  
**Quality attributes involved:** Reliability, Accuracy, Availability, User Trust

### App status and context:

María is driving Carlos to campus at 8:10 AM.  
Ride is active and GPS tracking is enabled.  
They enter an underground parking exit area near downtown Bogotá.

### Changes in context:

- GPS signal weakens due to urban infrastructure interference.
- Location updates become inconsistent.
- ETA fluctuates unexpectedly from 5 minutes to 12 minutes.
- Live map shows slight route deviation.

### System reaction:

- App detects GPS confidence drop (<70% accuracy threshold).
- Switches to hybrid positioning:
  - Combines last known GPS.
  - Uses accelerometer + gyroscope movement prediction.
  - Cross-references road network constraints.
- Displays subtle banner:
  > “Location accuracy temporarily reduced. Adjusting ETA.”
- Prevents false route deviation alerts.
- Maintains stable ETA range using predictive smoothing algorithm.
- Once GPS signal stabilizes:
  - Restores full-precision tracking.
  - Recalculates ETA within 2 seconds.
  - Removes accuracy banner.

**Success criteria:**

- No false safety alerts triggered.
- ETA does not fluctuate excessively.
- Ride tracking remains visually stable.
- Passenger trust preserved despite GPS instability.
---
### QS6: Simultaneous high-volume ride confirmations at peak hour

**Scenario name:** Concurrent ride confirmations during morning peak  
**Quality attributes involved:** Scalability, Performance, Consistency, Availability

### App status and context:

Time: 7:00 AM Monday.  
Morning peak hour.  
350 passengers browsing available rides.  
120 drivers with active departures between 7:15–7:45 AM.

### Changes in context:

- 180 passengers attempt to confirm rides within 60 seconds.
- Multiple confirmations target overlapping seat availability.
- Payment holds initiated simultaneously.

### System reaction:

- Backend activates atomic seat-lock mechanism:
  - Seat temporarily locked for 10 seconds during confirmation.
- First confirmed payment hold secures the seat.
- Subsequent requests for same seat receive:
  > “Seat no longer available. Here are similar rides.”
- Payment processing handled via asynchronous queue.
- 95% of confirmation responses delivered in <1.5 seconds.
- Real-time dashboard monitors seat conflict rate.
- No double-bookings allowed.

If system load exceeds threshold:
- Non-essential analytics temporarily deprioritized.
- Core functions (search, reserve, payment hold) prioritized.

**Success criteria:**

- Zero double seat assignments.
- Payment integrity maintained.
- Average confirmation response time under 2 seconds.
- No system downtime during peak concurrency.

---
### QS7: Location integrity against GPS drift & spoofing (anti-fraud)

**Scenario name:** Location spoofing during pickup and ride tracking  
**Quality attributes involved:** Integrity, Security, Reliability, Fraud Resistance

### App status and context:

Passenger is attempting to check in remotely (not physically at pickup).
Device has developer options enabled and may use mock locations.

### Changes in context:

Passenger taps “Check in” while GPS reports they are within geofence, but network/Wi-Fi/sensor signals disagree

### System reaction:

Detect anomaly signals such as:
  -Mock location flag / developer options
  -Unnatural jumps in position or speed
  -GPS vs network location mismatch beyond threshold
  -Sensor fusion inconsistency (accelerometer indicates still; GPS indicates movement)
If suspicion score is high:
  -Require QR check-in (driver screen) OR manual confirmation by driver
  -Block automated check-in and label seat “pending verification”
  -Log event for review; repeated cases reduce trust score / restrict bookings

**Success criteria:**

> 95% of remote spoof attempts are blocked from auto check-in
False positives < 1% (the real users are not harmed)
No impact > 300ms added latency to normal check-in flow

---
### QS8: Battery & background tracking efficiency during active ride

**Scenario name:** Battery-efficient tracking under real commuting conditions
**Quality attributes involved:** Efficiency, Performance, Usability, Responsiveness

### App status and context:

Driver uses UniRide in foreground for navigation + ride tracking for 60–90 minutes.
Passenger may have app in background.

### Changes in context:

Device enters battery saver / low power mode OR OS throttles background updates.

### System reaction:

Use adaptive tracking:
  -High-frequency updates when moving fast / near pickup or destination
  -Lower-frequency updates when stationary or in traffic
  -Batch uploads to reduce radio wakeups
Ensure safety-critical features are unaffected:
  -Panic button remains available instantly
  -Emergency tracking uses priority channel
Provide UX feedback:
  -“Battery saver active — tracking reduced, ETA confidence may decrease.”

**Success criteria:**

Average battery drain:
  -Driver: < 6% per hour on mid-tier Android device
  -Passenger (background): < 3% per hour
Tracking accuracy:
  -Location update interval ≤ 5s when moving normally (foreground)
  - < 15s in low power mode, without losing ride state
No missed ride completion detection in ≥ 99.5% of rides

---
### QS9: Recurring Ride Stability Under Driver Cancellation

**Scenario name:** Recurring driver cancels 3 hours before departure
**Quality attributes involved:** Reliability, User Trust, Recovery, Predictability

### App status and context:

Andrés has a recurring all-week 7:30 AM ride. 4 passengers have booked weekly with Andrés. It’s Tuesday 4:15 AM, and departure is scheduled for 7:30 AM.

### Changes in context:

Andrés cancels today’s ride due to vehicle issue. 4 passengers are automatically affected, and two of them have no alternative ride booked.

### System reaction:

* System triggers "Recurring Recovery Mode":
   * Instantly searches for drivers in similar route/time.
   * Sends priority notification: “Your recurring ride was canceled. 3 similar rides available now”.
* Temporarily boosts affected passengers in queue ranking.
* Marks cancellation in Andrés’ reliability metrics.
* If driver cancellation rate > threshold → recurring scheduling temporarily disabled.

**Success criteria:**

* Alternative suggestions delivered in < 5 seconds after rides cancellation.
* 90% of affected passengers see alternatives within 1 minute.
* There are no duplicate charges after cancellation.
* Trust score is recalculated correctly.

---
### QS10: Reputation Score Manipulation Attempt

**Scenario name:** User attempts to artificially inflate reputation through coordinated ratings
**Quality attributes involved:** Integrity, Trust, Fraud Resistance, Fairness

### App status and context:

Three students are simultaneously drivers and passengers, they repeatedly book rides with each other, and they always give each other 5-star ratings.

### Changes in context:

The three users complete 12 rides in 10 days. One student had a rating of 3.5 stars before the 10 rides, and after he had 4.3 stars. The system detects a high rating concentration within same user cluster, and a sudden rapid increase in reputation score.

### System reaction:

* Backend anomaly detection model flags the cluster.
* Rating weight from repeated mutual interactions is reduced.
* Reputation growth rate temporarily capped.
* Soft flag added to monitoring dashboard.
* No user-facing alert is shown unless manual review confirms abuse.
* If the system confirms abuse, the artificial ratings are removed, and a temporary reputation freeze is applied.
* If the user exits the cluster and start having more interaction diversity, the user enters a trial period, and then the system lifts the restrictions.

**Success criteria:**

* ≥90% of coordinated rating inflation attempts detected.
* False positive rate <5%.

## 10. Ethics video

In this video, we analyze the ethical implications and social impact of our project.

* **Video Link:** [Watch the Ethics Reflection Video](https://www.canva.com/design/DAHDs4LgZgE/pkAkU8hdgYI6mBJY7JFkiA/edit?utm_content=DAHDs4LgZgE&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)


