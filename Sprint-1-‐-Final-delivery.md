# Scenarios - UniRide 

## FUNCTIONAL SCENARIOS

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

## QUALITY SCENARIOS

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
