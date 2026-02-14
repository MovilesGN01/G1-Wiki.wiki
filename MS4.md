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

Link: [Analytics Persona](https://drive.google.com/file/d/1g1GcxUORR5ZyJgHpXa1hP0fsGJHUulEs/view?usp=sharing)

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

# 4. Context Canvas

PDF : [Context Canvas](https://uniandes-my.sharepoint.com/:b:/g/personal/af_garciag1_uniandes_edu_co/IQAwCu2ZW2s3QIXI_VFJCz2BAXvOsB_DHKDyAjZkTsEZzxQ?e=qneVVE)

---

# 5. Business Questions

- Type 1 → 1 question  
- Type 2 → 4 questions  
- Type 3 → 3 questions  
- Type 4 → 1 question  
- Type 5 → 1 question  

---

# 🔵 TYPE 1 – App Telemetry (1 Question)

## BQ1

**Business Question:**  
What is the average API response time and failure rate of the ride-matching service during peak usage hours?

**Justification (Why Type 1?):**  
This question focuses on technical telemetry metrics of the application, specifically backend performance and system reliability. It evaluates response latency and failure rates rather than user perception or feature effectiveness. Since it measures raw operational system performance data, it belongs to Type 1 (App Telemetry).
 

---

# 🟢 TYPE 2 – User Experience Improvement (4 Questions)

## BQ2

**Business Question:**  
What are the users’ commuting patterns (origin zones, preferred departure times, and frequency per week), and which recurring ride options should be recommended to them based on those patterns?

**Justification (Why Type 2?):**  
This question identifies user behavior patterns (when and from where they commute) so the app can improve the experience through personalized ride recommendations (e.g., suggested recurring rides, preferred zones/times). Since the primary goal is to enhance the user experience via recommendations derived from usage patterns, it belongs to Type 2.

## BQ3: 

**Business Question:**
Which available rides tomorrow match the user's schedule and route preferences based on weather forecast and driver reputation?

**Justification (Why Type 2?):**
This question focuses on improving the daily user experience by providing personalized, proactive ride recommendations. The answer is presented directly to the user through push notifications or dashboard displays (e.g., "3 high-reputation drivers available tomorrow 7 AM on your Chapinero→Campus route. Rain forecasted afternoon - reserve now"). It uses internal data (user schedule, ride availability, driver reputation scores) combined with external data (weather API) to help guide the user's transportation planning. This directly addresses the pain point identified in our interviews where Daniel Cardozo expressed anxiety about not knowing if rides would be available the next day. The information empowers users to make informed decisions and reduces the daily cognitive burden of transportation coordination, which is a core Type 2 objective: improving direct user interaction and experience.

## BQ4:

**Business Question:**
Which passengers in the waiting queue have the highest compatibility scores and reliability history for a driver's recurring weekly schedule?

**Justification (Why Type 2?):**
This question enhances the driver's daily experience by providing smart matching suggestions that reduce coordination friction. The answer is displayed directly in the driver interface (e.g., "María (96% match - same program, punctual) and Carlos (91% match - mutual friends) requested Mon/Wed rides for 3 weeks. Create recurring schedule?"). It analyzes internal data (compatibility algorithm scores, past ride history, "no-show" tracking, ratings) to help drivers identify reliable passengers for recurring arrangements. This addresses Andrés' pain points about unpredictable demand and unreliable passengers from informal WhatsApp coordination. By presenting actionable intelligence within the app, it guides drivers toward building stable, recurring ride partnerships that optimize their weekly schedules. The focus is on improving the individual driver's interaction with the platform through personalized, helpful suggestions—a hallmark of Type 2 questions.

---

## BQ5

**Business Question:**  
How can we dynamically reorder the waiting queue based on user reputation score, punctuality history, and ride frequency to reduce average pickup waiting time for reliable users?

**Justification (Why Type 2?):**  
This question focuses on improving the passenger’s direct experience inside the app by optimizing how the waiting queue operates. Instead of a static first-come, first-served model, the system would prioritize users with strong reliability indicators (high reputation score, consistent punctuality, frequent participation). The outcome is directly reflected in the interface (e.g., improved queue position or visible priority status), rewarding responsible behavior and reducing uncertainty. Since the purpose of the question is to enhance fairness, transparency, and perceived efficiency in the ride allocation process, it clearly belongs to Type 2 (Direct User Experience Improvement).


---

# 🟡 TYPE 3 – New / Updated Features (3 Questions)

## BQ6

**Business Question:**  
What percentage of users who receive the notification 30 minutes before the service cancel the service, compared to those who do not receive the notification?

**Justification (Why Type 3?):**  
This question is Type 3 because it evaluates the effectiveness of the 30-minute notification feature, by comparing cancellation rates between users who receive it and those who do not. The results are used internally by us to guide feature improvement or roadmap decisions, rather than being presented directly to users or focused on monetizing data.


## BQ7

**Business Question:**  
What is the impact of introducing a reputation-based priority queue on ride confirmation rates and weekly active user retention compared to the previous first-come, first-served system?

**Justification (Why Type 3?):**  
This question evaluates the effectiveness of a newly introduced feature: the reputation-based priority queue. It compares key performance indicators before and after the feature’s implementation to determine whether it increases ride confirmations and improves user retention. The results are not shown directly to users but are instead used internally to validate the feature, adjust the scoring logic, or refine the product roadmap. Since it assesses whether a specific feature generates measurable improvement in platform performance, it belongs to Type 3 (New / Updated Features).


---

## BQ8

**Business Question:**  
What is the percentage of female user adoption and ride frequency after the introduction of the in-app emergency button and verified badge system during early morning and late-night hours?

**Justification (Why Type 3?):**  
This question is type 3 because it evaluates the in-app emergency button actually changes user behavior. It measures adoption and frequency before vs after implementation, and its answer helps us to determine the relevance of the feature based on if it had a real impact on the app usage.

**Data Sources:**  
- Female user registration rate
- Ride frequency by time window
- Feature usage logs
- Retention rate by gender

---

# 🟣 TYPE 4 – Benefits from Data (1 Question)

## BQ9

**Business Question:**  
What is the peak time for service demand, according to the area?

**Justification (Why Type 4?):**  
We can sell this information to the the University for their "bus service", knowing the peak time for service demand would help them to know if a route would be profitable on certain areas, this is information of value to them and this question is number 4 because the user does not get a benefit directly, we would get benefit from the user's data and other third-party companies, in this case Uniandes.


# 🔴 TYPE 5 – Strategic / Combined (1 Question)

## BQ10

**Business Question:**  
Which combination of reputation incentives, weather-based demand prediction, and dynamic queue prioritization generates the highest increase in weekly active users and ride completion rate without negatively affecting perceived fairness?

**Justification (Why Type 5?):**  
This question is type 5 because it combines multiple platform mechanisms to evaluate their collective strategic impact on growth, retention, and system balance. It does not focus on a single feature but instead analyzes how multiple components interact to influence core business KPIs such as weekly active users, ride completion rate, and fairness perception. The results guide high-level strategic decisions regarding product direction, incentive structure, and platform governance.

**Data Sources:**  
- Weekly active users
- Ride completion rate
- Reputation score distribution
- Weather-triggered demand spikes
- Queue allocation outcomes
- User fairness perception survey results
- Retention rate by cohort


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
