# Profile

Who the learner is, and what they've actually demonstrated.
Durable observations only — things still true in three months.
The learner edits this file directly; their corrections are final.

Run the `tutor-init` skill to fill in or change the top three sections.

## Identity
- Name: Sudarshan

## Background
*(role, years, what they build day to day, relevant prior study)*
- Backend developer at fueleo — an operational SaaS (close to an ERP) for fuel marketers in the USA. 1.5 years there.
- Works in Python: FastAPI, SQLAlchemy/Postgres, taskiq, Centrifugo, LangChain, Docker.
- One of the main people making backend decisions at fueleo. No senior backend engineers above them.
- Also does the AI work there, but applied rather than research: basic RAG, email parsing, that tier.
- BSc CSIT (recent graduate). 6-month AI fellowship, plus an earlier AI internship.
- Most work at fueleo arrives as business complexity, not as technical spec.

## Here to learn
- Domain: backend, broadly and deeply. Fundamentals and architecture over tools. Explicitly aimed at scale
  the system hasn't hit yet — 20 orders/day → 2000, 5 drivers → 100, hundreds of thousands of data points.
  Priority is on the judgment an AI assistant handles badly: design decisions, tradeoffs, failure modes.
- AI is a secondary interest at most — considers their AI foundation adequate for what they need.
- Out of scope: language syntax; frameworks and APIs (FastAPI/SQLAlchemy/etc. at docs level); anything that
  is about code rather than architecture and fundamentals. Framework specifics only when a topic genuinely
  cannot be taught without them.
- Why now: they're the senior backend voice at fueleo with nobody above them to learn from, and they can
  handle the current scale. They want to still be able to handle it as the company grows.

## Solid
*(demonstrated, not assumed — the tutor writes this)*
- Practical concurrency instinct without the vocabulary: reached for `SET balance = balance - 30`
  and row locks unprompted, and correctly described a blocked transaction re-reading the new row
  version after the other commits.
- Derives design rationale when asked "why not the obvious alternative" — got the line-pointer
  indirection argument (defragment a page without rewriting every index) from a bare prompt.
- Arithmetic on physical layout is reliable; does the estimation rather than hand-waving it.
- Asks when he doesn't understand instead of bluffing forward. Stopped the module twice to get
  page structure nailed down. Treat those stops as signal, not as lost time.

## Recurring gaps
*(patterns seen across multiple topics, with evidence — the tutor writes this)*
- **Answers "what would you do", skips "what does it cost".** Twice in the first session
  (2026-08-16). Both times the fix was right and the price went unnamed. Ask the cost as a
  separate question; don't accept it bundled.
- **Adjectives where numbers belong.** "Slightly slower" for what was ~200 extra random page
  reads (2026-08-16). Push for a count of reads/rows/pages before accepting an answer.
- *(inferred, not yet confirmed)* 1.5 years spent on business complexity means correctness
  intuition is well developed and performance intuition is nearly absent — he says so himself.
  Expect the gap to be knowledge, not ability.
