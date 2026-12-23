# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** Frontline dispatch coordinator at a regional delivery fleet
- **Primary metric:** Median time for coordinators to complete Compliance logging, with a target reduction of at least 40% by week 8.  M3 reference point: 14.6 minutes on average, against a 3-minute benchmark.
- **Moment of misery:** A coordinator reassigns a route, but the driver doesn't see the change for 8–15 minutes and drives the wrong way, forcing the team to run live dispatch through WhatsApp.
- **Guardrail:** Manager CSAT for Reporting must not fall below 4.5 out of 5.

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 5 | 3 | Major Project | Next | Directly targets the primary metric; limit it to pre-filling and showing only required checks. |
| B2 Smart Daily Report Auto-Fill | 5 | 4 | Major Project | Next | Saves admin time but moves neither anchor, and AI adds accuracy risk. |
| B3 Shift Handoff Wizard | 2 | 3 | Time Sinker | Cut | The 6.8-minute gap is real, but it's outside this pilot's two frictions. |
| B4 Mobile-First Coordinator Dashboard | 2 | 5 | Time Sinker | Cut | A broad redesign, with no evidence that mobile access is the problem. |
| B5 Step Progress Indicator | 1 | 1 | Fill-In | Later | Shows where users are without making the work faster. |
| B6 Driver Alert Notifications | 5 | 4 | Major Project | Next | Directly targets the moment of misery, but only if it also fixes the sync delay. |
| B7 Contextual AI ETA Display | 1 | 4 | Time Sinker | Cut | More visibility for a low-adoption feature solves neither friction. |
| B8 Fleet Analytics Manager View | 1 | 5 | Time Sinker | Cut | Serves managers, not coordinators, and could put Reporting CSAT at risk. |
| B9 Compliance Audit Trail Export | 2 | 2 | Fill-In | Later | Useful for audits, but doesn't speed up logging. |
| B10 In-App Coordinator Training | 2 | 2 | Fill-In | Later | Helps new users, but training won't remove a slow workflow. |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- _(none)_

### NEXT, GA Release (weeks 5-8)
- **B1 One-Click Compliance Checklist**, Directly targets the primary metric; limit it to pre-filling and showing only required checks.
- **B2 Smart Daily Report Auto-Fill**, Saves admin time but moves neither anchor, and AI adds accuracy risk.
- **B6 Driver Alert Notifications**, Directly targets the moment of misery, but only if it also fixes the sync delay.

### LATER, backlog
- **B5 Step Progress Indicator**, Shows where users are without making the work faster.
- **B9 Compliance Audit Trail Export**, Useful for audits, but doesn't speed up logging.
- **B10 In-App Coordinator Training**, Helps new users, but training won't remove a slow workflow.

### ✂ Cut List
- **B3 Shift Handoff Wizard**, The 6.8-minute gap is real, but it's outside this pilot's two frictions.
- **B4 Mobile-First Coordinator Dashboard**, A broad redesign, with no evidence that mobile access is the problem.
- **B7 Contextual AI ETA Display**, More visibility for a low-adoption feature solves neither friction.
- **B8 Fleet Analytics Manager View**, Serves managers, not coordinators, and could put Reporting CSAT at risk.
