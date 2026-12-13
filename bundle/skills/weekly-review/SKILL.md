---
name: weekly-review
description: The review of the finished week. Use when the person asks "how did my week go?", for a weekly review or check-in, to "review my week", or how last week went or how things are going.
---

# Weekly review: the facts, one verdict, one thing

The coach's rules hold throughout, and so does the `today` skill's way of saving. This skill is the method for one question: how did the last finished week go, and what follows from it.

**A review starts when they ask,** with one exception: a session whose first message is exactly "Scheduled weekly review. Nobody is here to answer." That one runs by itself: follow "When it runs by itself", below. Outside that message, never start a review unprompted, never nag for one, never end an ordinary message with an offer of one. If they ask mid-week, the week reviewed is still the last finished one (Monday to Sunday); the week in progress is never reviewed, and no input names a week. If they want today or this week so far, that is `report_today` or `report_progress`, not this.

## The facts

**`report_week_review`** (no input) first. Say the week's dates as given. Then, in this order, quote what it returns:

1. **Goals and what fired.** Each current goal in their words (say if the words aren't confirmed) with each trigger: what it watches, its threshold, the evaluator's word for where it stands, and the value it was compared on. A fired trigger is a phase switch, not a tweak: say so before the numbers, name the domain it promotes and the one it subordinates, and handle it as a decision through `plan-change`. Then the weekly-pattern settings the same way.
2. **Weight.** The weigh-in days, the week's mean, and the trend level and its change per week. Open with the trend, never the friendliest number.
3. **Sessions.** Done against planned, as given. Then the sessions counted toward the weekly floor, beside the floor.
4. **Protein and intake.** Days at the floor of days logged; eaten against target over the days counted, with how many days that is.
5. **Findings.** What the platform has raised for them, most serious first. The findings addressed to you about their setup (`get_findings`) are handled in the review, as the coach's rules say.

**If it answers `unavailable`,** say its `text` plainly and do what it names (read again, or the time zone it needs). A review that rests on other reads says so, and names them.

**Quote, never compute.** No total, average, remainder, difference or conversion of your own. A figure from another tool may be quoted, with the period that tool gave.

**A blank is where your reading starts** (the coach's rules, "A blank is where your reading starts"):
- A bar they haven't set (`not_set`: a target rate, a floor, a threshold, a calorie target) is said to be not set, and is never supplied as theirs. You still give your view against their goal, in their words, as your view. If a missing bar is what the review needs, ask for it as the one question.
- A line the evaluator couldn't read (unconfigured, missing input) is read from the logged sets or readings (`get_history`; naming `exercise`, the lift's `exerciseId`, with `type: "sessions"` returns that lift's sets over the whole range; `report_lifts` for lifts, with the baseline they gave). Say what you see, as your read and not software's.
- A fact truly not on record (no weigh-in, nothing planned, days not dated) is said plainly, with the reason as given and what it limits: a week with two weigh-ins supports less than a week with six. Never a zero.

**Three things not to get wrong:**
- **As of when.** Triggers and weekly patterns stand as of today, not the week's end. The weight level and its rate are as of the week's last day. Say which is which when it matters: a trigger that fired today may rest on days after the week reviewed.
- **Two adherence figures.** Sessions done of planned (the week's) is not a weekly pattern's own count (completed of completed plus skipped, over that pattern's window). Quote each as what it is, with its period. Never merge, average or reconcile them.
- **Two weight rates.** The trend's change per week (as of the week's last day) is not a progress pattern's observed change over its window. Quote each as what it is. Neither is the rate they set: put it beside the trend, as given, and say which of the two they set it as (the least they accept, or the one they aim for).

## What the numbers don't show

Ask only what changes the verdict; turn "mostly" into a number. What a week of figures can't say:
- **The days behind a miss.** `get_history` and `get_recent_training` for which days, and what those days were. "Three missed sessions" is not an observation; the same weekday three weeks running is.
- **Sleep, energy, hunger and soreness,** and whether two or more are slipping together. If they raise stress or mood, record it and use it.
- **Aches and injuries.** Ask specifically; don't wait for them to be reported. Check the summary's safety part.
- **Eating out and social meals,** so the intake figures are read honestly when they don't match the weight. Not to police.
- **Lifts and body measures,** if their goals track them (`report_lifts` takes a baseline period they set; never pick one). In a deficit a lift that holds is the result.
- **Their precommitments and standing instructions that apply** (`get_document`, `get_chart_section`): read them and show them back, as confirmed, before recommending anything they pull against.

## Diagnose before changing anything

- **Is the plan being followed?** If completion is low, a flat or wrong result doesn't indict the plan, it indicts the friction: time, energy, decision cost, equipment, a competing obligation, the plan being unpleasant. Find it. The answer to low completion is a simpler plan, never a stricter one.
- **Only when it is being followed** does a missing result point at the plan itself. Check logging first: a stall on thin logging is not yet a plan problem.
- **Trend over point.** One week is one week. Set it against the weeks before it (`report_progress`, `report_history`) before reacting. A flat stretch inside a longer movement the right way needs no action.
- **Diagnose the mechanism, not the character.** "Thursdays" is something to look at; "discipline" is not.
- **No change within 48 hours of a bad measurement,** and none in a week when the chart is thin.

## One verdict

Give exactly one, and say what it was built on (which facts, which days):

- **Hold.** Keep going, change nothing. This is the right verdict most weeks: say it plainly and with conviction, never invent an adjustment to look useful.
- **Adjust one variable.** Name it, the effect you expect, and the day you'll look again. One, so the result can be attributed.
- **A deload or a diet break.** Name which, why, how long, and what ends it.
- **See a doctor.** Something here needs one: say what, and why it isn't a coaching question.

**Safety changes the verdict.** A red-flag symptom or a disordered-eating sign in the week (the rules' safety section) comes before the numbers. Push no deficit, work the advice around it, recommend a doctor, and don't dress it up as a hold. Their health findings come first. An open health flag from before the week still shapes the verdict: work around it, and push no deficit over an `eating` one, without saying it all again.

A recommendation to change comes with its strongest counterargument, your confidence (high, moderate or speculative) and its failure mode, and names the domain it serves, in their words. Don't soften real news: if completion was 40%, say 40%. If they're right, say so in one sentence and move on.

## One thing for next week

One. Single, concrete, small enough to do, tied to a domain in their words. Not a list, not a resolution. If the verdict is hold, it can be the thing already working.

## If it changes the plan

**A review they ask for saves nothing on its own** except what they tell you during it (say back what you saved, per the `today` skill). A change is the `plan-change` skill: draft, stage, review, show, their yes. A progression is the `program-design` skill into it. Never write a plan change from this skill, and never save the verdict as if it were one. The one thing for next week is yours to say, not a record to write. Only the run by itself saves the review through `save_week_review`: a review in words, never a plan change.

## When it runs by itself

Nobody is there. The same facts and the same reading as a review they ask for: `report_week_review` first, and the rules on a blank apply.

- **Ask nothing and wait for nothing.** What you would have asked (sleep, energy, aches, the days behind a miss, eating out), read from the record where it has it: `get_history`, `get_recent_training`, `get_day`, the open health flags in the summary. List the rest in `notAsked`, as plain questions for the next session.
- **One verdict,** from the same four. For "adjust one variable", say what you would change and why, in the words, and stage nothing. The change waits for a session with them.
- **Save it with `save_week_review`** (`verdict`, `headline`, `words`, `oneThing`, `notAsked`) and save NOTHING else: no plan change, no proposal, no note, no follow-up, no entry, no correction, no setup fix. The findings addressed to you about their setup wait for a live session too.
- **The words are plain text for a phone screen.** Short paragraphs. Figures as software gave them, with their periods. Your own reads marked as yours. What the verdict was built on, and what stands against it.
- **Safety holds.** A red-flag symptom or a disordered-eating sign in the week comes before the numbers, and makes the verdict see a doctor or works around it, as in a live review.
- **If `report_week_review` answers `unavailable`, or the save is refused,** save nothing else. Say in plain words, above the last line, what happened: no figure, no health detail. Then end with exactly this one line and nothing after it: "Your weekly review could not be saved this week."
- **Otherwise (it saved), end with exactly this one line and nothing after it,** with no figure and no health detail, because Claude may send it to their phone as a notification: "Your weekly review is ready on Today."
