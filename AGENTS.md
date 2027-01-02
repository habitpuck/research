# AGENTS.md

This repo collects the reasons behind HabitPuck: what studies say, what other trackers do, what people say about them, and what we decided. It is text only: no code, no build, no tests.

**Research serves the product.** The [mission of the product](https://github.com/habitpuck/habitpuck/blob/main/docs/what-is-habitpuck.md) stands above everything here, above all its test for every idea. What we collect must serve one of the [four pillars](pillars.md): build or break habits are the goals, track and review are the ways. HabitPuck is first of all a helper for tracking, so that pillar comes first when there is a choice. If it serves none, it does not get collected. The maintainer decided on the pillars, so do not change them unless he asks for it.

## Read before you start

- The [mission of the product](https://github.com/habitpuck/habitpuck/blob/main/docs/what-is-habitpuck.md)
- [pillars.md](pillars.md): the four pillars and the naming rules
- [decisions.md](decisions.md): what we decided, and what we dropped
- [questions.md](questions.md): what is open, and the leads not read yet

## Where things go

| You have | It goes to |
|---|---|
| A finding from a study | [evidence.md](evidence.md), under a heading that names the question |
| A study you have not read in full | [questions.md](questions.md), under *To read*, not into evidence.md |
| How another tracker works | [trackers.md](trackers.md) |
| What people say about trackers | [voices.md](voices.md) |
| A decision we took, or dropped | [decisions.md](decisions.md) |
| A kind of habit, or a way to sort them | [taxonomy.md](taxonomy.md) |
| A question we cannot answer yet | [questions.md](questions.md) |

Nothing gets its own file for one scan or one topic. The files are the six above and pillars.md, plus the README and this one.

## Fixed rules

1. **Findings and conclusions stay apart.** What a study says comes first, what we make of it starts with **In HabitPuck:**. The summary table keeps the same order.
2. **Every claim has a source that others can open,** and that source says it. Take authors, year and title from the source itself, never from memory. New sources become the next numbers in the reference list of evidence.md.
3. **Say what was actually read.** Abstract, summary or full text: the text says so, and evidence.md keeps the dates of the checks in its header.
4. **Confidence is our own judgement** and uses the words of the README: *good, moderate, weak, contested*. A finding does not get a better grade because it fits the product.
5. **Behaviour is not habit.** Many studies measure whether people did something, not whether it became a habit. Say which of the two a study measured. Dependence and illness are neither: such cases can hint at something, but they prove nothing about everyday habits.
6. **Keep the things we do not claim.** No medical advice, no "makes habits form faster", no "a dedicated device beats an app". New promises do not get added silently.
7. **Use the naming rules of [pillars.md](pillars.md)**: review, not insights; track, not monitoring.
8. **Check the source itself, not a summary of it.** Search results, blogs and press releases are leads, not evidence.

## Language and style

- Everything in the repo is in English: files, commits, issues. Conventional Commits, mostly `docs: ...`.
- Plain sentences, no hype. A finding does not get louder words than it deserves.
- The text is under CC BY-SA 4.0. Quote others only briefly, and with the source.

## How to work

1. Start from a question the product needs answered, and say which pillar it serves.
2. Read what is there first: a question already answered, a decision already taken or a lead already listed changes what you do.
3. Keep the files cross-linked: when a file or a heading is renamed or removed, every link to it goes with it, in this repo and in the others. The [code repo](https://github.com/habitpuck/habitpuck) and the [website](https://github.com/habitpuck/habitpuck.github.io) link to single headings here. There is no test for that, so search for the name.
4. Do not commit or push unless the maintainer asked for it.
