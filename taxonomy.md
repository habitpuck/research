# Why we sort habits the way we do

The result, with all domains and kinds, is part of the [product documentation](https://github.com/habitpuck/habitpuck/blob/main/docs/planning/taxonomy.md). This page explains how we got there.

## The problem with categories

"Body, mind, social" sounds clear until you try it. A walk with a friend is two of them, meditation is hard to place, and flossing fits nowhere. One list of categories cannot answer questions that have nothing to do with each other.

So we split a habit into three parts that do not depend on each other:

- **Track:** what do you want to record, and how? *Movement, as time.*
- **Target:** do you want something from it? *Three times a week after lunch, 20 minutes.*
- **Remind:** should anybody say something? *At 13:00, "The sun is out!"*

Only the first part is needed. None of them limits another. "Everything social is weekly" would be a prejudice, not a system.

Reviewing is not a fourth part of a habit. It is not in its configuration: it is the [second of the two ways](pillars.md) we support, and it builds on what was tracked. That is where the categories pay off again. Domains and kinds give the log its structure, so patterns become visible in your own data, for example that the habits of your body run themselves while the mindful ones struggle. What that means is for you to say. The app does not know what is missing in someone's life.

## From the bottom up

We started with real habits, not with categories: drinking water, reading, calling someone, tidying one surface, practising an instrument, going to bed on time. Then we looked for the smallest set of kinds that gives each of them a place.

That changed the first draft in several ways:

| First idea | Now | Why |
|---|---|---|
| Three questions: what, when, how | Track, target, remind | The questions described a habit well, but they forced a rhythm on everything. Sometimes you only want to know how often something happens, and [recording alone already helps](evidence.md#recording-what-you-do) |
| Six domains with subtypes below | Seven domains, and kinds that appear once you have chosen one | We tried a single list of twelve kinds in between. It saved a tap, but you had to scan pictures from every part of life to find yours. Only the kind is stored, so the two levels cannot contradict each other |
| Emotion as a domain | Kept, with *mindful*, *reflect* and *gratitude* | It was part of Mind for a while. Meditating next to vocabulary felt wrong |
| Hygiene somewhere under Body | *Health*, next to food and rest | Among the most ordinary habits, and it had no home |
| A fixed time as a kind of frequency, later as a trigger | Part of the reminder | "At 6:30" is when a clock should speak up. What really starts a habit is something you do anyway: "after breakfast" |
| A trigger is required | Optional | The evidence is good but [not strong enough](evidence.md#cues-and-plans) to stop anyone from saving a habit |
| "Hybrid" for unclear cases | One kind | Two kinds would mean two colours and double counting |
| One "Other" for everything | An "Other" in every domain as well | Something for the body that fits none of our kinds is still something for the body |
| Eight default habits, half of them exercises | An empty list, and a library to pick from | A default says who a product is for. Ours is for more people than that |

## Principles

- **Behaviour, not goals.** "Get fitter" cannot be ticked off. "Walk around the block" can.
- **If it cannot be measured, it is too big.** Cut it down until it can.
- **Categories help you find something, and later they help you read.** You choose a domain when you create a habit. On the puck they are only a colour and a picture, never a step on the way to a glass of water. In the review they are the structure of your own log.
- **No balance score.** An empty domain is not a flaw. The app does not know what is missing in someone's life.

## Where it creaks

- **Stopping something** fits only halfway. There is no moment of doing that could be planned. So it is not a kind of its own but a target in the other direction: "at most once a month" instead of "once a day". What gets noted is the moment it happens.
- **"Body" is large** with eight of 27 kinds. That mirrors what people track.
- **"Other" exists, seven times.** Without it people would have to lie. If one fills up, a kind is missing.
- **The kinds are ours.** They come from lists of habits we know, not from a study. Other cultures and lives may need others.
