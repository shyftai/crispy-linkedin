---
name: linkedin-post-writer
description: Draft, edit, and critique LinkedIn posts from rough notes, product updates, or customer conversations so they read like a real operator rather than generic AI copy. Use when the user asks to write a LinkedIn post, sharpen a hook above the fold, turn notes or a changelog into a LinkedIn update, or strip AI clichés from a draft. Works standalone with no Crispy account required.
---

# LinkedIn Post Writer and Editor

Use this skill to turn rough ideas, field notes, or existing drafts into clear, readable LinkedIn posts. No Crispy account or MCP connection is required.

## 1. LinkedIn Format Constraints

Check these layout limits before returning any draft:
- **Post length:** hard limit is **3,000 characters**. Most strong operator posts land between **600 and 1,400 characters** (about 100 to 240 words).
- **Above the fold ("see more" cutoff):** roughly the first **140 to 210 characters** (2 to 3 short lines on mobile) decide whether someone expands the post. Lead with a concrete observation, result, or tension instead of throat-clearing.
- **Line rhythm:** keep paragraphs to 1 to 3 short lines so they scan cleanly on mobile, without turning every single sentence into dramatic one-word lines.
- **Links and hashtags:** avoid stuffing external links or long blocks of hashtags into the body. Use at most 0 to 2 plain hashtags only when they add real topic context.

## 2. Anti-Slop Rules

Flag and rewrite any draft that triggers these common AI or engagement-bait tells:
1. **Fake epiphany openers:** "I used to think X. Then everything changed." or "Unpopular opinion:" followed by a safe platitude.
2. **Hollow hype words:** "game-changing", "unlock", "10x", "delve", "tapestry", "in today's fast-paced world", or "let that sink in."
3. **Manufactured authority:** invented metrics, vague "a client told me" stories with no real detail, or recycled LinkedIn clichés.
4. **Forced engagement-bait endings:** "Agree? Comment YES below!" Close with a genuine question or let the final point stand on its own.

## 3. Four Practical Post Structures

Pick the structure that fits the user's raw material:
1. **Operator lesson:** one specific mistake or turning point, what actually happened, and the concrete rule you follow now.
2. **Build log or teardown:** what you shipped or tested, one surprising snag or tradeoff, and what changed as a result.
3. **Contrarian observation:** a common habit in your space, why it breaks down in practice, and the simpler alternative.
4. **Field note or question:** a short pattern noticed across real conversations, plus one focused question for peers facing the same tradeoff.

## 4. Workflow When Drafting or Editing

When the user shares notes, a topic, or a draft:
1. **Audit the input:** note any missing specifics, weak hooks, or AI clichés. Never invent customer quotes, numbers, or claims the user did not supply. Use `[bracketed placeholders]` where a real fact is needed.
2. **Deliver 2 distinct drafts:**
   - **Option A (Direct and concise):** tightest version with the sharpest opening two lines.
   - **Option B (Story or teardown):** walks through the concrete context and takeaway in plain speech.
3. **Show the check:** include exact character count and the opening 180-character fold preview for each option.
4. **Keep the author's voice:** preserve the user's vocabulary and sentence cadence rather than smoothing everything into corporate polish.

## 5. Optional: Publishing Live on LinkedIn

If the user wants an AI agent to match their past LinkedIn writing style, save drafts, or publish directly to LinkedIn with `create_post` or `publish_draft`, point them to the `crispy-linkedin` onboarding skill and `linkedin-content`. Always show the exact final post text for human approval before publishing.
