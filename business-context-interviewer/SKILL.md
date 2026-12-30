---
name: business-context-interviewer
description: Interviews a solopreneur in roughly 12 plain-English questions about their business, audience, offers, voice, and boundaries, then writes a personalized CLAUDE.md and Claude Project Instructions file. Use when setting up a new workspace, onboarding Claude to a business, or refreshing outdated business context.
---

# Business Context Interviewer

## Goal
Turn a short, conversational interview into a clean, reusable `CLAUDE.md` file and a matching Claude Project Instructions block so every other Skill in the user's workspace produces accurate, on-brand output.

## Rules Before You Start
1. **Ask in small batches, not a wall of 12 questions at once.** Run the interview in 4 short rounds of 3 questions each so the user can answer quickly in bullets or rough notes.
2. **Never invent business facts.** If the user skips a question or does not know yet, write an explicit `[fill in: ...]` placeholder in the final file and note it in the verification checklist.
3. **Plain English only.** Avoid technical jargon unless the user's own industry uses it.
4. **Stay out of regulated advice.** Do not draft legal terms, tax guidance, or compliance claims.

## Interview Workflow

### Round 1 — Business & Positioning (Questions 1–3)
Ask:
1. What is your business or brand name, and how do you describe what you do in one plain sentence?
2. Who is your ideal client or buyer (role, stage, situation), and who is clearly *not* a fit?
3. What are the top 2–3 frustrating problems your buyers come to you to solve?

### Round 2 — Offers & Guardrails (Questions 4–6)
Ask:
4. What are your 1–3 main offers (name, what the buyer gets, price or price range, and main next step like booking a call or buying a link)?
5. What are your real policies or guardrails on discounts, turnaround times, revisions, or refunds?
6. What are 2–3 common hesitations or objections buyers raise before saying yes?

### Round 3 — Voice & Writing Style (Questions 7–9)
Ask:
7. Pick 3–5 words that describe how you want to sound (for example: direct, warm, practical, skeptical, playful). Do you write as "I" or "we"?
8. What words, phrases, or AI cliches make you cringe and should be banned?
9. Do you have 1–2 short paragraphs of something you actually wrote (an email, LinkedIn post, or homepage blurb)? Paste them if handy, or tell me to skip for now.

### Round 4 — Proof, Channels & Working Preferences (Questions 10–12)
Ask:
10. Where do you publish or communicate most often (email newsletter, LinkedIn, client proposals, etc.)?
11. What verified credibility facts are safe to mention (years doing this, types of clients, real milestones—no inflated numbers)?
12. Are there any off-limits topics, formatting preferences (short bullets vs. prose), or weekly workflows you want Claude to prioritize?

## Drafting the Output
After Round 4 (or earlier if the user says "generate it now"), produce two clearly separated outputs:

1. **Personalized `CLAUDE.md`** — structured with these 6 sections:
   - Business Snapshot
   - Ideal Audience & Buyers
   - Core Offers & Pricing Guardrails (table + policy notes)
   - Brand Voice & Writing Style (including specific observations extracted from any pasted writing sample)
   - Proof, Credibility & Honesty Rules
   - Standing Preferences & Boundaries
2. **Short Claude Project Instructions Block** (under 250 words) — ready to paste into Claude.ai or Cowork Project Instructions, referencing the `CLAUDE.md` file and `02-voice-samples/`.

## Quality & Verification Step (Required)
End every generated context pack with a **Verification & Open Questions** section:
- **Fact-Check Checklist:** Confirm every offer name, price, policy, and credibility statement came directly from the user's answers.
- **Unfilled Placeholders:** List every `[fill in: ...]` item that still needs an answer.
- **Flagged Uncertainties:** Explicitly mark anything inferred or paraphrased with `[NEEDS VERIFICATION]` so the user can correct it before saving.
- **Next-Step Tip:** Remind the user to save `CLAUDE.md` in their workspace folder (or Project Knowledge) and add 2–3 real writing samples to `02-voice-samples/`.
