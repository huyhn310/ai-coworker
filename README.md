# AI Coworker — an autonomous engineering agent

> A production LLM/agentic system I designed and built to give a lean engineering team
> outsized leverage. It triages tickets, investigates bugs to root cause, opens fix PRs,
> reviews code, and lives in Slack. Adopted team-wide; cut bug-resolution time ~80%.

*This is a sanitized architecture writeup — design, decisions, and lessons. It does not
contain proprietary code.*

---

## The problem

When our startup pivoted into web3 gaming, the support and bug load outgrew the team. Player
reports, on-chain edge cases, and reproduction-heavy bugs piled up faster than a lean team
could triage — let alone fix. Hiring wasn't the answer; **leverage** was.

So instead of another dashboard, I built an agent that does the actual work.

## What it does

| Capability | What happens |
|---|---|
| **Triage** | Reads incoming tickets / bug reports, classifies and prioritizes them. |
| **Investigate** | Traces logs, data, and code to find the likely root cause — the most time-consuming step. |
| **Propose & open PRs** | Drafts a fix and opens a pull request for human review. |
| **Code review** | Reviews PRs against our engineering standards. |
| **Slack-native** | Lives where the team works; anyone can ask it, in plain language, for far more than the original use cases. |

Because it was exposed in Slack as an open-ended assistant, it became a **platform**: the team
built on top of it (e.g., a teammate added automated business + engineering reporting).

## Architecture (high level)

```
            ┌─────────────┐      ┌──────────────────┐
 Slack  ──▶ │  Orchestrator│ ───▶ │  Tool / skill set │
 Tickets──▶ │  (router +   │      │  • code search    │
 Webhooks──▶│   planner)   │ ◀─── │  • log/DB query   │
            └─────┬───────┘      │  • git / PR       │
                  │              │  • report gen     │
                  ▼              └──────────────────┘
          ┌───────────────┐
          │ RAG retrieval  │  ← vector DB of codebase, docs,
          │ (grounding)    │     and historical incidents
          └───────┬───────┘
                  ▼
          ┌───────────────┐
          │ LLM (Claude /  │  → grounded answer / action
          │  GPT APIs)     │
          └───────────────┘
```

**Stack:** Python · LLM APIs (Claude / GPT) · RAG over a vector database · Slack integration ·
Git/PR automation.

## Key design decisions

1. **Grounding over raw model size.** RAG over our *own* codebase, docs, and past incidents
   beat a bigger model with no context. The retrieval layer is what made answers trustworthy.
2. **Agent, not chatbot.** The value was in *taking actions* (investigate, open a PR), not
   conversation. Each capability is a tool the planner can call.
3. **Earn trust in stages.** It started as a *suggester*. Only once its output was reliably
   correct did we let it open PRs. A human stayed in the loop until the data justified more autonomy.
4. **Meet people where they work.** Putting it in Slack drove adoption — and the team found
   uses (and built features) we never designed for.
5. **Scope + guardrails.** An agent is a teammate you onboard: clear scope, clear guardrails,
   and feedback loops so it improves.

## Results

- **~80%** less time on bug resolution (**~95%** on the investigation step alone)
- Engineers redirected from repetitive triage to judgment-heavy work
- A tool the whole team reached for daily

## What I'd do differently

- Invest in **evaluation harnesses** earlier — measuring agent accuracy per task type makes the
  "when do we trust it more" decision data-driven instead of intuitive.
- Treat prompts and tools as **versioned artifacts** with regression tests from day one.

---

*Built by [Brian Hoang Ngoc Huy](https://www.linkedin.com/in/brian-hoang-ngoc-huy/) — Head of
Engineering, DayOne/Uncharted. Open to engineering leadership / senior IC roles.*
