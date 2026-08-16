# Self-Learning Tutor

A long-running, self-directed learning system built on Claude Code. You tell it what you want
to learn and how you want to be taught; it teaches through interrogation, building, and
debugging, never lecture. State lives on disk in plain markdown, not in the conversation, so a
session picks up exactly where the last one left off, weeks later if needed.

Nothing here is specific to one person — the repo ships unconfigured, and the first thing you
do is make it yours.

## First run

Clone it, then run `claude` from this directory and say:

```
set up the tutor
```

That triggers the `tutor-init` skill: a five-minute interview covering your name and pronouns,
your background, what you want to learn (and what you explicitly don't), and how you want
sessions to run — hints, length, homework, tone. It writes `state/profile.md`,
`state/style.md`, and your backlog. Then you're ready.

## Using it

Run `claude` from this directory and just talk to it:

- **`continue`** — resumes the active topic from `state/current.md`. This is the default
  action if you show up with no instruction.
- **Name a topic** (e.g. "let's do database internals") — starts a new topic if none is
  active, or offers a menu from `state/backlog.md`.
- **Ask to be quizzed/tested** — triggers a check inside the current phase.
- **Mention something you want to learn later** — gets added to the backlog for approval,
  not started immediately.

There are no special commands to memorize. The `tutor` skill picks up on intent automatically.

## Changing how it teaches

Say what's wrong, in plain words — "you're giving me too many hints", "sessions are too long",
"stop the homework", "I want builds in Rust", "I don't care about distributed systems anymore".
That re-enters `tutor-init`, which edits `state/style.md` and hands you straight back. You can
also just open the file and edit it yourself; the file wins over anything the model remembers.

`style.md` covers how sessions run. If you want to change the *teaching method itself* — the
phases, the gates, what a topic map contains — that's `.claude/skills/tutor/SKILL.md`, and
you can edit it directly or ask for the change.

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

Sessions favor struggle over hand-holding: by default hints come only when you ask, exercises
are never syntax-error chores, and nothing gets rescued just because you look stuck. All of
that is adjustable in `state/style.md` — but the no-rescue default is the part that makes the
system work, so change it knowingly.

## Layout

Two skills, and a pile of markdown:

- **`.claude/skills/tutor-init/SKILL.md`** — the setup interview. Owns your profile, your
  style contract, and the seed of your backlog. Re-runnable any time, and only changes what
  you came to change.
- **`.claude/skills/tutor/SKILL.md`** — the teaching playbook: phases, gates, session
  protocol, tone. Deliberately generic; it holds no personal detail. Edit it directly if the
  teaching *method* feels wrong.
- **`state/profile.md`** — who you are and what you've demonstrated: name, pronouns,
  background, the domain you're here for, plus strengths and recurring gaps the tutor observes
  over time. Edit it freely — your corrections always win over the tutor's inferences.
- **`state/style.md`** — the teaching contract: hint policy, session length and cadence,
  homework, toy-or-real builds, tone, anything off-limits. The tutor follows this file and
  never writes to it.
- **`state/current.md`** — the active topic, module, phase, what's shaky, and the open
  assignment. Read first at the start of every session.
- **`state/topics/<topic>.md`** — one map per topic: its modules, their depths, what was
  deliberately deferred, and the revisit-deeper list. Copied from `state/topics/_template.md`
  by the tutor when a topic starts.
- **`state/backlog.md`** — four lists: what you've asked to learn (never reordered by the
  tutor), gaps the tutor has proposed (capped at 5, needs your approval to start), parked
  topics (stalled, no guilt, never re-proposed unprompted), and finished ones.
- **`state/log/`** — one terse file per session (`YYYY-MM-DD.md`), 5 lines max. History for
  you to read back; the tutor itself never re-reads this during a session.
- **`work/`** — wherever anything you build during a session lands.

Everything is plain markdown, meant to be read and hand-edited. If a note about you is wrong,
just delete or fix it — the file is the source of truth, not the model's memory of it.

## Starting over

Delete the contents of `state/current.md`, `state/topics/`, and `state/log/`, then run
`set up the tutor` again. Or hand the repo to someone else as-is and let them run the
interview; nothing outside `state/` knows who you are.
