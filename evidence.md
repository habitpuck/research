# Evidence

What studies say about building habits, how sure we are, and what HabitPuck makes of it. Checked against the sources on 2026-12-31, *How many at once* on 2027-01-01, and widened with a scan of the wider field and the Theory of planned behaviour on 2027-01-02. How we sort what we find is in [pillars.md](pillars.md).

Two things to know first:

- **Nobody has tested a habit tracker like this one.** Most studies below look at apps, gym programmes, pedometers and pen-and-paper plans. Applying them to a puck on a shelf is an educated guess. The studies of physical objects are in their own section, *Physical devices*, below.
- **Effects are small to moderate, and many fade.** HabitPuck can make a good intention easier to keep. It does not create one, and it is not medical advice.

## Summary

| Finding | Confidence | What HabitPuck does with it |
|---|---|---|
| Recording what you do helps you do it | good | Logging a habiton is the core of the product |
| Intentions alone do not make behaviour | good | Tracking first, targets and reminders later |
| Habits take months, and it varies hugely | good | No "21 days" or "66 days" countdown |
| One missed day does no measurable harm | moderate | A miss is shown neutrally |
| Coming back after a miss is the moment to support | moderate | The first completion after a miss gets the warmest feedback |
| Seeing a broken streak lowers motivation | moderate | No streaks. A percentage drops a little instead |
| A concrete "when X, then Y" plan helps | good in general, small for exercise | Every habit can have a cue |
| Much of the day is repetition in a stable context | moderate | A fixed place for the puck, a stable cue |
| Reminders help | moderate, best form unknown | Few, only when something is open |
| A few changes at once do not get in each other's way | moderate for two or three, unknown for more | We suggest two or three to start with, without a limit |
| Enjoying it now predicts sticking with it | moderate | Pleasant, instant feedback, no lectures |
| Gamified programmes move activity a little, and it fades | moderate | No points, badges or leagues |
| An object in the room gets more attention than a screen | weak, one small study | A puck with a fixed place |
| A phone nearby drains your mind | **contested** | Not used as an argument |

## Recording what you do

In a meta-regression of physical activity and healthy eating programmes, self-monitoring explained more of the difference between programmes than any other technique [1]. A later analysis of phone-based activity programmes found practically no effect when neither goals nor self-monitoring were used, and a clear gain with either. Using both added little [2].

A 2024 review of 41 digital habit studies lists self-monitoring, goal setting and prompts as the *most used* techniques [3]. That is sometimes quoted as "most effective", which the review's headline result does not say.

**In HabitPuck:** one tap or one button to log. Goals are optional per habit.

## Deciding is not doing

People regularly do not do what they intend to do, and the gap between intention and behaviour is one of the best replicated findings of health psychology [29]. For exercise it is especially wide. Working on motivation alone therefore reaches little, while working on how behaviour is recorded and supported reaches more.

The model behind much of this research is the Theory of planned behaviour: attitude, subjective norms and perceived control form an intention, and the intention sits right before the behaviour [45]. Across 185 studies the model explained 39% of the differences in intentions, but only 27% of the differences in behaviour [46]. Two details matter for us. When behaviour was measured objectively instead of asked, only 21% remained, so part of the usual 27% is how kindly people report themselves. And what somebody had done before predicted further behaviour even with the whole model on the table [46]. Causally it is the same picture: interventions that changed intentions by d = 0.66 changed behaviour by d = 0.36 [47]. Intention is the best single predictor there is, and it is still not the behaviour.

**In HabitPuck:** tracking is the first product. Targets and reminders come after it, and just tracking is a complete use.

## How long it takes

The famous 66 days come from a study with 96 volunteers over 84 days. The figure is the median of the 39 people whose data fitted the model well. Their range was 18 to 254 days, and everything beyond day 84 is extrapolated [4]. Exercise habits appeared slower than drinking or eating habits, but the difference was not statistically significant.

A 2024 review of 20 studies with 2,601 participants reports medians of 59 to 66 days and individual times from 4 to 335 days [5].

The "21 days" of popular advice come from no study at all. A plastic surgeon observed in a 1960 self-help book that his patients needed about three weeks to get used to their new faces, and the number wandered from there [35].

**In HabitPuck:** no promise and no countdown. The log keeps everything, so you can look at your own curve.

## Missing a day

In the 66-day study, a single missed opportunity did not noticeably disturb the process [4]. It did not test several misses in a row.

The largest field experiment on the topic followed more than 60,000 gym members through dozens of four-week programmes. 45% of the programmes raised weekly visits, by 9% to 27%. The best one paid a tiny extra reward for *returning after a missed workout*. Only 8% of the programmes still had a measurable effect after they ended [6].

**In HabitPuck:** no blame for the miss, a warm welcome for the return.

## Streaks

Seven studies compared logs that highlight an intact streak with logs that highlight a broken one. People were more likely to continue when they saw an intact streak. What counted was how the log *presented* the past, not what had happened. The harm was smaller when a broken streak could be repaired, and larger when people blamed themselves for the break [7].

Outside the lab, a product manager of Duolingo reports more than 600 experiments on its streak, and says that people are most likely to drop out in the first seven days [36]. That is a company talking about its own product, not a study, and it is about coming back, not about whether the habit does anybody good.

**In HabitPuck:** there are no streaks. We had them and planned a forgiving version, then took them out: days in a row say nothing about something you do every three days, and the part of them that motivates comes with the part that hurts. Instead there is a *habit level*, the share of your target you reached in the last weeks. **That it motivates better is not shown.** We know of no study that compares the two, and giving up intact streaks may cost something.

## Cues and plans

Plans of the form "when I have brushed my teeth, I read one page" had a medium-to-large effect across 94 tests of all kinds of goals [8]. A 2024 update across 642 tests confirmed the effect and measured it smaller on average, between 0.27 and 0.66 standard deviations depending on the outcome, larger with a real if-then format and with rehearsal [28]. For physical activity the effect is smaller: small to medium in one meta-analysis [9], about 0.25 standard deviations with reinforcement in another [10], and lower still in recent work [11]. It costs one sentence, so it is still worth it.

Habit theory points the same way: repetition in a stable context is what makes behaviour automatic [12]. Two diary studies show the context: 35% and 43% of everything people did was performed almost daily in the same place, and habitual actions came with less stress than nonhabitual ones [30]. The numbers count what already runs in a stable life, not what a product can automate.

**In HabitPuck:** an optional cue per habit, and the advice to give the puck a fixed place.

## Reminders

Timing reminders to the situation sounds convincing, but a review of such systems for physical activity called the research early-stage and drew no firm conclusion on effectiveness [13]. A small trial found tentative signs that prompts help when combined with a commitment [14].

**In HabitPuck:** a time you choose yourself, at most two repeats, and silence once the habit is done. The exact number is a design choice, not a finding.

## Immediate rewards

In five studies, how much people enjoyed an activity in the moment predicted whether they kept it up. Distant benefits did not predict it as well [15]. This is about liking the activity itself. A vibration is not the same thing, so we treat good feedback as good craft and not as a proven driver.

Enjoyment can even carry a behaviour for a while when it is tied to it: gym visits rose by up to half while tempting audiobooks worked only at the gym, then sank again over time, and teaching people the trick added little [33] [34].

In a meta-regression on physical activity habits, help with solving problems went along with stronger habits, social rewards with weaker ones [16].

**In HabitPuck:** instant, pleasant confirmation. No points, badges or leaderboards.

## Points and games

Gamified programmes do move behaviour: across 16 trials with 2,407 people, physical activity rose by a small to medium amount (g = 0.42). Against real programmes without game elements the advantage shrank to g = 0.23, and about 14 weeks after the end only g = 0.15 remained [37]. A review of health apps found slightly better activity and weight outcomes when apps used gamification, and nothing about which element did it [38]. No review isolates streaks, badges or points, and none measures habits rather than activity.

**In HabitPuck:** no points, badges or leagues. The pleasure comes from the tap, the sound and the level, not from a game.

## Fresh starts

People take up goals more often at the start of a week, month or year [17], and observation data from city cycling shows the same pattern [39]. But resetting someone's numbers helps only after a weak phase. After a strong one it *lowers* motivation [18].

Life events work like landmarks: after a move, a behaviour change intervention reached more people, because the move had disturbed old habits and something new could settle [31].

The oldest observation of this kind comes from the military. One in five US soldiers interviewed after their return from Vietnam had been dependent on heroin or opium there. In the first year at home it was about one in a hundred of all returnees, and about one in eight of those who had been dependent before [42] [44]. That was surprisingly few. The old surroundings were gone, but so were cheap and pure drugs and a setting in which using them was accepted, and a later review explains the numbers with exactly these differences [43]. Men who had used opiates before the war relapsed more often. This is one unusual case, and it is about dependence, not about everyday habits. So it is a hint that context matters next to willpower, and no proof.

**In HabitPuck:** new weeks and months simply begin. Nothing you achieved is wiped. A puck that has just arrived on a shelf may be such a moment. That is our guess, nobody has looked.

## Not doing something

Most of the research above is about *starting* something. Stopping works differently. In diary studies, people held back strong bad habits best by watching themselves closely in the moment, and an experiment supported this. For ordinary temptations that was not the best strategy [25]. The help is needed when the old cue shows up, not in the evening.

The clinical version of watching closely is habit reversal training. A meta-analysis of 18 studies with 575 people found it effective for repetitive behaviours such as tics, stuttering and nail biting [32]. It works with a therapist in clinical settings, which says nothing about noting a temptation on a shelf device.

**In HabitPuck:** a habit can be something to *avoid*. You note it on the puck when it happens, not at night that it did not. That is close to watching yourself in the moment, but it is not the same: the studies are about holding back, we only record. Whether it helps is an [open question](questions.md).

## How many at once

"One habit at a time" is common advice, and so are 3, 5 and 8. We found no study that names a best number.

What there is speaks against one at a time. In an experiment with more than 1,400 people over two months, those who worked on two health behaviours got further than those who chose one, and neither suffered [26]. A review of 61 trials with chronically ill people found that programmes aiming at several behaviours at once, mostly three, helped with almost all of them. Smoking was the exception [27]. Nobody in these studies ticked off eight things a day, so they say nothing about long lists.

**In HabitPuck:** we suggest two or three to start with, and call it what it is: common sense. There is no limit. That a page of the puck holds six has to do with the size of a finger.

## Why people stop tracking

The main reasons former users of activity trackers gave were lost motivation and events that interrupted tracking. Doubts about accuracy and usefulness mattered too [19].

**In HabitPuck:** little effort per entry, picking up again without friction, and your data stays yours.

## Physical devices

HabitPuck is an object, not an app. This is what studies say about that, and it is not much.

**A shoe that shows your activity (2025).** 24 people lived with a fitness tracker for nine weeks: three weeks alone, three weeks with a real sports shoe whose LED strip showed the day's progress, three weeks with the same shoe drawn on a tablet in a picture frame. They looked at the real shoe more often than at the picture and rated it as more motivating. Couples talked about it. **But they did not move measurably more** with one than with the other. The authors point to the small group and the changing weather [40].

**I/O Bits (2021).** Researchers built small battery-powered trackers with an e-paper display and simple buttons, each for one kind of activity and placed where that activity happens. Participants made their own and used them. The paper argues that a tracker with a place of its own avoids two problems of phones: competing with everything else on the screen, and too many steps for one entry [41]. We only read the abstract and introduction.

| Claim | Support |
|---|---|
| An object in the room is looked at more often than a screen | weak, one small study |
| It can start conversations | weak, interviews |
| It lowers the effort of logging | plausible, argued but not measured |
| It makes people do more | **not shown** |
| It makes habits form faster | **nobody has looked** |

**In HabitPuck:** the puck belongs where the habit happens or where you pass by every day. It does one job, its face smiles and never looks sad, and it keeps counting without Wi-Fi or server, because one more device must not mean one more thing that breaks.

## What we do not claim

**"Your phone drains your brain."** A well-known 2017 study reported that the mere presence of a smartphone reduces cognitive capacity [20]. A direct replication found no effect [21]. One meta-analysis found no overall effect [22], another a small one limited to working memory [23], a third a small negative effect that also includes phone *use* [24]. None of them measured habits. The honest argument for a separate device is simpler: it is always visible, does one thing, and has nothing else on it. What little is known about that is in the section *Physical devices* above.

We also do not claim that HabitPuck makes habits form faster, that vibration is a reward in the scientific sense, that a dedicated device beats an app, or that the review draws conclusions for you: it lays out the log, the insights are yours.

## References

1. Michie et al. (2009). Effective techniques in healthy eating and physical activity interventions. *Health Psychology* 28(6). [doi:10.1037/a0016136](https://doi.org/10.1037/a0016136)
2. Eckerstorfer et al. (2018). Key elements of mHealth interventions to successfully increase physical activity. *JMIR mHealth and uHealth* 6(11). [Article](https://mhealth.jmir.org/2018/11/e10076/PDF)
3. Zhu et al. (2024). Digital behavior change intervention designs for habit formation. *JMIR* 26. [doi:10.2196/54375](https://doi.org/10.2196/54375)
4. Lally et al. (2010). How are habits formed. *European Journal of Social Psychology* 40(6). [doi:10.1002/ejsp.674](https://doi.org/10.1002/ejsp.674). Close reading: [The Behavioral Scientist](https://www.thebehavioralscientist.com/articles/how-long-to-form-a-habit)
5. Singh et al. (2024). Time to form a habit. *Healthcare* 12(23). [doi:10.3390/healthcare12232488](https://doi.org/10.3390/healthcare12232488)
6. Milkman et al. (2021). Megastudies improve the impact of applied behavioural science. *Nature* 600. [doi:10.1038/s41586-021-04128-4](https://doi.org/10.1038/s41586-021-04128-4)
7. Silverman & Barasch (2023). On or off track: How (broken) streaks affect consumer decisions. *Journal of Consumer Research* 49(6). [Open version](https://udspace.udel.edu/items/42ce576b-8e1f-429a-8541-e29e48dbcfbb)
8. Gollwitzer & Sheeran (2006). Implementation intentions and goal achievement. *Advances in Experimental Social Psychology* 38. [Record](https://psycnet.apa.org/record/2007-19538-002)
9. Bélanger-Gravel et al. (2013). Implementation intentions and physical activity. *Health Psychology Review* 7(1). [doi:10.1080/17437199.2011.560095](https://doi.org/10.1080/17437199.2011.560095)
10. Impact of implementation intentions on physical activity practice in adults (2018). *PLOS ONE*. [doi:10.1371/journal.pone.0206294](https://doi.org/10.1371/journal.pone.0206294)
11. Divine & Astill (2025). Reinforcing implementation intentions with imagery. *British Journal of Health Psychology*. [Article](https://pmc.ncbi.nlm.nih.gov/articles/PMC11920387/), which also cites the 2024 update by Sheeran et al.
12. Wood & Neal (2007). A new look at habits and the habit-goal interface. *Psychological Review* 114(4). [PDF](https://dornsife.usc.edu/wendy-wood/wp-content/uploads/sites/183/2023/10/wood.neal_.2007psychrev_a_new_look_at_habits_and_the_interface_between_habits_and_goals.pdf)
13. Hardeman et al. (2019). Just-in-time adaptive interventions to promote physical activity. *IJBNPA* 16. [doi:10.1186/s12966-019-0792-7](https://doi.org/10.1186/s12966-019-0792-7)
14. Baretta et al. (2024). HabitWalk. *Applied Psychology: Health and Well-Being*. [doi:10.1111/aphw.12605](https://doi.org/10.1111/aphw.12605)
15. Woolley & Fishbach (2017). Immediate rewards predict adherence to long-term goals. *Personality and Social Psychology Bulletin* 43(2). [PDF](https://kaitlinwoolley.com/wp-content/uploads/2017/08/woolleyfishbachpspb.pdf)
16. Ma et al. (2023). Effects of habit formation interventions on physical activity habit strength. *IJBNPA* 20. [doi:10.1186/s12966-023-01493-3](https://doi.org/10.1186/s12966-023-01493-3)
17. Dai, Milkman & Riis (2014). The fresh start effect. *Management Science* 60(10). [doi:10.1287/mnsc.2014.1901](https://doi.org/10.1287/mnsc.2014.1901)
18. Dai (2018). A double-edged sword: How and why resetting performance metrics affects motivation and performance. *Organizational Behavior and Human Decision Processes* 148. [Abstract](https://ideas.repec.org/a/eee/jobhdp/v148y2018icp12-29.html)
19. Attig & Franke (2020). Abandonment of personal quantification. *Computers in Human Behavior* 102. [doi:10.1016/j.chb.2019.08.025](https://doi.org/10.1016/j.chb.2019.08.025)
20. Ward et al. (2017). Brain drain. *Journal of the Association for Consumer Research* 2(2). [doi:10.1086/691462](https://doi.org/10.1086/691462)
21. Ruiz Pardo & Minda (2022). Reexamining the "brain drain" effect. *Acta Psychologica* 230. [doi:10.1016/j.actpsy.2022.103717](https://doi.org/10.1016/j.actpsy.2022.103717)
22. Hartanto et al. (2024). The effect of mere presence of smartphone on cognitive functions. *Technology, Mind, and Behavior*. [PDF](https://researchonline.jcu.edu.au/91280/1/2024-31279-001.pdf)
23. Parry (2024). Does the mere presence of a smartphone impact cognitive performance? [Record](https://research.vu.nl/en/publications/does-the-mere-presence-of-a-smartphone-impact-cognitive-performan/)
24. Böttger et al. (2023). Does the brain drain effect really exist? *Behavioral Sciences* 13(9). [doi:10.3390/bs13090751](https://doi.org/10.3390/bs13090751)
25. Quinn et al. (2010). Can't control yourself? Monitor those bad habits. *Personality and Social Psychology Bulletin* 36(4). [doi:10.1177/0146167209360665](https://doi.org/10.1177/0146167209360665)
26. Conner et al. (2022). Goal prioritization and behavior change. *Health Psychology* 41(5). [doi:10.1037/hea0001149](https://doi.org/10.1037/hea0001149). Read in a [summary](https://www.psychologytoday.com/us/blog/your-future-self/202205/another-way-moving-toward-your-health-goals)
27. Effectiveness of interventions for changing more than one behavior at a time to manage chronic conditions (2024). *Annals of Behavioral Medicine* 58(6). [Article](https://pmc.ncbi.nlm.nih.gov/articles/PMC11112274)
28. Sheeran, Listrom & Gollwitzer (2024). The when and how of planning: Meta-analysis of the scope and components of implementation intentions in 642 tests. *European Review of Social Psychology* 36(1). [doi:10.1080/10463283.2024.2334563](https://doi.org/10.1080/10463283.2024.2334563)
29. Sheeran & Webb (2016). The intention-behaviour gap. *Social and Personality Psychology Compass* 10(9). [doi:10.1111/spc3.12265](https://doi.org/10.1111/spc3.12265)
30. Wood, Quinn & Kashy (2002). Habits in everyday life: Thought, emotion, and action. *Journal of Personality and Social Psychology* 83(6). [PDF](https://dornsife.usc.edu/wendy-wood/wp-content/uploads/sites/183/2023/10/Wood.Quinn_.Kashy_.2002_Habits_in_everyday_life.pdf)
31. Verplanken & Roy (2016). Empowering interventions to promote sustainable lifestyles: Testing the habit discontinuity hypothesis in a field experiment. *Journal of Environmental Psychology*. [Article](https://www.sciencedirect.com/science/article/pii/S0272494415300487)
32. Bate et al. (2011). The efficacy of habit reversal therapy for tics, habit disorders, and stuttering: a meta-analytic review. [PubMed](https://pubmed.ncbi.nlm.nih.gov/21549664/)
33. Milkman, Minson & Volpp (2014). An evaluation of temptation bundling. [NBER](https://www.nber.org/roybal/6418-evaluation-temptation-bundling)
34. Kirgios et al. (2020). Teaching temptation bundling to boost exercise: A field experiment. [Article](https://www.sciencedirect.com/science/article/pii/S074959782030385X)
35. UCL Health Chatter (2012). Busting the 21 days habit formation myth. [Blog](https://blogs.ucl.ac.uk/bsh/2012/06/29/busting-the-21-days-habit-formation-myth/)
36. Shuttleworth (2024). Behind the product: Duolingo streaks. *Lenny's Podcast*. [Episode](https://www.lennysnewsletter.com/p/jackson-shuttleworth)
37. Evaluating the effectiveness of gamification on physical activity (2022). *Journal of Medical Internet Research* 24(1). [Article](https://www.jmir.org/2022/1/e26779)
38. Effect of digital health applications with or without gamification on physical activity and cardiometabolic risk factors (2024). *eClinicalMedicine*. [PubMed](https://pubmed.ncbi.nlm.nih.gov/39764571/)
39. Urban active transportation behaviour is sensitive to the fresh start effect (2025). [Paper](https://www.researchgate.net/publication/386474686_Urban_Active_Transportation_Behaviour_is_Sensitive_to_the_Fresh_Start_Effect_Triangulating_observational_evidence_from_real_world_data)
40. Keppel et al. (2025). Situated Artifacts Amplify Engagement in Physical Activity. *DIS '25*. [PDF](https://sven-mayer.com/wp-content/uploads/2026/03/keppel2025situated.pdf)
41. Wannamaker, Kollannur, Dörk & Willett (2021). I/O Bits: User-Driven, Situated, and Dedicated Self-Tracking. *DIS 2021*. [Record](https://uclab.fh-potsdam.de/publications/io-bits-user-driven-situated-and-dedicated-self)
42. Robins, Davis & Nurco (1974). How permanent was Vietnam drug addiction? *American Journal of Public Health* 64(12 Suppl). [Article](https://pmc.ncbi.nlm.nih.gov/articles/PMC1775687)
43. Hall & Weier (2017). Lee Robins' studies of heroin use among US Vietnam veterans. *Addiction* 112(1). [PubMed](https://pubmed.ncbi.nlm.nih.gov/27650054/)
44. Robins. Vietnam: Follow-up study. Her own summary in an encyclopedia. [Entry](https://encyclopedia.com/education/encyclopedias-almanacs-transcripts-and-maps/vietnam-follow-study)

45. Ajzen (1991). The theory of planned behavior. *Organizational Behavior and Human Decision Processes* 50(2). [doi:10.1006/obhd.1991.1347](https://doi.org/10.1006/obhd.1991.1347)
46. Armitage & Conner (2001). Efficacy of the Theory of Planned Behaviour: A meta-analytic review. *British Journal of Social Psychology* 40(4). [PubMed](https://pubmed.ncbi.nlm.nih.gov/11795063/)
47. Webb & Sheeran (2006). Does changing behavioral intentions engender behavior change? A meta-analysis of the experimental evidence. *Psychological Bulletin* 132(2). [PubMed](https://pubmed.ncbi.nlm.nih.gov/16536643/)
Most entries were checked against abstracts and summaries, not full texts. Corrections are welcome.
