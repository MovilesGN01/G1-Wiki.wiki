## 1. Brainstorming Process

### 1.1 Context
Brief description of the problem space explored during the brainstorming session and how it relates to the findings from MS2.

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

- **User: Daniel Santoyo**

**Situation description**

This empathy map represents the situation of a university student at Universidad de los Andes who reflects on his daily commuting experience after repeatedly facing overcrowded public transportation, safety concerns, and uncertainty in ride availability. Rather than focusing on a single trip, the map captures his thoughts, emotions, and behaviors as he evaluates whether to continue relying on informal carpooling and public transportation or switch to a more structured and secure carpooling solution within the university community.

The situation highlights how recurring stress, lack of predictability, and safety considerations influence his motivation to seek a more comfortable and reliable transportation alternative, even if sustainability is a secondary concern compared to practicality and security.

> **Empathy Map:** [Empathy Map 3](https://www.canva.com/design/DAHAkkSjoDQ/qE0pbaLSKqNLHLDAr29CPw/edit?utm_content=DAHAkkSjoDQ&utm_campaign=designshare&utm_medium=link2&utm_source=sharebutton)

---

<!-- Add more empathy maps if required by group size -->

---

## 4. YX Personas

> Personas are derived from the empathy maps and interviews, following the **C2 workshop template**.

### 4.1 Persona 1 – Student Passenger

- **Age:** 23  

- **Occupation / Context:**  
  Undergraduate student at Universidad de los Andes. Commutes daily to campus from home and occasionally stays late due to classes, sports practice, or group work.  

- **Goals:**  
  Arrive on time to classes every day, reduce commuting costs, and have a reliable transportation option within the university community.  

- **Motivations:**  
  Save money compared to ride-hailing apps, travel with people from Uniandes he can trust, and avoid the uncertainty of public transportation.  

- **Frustrations / Pain points:**  
  Unpredictable delays in public transportation, traffic congestion, sudden road closures, and lack of affordable transportation options during peak hours.  

- **Needs:**  
  A safe, reliable, and low-cost transportation alternative, with clear pickup times, trusted drivers, and routes aligned with university schedules.  

- **Relation to the problem:**  
  Daniel frequently experiences uncertainty and delays when commuting to campus. A university-based carpooling app would directly address his need for reliable, safe, and affordable transportation within a trusted academic community.

> [Persona 1](https://drive.google.com/file/d/1YTnrqfEaitaC7qmrAyI4AXhviKyojS1u/view?usp=sharing)

---

### 4.2 Persona 2 – Student Driver

(Content following the same template)

> [Persona 2](link_to_image)

---

<!-- Add more personas if required by group size -->

---

## 5. Solution Description

### 5.1 Problem Summary
Briefly restate the selected problem, supported by i
