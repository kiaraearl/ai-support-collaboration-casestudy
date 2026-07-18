# AI as a Support Collaborator — A Practice Case Study

**Type:** Standalone case study (general practice piece — not tied to a specific employer)
**Based on:** Journey, Rema & Sage — my working AI job-search toolkit (Python/Flask, Claude API)
**Relevance:** Support/service desk QA workflows, AI-augmented Tier 1 triage

---

## Purpose

Most entry-level support and SOC roles now involve working *alongside* AI tooling rather than instead of it — reviewing AI-drafted replies for accuracy, catching what the model got wrong, and feeding corrections back into a knowledge base. I already built and run a live system that does exactly this pattern in a different domain: Journey, Rema & Sage automates my job search using Claude to draft, score, and act, with a human (me) reviewing every output before it goes out.

This case study extracts that pattern and reframes it generally — as a model for "AI as a support collaborator" — because the underlying QA discipline is the same regardless of whether the AI is drafting a cover letter or a ticket reply.

---

## The Core Pattern: AI Drafts, Human Verifies, System Learns

Every AI-assisted workflow in my toolkit follows the same three-stage loop:

1. **AI drafts** — Claude generates a response, score, or recommendation from structured source data
2. **Human reviews** — I check the draft against ground truth before anything goes out the door
3. **System captures the correction** — gaps, misses, and edits feed back into either the source data or the confidence thresholds, so the same mistake is less likely next time

This is the same loop a support QA process should run: AI drafts a ticket reply → analyst reviews for accuracy → misses get logged → knowledge base gets updated → the model has better source material next time.

---

## Mapping Toolkit Mechanics to Support Triage

| Toolkit Component | What It Actually Does | Support/QA Equivalent |
|---|---|---|
| ATS keyword scoring (`ats_score()`) | Scores 0-100% match between a job description and my resume, returns matched/missing keywords | Confidence scoring on ticket categorization — how well does this ticket match a known issue type |
| AI Score + Recommendation (Job Agent Pass 1) | Claude rates each job 1-10, flags disqualifiers and gaps, recommends APPLY NOW / REVIEW MANUALLY / SKIP | Triage confidence tiers — auto-resolve / route to human / escalate |
| `AI_SCORE_THRESHOLD` (score 7+ triggers action) | Only high-confidence matches get a generated resume + cover letter | Auto-resolution threshold — only high-confidence AI replies get sent without review |
| Recruiter Finder draft-then-review flow | AI drafts 3 outreach messages; I review and edit before clicking Add to Queue | Reviewing an AI-drafted support reply before it goes to the customer |
| `master_resume.json` / `bio.txt` | Structured source-of-truth the AI reads from to generate every draft | Knowledge base articles the AI draws from to draft ticket responses |
| Gaps / Disqualifiers fields | Explicit list of what's missing or blocking a match | Recurring miss log — what the AI keeps getting wrong or doesn't know |
| Error handling (failed scoring → REVIEW MANUALLY, run continues) | The pipeline never crashes on a single bad response; it degrades gracefully and logs the failure | Fallback routing — AI uncertainty routes to a human instead of failing silently |

---

## 1. Reviewing AI-Drafted Responses for Accuracy

Nothing in my toolkit auto-sends anything. The agentic loop (`job_agent.py`) fetches, scores, and drafts documents automatically, but every generated resume and cover letter still gets a human pass before it's used — and Rema's recruiter outreach is explicitly staged as **draft → review → add to queue**, three separate steps, not one.

Applied to support: an AI-drafted ticket reply should follow the same staging. Confidence score visible, draft visible, human approves or edits before send. The mistake to avoid is collapsing "AI drafted it" into "AI sent it" — my toolkit never does that, on purpose.

## 2. Identifying Gaps

The scoring pipeline explicitly surfaces what it doesn't know, rather than papering over it. Each job gets a **Gaps** field (certs/skills missing) and a **Disqualifiers** field (hard blockers) alongside the score — the AI is required to say what it's unsure about, not just produce a confident-sounding number.

Applied to support: a triage AI should be structured the same way — not just "resolved / not resolved" but an explicit list of what information was missing, unclear, or outside its training data. That list is the actual QA signal; a clean-looking reply with a silent gap is worse than a flagged one.

## 3. Retraining on Recurring Misses

The 30-day fallback expansion in Job Agent is a small example of the system adjusting its own behavior when the first pass underperforms (fewer than 10 strong matches → automatically widen the search window and re-score). It's not model retraining, but it's the same principle: **when the current pass isn't producing enough good matches, the system doesn't just report failure — it adjusts and tries again with a wider net.**

Applied to support: if a category of tickets keeps getting flagged REVIEW MANUALLY or generates wrong AI answers, that's a signal to either widen the source data the AI is drawing from, or tighten the confidence threshold for that category specifically until the KB catches up.

## 4. Writing Knowledge Base Content the AI Draws From

Every draft the toolkit produces is only as good as `master_resume.json` and `bio.txt` — the structured source data. When those files were sparse, the AI's outputs were generic; once I filled them in properly with real, specific detail, the tailored resumes and cover letter quality jumped. There's no separate "prompt engineering" fix for bad source data — the fix is always improving the source.

Applied to support: an AI answering tickets from a knowledge base is bottlenecked by the KB, not the model. Writing and maintaining accurate, specific KB articles is the actual lever — the same lesson, same mechanism, different domain.

---

## Why This Matters

AI-assisted support isn't "let the bot answer tickets." It's a QA discipline: draft, review, log the miss, fix the source, repeat. I already run that loop daily in a system I built and maintain myself, end to end — fetch, score, draft, human review, correct, feed forward. That's the same skill a Tier 1 analyst reviewing AI-drafted responses needs, just applied to job search data instead of ticket data.

---

## Resume Framing

This case study is framed as *directed architecture, leveraged AI-assisted tools* — I designed the workflow, the scoring logic, and the review gates; Claude Code implemented the pipeline under my direction. Same framing as the rest of the portfolio.
