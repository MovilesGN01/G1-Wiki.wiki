# MS6 - Detailed Description (Optional Deliverable)

## 1. Value Proposition
The following solution focuses on a single, well-defined idea to understand the core value proposition for the university community.

### 1.1 For Students and Staff
* **A trusted and university-verified commuting network:** Ensuring all users belong to the institutional community.
* **Reduced stress:** A more comfortable alternative compared to overcrowded public transportation.
* **Transparency:** Predictable and transparent pricing for every trip.
* **Safety:** Improved security through identity verification and integrated emergency tools.
* **Efficiency:** Easier coordination than existing informal chat-based carpooling groups.

**Core Value:** A safe, reliable, and structured way to commute within the university community.

### 1.2 For Drivers
* **Cost-sharing:** Easily split fuel and vehicle maintenance expenses.
* **Verified passengers:** Drive only with members of the Uniandes community.
* **Automation:** Automated recurring ride coordination to save time.
* **Frictionless:** Greatly reduced coordination effort compared to manual messaging.

**Core Value:** Safely monetize unused vehicle capacity within a trusted network.

### 1.3 For the University
* **Congestion relief:** Reduced vehicle pressure and traffic around campus.
* **Sustainability:** Promotion of eco-friendly and sustainable mobility practices.
* **Wellbeing:** Improved student mental health and better punctuality for classes.
* **Data Insights:** Potential access to anonymized commuting insights for future planning.

**Core Value:** A structured mobility solution aligned with sustainability and community wellbeing objectives.

---

## 2. UI/UX Design Aspects

### 2.1 Color Palette & Rationale
The application uses a clean and professional color scheme, prioritizing legibility and institutional trust.

<img width="1308" height="542" alt="image" src="https://github.com/user-attachments/assets/5129e87d-455d-4e03-b84c-258ebab097a7" />

* **Primary Blue:** `#1F5DFF` - Used for primary actions, buttons, and branding to convey reliability.
* **Pure White:** `#FFFFFF` - The main background color to ensure a clean, modern interface.
* **Secondary Grays & Accents:**
    * `#555555` / `#111111`: Primary and secondary text for high contrast.
    * `#E5E7EB` / `#F8FAFC`: Subtle borders and background variations.
    * `#94A3B8`: Muted details and placeholders.

### 2.2 Typography (Fonts)
* **Main Font:** **Poppins** - Selected for its geometric clarity and modern aesthetic, ensuring high readability across all mobile screen sizes.

### 2.3 Icons and Images
The application utilizes a consistent set of core icons for primary navigation:
* **Home:** Represents the main dashboard and overview.
* **Rides:** Visualizes the route and trip management.
* **Community:** Represents the verified network of users.
* **Profile:** Access to personal settings and verification status.

**Quality:** All assets are high-resolution to ensure clarity across different screen densities, strictly avoiding pixelation.

### 2.4 UI Prototype
The interactive prototype illustrates the end-to-end user journey, from ride discovery to completion.

**Prototype Link:** [Prototype ](https://www.figma.com/proto/lq9Spx9QaQ5XfgHKj3K2pL/UniRide?node-id=26-705&p=f&t=B0GlCIWkKoHjNVJu-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=26%3A705)

### 2.5 Navigational Patterns
The application follows a **hierarchical and task-oriented navigation structure** designed for high efficiency in a mobile environment.

* **Primary Navigation (Bottom Navigation Bar):** Provides persistent access to Home, Rides, Community, and Profile. This pattern adheres to the "Rule of Thumb," keeping the most frequent actions within easy reach to allow for seamless one-handed use.
* **Modular Dashboard:** The Home screen uses a card-based layout to categorize user intents (Search, Alternatives, Recurring Rides), allowing users to jump directly into specific workflows without navigating deep menus.
* **Linear Process Flows:** Critical tasks like **Identity Verification** (NFC/Email) and **Ride Check-in** utilize a sequential linear navigation (stepper-like flow). This minimizes cognitive load by presenting one decision at a time and preventing users from getting lost in complex sub-menus.
* **Contextual Modals and Overlays:** High-priority actions, such as the "Emergency Assistance" or "Message Driver" buttons, use contextual overlays to keep the user within their current task's context while providing essential secondary tools.

