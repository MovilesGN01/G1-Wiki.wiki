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

- **Idea 1:** The app integrates with real-time weather APIs (such as OpenWeatherMap) to automatically adjust ride recommendations, pricing transparency, and proactive notifications based on current and forecasted weather conditions. This feature recognizes that in Bogotá, weather dramatically impacts transportation decisions—when it rains, public transit becomes overcrowded, and students who normally bike or walk suddenly need rides.

  How it works technically:

  - **Automatic Weather Monitoring:** The app queries OpenWeatherMap API every 30 minutes for Bogotá's weather forecast

  - **Demand Prediction Algorithm:** Historical data correlates weather patterns with ride demand (e.g., rain = 40% increase in ride requests)

  - **Proactive Notifications:**
    - To passengers: "Heavy rain forecasted tomorrow 7-9 AM. Ride demand will be high. Pre-book your ride now?"
    - To drivers: "Rain forecasted tomorrow morning. Expected high demand. Consider offering rides for premium pricing."

  - **Dynamic Availability Display:** Shows predicted wait times based on weather-adjusted demand

- **Idea 2:** The application includes a conversational assistant that provides personalized mobility suggestions based on the user’s current context. This chatbot helps users evaluate available transportation alternatives by considering factors such as location, time constraints, disruptions, and personal preferences. Instead of forcing users to manually compare options, the chatbot guides decision-making by suggesting the most convenient and reliable routes or alternatives for each situation, helping reduce uncertainty and stress during daily commuting.

- **Idea 3:**

- **Idea 4:**

- **Idea 5:** To encourage responsible and reliable carpooling behavior, the app assigns students a reputation score derived from their past trips. This score unlocks different advantages, such as priority access to rides during high-demand periods, creating an incentive structure that benefits both drivers and passengers while strengthening trust within the university community.

### 1.4 Evidence
<img width="777" height="142" alt="image" src="https://github.com/user-attachments/assets/a3e4c64b-7e9c-4f06-a523-9c6005b2372a" />


<img width="780" height="215" alt="image" src="https://github.com/user-attachments/assets/3bd1a38e-44aa-4fda-8136-7d61d4ac8c3e" />


---

## 2. Decision Process

### 2.1 Convergence Strategy
Explain the technique used to converge and select one idea (e.g., voting, decision matrix, feasibility vs impact, etc.).

### 2.2 Selected Idea
Clearly state which idea was selected for the semester project.

### 2.3 Justification
Explain why this idea was chosen over the others, based on the applied decision technique and insights from interviews, empathy maps, and journey maps.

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


## 4. YX Personas

> Personas are derived from the empathy maps, following the **C2 workshop template**.

### 4.1 Persona 1 – Student Passenger

This persona represents a Uniandes undergraduate student who relies mainly on public transportation to commute to campus. She values predictability and simplicity in her daily routine, as frequent delays, overcrowding, and route disruptions directly affect her academic schedule and stress levels. Although she is open to alternative transportation options, she tends to avoid solutions that require excessive coordination or uncertainty, preferring reliable and low-effort ways to move within the university context.

> [Persona 1](https://drive.google.com/file/d/1YTnrqfEaitaC7qmrAyI4AXhviKyojS1u/view?usp=sharing)

---

### 4.2 Persona 2 – Student Driver

This persona represents a Uniandes undergraduate student who commutes daily to campus using his own car. He is motivated to reduce commuting costs and avoid driving alone, but is cautious about offering carpooling due to the lack of structured coordination and fear of losing control over his schedule. Reliability and clear expectations are essential for him, as any delay can impact his academic responsibilities. A trusted, university-based environment would make carpooling a more viable and attractive option for this profile.

> [Persona 2](link_to_image)


---

## 5. Solution Description

### 5.1 Problem Summary
Briefly restate the selected problem, supported by i
