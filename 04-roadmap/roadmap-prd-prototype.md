# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## High-level product roadmap

_Future direction, key milestones, and phased execution over time._
https://iweof-my.sharepoint.com/:u:/r/personal/maria_scharffenberg_ingka_ikea_com/Documents/Documents/Copilot/Created/routelogic_velocity_roadmap.html?d=wa8e9a2eefe8448388311de6f5d234025&csf=1&web=1&e=uaCccF

<img width="793" height="853" alt="image" src="https://github.com/user-attachments/assets/4c1ef55e-8fb0-4e22-91df-35defa7bad44" />

_____

## PRD snippets

_The key elements of your simplified PRD._
# Driver Alert Notifications, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** Fleet Dispatcher

## 1. The Big Picture
- **Vision:** To eliminate delays, uncertainty, and manual workarounds in fleet coordination by enabling instant, reliable route updates and driver acknowledgments in one simple, trusted platform.
- **Press release:** Today, RouteLogic Velocity launched Driver Alert Notifications, transforming how Fleet Dispatchers manage time-sensitive route changes. Previously, dispatchers faced delays of up to 15 minutes before drivers received updated instructions, forcing them to rely on WhatsApp and manual follow-ups. This created frustration, uncertainty, and unnecessary operational delays.
- **Success metric:** The percentage of route reassignments completed and acknowledged by drivers within 60 seconds, without requiring external communication or manual workarounds.
- **Guardrail:** Maintain enterprise manager satisfaction with advanced reporting capabilities at ≥4.5/5 while simplifying frontline workflows.

## 2. The Details
### User stories
- As a Fleet Dispatcher, I want drivers to receive an automatic notification whenever I reassign a route,
- so that they can immediately act on updated instructions without me contacting them through WhatsApp.
- As a Delivery Driver, I want to receive a clear route-change alert and acknowledge it with one action,
- so that my dispatcher knows I have received the correct instructions.
- As a Fleet Dispatcher, I want to see whether a driver has received and acknowledged a route change,
- so that I can confidently coordinate deliveries without manually chasing drivers.
### Screens to build
- Entry Point
- Feature Core
- Success / Confirmation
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
- No external APIs
- No backend integration.
- No real push notification service.
- No WhatsApp integration.
- No external mapping or routing service.
- No login
- No authentication.
- No user registration.
- No account management.
- useState only
- No Redux.
- No Zustand.
- No complex state management libraries.
- No persistent database.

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
- Display Pending or Failed; never show a false acknowledgment.
- Show Failed with a clear error message.
- Keep status Pending and flag when 60 seconds have elapsed.
- Prevent acknowledgment of the outdated version.
- Only the latest confirmed assignment can be acknowledged.
- Preserve the original acknowledgment and prevent duplicate events.
- Disable Confirm Reassignment.
- Block confirmation and display a clear error.
- No automatic acknowledgment without an explicit driver action.
- No fabricated delivery timestamps.
- No success message based only on notification generation.
- No acknowledgment of outdated route versions.
- No claim that a driver is following the updated route simply because they acknowledged receiving it.
### Decision log
- D1: Build notification and acknowledgment, not messaging. he persona needs verified route communication, not another chat application. WhatsApp integration would reinforce the workaround rather than eliminate it.
- D2: Prioritize accurate status over advanced UI functionality. Reliable acknowledgment visibility directly supports the primary metric. Full dashboard redesign and notification customization do not.
### Evals
- 100% correct route and acknowledgment state in predefined test scenarios.
- ≥90% of tested route-reassignment journeys completed and acknowledged within 60 seconds without external communication.
- 100% of predefined failure scenarios trigger the correct warning or blocked action.

## MoSCoW scope
- **Must:** Drivers must be alerted immediately when dispatchers reassign a route.; Notifications must reference the latest route assignment, not outdated information.; Drivers must be able to confirm they received the updated route.; Dispatchers must see whether the driver acknowledged the change without using WhatsApp.; Dispatchers must know when an update has not reached the driver instead of assuming success.
- **Should:** Drivers can find route changes even after dismissing push notifications.; Dispatchers can identify route changes requiring attention before delays escalate.; Temporarily failed notifications can be retried automatically.; Dispatchers can review recent route changes and acknowledgment timestamps.
- **Could:** Personalization is less important than reliable route communication.; Different visual treatments can improve clarity but are not essential.; Advanced reporting is unnecessary for the initial pilot.; SMS or email fallback adds complexity beyond the core in-app workflow.; Grouping multiple updates improves convenience but does not solve the primary friction.
- **Won't (now):** Full mobile-first dashboard redesign; AI-powered ETA predictions; Compliance alert workflows; Advanced fleet analytics; WhatsApp integration; Full messaging or chat functionality; Advanced notification customization; Automated route optimization improvements

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.

_____

## Wireframes / prototype

_A visual or interactive model of your proposed solution._
https://iweof-my.sharepoint.com/my?id=%2Fpersonal%2Fmaria%5Fscharffenberg%5Fingka%5Fikea%5Fcom%2FDocuments%2FDocuments%2FCopilot%2FCreated%2FRouteLogic%5FVelocity%5FPrototype%5FFIXED%2Ehtml&parent=%2Fpersonal%2Fmaria%5Fscharffenberg%5Fingka%5Fikea%5Fcom%2FDocuments%2FDocuments%2FCopilot%2FCreated&ga=1
_[screenshot or link to your prototype]_
