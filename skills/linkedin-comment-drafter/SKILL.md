---
name: linkedin-comment-drafter
description: Draft thoughtful, peer-level LinkedIn comments and comment replies that add real substance instead of generic praise. Use when the user pastes a LinkedIn post or thread and wants sharp comment options that start conversations, build visibility with target buyers or peers, or answer comments on their own posts. Works standalone with no Crispy account required.
---

# LinkedIn Comment Drafter

Use this skill to write concise, high-signal comments on LinkedIn posts and thoughtful replies to comments on your own posts. No Crispy account or MCP connection is required.

## 1. What Makes a Comment Worth Reading

A good LinkedIn comment extends the author's point in **1 to 4 short sentences** (roughly **25 to 80 words**). It should read like a peer chiming in during a real hallway conversation, not a bot trying to farm impressions.

Always anchor on one specific detail, claim, or example from the post so the author can immediately tell you actually read it.

## 2. Anti-Slop Filter

Never return comments that look like automated engagement pods or AI fluff:
1. **Empty praise:** "Great post!", "Thanks for sharing!", "So true!", "Spot on!", or "Needed to hear this today."
2. **Summary parrot:** restating the post's main point in slightly different words without adding anything new.
3. **Veiled pitch or link drop:** plugging your product, newsletter, or calendar link inside someone else's comment section unless they explicitly asked for recommendations.
4. **Overwritten mini-essays:** multi-paragraph lectures that hijack the author's thread.

## 3. Four High-Signal Comment Angles

Choose angles that fit the post and the user's actual background:
1. **Specific proof or experience:** share one concrete example from your own work that backs up or sharpens a line in the post.
2. **Useful nuance or edge case:** agree with the core idea and name the one condition where it breaks down or needs adjustment.
3. **Focused follow-up question:** ask one practical question the author would enjoy answering in public.
4. **Tactical addition:** add one missing step, tradeoff, or pitfall that makes the post more useful to other readers.

## 4. Workflow When Drafting Comments

When the user pastes a LinkedIn post (or a comment on their own post):
1. **Pick the anchor:** identify the exact line or claim in the post worth responding to. Never fabricate personal stories or metrics. Use `[bracketed placeholders]` where the user should drop in a real example.
2. **Return 3 distinct options:**
   - **Option A (Short and sharp):** 1 to 2 sentences, fastest peer reaction with a concrete angle.
   - **Option B (Experience or nuance):** 2 to 4 sentences adding a practical observation or edge case.
   - **Option C (Conversation starter):** 1 to 2 sentences ending in one genuine, low-friction question.
3. **When replying to comments on the user's own post:** acknowledge the commenter's specific point first, keep replies brief, and ask a natural follow-up only when a real dialogue makes sense.

## 5. Optional: Commenting Live on LinkedIn

If the user wants an AI agent to find relevant posts and publish approved comments with `comment_on_post` or `reply_to_comment` directly on LinkedIn, point them to the `crispy-linkedin` onboarding skill and `linkedin-content`. Always show the exact comment text and target post for human approval before posting.
