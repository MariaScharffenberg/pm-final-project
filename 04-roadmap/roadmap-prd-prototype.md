# Roadmap, PRD & Prototype

## Your strategic anchors
- **Persona (M2), who are you solving for?:** The Fleet Dispatcher
- **Primary success metric (M3), your leading indicator:** The percentage of route reassignments completed and acknowledged by drivers within 60 seconds, without requiring external communication or manual workarounds.
- **Moment of misery (M2), the specific friction blocking the goal:** During a time-sensitive route reassignment, the dispatcher updates RouteLogic, but the driver doesn't receive the change for 10–15 minutes and continues in the wrong direction. Unable to trust the system, the dispatcher relies on WhatsApp to coordinate drivers.
- **Guardrail metric (M3), what must not drop or break:** Maintain enterprise manager satisfaction with advanced reporting capabilities at ≥4.5/5 while simplifying frontline workflows.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** B6 for direct response to changes, B1 for decreasing manual work, B4 dashboard to see progress in quick taps.

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):** I changed B6 Driver Alert Notifications to "now". I got nothing in "now" from AI.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** Yes, to some extent. AI has overvalued B4, the Mobile-First Coordinator Dashboard, because our M2 interviews highlight unreliable route synchronization rather than dashboard design as the Fleet Dispatcher's primary frustration. While simplifying navigation supports our broader strategy, a full redesign does not directly address the WhatsApp workaround or our 60-second acknowledgment metric. (Will keep it in "next" though as document is generated and saved etc and no time to fix it.)
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes, B1 One-Click Compliance Checklist has stronger quantitative evidence than its position in the "next" bucket but since B1 will not move the success metric is will stay in the "next", but first.

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** 
B6 · Driver Alert Notifications, Directly addresses missing route-change alerts and the need for WhatsApp verification.
- **What I cut, and the “no” I’m protecting the scope from:** 
B2 · Smart Daily Report Auto-Fill, AI complexity is high; daily reporting does not solve the WhatsApp workaround.
B3 · Shift Handoff Wizard, Reduces handoff friction but has limited impact on real-time route reassignment.
B7 · Contextual AI ETA Display, Low adoption and limited relevance to the route-change acknowledgment metric.
B8 · Fleet Analytics Manager View, Sales-driven enhancement with little frontline value; existing reporting must be protected, not expanded.

- **Prototype/roadmap screenshot link (paste into your deliverables):** 

https://github.com/MariaScharffenberg/pm-final-project/blob/main/04-roadmap/Driver_Notifications_Prototype.html

https://github.com/MariaScharffenberg/pm-final-project/blob/main/04-roadmap/routelogic_velocity_roadmap.html

<img width="793" height="853" alt="image" src="https://github.com/user-attachments/assets/4c1ef55e-8fb0-4e22-91df-35defa7bad44" />

