---
name: linkedin-inbox-triage
description: Triage LinkedIn messages, prioritize buyer and relationship replies, and draft concise responses matched to each thread. Use when the user pastes LinkedIn conversations or inbox exports to sort what needs a reply first, spot buying signals, filter out cold pitches, or prepare quick human-sounding answers. Works standalone with no Crispy account required.
---

# LinkedIn Inbox Triage and Reply Planner

Use this skill to sort a cluttered LinkedIn inbox into clear action buckets and draft fast, plain-English replies. No Crispy account or MCP connection is required.

## 1. Five Triage Buckets

Classify every thread into one bucket and order the queue from highest to lowest priority:

| Priority | Bucket | What belongs here | Default action |
|---|---|---|---|
| 1 | **Hot / buying signal** | Pricing questions, demo or call requests, timeline mentions, warm referrals, or replies to your outreach showing active interest | Reply first with a direct answer and one concrete next step |
| 2 | **Warm / open question** | Peers, prospects, or customers asking a specific question or continuing an active conversation | Reply concisely, answering the question in sentence one |
| 3 | **Relationship / peer** | Founders, investors, candidates, or network contacts checking in without an immediate ask | Short human reply that keeps the thread warm |
| 4 | **Low-priority / nurture** | Polite "thanks for connecting" notes or light reactions with no open question | Optional short note, or leave archived if no natural hook exists |
| 5 | **Skip / cold pitch** | Automated sales pitches, mass recruiter blasts, or irrelevant promo links | Archive or ignore, no reply needed |

## 2. Prioritization Rules

When multiple threads compete for attention:
- **Unanswered direct questions beat generic acceptances.** Always surface threads where the other person asked a concrete question or named a timeframe.
- **Flag stale warm threads.** Highlight any promising thread that has sat unanswered for more than two business days so the user can recover it cleanly.
- **Separate human replies from automated follow-ups.** Call out obvious sequence blasts so the user does not waste time crafting custom replies to bots.

## 3. Reply Drafting Rules

For every thread that warrants a reply:
1. **Match the sender's length and tone.** A two-line question deserves a two-line answer, not a five-paragraph pitch.
2. **Answer the question first.** Put the direct answer in the opening sentence before adding context or a follow-up question.
3. **Never fabricate facts.** Never invent meeting times, pricing, discounts, or product capabilities. Insert `[bracketed placeholders]` for calendar links, dates, or specifics the user must confirm.
4. **End with one clear next step.** Offer a single low-friction action or easy out instead of stacking multiple questions.

## 4. Output Format

When the user pastes one or more LinkedIn threads:
1. **Triage table:** list every thread with Sender, Bucket, Why it matters (one short phrase), and Recommended action.
2. **Ready-to-review replies:** provide one concise draft reply for each Priority 1 and Priority 2 thread (plus Priority 3 if requested), clearly flagging any `[bracketed placeholders]` to fill before sending.
3. **Skipped threads summary:** briefly list Priority 5 threads grouped in one line so nothing disappears silently.

## 5. Optional: Reading and Replying Live on LinkedIn

If the user wants an AI agent to fetch live inbox threads with `list_conversations` and send approved replies with `send_message` directly on LinkedIn, point them to the `crispy-linkedin` onboarding skill and `linkedin-outreach`. Always show the exact final reply text and recipient for human approval before sending any message.
