# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** Primary user: the real-time fleet coordinator, meaning dispatchers and dispatch supervisors at regional delivery fleets who make time-sensitive routing decisions while trucks are moving.
- **Goal, what is this user ultimately trying to achieve?:** Make the right reassignment or reroute call within seconds, so every time-sensitive delivery arrives inside its window and nothing falls through the cracks.
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** In a time-critical reassignment, RouteLogic makes Dana navigate a module menu, load a heavy view, and fill out audit-oriented fields before she can act, so she abandons the product mid-decision and finishes the job in Google Maps, a spreadsheet, and a text thread.
- **External tools, the outside platforms or tools the user is forced to use:** Google Maps/Waze for live traffic, a personal spreadsheet for routes and driver contacts, SMS/WhatsApp and phone for driver and customer communication, and a whiteboard for open exceptions.
- **The process, the 3 to 5 manual steps the user takes to get the job done:** (1) Take the driver's call and hold the exception in memory. (2) Check traffic in Google Maps. (3) Look up the nearest driver in a personal spreadsheet. (4) Text the driver and call the hospital. (5) Update the whiteboard or sheet, and log in RouteLogic afterward, if at all.
- **Core frustration, the exact moment the process feels most “broken”:** The dispatcher knows exactly which driver should take the stop, but the reassign form demands audit fields before it lets her act, so with a delivery window closing she abandons the product and texts the driver instead.
- **The evidence, a specific quote or behavior from the research that proves this:** Internal telemetry shows declining usage among real-time coordinators, and the largest enterprise account describes RouteLogic as an administrative burden that slows time-sensitive work. Hypothesis: dispatchers bypass the product at the reassign step. Validate via shadowing of 10 to 15 dispatchers and session recordings.
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** # Journey Map: Dispatcher Reassignment (Hypothesis, Not Yet Validated)

**Persona:** Dana, dispatcher, 28 trucks
**Scenario:** 2:40 PM, medical delivery will miss its 3:00 PM hospital window
**Time budget:** ~90 seconds

| Stage | What Dana does | Tool | Feeling | Pain point | Evidence status |
|---|---|---|---|---|---|
| 1. Alert | Driver calls about the dock delay; she holds it in memory | Phone | Alert, focused | Exception queue too noisy to trust as the alert | Hypothesis |
| 2. Assess | Checks traffic and nearby trucks | Google Maps / Waze | Rushed | In-product map slow, no live traffic at a glance | Hypothesis |
| 3. Decide | Finds closest driver and phone number | Personal spreadsheet | Confident, then blocked | Needed fields not in RouteLogic dispatch view | Hypothesis |
| 4. Act (breaking point) | Tries to reassign; form demands audit fields | RouteLogic, then phone/SMS | Frustrated: "I know what to do and this is in my way" | Audit-heavy form blocks action | Hypothesis, to test |
| 5. Notify | Texts driver, calls hospital | SMS / phone | Relieved, uneasy | Messaging and templates slower than a text | Hypothesis |
| 6. Record | Updates whiteboard or sheet; logs in RouteLogic later, if at all | Whiteboard / sheet | Indifferent | Product is a chore, not part of the decision | Hypothesis |

**Opportunity:** Collapse stages 2-5 into one screen: live map, nearest driver, two-click reassign, templated messages. The record is created by the decision.

**Validation:** Shadow 10-15 dispatchers. Confirm the exit point from RouteLogic clusters at stage 4.
