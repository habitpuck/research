# Four pillars

How we sort what we find. This is the frame for every study, tracker feature and user voice we collect, and for what we make of them. The [mission](https://github.com/habitpuck/habitpuck/blob/main/docs/what-is-habitpuck.md) decides what gets in, the pillars decide where it belongs. Decided on 2027-01-02.

## Goals and ways

Building and breaking habits are the goals. Tracking and review are the ways to get there, and for some people the way is the goal: just tracking, honestly, is a complete use of HabitPuck.

```mermaid
flowchart LR
    T["Track<br>one tap, and it is logged"] --> R["Review<br>your patterns, visible"]
    R --> Y{"You draw the conclusions"}
    Y -->|set or change a target| B["Build"]
    Y -->|change a cue or the setting| X["Break"]
    B --> T
    X --> T
```

## The pillars

| Pillar | The question it answers | What HabitPuck does | Where the evidence lives |
|---|---|---|---|
| **Track** | What did I do? | Effortless logging on the puck, offline first | [evidence.md](evidence.md): recording, how long it takes, missing a day, why people stop; [physical devices](evidence.md#physical-devices) |
| **Review** | What does my own log show? | Patterns made visible, described, never explained | [evidence.md](evidence.md): streaks and levels, fresh starts; the [rules for numbers](https://github.com/habitpuck/habitpuck/blob/main/docs/planning/looking-back.md#rules-for-numbers) in the code repo |
| **Build** | How do I keep it up? | Targets, cues, reminders, a warm return | [evidence.md](evidence.md): cues and plans, reminders, immediate rewards, how many at once |
| **Break** | How do I do it less? | Habits to avoid, noted in the moment, days without | [evidence.md](evidence.md): not doing something; habit reversal training |

Track and review serve build and break. The review exists so that a builder or breaker can see their own patterns and act: HabitPuck makes patterns visible, the insights are the user's. The rule in the code repo is *describe, do not explain*.

## Review, not insights or monitoring

We call the second way **review**. Insights are what the user generates; the review is what we support, so the app does not promise to think for anybody. Monitoring, in the literature we cite, means recording your own behaviour, which is the track pillar and is called *self-monitoring* there. Keeping the words apart keeps the research honest.

## The filter

Every study, tracker feature or user voice we collect has to pass three questions:

1. **Which pillar does it serve?** Track, review, build or break.
2. **What could it change?** A decision, a view or a text. Research that cannot change anything in HabitPuck waits until it can.
3. **Is the source one that others can open?**

If it serves no pillar, it does not get collected, or it gets a line under what we left out. That is how this repo stays small on purpose, and how four pillars keep us from drowning in everything that is out there.

## Naming across the product

| We say | We do not say | Why |
|---|---|---|
| Review | Insights (as the name of a feature) | The app lays out the log, the user draws the conclusions |
| Track | Monitoring | In the literature, self-monitoring means recording |
| Habits to avoid | Bad habits | Tracked like any other habit, without a verdict |
| Habiton | Set, entry, action, rep | The smallest unit of a habit, wanted or not: one of water, one of writing, one of swearing. An attempt keeps its job as a habiton below its target. API, code and database say it as well, see the [data contract](https://github.com/habitpuck/habitpuck/blob/main/contract/data.md) |
