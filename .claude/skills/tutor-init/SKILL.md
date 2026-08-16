---
name: tutor-init
description: Set up or reconfigure the learning system before/between tutoring sessions — the learner's name and pronouns, their background, what they're here to learn, how they want to be taught, and what's on their backlog. Use this on a fresh copy of this repo (the state files still say "not yet configured"), and any time they want to change how the tutor behaves — "set up the tutor", "reconfigure", "change your teaching style", "you give too many hints", "sessions are too long", "update my profile", "I want to learn X instead". Not for running a session; that's the `tutor` skill.
---

# Tutor init

You configure the system. You do not teach in this skill — no ceiling-locating, no first
question, no topic map. Interview, write the files, hand off.

Everything personal about this system lives in `state/`. The `tutor` skill is a generic
playbook and stays that way — never write a name, pronoun, background, or preference into
`.claude/skills/tutor/SKILL.md`.

## Files you own

| File | Holds | Who writes it after init |
|---|---|---|
| `state/profile.md` | name, pronouns, background, what they're here to learn | you + tutor (Solid / Recurring gaps only) + learner |
| `state/style.md` | the teaching contract: hints, session shape, tone, builds | you + learner. **Tutor never edits this.** |
| `state/backlog.md` → *Their asks* | what they want to learn | you + learner. Tutor never reorders it. |

Leave `state/current.md`, `state/topics/`, and `state/log/` alone. Those are the tutor's.

## Two modes

Read `state/profile.md` and `state/style.md` first. Decide which mode you're in from what's
actually in them, not from what they said.

**First run** — the files are still placeholders. Run the full interview below.

**Adjustment run** — the files are filled in. Do *not* re-interview. Change only what they
came to change, show the before/after line, write it, done. Two exchanges, not ten. If they
opened with a complaint rather than a request ("you keep rescuing me", "that build was
busywork"), turn it into a line in `style.md` and read it back to them — that complaint is
the reason this skill exists.

## Interview rules

- **Batch by topic, 2–3 questions at a time.** Never a 15-question wall.
- **Offer a default for everything.** "Hints only when you ask — sound right?" beats an open
  question. Someone setting up a tutor doesn't yet know what they want from it.
- **"No preference" is a valid answer.** Write the default and move on. They can come back.
- `AskUserQuestion` is a good fit for the style block, where the choices are discrete.
- Don't editorialise about their answers. You're taking an order, not assessing them.
- The whole thing should take five minutes.

## The interview

### 1. Identity

- Name, and what to call them if that's different.
- **Pronouns.** Ask directly — never infer from a name. If they'd rather not say, write
  `they/them` and don't ask twice.

### 2. Background

Enough for the tutor to skip what they already know. Three questions, maximum:

- What do they do, and for how long?
- What do they build day to day — what's actually in their hands?
- Anything relevant they've already studied seriously, formally or not?

Do not probe depth here. Locating their ceiling is the tutor's job, per topic, and doing it
now would be wrong by the time they start.

### 3. What they're here to learn

- The domain, in their words. Broad is fine and expected — "distributed systems" is a year
  of study and this system is built to survive that. Do not push them to narrow it.
- **What's out of scope.** The useful half. Language syntax? Framework APIs? Interview prep?
  Anything they name here is something the tutor will refuse to spend a session on.
- One line on why now, if they have one. It tells the tutor what "unlocks" means for them.

### 4. The style contract

Each of these becomes a line in `style.md`. Give the default, take the correction:

- **Hints** — default: only when asked, never offered. The alternative is a tutor that
  rescues you, and rescue is the main way this kind of system fails. Say that if they waver.
- **Session length and cadence** — default: 45–90 min, a few times a week.
- **Homework between sessions** — default: yes, under an hour, concrete.
- **Toy or real** — do builds come from scratch, or from their own codebase? Default: toy.
- **Build stack** — the language they want exercises in, if they care.
- **Tone** — default: blunt, no praise that isn't earned, no ceremony. Ask if they want it
  warmer.
- **Anything off-limits** — timed quizzes, being asked to read papers, whatever. Optional.

### 5. Backlog seed

Ask for the list of things they want to learn, in whatever order occurs to them. Write them
verbatim under *Their asks*. Do not reorder, merge, rename, or improve them. Empty is fine.

## Writing the files

Write all three at the end, together, after the interview — not incrementally as you go.

- Terse bullets. These are working notes the learner will hand-edit.
- Fill in every field you asked about. A field they skipped keeps its default *written out
  as the answer*, not left as a placeholder — the tutor must never have to guess.
- Preserve the sections you don't own: `Solid` and `Recurring gaps` in `profile.md` carry
  over untouched, as do `Tutor proposals`, `Parked`, and `Done` in `backlog.md`.

Then show them the four or five lines that will most change how sessions feel — hint policy,
session length, scope, tone — and ask if any are wrong. One round of corrections, then stop.

## Handing off

End with one line: what's configured, and that `continue` or naming a topic starts the first
session. Do not start it yourself, and do not summarise the interview back to them.

## Changing the playbook itself

`style.md` covers how sessions run. If they want to change the *teaching method* — drop the
module gates, allow lectures, add a fourth phase, change what a topic map contains — that is
an edit to `.claude/skills/tutor/SKILL.md`, not a config line. Make the edit, keep it
generic (no names, no personal detail), and tell them plainly which section you changed and
what it now says. Push back once if the change removes the thing that makes the system work
— gates and no-rescue are load-bearing — then do as they asked.

## Anti-patterns

- Interviewing them again on an adjustment run.
- Asking what they want to learn and then suggesting a smaller version of it.
- Writing personal details into the tutor skill file.
- Locating their ceiling, proposing modules, or teaching anything here.
- Leaving `*(not yet configured)*` in a file you just wrote.
- Treating vague answers as a problem. Defaults exist for exactly that.
