## 1. Brainstorming Process

### 1.1 Context
The problem of sustainable transportation on a university campus is very common. Many universities have a high number of students, faculty, and staff who commute to and from campus daily, resulting in a large carbon footprint and traffic congestion. An app could address this problem by providing a convenient and easy-to-use platform for coordinating carpooling and ride sharing, which can reduce the number of single-occupancy vehicles on the road, thus reducing the university's carbon footprint and traffic congestion. The app also could aim to promote active transportation by providing a feature for renting or borrowing bicycles or electric scooters from the university or from other users. Additionally, the app could aim to make it easier for users to find and use sustainable transportation options, such as public transportation, by providing real-time information on schedules and routes and integrating with local car-sharing services.

### 1.2 Methodology
Our brainstorming session followed a structured divergent-convergent approach taught in class. The process unfolded in three distinct phases:
Phase 1: Individual Ideation (Divergent Thinking)
Each team member was tasked with generating two smart feature ideas that could leverage mobile capabilities to solve the sustainable campus transportation problem. This individual brainstorming phase lasted approximately 20 minutes, during which we focused on quantity over quality, avoiding any premature judgment of ideas.
The key instruction was to think about features or innovative—ideas that would genuinely differentiate our solution from existing ride-sharing apps like Uber or DiDi. We specifically focused on mobile-specific capabilities: sensors, APIs, context-awareness, and automation.


Phase 2: In-Class Discussion with Professor (Convergent Thinking)
We brought all 10 generated ideas to class and worked through them collaboratively with our professor's guidance. During this session, the professor helped us evaluate each idea and complement it.

Phase 3: Final Selection
After mapping our ideas to these categories, the professor guided us to select features that:

Address real pain points from our Interviews
Are technically feasible within our semester timeline
Differentiate us from generic ride-sharing apps
Leverage the university context specifically

### 1.3 Generated Ideas

List and briefly describe the main ideas generated during the brainstorming process.

- **Idea 1: Weather-Aware Smart Scheduling**  
  The app integrates with real-time weather APIs (such as OpenWeatherMap) to automatically adjust ride recommendations, pricing transparency, and proactive notifications based on current and forecasted weather conditions. This feature recognizes that in Bogotá, weather dramatically impacts transportation decisions—when it rains, public transit becomes overcrowded, and students who normally bike or walk suddenly need rides.
  
  **How it works technically:**
  - **Automatic Weather Monitoring:** The app queries OpenWeatherMap API every 30 minutes for Bogotá's weather forecast
  - **Demand Prediction Algorithm:** Historical data correlates weather patterns with ride demand (e.g., rain = 40% increase in ride requests)
  - **Proactive Notifications:**
    - To passengers: "Heavy rain forecasted tomorrow 7-9 AM. Ride demand will be high. Pre-book your ride now?"
    - To drivers: "Rain forecasted tomorrow morning. Expected high demand. Consider offering rides for premium pricing."
  - **Dynamic Availability Display:** Shows predicted wait times based on weather-adjusted demand

- **Idea 2: Conversational AI Assistant for Route Optimization**  
  The application includes a conversational AI chatbot that provides personalized mobility suggestions based on the user's current context. This assistant helps users evaluate available transportation alternatives by considering factors such as location, time constraints, weather conditions, and personal preferences. Instead of forcing users to manually compare options across multiple apps, the chatbot guides decision-making through natural language interaction, reducing uncertainty and decision fatigue during daily commuting.
  
  **How it works technically:**
  - **Natural Language Processing:** Uses Dialogflow to understand queries like "I need to get to campus by 2 PM, what's my best option?"
  - **Context-Aware Recommendations:** Considers current location (GPS), time constraints, weather forecast, and available transportation modes (carpooling, TransMilenio, SITP, walking)
  - **Multi-Modal Comparison:** Presents options with trade-offs: "Option 1: Carpool with Juan (fastest, $12,000). Option 2: TransMilenio + 10 min walk (cheapest, $3,500). Option 3: Wait 20 min for next carpool (balanced)"
  - **Proactive Assistance:** Sends alerts when usual routes are disrupted: "Heavy traffic on your normal route. Suggest alternative via Calle 100? Saves 15 minutes"
  - **Learning User Preferences:** Remembers past choices to improve future suggestions (e.g., if user consistently prefers cost over speed, prioritize cheaper options)

- **Idea 3: Smart Matching Algorithm - Intelligent Carpooling Recommendations**  
  The app employs a machine learning-powered matching algorithm that analyzes multiple compatibility factors to suggest optimal carpooling matches. Beyond simple route and time coordination, the system evaluates behavioral patterns, social connections within the university, preferences, and historical ratings to create personalized carpooling experiences that increase satisfaction and reduce friction in shared rides.
  
  **How it works technically:**
  - **Multi-Factor Analysis:** Evaluates route/schedule compatibility, preference alignment (music, conversation style, temperature), social graph (shared classes, mutual friends), and behavioral scoring (punctuality, ratings, response time)
  - **Personalized Match Ranking:** Results ranked by compatibility score (0-100%): "Andrea (98% match) - Systems Engineering classmate, prefers indie music like you, 3 previous rides with 5★ ratings"
  - **Gender-Based Safety Filters:** Optional setting allowing female students to filter for female drivers/passengers, addressing safety concerns from interviews
  - **Continuous Learning:** Tracks which matches result in completed rides vs. cancellations, analyzes post-ride ratings to refine predictions
  - **Automated Suggestions:** Proactive notifications: "You usually ride with Andrea on Wednesdays. She just posted availability for tomorrow 7 AM. Reserve now?"

- **Idea 4: Comprehensive Gamification System - Social Carpooling Score**  
  The application implements a gamification system that incentivizes sustainable transportation behaviors and rewards reliability through points, badges, leaderboards, and tangible benefits. Users earn rewards for trip completion, punctuality, high ratings, and environmental impact, transforming carpooling from a transactional service into an engaging community experience that motivates continued participation.
  
  **How it works technically:**
  - **Point System:** Earn points for completed rides (+10), punctuality (+5), 5-star ratings (+15), environmental impact (+3 per km shared), referrals (+50), and consistency streaks (multipliers for consecutive weeks)
  - **Badge & Achievement System:** Unlock badges like Eco-Warrior (100 trips), Reliable Rider (50 on-time pickups), Community Builder (25 different companions), Road Scholar (1000 km carpooled)
  - **Tiered Reputation Levels:** Bronze/Silver/Gold/Platinum tiers unlock progressive benefits: priority queue access, enhanced profile visibility, discounted zone pricing (-10% for Gold), and exclusive features
  - **Leaderboard & Social Competition:** Weekly top carpoolers, faculty/department competitions, environmental impact tracking, friend comparisons
  - **Penalty System:** Negative points for late cancellations (-20), no-shows (-50), low ratings (-10), with temporary suspension below -100 points
  - **Tangible Rewards:** University partnerships offer cafeteria discounts, library credits, gym membership discounts, monthly prize drawings for top users

- **Idea 5: Queue Priority System with Smart Balance Management**  
  Building on the reputation system, this feature implements queue-based ride allocation during high-demand periods where users with higher reliability scores receive priority access. The system also manages trip formation and sends intelligent balance notifications to ensure users have sufficient funds for confirmed rides, eliminating payment friction and reducing no-shows.
  
  **How it works technically:**
  - **Priority Queue Algorithm:** During peak demand (rain, events), requests sorted by 60% reputation score + 25% request time + 15% urgency flags. Users see position: "You are #3 in queue. Your Gold status moved you up 5 positions"
  - **Automatic Trip Formation:** When driver posts availability, system automatically selects highest-scored compatible passengers from waiting queue and forms trip group
  - **Balance Notification Sequence:** Automated alerts at 24h, 12h, and 2h before ride: "Your ride with Juan tomorrow 7 AM is confirmed. Current balance: $8,000. Trip cost: $12,000. Please recharge $4,000"
  - **Auto-Hold & Payment:** System places hold on balance when ride confirmed, automatically processes payment when ride completes (detected via geofencing at campus arrival)
  - **Smart Recharge Recommendations:** System learns weekly ride frequency and suggests optimal amounts: "You typically take 8 rides/week (~$96,000). Recommended recharge: $80,000 for next week"


### 1.4 Evidence
<img width="777" height="142" alt="image" src="https://github.com/user-attachments/assets/a3e4c64b-7e9c-4f06-a523-9c6005b2372a" />


<img width="780" height="215" alt="image" src="https://github.com/user-attachments/assets/3bd1a38e-44aa-4fda-8136-7d61d4ac8c3e" />


---

## 2. Idea Selection

From the MS2 deliverable, we had 4 different problems with feasible solutions. However, to decide which was the optimal to develop, we used the converge and diverge strategies.

### 2.1 Divergence

This stage started with the MS2 deliverable, and the 4 problems described in there. During this stage we prioritized quantity over quality, without taking into account yet which one was more suitable for the project. 

### 2.2 First Convergence
 
With the 4 problems totally defined, taking into account factors such as feasibility, interesting and suitable for the time of the semester, the members of the group voted for Fair Ride Price and Sustainable transportation on university campus.

### 2.3 Second Convergence

To decide between the 2 resulting problems, we followed the class instructions for the MS2 and we made the brainstorm process (the complete process can be found on the [MS2 deliverable on Section 6](https://github.com/MovilesGN01/G1-Wiki/wiki/MS2#6-brainstorming-process-and-solutions)) to detect possible features that solve the problems, and then we classified them in the next groups to evaluate the solution: **The Rational Choice, The Most Likely to Delight, The Darling and The Long Shot**. With this classification, the team justified that due to the scope of the class, a solution with more **Rational** and **Most Likely to Delight**, and less **Long Shot** features was more suitable for the project of the semester. 

Fair Ride Price had a lot of Long Shot features that led the team to feel like the scope of the class would not be enough, and there would not be enough time to make a meaningful solution to the users. On the other hand, for Sustainable transportation on university campus the team concluded that the Rational Choices were meaningful solutions to the problem that the users although they knew would be basic functionalities, they would love them anyway. In addition, the situations resulted from the interviews gave the insights to also conclude that a solution for sustainable transportation on the university would bring a significant value to the community.


### 2.4 Selected Idea
The selected idea for the semester project is a university-based carpooling application that connects students traveling to and from campus within a trusted academic community.

### 2.5 Justification
This idea was chosen because it showed the highest balance between feasibility and impact. User research revealed recurring pain points related to transportation cost, reliability, and safety. Compared to other alternatives, the selected solution directly addresses these issues while remaining technically achievable within the course scope and timeline.

---

## 3. XY Empathy Maps

> Each empathy map corresponds to a **different prospective user** and follows the **official course template**.

### 3.1 Empathy Map 1 – Daniel Alfonso Rudas Bohorquez

- **User: Naomy Moreno**

**Situation description**

This empathy map describes Naomi’s **daily commuting routine** to and from University under normal conditions. It focuses on her usual experience using Transmilenio, including overcrowding, discomfort, and the strategies she has developed over time to adapt to an unreliable transportation system. The map captures how she navigates her routine commute despite these challenges.


> **Empathy Map:** [Empathy Map 1](https://www.canva.com/design/DAHAa02bkCM/xeWmX4--4ih1UaxPa-IjHg/edit)

---

### 3.2 Empathy Map 2 – Edward Camilo Sánchez Novoa

- **User: Naomy Moreno**

**Situation description**

This empathy map represents a **different situation**, where Naomi reflects on whether her current commuting strategy is sustainable after repeatedly experiencing transportation uncertainty. Instead of focusing on a specific trip, this map explores her thoughts, emotions, and behaviors when considering whether to change her commuting habits or continue adapting to an unreliable system.


> **Empathy Map:** [Empathy Map 2](https://www.canva.com/design/DAHAlJ_iiVU/h8oXYVelZrWJEVBsBnas5A/edit?utm_content=DAHAlJ_iiVU&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)


---

### 3.3 Empathy Map 3 – Carlos Daniel Santoyo Sanchez

- **User: Daniel Cardozo**

**Situation description**

This empathy map represents the situation of a university student at Universidad de los Andes who reflects on his daily commuting experience after repeatedly facing overcrowded public transportation, safety concerns, and uncertainty in ride availability. Rather than focusing on a single trip, the map captures his thoughts, emotions, and behaviors as he evaluates whether to continue relying on informal carpooling and public transportation or switch to a more structured and secure carpooling solution within the university community.

The situation highlights how recurring stress, lack of predictability, and safety considerations influence his motivation to seek a more comfortable and reliable transportation alternative, even if sustainability is a secondary concern compared to practicality and security.

> **Empathy Map:** [Empathy Map 3](https://www.canva.com/design/DAHAkkSjoDQ/qE0pbaLSKqNLHLDAr29CPw/edit?utm_content=DAHAkkSjoDQ&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

### 3.4 Empathy Map 4 – Andres Felipe Garcia

- **User: Daniel Cardozo**

**Situation description**

This empathy map represents the planning moment that occurs the evening before Daniel Cardozo's afternoon commute to Universidad de los Andes. It is Monday evening at 9 PM, and he needs to attend classes Tuesday afternoon starting at 2 PM. He opens the informal carpooling WhatsApp group to check if anyone is offering rides for Tuesday afternoon from his neighborhood to campus. After scrolling through recent messages, he realizes there are no available seats for the time window he needs (around 12:30 PM - 1:30 PM departure). He now faces the decision of what to do: should he keep checking the group periodically hoping someone posts availability, or should he accept that he'll need to use public transportation and start planning that route instead?
Unlike empathy map 3 which captures post-experience reflection about whether to change his overall transportation approach, this map captures Daniel Cardozo's pre-commute planning anxiety and decision-making process—the mental and emotional load that happens every single evening as he tries to coordinate the next day's transportation. This situation highlights how the lack of structured, predictable carpooling creates ongoing cognitive stress and forces daily logistical problem-solving, even during personal time that should be used for rest or study.

> **Empathy Map:** [Empathy Map 4](https://www.canva.com/design/DAHAmNjzHUM/fH2XEkhI783OX0B1pXXABA/edit?utm_content=DAHAmNjzHUM&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

### 3.5 Empathy Map 5 – Juan Sebastian Ojeda Romero 

- **User: Darwin Torres**

**Situation description**

This empathy map represents a typical day in the life of Darwin, a student who mainly uses carpooling services via WhatsApp groups to commute to campus, but also uses public transport only when is really necessary (because he does not like it). This map shows his gratification on using a service that adapts to his budget that also is secure, but also shows his dissatisfaction with the discomfort of using WhatsApp groups to ask for carpooling services, and some difficulties on the process itself.

> **Empathy Map:** [Empathy Map 5](https://www.canva.com/design/DAHAjHsq8rs/np8rMKWD6F3NeCSruX2CnQ/edit?utm_content=DAHAjHsq8rs&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

## 4. YX Personas

> Personas are derived from the empathy maps, following the **C2 workshop template**.

### 4.1 Persona 1 – Student Passenger

This persona represents a Uniandes undergraduate student who relies mainly on public transportation to commute to campus. She values predictability and simplicity in her daily routine, as frequent delays, overcrowding, and route disruptions directly affect her academic schedule and stress levels. Although she is open to alternative transportation options, she tends to avoid solutions that require excessive coordination or uncertainty, preferring reliable and low-effort ways to move within the university context.

> [Persona 1](https://drive.google.com/file/d/1pJqbgzzL4ghrJzg6HGXLVYTDH8lBNzvz/view?usp=sharing)

---

### 4.2 Persona 2 – Student Driver

This persona represents a Uniandes undergraduate student who commutes daily to campus using his own car. He is motivated to reduce commuting costs and avoid driving alone, but is cautious about offering carpooling due to the lack of structured coordination and fear of losing control over his schedule. Reliability and clear expectations are essential for him, as any delay can impact his academic responsibilities. A trusted, university-based environment would make carpooling a more viable and attractive option for this profile.

> [Persona 2](https://uniandes-my.sharepoint.com/:b:/g/personal/af_garciag1_uniandes_edu_co/IQDbW6JkuSVnRrciEvG_2HrUASxyYbcHrHGk7DUFaAmgkoA?e=Pgvf1U)


---

## 5. Solution Description

### 5.1 Problem Summary

With universities having a large number of students commute daily to the campus, the usage of individual transportation contributes to large carbon footprint and traffic congestion. In addition, many students are searching for transportation methods that can offer security, comfort, and a low impact on their budget.

### 5.2 General description
The proposed solution is a carpooling application designed to improve access to transportation options. The app provides a centralized and user-friendly platform where students can offer and request shared rides within the university community, thereby replacing the informal and inefficient coordination methods such as WhatsApp groups. This approach is focused on the trust and safety of the students, by limiting the access of the app to users that only have the official e-mail.

The application works as a real-time display of nearby and upcoming ride options. Drivers can publish ride offers indicating date, time, route, and available seats, while passengers can browse from the list of available offers and select the option that best fits their needs in terms of schedule, cost, and preferences.

Furthermore, with the aim of enhance decision-making and usability, the app incorporates smart features that adapt to the users’ context. Weather-aware scheduling adjusts ride recommendations and availability based on real-time and forecasted weather conditions, recognizing that rain and adverse weather significantly increase demand for motorized transport in cities like Bogotá. Additionally, a conversational AI assistant helps users compare transportation alternatives—such as carpooling versus public transport—based on time constraints, location, weather, and personal preferences.

The platform also includes an intelligent matching system that recommends carpooling partners by analyzing route compatibility, schedules, preferences, social connections within the university, and past behavior. Moreover, to encourage sustained use and responsible behavior, the app integrates a gamification and reputation system that rewards punctuality, reliability, and environmentally friendly actions through points, badges, and tangible university-related benefits.

In addition, during periods of high demand, a queue priority system ensures fair and efficient ride allocation by considering user reputation and urgency, while smart balance management minimizes cancellations and no-shows by handling payment notifications and confirmations automatically.

Moreover, the application places special emphasis on safety, particularly for female users due to the actual conditions on social security. Female passengers are allowed to know whether other women are part of the ride, and if any of them feels vulnerated by any user, they can use an emergency button to alert the authorities.

Finally, this application focuses on the commodity of the user. With the aforementioned features, the app can ease the students lives by offering a coordinated and personalized carpooling system, giving them matching rides based on necessities, preferences and demand. It can also highly impact on the reduction of carbon footprint by offering joint transportation, and encouraging students to take more environmentally friendly transportation options. 