# Decisions and reasons

What we decided while building HabitPuck, and why. **Based on** says how much is behind it: *evidence* (studies), *practice* (how other trackers do it), or *principle* (our own idea of a good product). Technical decisions are in the [code repo](https://github.com/habitpuck/habitpuck/blob/main/docs/planning/decisions.md).

## The object

**A device instead of an app.** *Principle, weak evidence.* It is always visible, does one thing and has a place. We do not claim that it works better than an app, because [nobody has shown that](evidence.md#physical-devices).

**Set up in the browser, use on the puck.** *Principle.* Typing on a round display is no fun. Everything you do once happens on a large screen, everything you do daily takes one tap.

**It works without network and server.** *Principle.* A habit does not wait for Wi-Fi.

**The puck has a face.** *Principle.* Every finished habit adds a piece to its smile. Without progress there is no smile yet, but never a sad face.

**It needs no care.** *Principle.* A tracker that wants a routine of its own is [one more chore](voices.md). Once it is set up, nothing in HabitPuck waits to be tidied, read or confirmed.

## Counting

**Logging takes one tap.** *Evidence, good.* [Recording what you do](evidence.md#recording-what-you-do) is the best supported technique of all. Every extra step works against it.

**One execution of a habit is a habiton.** *Principle.* The word had drifted: the API said *set*, the code said *session*, the log said *attempt*, the setup said *entry*. One word for the smallest unit of a habit has to fit a dead hang, a glass of water and a noted swear alike, so it became a coinage: as the photon is to light, the habiton is to a habit. An attempt keeps its job as a habiton below its target. The API, the code and the database say it as well. What it consists of: [data contract](https://github.com/habitpuck/habitpuck/blob/main/contract/data.md). Naming rules: [pillars.md](pillars.md).

**You can count without wanting anything.** *Evidence, moderate.* A habit needs no goal. In phone-based activity programmes, [recording alone brought a clear gain](evidence.md#recording-what-you-do). And "how often do I open the fridge?" is a fair question on its own.

**A target you missed does not count, but it is kept.** *Principle.* 40 of 60 seconds is not done, otherwise the target means nothing. But it is not nothing either, so we call it an attempt. It stays in the log and in the calendar, and a second number can show what it would be if every attempt counted.

**The puck asks whether you finished.** *Principle.* When the time is up, it cannot know whether you held the plank or only the clock did. So it asks, and a no is as easy to tap as a yes.

**Numbers do not add up over the day.** *Principle.* 400 words and later 600 are not 1000 words in one go. You enter the number once, when you have reached it.

**Goals per day, week or month.** *Practice.* Calling a friend is not a daily habit, and it does not have to pretend to be one.

**Some habits are there to be avoided.** *Principle, with indirect evidence.* You note them when they happen, not every evening that they did not. The puck says "Noted" and nothing else. What is known about that, and what is not: [evidence.md](evidence.md#not-doing-something).

**The day ends at midnight.** *Principle.* Other trackers stretch the day into the night. We chose the rule nobody has to look up.

## Missing and returning

**A missed day is information, not a failure.** *Evidence, moderate.* [One miss does no measurable harm](evidence.md#missing-a-day). No red, no "lost", no reproach.

**The return gets the warmest welcome.** *Evidence, moderate.* In the largest field experiment on the topic, a small reward for coming back after a miss did best.

**A percentage instead of streaks.** *Principle, with moderate evidence against broken streaks.* Streaks motivate while they last and [hurt when they break](evidence.md#streaks). They also make no sense for anything that is not daily. So HabitPuck shows how much of a habit something is, from 0 to 100%. For something you want to stop, the same number should fall. We do not say from which percentage on it *is* a habit, because no study we know does.

**Any day is a good day to return.** *Evidence, moderate.* Mondays help people start, but waiting for one turns a missed day into a missed week. So the welcome does not depend on the calendar.

**No reset of what you achieved.** *Evidence, moderate.* New weeks help people start, but [wiping good results lowers motivation](evidence.md#fresh-starts).

## Reminding and rewarding

**A cue for every habit, if you like.** *Evidence, good in general, small for exercise.* "After brushing my teeth" [costs one sentence](evidence.md#cues-and-plans).

**At a time you choose, only while the habit is open, with at most two repeats.** *Evidence, moderate.* That reminders help is fairly clear, [which form is best is not](evidence.md#reminders). The number of repeats is our choice.

**In your own words.** *Principle.* You write what the puck says, or leave it empty. We do not know of a study that compares both, but nobody knows better than you what gets you up.

**Instant, pleasant feedback.** *Principle, with indirect evidence.* What people enjoy, they keep doing. A vibration is [not the same as joy](evidence.md#immediate-rewards), so we call it good craft and nothing more.

## Data

**You own the log.** *Principle.* Every habiton stays in your home and can be exported at any time.

**Two habits next to each other, but no cause.** *Principle.* You can lay other habits over a calendar and see how often they come together. That is counting. Whether one leads to the other, nobody can tell from it, and the page says so.

**The puck shows today, the web app the past.** *Principle.* First we wanted to leave all charts to other programs. But not everyone runs Home Assistant, and looking back is when a log pays off. So calendars, months and a review of the year belong in HabitPuck itself. They describe and never judge.

**What you did stays, whatever you change.** *Principle.* A habiton that reached its target stays done. How often it should happen is a matter of today: the past is read with the habit as it is now.

**Never how much time is left.** *Principle.* Some trackers show a whole life as dots. That drives some people and [frightens others](voices.md). We look back at what was done, and only when asked.

## What we left out

| Idea | Why |
|---|---|
| "66 days to a habit" | The famous figure is the median of 39 people. The [range](evidence.md#how-long-it-takes) runs from days to almost a year |
| "Your phone drains your brain" | The study is famous, [replications disagree](evidence.md#what-we-do-not-claim) |
| Stronger reminders after two missed days | No evidence, and pressure is what we want to avoid |
| Streaks, also as "your longest one was 23 days" | Point at the loss, and say nothing about a habit for every third day |
| Points, levels, penalties, rankings | See [trackers.md](trackers.md#what-we-leave-out) |
| A limit on the number of habits, or a hint that there are too many | Nobody asked for that advice, and [no study](evidence.md#how-many-at-once) says where too many begins |
| Importing the log of another tracker | HabitPuck is where a log begins. Data flows out of it, not in |
| "8 habits are the sweet spot", or any other number | We found [no study](evidence.md#how-many-at-once) that names one |
| Motivational quotes | We know of no evidence for them, and they get old fast |
| "One of several is enough", with tags and groups | We had built it, and it was too hard to explain. "Some fresh air" can be a walk or the balcony, so the idea is good. It may come back in a simpler form |
| Recognising activities by sensor | A promise we could not keep. Counting how often a door moves is another matter, the puck need not know what it is |
| Rep, tick, vote or bit as the name for one execution | Rep is gym slang and would celebrate a noted relapse, tick names the button and is already a mode, vote becomes a ballot in German, bit belongs to computers |

## Who it is for

**For all kinds of habits, not mainly for sport.** The first design was built on weight plates. It looked good and told everyone else that this was not for them. HabitPuck can count push-ups, but it is not a gym companion. How we sort habits: [taxonomy.md](taxonomy.md).
