# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** Primary user: the real-time fleet coordinator, meaning dispatchers and dispatch supervisors at regiona l delivery fleets who make time-sensitive routing decisions while trucks are moving.
- **Goal , what this user is ultimately trying to achieve:** Make the right reassignment or reroute call within seconds, so every time-sensitive delivery arrives inside its window and nothing falls through the cracks.
- **Friction / moment of misery , the specific pain blocking their goal:** In a time-critical reassignment, RouteLogic makes Dana navigate a module menu, load a heavy view, and fill out audit-oriented fields before she can act, so she abandons the product mid-decision and finishes the job in Google Maps, a spreadsheet, and a text thread.
- **Current workaround , the external tool or manual process they rely on (M2):** Google Maps/Waze for live traffic, a personal spreadsheet for routes and driver contacts, SMS/WhatsApp and phone for driver and customer communication, and a whiteboard for open exceptions.
- **Problem Hook , your one-sentence framing of the business crisis (M1):** RouteLogic's dispatchers are quietly abandoning a product that was built to speed them up, so unless we make the frontline fast again, our largest enterprise account, and the market position behind it, will follow them to a leaner competitor.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** # Value Proposition: RouteLogic Velocity

I'm going with **Velocity**, the initiative I've been building. I'm not familiar with Spotlight, so I can't speak to how it differs.

## The new value

**RouteLogic Velocity makes the platform the fastest tool a dispatcher has in front of them, without taking away the depth the rest of the company depends on.**

It works because it gives each role the right product by default:

- **For dispatchers and coordinators:** one operational screen where the live map, exceptions, reassignment, and driver messaging are seconds away. Decisions happen in RouteLogic instead of in a spreadsheet, a text thread, or Google Maps.
- **For executives, compliance, and finance:** the same enterprise power, in dedicated workspaces. Reporting, audit trails, and global shipping compliance stay intact, and they get *better* data because frontline work is back on the platform.
- **For admins:** complexity becomes a setting. They control which workspaces and fields each team sees.

In one line: **the speed of a lean tool with the depth of an enterprise system, and no trade-off between them.** That combination is what the competitor can't match quickly, and what RouteLogic has been failing to deliver on its own.

## Why it's urgent now

1. **The trial clock is running.** The largest enterprise account is evaluating a competitor today. A pilot in weeks 3 to 8 can still change that outcome, while a full rebuild cannot.
2. **The decline is a leading indicator.** By the time frontline disengagement shows up in renewals, the damage is already done and the competitor has a flagship reference.
3. **The window for the "depth" advantage is closing.** The competitor's weakness is breadth, and breadth is easier to add than simplicity is to retrofit. If they close that gap first, our differentiator disappears.
4. **Complexity compounds.** Every quarter adds features and per-account customizations, which makes re-architecture slower and more politically costly later.
5. **Data quality is degrading.** Work happening off-platform undermines the executive reporting that justifies the contract in the first place.

## The proof point

Success is measurable and fast: **median time-to-action for a dispatcher, and the number of off-platform tools used per shift.** If both fall during the pilot with the at-risk account, we have the evidence to win the trial and fund the broader rollout.

If useful, I can compress this into a two-line version for a board slide or an elevator pitch.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** **Burden: not confirmed.** Low daily use (Financial Reporting 8%, AI ETAs 23%, Scheduling 42% for coordinators) shows that many don't use these tools each day, not that the tools slow them down. To confirm it, we need to observe whether they cause extra clicks, search time or errors during live dispatch.

 **Match with M2: weak.** The moment of misery is rerouting a disrupted delivery, where the clearest evidence is the 8–15 minute reassignment delay (BUG-2044). Low scheduling adoption would matter only if coordinators need driver availability from that module and can't get it quickly.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** The data doesn't show the hack, and it doesn't explain why coordinators avoid RouteLogic during a disruption.

The workaround with support is the dispatcher's WhatsApp group (UXR-02), tied to reassignments taking too long to reach drivers. The side spreadsheet was my own hypothesis, and nothing you've shared confirms it.

Route Assignment: 29% don't complete it and it runs 4.2 minutes over benchmark. This is the closest link to M2, but it measures assigning routes through the optimizer, not reassigning a disrupted one.
Compliance and later steps: The large gaps could push people toward offline workarounds, but we have no evidence of where they go or why. These steps don't explain the group chat.
Propagation delay: The 8–15 minute lag (BUG-2044) is the strongest explanation for the hack, and the funnel doesn't measure it.
The funnel shows friction in the daily workflow but does not validate the M2 workaround. WhatsApp use is better explained by delayed reassignments, which we need to measure end to end.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** Cell: Coordinators × Compliance, 2.2 out of 5. Reporting scores lower (1.3), but only 8% of coordinators use it daily, compared with 77% for Compliance. It also takes 14.6 minutes against a 3-minute benchmark.

This maps to their biggest measured friction, not directly to the M2 rerouting moment. The nearest cell for that is Core Dispatch at 4.1, which may be too broad to reveal reassignment problems.

NPS and urgency: A fall from +18 to –12 over two years shows coordinator sentiment has moved from net positive to net negative. Together with complexity appearing in 4 of 5 churn accounts and our largest account trialing a competitor, it justifies acting now. NPS alone doesn't prove what caused the decline or when the account might leave.
Updated M1 hook:

For frontline dispatch coordinators, Compliance friction and delayed reassignments are slowing daily work; with coordinator NPS down 30 points and our largest account trialing a leaner competitor, Velocity needs to fix both now.

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** > "I reassign a route and the driver doesn't see it for ten, fifteen minutes. By then they've driven the wrong way. We keep a WhatsApp group as the real system."
>
> **UXR-02, Fleet dispatcher, mid-size 3PL**

This is the strongest M2 evidence because it shows the trigger (a reassignment), the consequence (a driver going the wrong way) and the workaround (WhatsApp). BUG-2044 corroborates it, logging 8–15 minute delays with no push notification.

It's one dispatcher's account, so present it as an illustration rather than proof of how widespread the workaround is. It also supports delayed reassignment, not Compliance friction, which rests on the workflow and CSAT data.
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** > **Coordinators lose an average of 31 minutes a day to manual workarounds, up from about 9 minutes two years ago (roughly 3.4×).**
>
> **Source: Snapshot 3, Account Health**

This is the best M3 match for the UXR-02 quote because it measures the cost of working around the product. It doesn't show how much of that time comes from WhatsApp or delayed reassignments.

For the reassignment delay itself, cite **8–15 minutes (BUG-2044)**, labeled as bug-report evidence from M2 rather than M3 analytics.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** > **Role:** Frontline dispatch coordinator at a regional delivery fleet.
>
> **Goal:** Keep deliveries on schedule by getting route changes to drivers quickly, while completing required daily tasks with minimal effort.
>
> **Confirmed friction:** Compliance logging is slow and poorly rated, taking **14.6 minutes against a 3-minute benchmark**, with a coordinator CSAT of **2.2 out of 5**.
>
> **Critical moment:** Reassignments take **8–15 minutes** to reach drivers (BUG-2044), and a dispatcher reports relying on WhatsApp as the real system (UXR-02).

The two frictions have different support. Compliance is backed by the M3 workflow and CSAT data, while the reassignment problem comes from the M2 bug report and interview. How widespread the WhatsApp workaround is, and any burden from unused features, still need validation.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** > **RouteLogic Velocity removes the slow Compliance logging and delayed route updates that stop frontline dispatch coordinators from completing daily tasks and rerouting drivers quickly.**

This covers two frictions. If your template allows only one, use Compliance, which has the stronger M3 support:

> **RouteLogic Velocity removes the slow, cumbersome Compliance logging that takes frontline dispatch coordinators 14.6 minutes against a 3-minute benchmark.**
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** > **Coordinators complete Compliance checks and reroute drivers inside RouteLogic, without falling back on WhatsApp. This should reduce complexity-driven churn and protect renewal revenue, starting with our largest account.**

**How it maps (hypothesis to test):**

- **Behaviour:** Compliance time falls from 14.6 minutes toward the 3-minute benchmark, and route changes reach drivers in under a minute (proposed target) instead of 8–15 minutes.
- **Adoption:** More coordinators finish the workflow, and daily time lost falls from 31 minutes toward the earlier level of about 9.
- **Retention and churn:** Fewer accounts cite complexity when leaving (currently 4 of 5 in the churn data), and the largest account renews.
- **Revenue:** Retained contracts protect recurring revenue. We need contract values and renewal dates before putting a figure on it.

Track task times and in-app rerouting during the pilot, since renewal and churn will take longer to show results.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** > **Median time for coordinators to complete Compliance logging: from 14.6 minutes toward the 3-minute benchmark.**

It leads retention and churn, responds quickly to product changes and ties to our strongest measured friction. The 14.6 figure is an average, so baseline the median before the pilot.

**Guardrail:** compliance accuracy and completion must not fall. A faster time means little if required checks are skipped.

This metric won't show whether the WhatsApp problem is improving. Track **time from reassignment to driver acknowledgment** as a secondary metric, with a proposed target of under a minute.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** > **Manager CSAT for Reporting must not fall below its current 4.5 out of 5.**

This protects the existing enterprise base. Managers use the Financial Reporting Suite heavily (86% daily), and the admin reporting is why at least one account bought RouteLogic (UXR-10). Simplifying the coordinator view shouldn't make their tools harder to use.

CSAT moves slowly, so during the pilot also check that managers can still complete key reporting tasks as quickly and successfully as before.

Keep **compliance accuracy** as a release condition too. Faster logging mustn't mean missed or incorrect checks, though we still need a baseline for it.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** > **Decision window: a 2-week baseline followed by a 6-week pilot with coordinators, including our largest account. Decide at week 8.**

| Decision | Threshold |
|---|---|
| **Scale** | Median Compliance time falls at least 40% from baseline, compliance accuracy holds, and manager reporting does not get worse |
| **Pivot** | Time falls 15–39%, or it improves but coordinators still switch to WhatsApp to reroute |
| **Kill or rethink** | Time falls less than 15% after one round of fixes |

**Minimum to proceed:** a 40% reduction with both guardrails intact. If the baseline median were 14.6 minutes, that would mean about 8.8 minutes or less. This is a first step toward the 3-minute benchmark, not the end goal.

If either guardrail fails, pause the rollout and fix it, however much faster logging becomes.

These thresholds and timings are proposals to agree with leadership before the pilot. If the largest account will decide on its competitor trial before week 8, add an earlier checkpoint with them. Don't wait for churn or renewal data to judge the pilot, but keep tracking both after scaling.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on an enterprise ops manager's report that frontline users "can't find that 5%" they need, and Compliance logging taking 14.6 minutes against a 3-minute benchmark (coordinator CSAT 2.2/5), I believe that simplifying Compliance logging for frontline dispatch coordinators will result in faster daily work inside RouteLogic and lower complexity-driven churn risk, as measured by at least a 40% reduction in median Compliance logging time.

I will protect manager Reporting CSAT (4.5/5) and compliance accuracy, and will make a go/no-go decision at week 8, after a 2-week baseline and 6-week pilot.
