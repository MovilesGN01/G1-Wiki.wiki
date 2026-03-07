# MS7 - Detailed Description (Mandatory Deliverable)

# 1: Complemented Value Proposition

UniRide has 3 main smart features, and each one amplifies the value proposition in a specific way.

## How do Smart Features generate value?

### 1. Weather-Aware Smart Scheduling
* **The Concept:** The integration with OpenWeatherMap turns a common problem in Bogotá (unpredictable rain) into a competitive advantage. Instead of the user finding out late that public transport is full, the app predicts the demand and lets them secure a seat the night before.
* **The Value:** It changes the uncertainty of Bogotá's transport into predictability: the user gets to class on time even if it rains, without stress. For drivers, the early demand information allows them to offer rides when they are most profitable. The platform, in turn, reduces last-minute cancellations by matching supply and demand before the weather event happens.

### 2. Conversational AI Assistant (Dialogflow)
* **The Concept:** The chatbot removes the friction of manually comparing transport options across multiple apps. A user who needs to arrive at 2 PM receives in a single interaction: which option is faster, which is cheaper, and how well it matches their preference history.
* **The Value:** It reduces the daily cognitive load on the student, increases adoption (fewer barriers to start using carpooling), and by learning user preferences, it increases long-term retention.

### 3. Smart Matching Algorithm (ML)
* **The Concept:** The algorithm goes beyond matching by route/schedule: it considers social connections within Uniandes, behavior history, and music/interaction preferences.
* **The Value:** It increases the rate of completed rides (more compatible matches = fewer cancellations), improves the subjective experience of the shared ride, and creates network effects within the university community that are hard to copy for generic apps like Uber.

---

## How do CAS Features (Context-Aware Services) generate value?

UniRide is inherently context-aware in 4 dimensions:

### 1. Location Context (GPS + Geofencing)
* **The Concept:** The system detects when a ride arrives at the campus using geofencing and processes the payment automatically, without the user having to do anything. 
* **The Value:** Payments without social friction. It removes the awkwardness of post-ride payment between people who know each other, which was one of the biggest blocks for informal carpooling.

### 2. Time Context (Recurring Schedules)
* **The Concept:** The app learns the user's schedule patterns (Monday/Wednesday/Friday 7:30 AM) and automates the coordination without needing manual interaction every day. 
* **The Value:** Carpooling stops feeling like a coordination task and becomes as predictable as TransMilenio, but more comfortable.

### 3. Identity and Community Context (Uniandes NFC)
* **The Concept:** NFC verification with the university ID creates a verifiable context of trust. The system knows that all users belong to the same institution, which allows features that are impossible in generic apps: gender restrictions, visibility of major/faculty, and institutional verification badges.
* **The Value:** It solves the perceived security problem that prevents many students (especially women) from using carpooling.

### 4. Security Context (Emergency Button + Audio Recording)
* **The Concept:** The emergency button is context-aware: it reacts the exact moment the user activates it, shares real-time location, and saves forensic evidence (encrypted audio, GPS log). 
* **The Value:** It turns a perception of risk into an operational guarantee, which expands the potential market of the app to users who would otherwise never use carpooling.

# 2. Native Prototype Implementation

At this stage, the UI/UX elements defined previously (color palette, typography, icons, navigation patterns, and design system) were implemented in the **native prototype**.

Since the team consists of **5 members**, a total of **10 implemented views** are required.

- **6 views implemented in Swift (iOS)**
- **4 views implemented in Dart (Flutter)**

These implementations follow the previously defined design system, including:
- **Color palette**
- **Typography (Poppins)**
- **Iconography**
- **Reusable UI components**
- **Navigation patterns**
- **Consistent layout and spacing**

---

## Swift Native Implementation (iOS)

**Repository:** [Link](https://github.com/MovilesGN01/GN1-Swift.git)

### 1. Home View - Edward Camilo Sánchez Novoa

**Description**

The Home screen acts as the main entry point of the application.  
It allows users to quickly plan their commute and explore transportation options.

**Implemented UI Elements**

- User greeting header with avatar
- Verified student badge
- Weather indicator
- Commute planning card
- Alternative transportation options
- Recurring rides section
- Floating chatbot assistant
- Bottom navigation bar

**Navigation Pattern**

This screen is part of the **Tab Navigation system**, allowing users to move between major sections of the application.

**Screenshot**

<img width="300" alt="image" src="https://github.com/user-attachments/assets/b7e59985-92bd-4a06-85fb-31443f4acd3e" />

---

### 2. Chatbot View - Edward Camilo Sánchez Novoa

**Description**

The Chatbot interface provides users with an assistant that helps them plan their commute and explore transportation options.

The chatbot is accessible globally through the **floating chatbot button** present in the main navigation layout.

**Implemented UI Elements**

- Chat header
- Assistant welcome message
- Scrollable chat message area
- Message input field
- Send message button
- Modal presentation pattern

**Navigation Pattern**

- Opened via **floating chatbot button**
- Presented as a **modal sheet**
- Accessible from any tab

**Screenshot**

<img width="300" alt="image" src="https://github.com/user-attachments/assets/3563c4f1-2fec-428c-a990-bdb9a55cf1a0" />

---

### 3. Ride Details Pre-Departure - Juan Sebastian Ojeda Romero

**Description**

The Ride screen lets users to access to the list of trips they have scheduled. When accessing to the details of one of the scheduled trips, the user can see the departure details.

**Implemented UI Elements**

- Navigation/Header
- Ride Information Card
- Participants Section
- Primary Action Button

**Navigation Pattern**

This view can be accessed via the Ride screen, which can be found on the tab navigation system.

**Screenshot**

<img width="222" height="507" alt="image" src="https://github.com/user-attachments/assets/2eeda306-4e97-405f-b72c-32ba5e04470e" />
 
**Clarification**

This view is a final mockup, and is presented as an alternative to the native prototype.

---

### 4. Ride in Progress - Juan Sebastian Ojeda Romero

**Description**

The Ride in progress screen appears when a driver confirmed the departure of a ride, and its purpose is to show the details of the trip.

**Implemented UI Elements**

- Back Button
- Ride Header
- Map View
- Ride Status Card
- Emergency Button

**Navigation Pattern**

This view is shown to the user automatically when the driver confirms the departure. The user may also exit this view, and return to it by pressing the details of a ride via Ride button on the tab navigation system.

**Screenshot**

<img width="223" height="506" alt="image" src="https://github.com/user-attachments/assets/e98f2edc-adec-459a-93df-afa53b9417b2" />

**Clarification**

This view is a final mockup, and is presented as an alternative to the native prototype.

---

### 5. 
---

### 6. 

---

## Dart Native Implementation (Flutter)

**Repository:** [Link](https://github.com/MovilesGN01/GN1-Dart.git)

### 7. Login View - Andres Felipe Garcia

**Description**
Entry point of the app. Users log in using their institutional Uniandes email.

**Implemented UI Elements**
- App logo and tagline
- Email field with @uniandes.edu.co placeholder
- Password field with visibility toggle
- Login button
- Register button
- Validation SnackBar for non-institutional emails

**Navigation Pattern**
On successful login, navigates to the Home screen using GoRouter (`/home`).

**Screenshot**

<img width="300" alt="image" src="https://github.com/user-attachments/assets/0026f790-9711-4f69-8d2d-f048e69577fc" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/538803a2-0f11-4583-9427-ee7258a21311" />


---

### 8. Home View - Andres Felipe Garcia

**Description**
Main dashboard where users can plan their commute and explore transportation options.

**Implemented UI Elements**
- User greeting header with avatar and verified student badge
- Weather chip (temperature + condition)
- Weather alert banner (CAS feature)
- Commute planning card with FROM/TO fields and departure time picker
- Explore Alternatives horizontal scroll (Carpool, University Bus, Walk & Transit)
- Available Now horizontal scroll with ride cards
- Recurring Rides section
- Floating chatbot button
- Bottom navigation bar

**Navigation Pattern**
Part of the Tab Navigation system. Start Search and Carpool buttons navigate to the Available Rides screen (`/rides`).

**Screenshot**

<img width="300" alt="image" src="https://github.com/user-attachments/assets/fc5bb8e1-74e1-442f-98f8-84019566acd5" />
<img width="300" alt="image" src="https://github.com/user-attachments/assets/c28dd353-9fa9-4d9a-9704-a6ac3a9d22a8" />


---

### 9. Available Rides View - Andres Felipe Garcia

**Description**
Shows the list of available rides matching the user's route and filters.

**Implemented UI Elements**
- Route summary card (FROM / TO + departure time picker + Search button)
- Filter chips (High Reliability, Female Driver, 4.5+ Rating)
- Ride cards with driver info, rating, route, ETA, price and seat count
- Driver badges (High Reliability in green, Female Driver in purple)
- Urgent seat indicator in red for rides with 1 seat left
- Reserve button with SnackBar confirmation

**Navigation Pattern**
Accessed from the Home screen. Back button returns to Home (`/home`).

**Screenshot**

<img width="300" alt="image" src="https://github.com/user-attachments/assets/13b69591-7038-458c-9ecf-70b15da62556" />


### 10. NFC view - Daniel Alfonso Rudas Bohorquez

**Description**

Shows the implementation of NFC as a sensor to detect the student's licence.

**Implemented UI Elements**

- Status bar
- Screen header
- NFC Icon
- Instruction Title and Instruction Text
- NFC Validation area with circular interaction area

**Screenshot**

<img width="326" height="665" alt="image" src="https://github.com/user-attachments/assets/c89a18a5-0243-4740-9480-42c1ebfe81f9" />

### 11. Ride Details - Daniel Alfonso Rudas Bohorquez

**Description**

This view shows the ride details such as the driver's information and trip summary.

**Screenshot**

<img width="323" height="661" alt="image" src="https://github.com/user-attachments/assets/e929bae1-5b76-4272-9a7c-47aeeac93c31" />


---

## Design System Integration

All implemented views follow the previously defined UI/UX system:

**Color Palette**

Primary Brand Color  
Used for buttons, navigation highlights, and primary actions.

**Typography**

Font: **Poppins**

Used with different weights to create visual hierarchy:
- Bold → Titles
- SemiBold → Section headers
- Regular → Body text

**Icons**

Icons follow Apple's **SF Symbols** system, ensuring visual consistency across the application.

**Reusable Components**

The prototype implements several reusable UI components such as:

- `HeaderView`
- `CommuteCard`
- `ServiceCard`
- `RecurringRideCard`
- `LocationRow`
- `ChatBotButton`
- `WeatherBadge`

These components ensure **modularity, scalability, and UI consistency** across the app.

**Navigation Pattern**

The app uses a **Tab Navigation structure** for the main sections:

- Home
- Rides
- Community
- Profile

Additionally, global actions such as the chatbot are accessible through **floating UI elements**.