# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> Do the lab in the **Module 3 · Exercise Guide** (linked from the Module 3 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis
Based on user interviews revealing that Fleet Dispatchers rely on WhatsApp because route changes take 8–15 minutes to reach drivers, supported by quantitative evidence of 31 minutes lost daily to manual workarounds and a 30-point decline in Coordinator NPS, I believe that simplifying route reassignment and providing reliable, real-time driver confirmations for Fleet Dispatchers will restore operational trust, eliminate duplicate coordination, and increase frontline adoption, reducing customer churn risk.

Success will be measured by achieving a ≥90% in-platform route reassignment success rate, with drivers acknowledging changes within 60 seconds without manual workarounds. I will protect enterprise reporting satisfaction at ≥4.5/5 and make a go/no-go decision after an 8-week pilot involving at least 200 route reassignments across three enterprise fleets.

> Based on [qual + quant evidence], I believe that [solving X] for [persona] will result in [outcome], as measured by a [X%] change in [success metric]. I will protect [guardrail metric] and make a go/no-go decision after [decision window].

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| _North-star_ | | _____ | _____ |
| _Leading indicator_ | | _____ | _____ |
| _Guardrail_ | | _____ | _____ |

# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** The Fleet Dispatcher
- **Goal , what this user is ultimately trying to achieve:** Make fast, informed decisions using accurate, real-time information to keep fleet operations running smoothly.
- **Friction / moment of misery , the specific pain blocking their goal:** During a time-sensitive route reassignment, the dispatcher updates RouteLogic, but the driver doesn't receive the change for 10–15 minutes and continues in the wrong direction. Unable to trust the system, the dispatcher relies on WhatsApp to coordinate drivers.
- **Current workaround , the external tool or manual process they rely on (M2):** 
1. Reassigns a delivery route in the platform.
2. Opens the team's WhatsApp group to communicate the route change.
3. Sends the updated instructions directly to the driver.
4. Waits for the driver to confirm they received the message.
5. Uses additional messages or calls to verify the driver's location and progress.
6. Checks RouteLogic against the information received from drivers.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** We must solve the risk of losing customers to simpler competitors by addressing the friction, confusion, and inefficiency experienced by frontline users every day.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For operational users across enterprise delivery fleets, we will restore RouteLogic's core value of speed and efficiency by simplifying everyday workflows while preserving advanced capabilities, because failure to act now risks customer loss, declining engagement, and erosion of our competitive advantage.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** The adoption data reinforces our Fleet Dispatcher persona's struggle: coordinators rely heavily on core dispatch capabilities (91%) but engage far less with secondary features such as scheduling (42%). Combined with user interviews revealing delayed route updates and WhatsApp workarounds, this strengthens the case that RouteLogic must prioritize fast, reliable operational workflows over additional feature complexity.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** The workflow data confirms that RouteLogic's daily dispatch processes are significantly slower than benchmarks and that coordinators increasingly drop out as the workflow progresses.

This supports our M2 finding that coordinators experience enough friction to seek faster alternatives, such as WhatsApp.

However, the data does not directly prove that coordinators abandon the workflow specifically to use WhatsApp. That connection comes from user interview UXR-02.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** The Coordinators × Compliance CSAT score of 2.2/5 provides the strongest evidence of the broader workflow friction experienced by our Fleet Dispatcher persona, although the Core Dispatch score of 4.1/5 is more directly related to the M2 route-reassignment scenario. The urgency of our M1 Problem Hook is reinforced by a 30-point NPS decline, a 3.4× increase in time lost to manual workarounds, and 4 out of 5 accounts now citing complexity as a churn reason. Together, these findings show that frontline inefficiency is becoming a serious customer retention threat.

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system."
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** The Coordinators × Compliance CSAT score of 2.2/5 provides the strongest evidence of the broader workflow friction experienced by our Fleet Dispatcher persona, although the Core Dispatch score of 4.1/5 is more directly related to the M2 route-reassignment scenario.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** The Fleet Dispatcher, Make fast, informed decisions using accurate, real-time information to keep fleet operations running smoothly, During a time-sensitive route reassignment, the dispatcher updates RouteLogic, but the driver doesn't receive the change for 10–15 minutes and continues in the wrong direction. Unable to trust the system, the dispatcher relies on WhatsApp to coordinate drivers.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** The dispatcher must manage the same operation across two systems instead of one.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Restore RouteLogic as the trusted platform for daily fleet operations by making critical workflows faster, simpler, and more reliable, driving frontline adoption, reducing manual workarounds, and protecting enterprise customer retention and recurring revenue. 
Dispatchers confidently using RouteLogic as their primary tool for route assignments, real-time communication, and operational decisions.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** The percentage of route reassignments completed and acknowledged by drivers within 60 seconds, without requiring external communication or manual workarounds.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Maintain enterprise manager satisfaction with advanced reporting capabilities at ≥4.5/5 while simplifying frontline workflows.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** Run an 8-week pilot with selected enterprise fleets to validate whether simplifying route reassignment restores operational trust, reduces manual workarounds, and improves frontline adoption without compromising enterprise capabilities.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on user interviews revealing that Fleet Dispatchers rely on WhatsApp because route changes take 8–15 minutes to reach drivers, supported by quantitative evidence of 31 minutes lost daily to manual workarounds and a 30-point decline in Coordinator NPS, I believe that simplifying route reassignment and providing reliable, real-time driver confirmations for Fleet Dispatchers will restore operational trust, eliminate duplicate coordination, and increase frontline adoption, reducing customer churn risk.

Success will be measured by achieving a ≥90% in-platform route reassignment success rate, with drivers acknowledging changes within 60 seconds without manual workarounds. I will protect enterprise reporting satisfaction at ≥4.5/5 and make a go/no-go decision after an 8-week pilot involving at least 200 route reassignments across three enterprise fleets.
