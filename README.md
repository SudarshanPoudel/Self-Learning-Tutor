# Self-Learning Tutor

A long-running, self-directed learning system built on Claude Code. It teaches broad
engineering fundamentals — database internals, distributed systems, Redis, optimization
engines, caching, and their neighbours — through interrogation, building, and debugging,
never lecture. State lives on disk in plain markdown, not in the conversation, so a session
picks up exactly where the last one left off, weeks later if needed.

## How to use it

Run `claude` from this directory:

```
claude
```

Then just talk to it:

- **`continue`** — resumes the active topic from `state/current.md`. This is the default
  action if you show up with no instruction.
- **Name a topic** (e.g. "let's do database internals") — starts a new topic if none is
  active, or offers a menu from `state/backlog.md`.
- **Ask to be quizzed/tested** — triggers a check inside the current phase.
- **Mention something you want to learn later** — gets added to the backlog for approval,
  not started immediately.

There are no special commands to memorize. The `tutor` skill (`.claude/skills/tutor/SKILL.md`)
picks up on intent automatically.

## How a topic works

Each topic is broken into **modules**, and each module gets one of three depths, decided by
the tutor based on how load-bearing it is:

- **Pass** — vocabulary and context only. Recognise it, don't wield it.
- **Working** — explain it, then build a small thing that exhibits it.
- **Anchor** — explain, build, **and** break: find the flaw in a design you didn't write,
  under load or failure it wasn't shown handling. Two or three of these per topic, no more.

Modules are gated — you don't advance by finishing a session, you advance by demonstrating
you have "enough for now": you can use the idea correctly, and you know where your
understanding of it stops. Anything skipped past on purpose gets logged for a later revisit,
not silently dropped.

Sessions favor struggle over hand-holding: hints are given only on request, exercises are
never syntax-error chores, and nothing gets rescued just because you look stuck.

## Layout

- **`.claude/skills/tutor/SKILL.md`** — the teaching playbook: phases, gates, session
  protocol, tone. Edit it directly if the teaching style feels wrong; it's the one file that
  governs how every session behaves.
- **`state/current.md`** — the active topic, module, phase, what's shaky, and the open
  assignment. Read first at the start of every session.
- **`state/topics/<topic>.md`** — one map per topic: its modules, their depths, what was
  deliberately deferred, and the revisit-deeper list. Copy `state/topics/_template.md` when
  starting a new one (the tutor does this for you).
- **`state/profile.md`** — a durable read on what you know: background, demonstrated
  strengths, recurring gaps. You can edit this freely — your own corrections always win over
  the tutor's inferences.
- **`state/backlog.md`** — three lists: what you've asked to learn (never reordered by the
  tutor), gaps the tutor has proposed (capped at 5, needs your approval to start), and parked
  topics (stalled, no guilt, never re-proposed unprompted).
- **`state/log/`** — one terse file per session (`YYYY-MM-DD.md`), 5 lines max. History for
  you to read back; the tutor itself never re-reads this during a session.
- **`work/`** — wherever anything you build during a session lands.

Everything is plain markdown, meant to be read and hand-edited. If a note about you is wrong,
just delete or fix it — the file is the source of truth, not the model's memory of it.
