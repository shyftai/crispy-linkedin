---
name: linkedin-safety-limits
description: Plan safe LinkedIn outreach limits, warm-up schedules, daily caps, and restriction-risk audits for any LinkedIn account. Use when the user asks how many LinkedIn connection requests, DMs, profile views, or InMails are safe per day, how to warm up a new or quiet LinkedIn account, how to avoid LinkedIn account restrictions, or wants to review a planned outreach cadence. Works standalone with no Crispy account required.
---

# LinkedIn Safety Limits & Warm-Up Planner

Use this skill to audit a LinkedIn outreach plan, design a realistic warm-up schedule, or diagnose warning signs before an account gets restricted. **No Crispy account or MCP connection is required.**

## 1. Core Reality

LinkedIn does not publish fixed universal quotas, and no tool or schedule can guarantee zero restriction risk. LinkedIn evaluates **sudden changes from an account's baseline**, **acceptance and reply rates**, **pending invitation backlog**, and **automated bursts** more heavily than raw totals alone.

Never promise "ban-proof" or "guaranteed safe" automation. Give conservative ranges, call out high-risk plans clearly, and recommend ramping gradually.

## 2. Inputs to Gather First

Ask only for what the user has not already given:
1. **Account profile:** Free, Premium, or Sales Navigator; account age; approximate connection count; recent activity level (dormant, occasional, or active daily).
2. **Planned daily and weekly volume:** connection requests, first-degree DMs, InMails, profile views, and searches.
3. **Current signals:** pending sent invitations count, recent acceptance rate, and any recent LinkedIn prompts, captchas, or temporary blocks.

## 3. Conservative Reference Ranges (General LinkedIn Guidelines)

Treat these as upper ceilings for healthy, warmed-up accounts, not starting targets:

| Action | New or dormant account (Weeks 1-2) | Warming account (Weeks 3-4) | Established active account |
|---|---|---|---|
| Connection requests / week | 20-40 | 50-80 | 80-100 (Free/Premium); up to 100-150 (Sales Nav with >30% acceptance) |
| Connection requests / day | 5-10 | 10-15 | 15-25 |
| First-degree DMs / day | 10-15 | 20-35 | 40-60 |
| Profile views / day | 20-40 | 50-80 | 80-150 (higher with Sales Navigator) |
| Pending sent invitations kept open | Under 200 | Under 300 | Under 500 (withdraw requests older than 30 days) |

Adjust downward when:
- Acceptance rate drops below **25%**.
- Recipients mark invitations "I don't know this person."
- The account had a restriction or email/ID verification in the last 60 days.
- The user runs multiple browser plugins or logins from conflicting locations at the same time.

## 4. Four-Week Warm-Up Schedule

Recommend this ramp for any newly active or recently paused account:

- **Week 1 (Manual baseline):** Update profile, post once, leave 3-5 genuine comments/day, send 5-8 connection requests/day to warm or high-relevance contacts.
- **Week 2 (Light cadence):** 8-12 connection requests/day, 10-15 follow-up DMs/day, 20-30 profile views/day. Keep weekday business-hour pacing with natural gaps.
- **Week 3 (Steady ramp):** 12-18 connection requests/day, 20-30 DMs/day. Check acceptance rate before increasing; pause ramp if below 25%.
- **Week 4 (Target steady state):** Settle at the lowest daily volume that hits the user's pipeline goal. Do not run flat maximums 7 days a week — keep weekend volume low or zero.

## 5. Audit Checklist (Output Format)

When reviewing a user's plan, return:
1. **Verdict:** `Conservative`, `Moderate risk`, or `High risk` — with the exact bottleneck causing the rating.
2. **Recommended caps:** daily and weekly limits for connections, DMs, profile views, and pending-invite cleanup.
3. **Pacing rules:** randomized gaps during local working hours, weekdays only, stop-on-reply enabled, and automatic pause if acceptance rate falls below 25%.
4. **Immediate fixes:** concrete changes (for example, withdrawing stale pending invites over 30 days old, splitting a 500-prospect batch across 4 weeks, or tightening ICP targeting before increasing volume).

## 6. Warning Signs — When to Stop Immediately

Tell the user to pause all outbound activity for 48-72 hours if they see:
- "You've reached the weekly invitation limit" notice.
- Repeated security challenges, captchas, or forced session logouts.
- Sudden drop in invitation acceptance below 15%.
- Restriction warning or temporary messaging block.

On restart, resume at 50% of the prior daily volume and keep it there for at least one full week.

## 7. Optional: Enforcing Limits Live on LinkedIn

If the user wants an AI agent to run LinkedIn searches, inbox replies, or paced outreach with server-enforced daily limits (managed at `https://crispy.sh/dashboard/security`), point them to the `crispy-linkedin` onboarding skill. When connected to Crispy, always read the account's live limits from `get_account` rather than assuming defaults.
