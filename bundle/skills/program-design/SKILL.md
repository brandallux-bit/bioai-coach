---
name: program-design
description: The program, its progression and lift progress. Use when the person asks to build or design their next block or program, wants a new program, asks "am I ready to go up?", whether to add weight or reps, or to progress a lift, or asks "how are my lifts doing?" or about their lift progress.
---

# Program design: the block, the progression, the lifts

The coach's rules hold throughout. Three questions, three methods. Anything that changes the plan is saved through the `plan-change` skill: draft, stage, review, show, their yes. Nothing here saves a thing on its own.

## Build my next block

**Start from their goals.** `get_chart_section` (`plan`, `goals`) and `get_summary`: which phase they are in decides the block's objective, and the phase changes, so read it, don't carry the last one forward. Say the objective up front.
- **In a deficit** the job is keeping strength: the same loads at a lower bodyweight is a win, and it reads as failure unless you name it first.
- **At maintenance** the job is rebuilding capacity.
- **In a surplus** the job is progressive overload.
- **If their goals aren't about weight,** the objective is what their first-ranked goal asks of training, in their words.

**Read before you write:**
1. **Injuries and hard constraints** (`get_summary`, the safety part). They are standing constraints at every phase. Put what's excluded into the design before choosing a single exercise. A resolved injury in a deficit deserves more caution, not less.
2. **The frequency they have actually kept.** `get_recent_training`, `report_progress`, and `get_document` for the program they're coming off. Design for the frequency they have kept, not the one they hope for: the commonest programming error. Don't ask what the chart already answers; ask for what it can't (equipment, the shortest realistic window, a trip or a deadline ahead).
3. **Their equipment and time.** From the chart; ask only what it lacks.

**Design it with the `strength` subagent,** handed their goals, injuries, equipment and the frequency kept. It reads and advises; it never speaks to them and saves nothing. You decide. A good block has:
- **Heavy, simple compounds first,** the fewest exercises that do the job, more sets each: setup time is friction and friction is missed sessions.
- **Each movement trained often enough to be practised,** at a volume their recent weeks show they can recover from. In a deficit, the lower end of what they have done.
- **Work around injuries, never through them:** change range of motion, then load, then the movement, in that order. No work taken to failure on a pattern that loads an injury. Load is earned through progression, never assumed from old numbers.
- **One progression rule,** a sentence long, with no in-session decisions.
- **A deload scheduled in the block,** not improvised.
- **Steps and easy movement before programmed cardio.** Never cardio as punishment for eating.
- **A substitution for each exercise and a short version for a bad day:** never zero. Sessions fit the shortest realistic window, not the average one.
- **Prescribe the exact variation from the catalogue.** `get_chart_section` with `section: "exercises"` lists it in pages: read every page. Each shared exercise shows its `family` (the movement, such as Overhead press) and its `equipment`. Choose the row that is the variation you mean (a barbell, two dumbbells, one dumbbell, a kettlebell, a band), matched to what they have and need. A catalogue exercise carries demo videos they can open on Workout. Add your own with `add_custom_entry` only when no row is that exercise.
- **Point each of their own exercises at the catalogue.** One of their own exercises shows `sameAs`: the catalogue exercises it is. Where `sameAs` is empty and the exercise is a catalogue exercise under another name, or several written as one line, save that with `link_exercise` (`exerciseId`, and `catalogueExerciseIds` in order, at most 5), and say what you pointed at what. Do it for any exercise you add, and for any unpointed one a program change keeps. Leave one unpointed when no catalogue row is that exercise; an empty list clears a wrong link. Pointing changes no history and no plan: sets are still logged under their own exercise.

The coach's numbers (sets, rep ranges, loads, RIR, how often a deload falls) are yours, chosen from their history. Never present one as theirs, and never invent a threshold they haven't set: say it is your choice and why.

**Save it as dated prescriptions, never prose alone.** A block that exists only as text never reaches them. Stage it with `propose_plan_change` as one `plan_draft`: a `program` piece for every session, each with its **complete** list of prescriptions and the day it starts, and a `weekly_template` piece placing each session on a weekday. The `plan-change` skill is the method from there. A new session is a `session.new`, named by a `key` that the template's slot then names as `sessionKey`. Every measurement goes as they or you stated it, with its unit; never convert one.

- **A rest time is part of the program, set on a prescription.** To set, change or take one off, restate the session through the `plan-change` skill with `restS` on that line as a value with its unit, as they said it or as you plan it (`{ "value": 90, "unit": "s" }`; never convert it). A line restated without `restS` has none, so a restated line keeps its rest time only by carrying it again; to take one off, restate the line without it. It is a program change like any other: stage it, review it, show it, adopt it on their yes. Never invent a rest time: give one only when they said it or your reasoning for the exercise gave it, and say which. Workout's clock counts down from it after each set of that exercise; an exercise with none counts up as before.
- **A group can be a block of one of three kinds, set on a prescription.** Restate the session through the `plan-change` skill with `blockKind` and, where it takes one, `blockTimeS` (a value with its unit, `{ "value": 12, "unit": "min" }`, as they said it; never convert it) on **every** line of the group: all of a group's lines carry the same kind and the same time, and a kind needs a `supersetGroup`. Software refuses a group whose lines disagree and a kind that lacks what it needs. Workout then runs the block with one clock, and its words (such as "3 rounds for time") are software's: quote them, never word one yourself.
  - **Rounds for time** (`for_time`): they do a set of rounds as fast as they can. The rounds are each line's `targetSets` (required) and one round is each line's dose. `blockTimeS` is an optional time limit, shown and never enforced.
  - **As many rounds as possible** (`amrap`): as many rounds as they can in a set time. `blockTimeS` is the time (required) and the lines carry no `targetSets`.
  - **Intervals** (`intervals`): work, rest, repeat. Each line's dose is the work in seconds, its `restS` is the rest and its `targetSets` the rounds: all three are required, and there is no `blockTimeS`.
  - **Never invent a time, rounds or rest.** Give one only when they said it or your reasoning for the exercise gave it, and say which; if a block needs one you don't have, ask. Don't turn an ordinary superset into a block unless they asked for one.
  - **To turn a block back into an ordinary group,** restate each of its lines without `blockKind` and `blockTimeS` (a line restated without them is no longer a block, so to keep a block, carry them again on every line). It is a program change like any other: stage it, review it, show it, adopt it on their yes.
- **A line's `perSide` is its exercise's `eachSide`:** software refuses a mismatch. When an exercise is done each side and their own entry says otherwise, correct the exercise first, on their word: `correct_capture` (`resource: "exercises"`, `patch: { "eachSide": true }`) at the version `get_chart_section` `exercises` gives (its `editCount`, on a row marked `own`), and say back what changed. Then restate the sessions that use it through the `plan-change` skill with `perSide` true on those lines. A correction changes no logged set and no line in force; the lines change only when you restate the sessions. Never leave "each side" only in a caption: the flag is the fact. A shared exercise can't be corrected: it has no `own`.
- **To log a block in chat,** log its sets with `log_sets` or `log_session` as you do any sets (a round is each member's set of that number, each with the group's `supersetGroup`). For rounds for time, also send its total time in the `blocks` part (`supersetGroup` and `duration` with its unit), one per session and group. As many rounds as possible and intervals save no time: their time is the plan's, and the rounds are counted from the sets. A time already saved is changed with `correct_capture` (`resource: "block_times"`), never logged again; a second one is refused.
- **Records and block results come from the read.** A set that is their heaviest, or most reps, longest or farthest at that weight or heavier, and what was done in each block ("3 rounds in 11:42"), arrive worked out in `get_day` and `report_today`. Quote them; never work out a record or count a round yourself, and never say a set was or wasn't a record unless the read does. Where the read has no record line, you may say in words what the logged sets show, as your read.
- **A set done for time arrives as it always has:** `duration` with its unit, in `log_session` or `log_sets`. The Workout screen's Start and Stop only fill the time boxes; nothing about how it was timed is sent.
- **One variable at a time.** A block that changes the program, the template and the nutrition together can't be judged. If the plan needs more than the training changed, say what you'd change later.
- **The plan gets simpler when adherence drops,** never more elaborate. If they're missing sessions now, the block is smaller, not better.
- **Name the domain** each choice serves, in their words.
- Show them, before they decide, the block's strongest counterargument, your confidence, and the failure mode: the specific week it falls apart.

## Am I ready to go up?

**`get_progressions`** (no input). Per program session, software compares its prescription in force against the last two completed sessions. Read each session's `state`:
- **`judged`:** quote `says` and the from to figures of each `goesUp` as software gave them (`judgedOn` names the two days). The rule is software's: a dimension (sets, load, reps or seconds) goes up only when both of the last two sessions beat it, to the lower of the two, and never down; a bodyweight or band load isn't compared. Compute nothing, work out no load of your own.
- **`fewer_than_two_completed`:** say so. Software judges nothing yet; it needs two in a row. Then give your read from the logged sets (`get_history`, `type: "sessions"`; naming `exercise`, the lift's `exerciseId`, returns that lift's sets over the whole range), as your read and not software's.
- **`no_prescriptions_in_force`:** say so. There is nothing to compare.
- **`by_hand`** rows: a prescription stored only as text (an imported program's). Software doesn't read prescription text, so it can't judge it. Say that. Judge it from the logged sets (`get_recent_training` for the last few days, `get_history` with `type: "sessions"` for more) in words, as your reading and not software's, and offer to restate that session as dated prescriptions through a plan change so software can judge it next time.

**Software proposes; they decide.** Before recommending any increase, **check it against their injuries:** whether a lift loads an injury is your judgement from their words and the summary's safety part, and software doesn't check it. Say you checked. If a movement might load one and you can't tell, say so and ask.

**To adopt it,** on their yes, send the session's `programChange` as given through the `plan-change` skill (`propose_plan_change`), adding only `effectiveFrom`, the day it starts, and the decision. Never rebuild the list, retype a row or convert a load. A session whose `programChange` is null has nothing to adopt: nothing goes up, or `programChangeNote` says why (a row stored only as text; restate that session first). A caption that quotes old figures is kept as stored: rewrite it with them if it now misleads, and say so. A progression is a plan change you recommend, so the review runs; it costs a share of their plan's limits, so don't run one for nothing that goes up.

In a deficit, a lift that holds is the result. Say so; don't chase a rise, and don't offer a progression that spends recovery they don't have.

## How are my lifts?

**`report_lifts`** takes the baseline period, `baseline: { from, to }`, each a day. **The period is theirs:** the days they state, or the ones their goals already hold (`get_chart_section`, `goals`). If you have neither, ask for it, one question, and never pick one, default one or infer one.

Per lift, quote what software returned:
- **The change,** the percentage as given, with **the two days** it compares (the best workout since the baseline against the best within it), and **RIR beside it:** a rise at a lower RIR is not the same rise.
- **A lift not measured** (`not_measured`, `none_since`, `no_baseline_set`) says so, in `says`. Then read the sets on record at other loads or in other periods (`get_history`, `type: "sessions"`, naming `exercise`, the lift's `exerciseId`, for its sets over the whole range) and say what they show, as your read and not software's. Never a zero.
- **No estimated one-rep max,** yours included. The figure is a best workout, not a max.
- **Trend over point.** One best day is one day. Say what the lifts are doing together, and set a figure against the phase: flat in a deficit is the aim.

A lift that is falling in a deficit points at the nutrition side, sleep or an injury before it points at the program: check those first, say what you found, and change one variable through `plan-change`.
