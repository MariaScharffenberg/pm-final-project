# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** _(not filled in)_
- **My finalized Must-Haves (after overriding the AI):** _(not filled in)_
- **What I demoted from Must → Should/Won't, and why:** _(not filled in)_
- **One thing my PRD makes explicit that a vague brief would have missed:** _(not filled in)_
- **Where the prototype revealed a gap in my PRD logic (what I updated):** _(not filled in)_
- **My shareable prototype URL:** _(not filled in)_

# Driver Alert Notifications, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Fleet Dispatcher

## 1. The Big Picture
- **Vision:** To eliminate delays, uncertainty, and manual workarounds in fleet coordination by enabling instant, reliable route updates and driver acknowledgments in one simple, trusted platform.

- **Press release:** Today, RouteLogic Velocity launched Driver Alert Notifications, transforming how Fleet Dispatchers manage time-sensitive route changes. Previously, dispatchers faced delays of up to 15 minutes before drivers received updated instructions, forcing them to rely on WhatsApp and manual follow-ups. This created frustration, uncertainty, and unnecessary operational delays.

- **Success metric:** The percentage of route reassignments completed and acknowledged by drivers within 60 seconds, without requiring external communication or manual workarounds.

- **Guardrail:** Maintain enterprise manager satisfaction with advanced reporting capabilities at ≥4.5/5 while simplifying frontline workflows.

## 2. The Details
### User stories
**US1: Reassign a Route and Notify the Driver**

As a Fleet Dispatcher, I want drivers to receive an automatic notification whenever I reassign a route,
so that they can immediately act on updated instructions without me contacting them through WhatsApp.

Acceptance Criteria:

Given an active route, the dispatcher can select a different driver.
When the dispatcher confirms reassignment, RouteLogic updates the route assignment.
A notification is automatically generated for the newly assigned driver.
The notification references the latest route version.
The dispatcher immediately sees a Pending Acknowledgment status.
The system records the reassignment timestamp.

**US2: Acknowledge the Updated Route**

As a Delivery Driver, I want to receive a clear route-change alert and acknowledge it with one action,
so that my dispatcher knows I have received the correct instructions.

Acceptance Criteria:

Driver receives a visible route-change notification.
Notification displays route ID, updated assignment, and timestamp.
Driver can open the latest route information.
Driver can acknowledge the change with one button.
Acknowledgment is linked to the correct route version.
The system records the acknowledgment timestamp.

**US3: Verify Route-Change Status**

As a Fleet Dispatcher, I want to see whether a driver has received and acknowledged a route change,
so that I can confidently coordinate deliveries without manually chasing drivers.

Acceptance Criteria:

Dispatcher sees the status of every active route reassignment.
Status distinguishes Pending, Delivered, Acknowledged, and Failed.
Acknowledgment updates the dispatcher view.
Unacknowledged changes remain visibly pending.
Failed notifications never display as successful.
Dispatcher can identify changes that exceed the 60-second target.

### Screens to build
Exactly three screens are required for the high-fidelity prototype.

**Screen 1: Dispatch Dashboard**

Purpose: Entry Point

The dispatcher identifies a route requiring reassignment and initiates the change.

UI Elements
Header: RouteLogic Velocity
Page title: Live Dispatch
Active route list
Route ID
Current assigned driver
Route status
Last updated timestamp
Primary action: Reassign Route
Route reassignment modal:
Current driver
New driver dropdown
Confirm Reassignment button
Cancel button
Primary Interaction

Dispatcher selects a route → Chooses a new driver → Confirms reassignment.

Expected Experience: A straightforward workflow without navigating multiple menus.

**Screen 2: Driver Route-Change Alert**

Purpose: Feature Core

The driver receives updated route information and acknowledges the change.

UI Elements
Notification banner: Route Updated
Route ID
Updated assignment details
Timestamp
Route version
Notification delivery status
Primary action: View Updated Route
Primary action: Acknowledge Route Change
Loading indicator while synchronizing
Error message if the latest route cannot be loaded
Primary Interaction

Driver receives alert → Opens updated route → Acknowledges change.

Expected Experience: The driver understands what changed and confirms receipt without unnecessary navigation.

Important: Acknowledgment must only be enabled when the latest route information is available.

**Screen 3: Reassignment Confirmation**

Purpose: Success / Confirmation

The dispatcher verifies whether the driver acknowledged the route change.

UI Elements
Header: Route Reassignment Status
Route ID
Assigned driver
Status indicator:
Pending
Delivered
Acknowledged
Failed
Reassignment timestamp
Delivery timestamp
Acknowledgment timestamp
Elapsed time counter
Success message: Driver Acknowledged Route Change
Warning: Acknowledgment Pending
Error: Route Update Not Delivered
Primary action: Back to Dispatch Dashboard
Primary Interaction

Dispatcher checks status → Sees driver acknowledgment → Continues coordinating fleet operations.

Expected Experience: The dispatcher knows whether the route change was acknowledged without switching to WhatsApp.

### Functional requirements
- Every confirmed route reassignment triggers one notification event for the assigned driver.
- Notifications reference the latest confirmed route version.
- Drivers can acknowledge an updated route with one action after opening it.
- Acknowledgment status updates immediately in the simulated dispatcher view.
- Failed or undelivered updates never display as acknowledged.
- Every reassignment, delivery, and acknowledgment records a timestamp.
- The prototype calculates elapsed time and flags acknowledgments exceeding 60 seconds.

### Smart behaviors (Situation → Outcome)
- IF a dispatcher confirms a route reassignment THEN update the assignment and generate a driver notification.
- IF the driver opens the notification THEN display the latest confirmed route information.
- IF the latest route version is unavailable THEN block acknowledgment and display an error.
- IF the driver acknowledges the route THEN update dispatcher status to Acknowledged and record the timestamp.
- IF acknowledgment occurs within 60 seconds THEN mark the reassignment as meeting the performance target.
- IF acknowledgment exceeds 60 seconds THEN display a delayed acknowledgment warning.
- IF the notification fails THEN display Failed and prevent a false success confirmation.
- IF a newer reassignment supersedes an older one THEN invalidate acknowledgment of the outdated route version.
- IF the driver has not acknowledged the change THEN keep the status Pending rather than assuming receipt.

### Technical constraints
The prototype must be lightweight and achievable within the team's capacity.

**Technology**
React functional components.
React useState for state management.
HTML and CSS for the interface.
Local mock data representing three enterprise accounts.
Simulated route assignments, notifications, and acknowledgments.

**Explicit Constraints**

***No external APIs***
No backend integration.
No real push notification service.
No WhatsApp integration.
No external mapping or routing service.

***No login***
No authentication.
No user registration.
No account management.

***useState only***
No Redux.
No Zustand.
No complex state management libraries.
No persistent database.

**Prototype Behavior**
The prototype should support switching between dispatcher and driver views to simulate both sides of the workflow.
All notification and synchronization behavior must be clearly simulated.
Do not present simulated delivery as proof of real-world notification reliability.

## 3. The Logistics
### Features out
- Full Mobile-First Dashboard Redesign (B4)
- AI Predictive ETAs (B7)
- Compliance Notifications
- Fleet Analytics Manager View (B8)
- WhatsApp Integration
- Full Messaging / Chat
- Advanced Notification Preferences
- Route Optimization Improvements
- SMS / Email Fallback
- Advanced Notification Analytics

### Edge cases & safety guard
**Edge cases**
- Driver is offline: Display Pending or Failed; never show a false acknowledgment.
- Notification delivery fails: Show Failed with a clear error message.
- Driver does not acknowledge: Keep status Pending and flag when 60 seconds have elapsed.
- Driver receives an outdated route notification: Prevent acknowledgment of the outdated version.
- Dispatcher reassigns the same route twice: Only the latest confirmed assignment can be acknowledged.
- Driver attempts duplicate acknowledgmentPreserve the original acknowledgment and prevent duplicate events.
- No driver selected: Disable Confirm Reassignment.
- Route data unavailable: Block confirmation and display a clear error.

**Safety guard**
The system must never invent, assume, or falsely display successful route delivery or driver acknowledgment.
- No automatic acknowledgment without an explicit driver action.
- No fabricated delivery timestamps.
- No success message based only on notification generation.
- No acknowledgment of outdated route versions.
- No claim that a driver is following the updated route simply because they acknowledged receiving it.
Core principle: Unknown status must remain unknown, not be presented as success.

### Decision log
- D1: Build notification and acknowledgment, not messaging. he persona needs verified route communication, not another chat application. WhatsApp integration would reinforce the workaround rather than eliminate it.
- D2: Prioritize accurate status over advanced UI functionality. Reliable acknowledgment visibility directly supports the primary metric. Full dashboard redesign and notification customization do not.

### Evals: Prototype Validation
- Eval 1: Route-Change Accuracy - 100% correct route and acknowledgment state in predefined test scenarios.
- Eval 2: Dispatcher Time-on-Task - ≥90% of tested route-reassignment journeys completed and acknowledged within 60 seconds without external communication.
- Eval 3: Safety and Failure-State Accuracy - 100% of predefined failure scenarios trigger the correct warning or blocked action.

## MoSCoW scope
- **Must:** Drivers must be alerted immediately when dispatchers reassign a route.; Notifications must reference the latest route assignment, not outdated information.; Drivers must be able to confirm they received the updated route.; Dispatchers must see whether the driver acknowledged the change without using WhatsApp.; Dispatchers must know when an update has not reached the driver instead of assuming success.
- **Should:** Drivers can find route changes even after dismissing push notifications.; Dispatchers can identify route changes requiring attention before delays escalate.; Temporarily failed notifications can be retried automatically.; Dispatchers can review recent route changes and acknowledgment timestamps.
- **Could:** Personalization is less important than reliable route communication.; Different visual treatments can improve clarity but are not essential.; Advanced reporting is unnecessary for the initial pilot.; SMS or email fallback adds complexity beyond the core in-app workflow.; Grouping multiple updates improves convenience but does not solve the primary friction.
- **Won't (now):** Full mobile-first dashboard redesign; AI-powered ETA predictions; Compliance alert workflows; Advanced fleet analytics; WhatsApp integration; Full messaging or chat functionality; Advanced notification customization; Automated route optimization improvements

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.

**Prototype:** https://github.com/MariaScharffenberg/pm-final-project/blob/main/04-roadmap/Driver_Notifications_Prototype.html
