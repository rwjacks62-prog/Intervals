# Intervals

Sub-41 10K training page (`index.html`).

`v2.html` is the same page plus a map of your route at the end of each run (pace-coloured line, km markers, GPX export), and the features below. It shares saved runs and weights with `index.html`; `index.html` is unchanged.

The main link (`index.html`) now opens `v2.html`. To see the original page, open `index.html?v1`.

**Which version am I on?** The bottom of the v2 home page shows a version line, e.g. "Version 16 Dec 2026 · New home, Plan and Free workout". It changes with every update (`APP_VER` in `v2.html`). A Home Screen app keeps the old version until it's fully closed (swipe it away in the app switcher) and opened again, and GitHub Pages can serve the old file for up to 10 minutes after a push.

## Ad version: pretend ads (30 Dec)

`ads.html` opens `v2.html?ads`: the same page and code with pretend ads switched on, to test how they feel. Without `?ads` none of it runs. No ad network, tracking or accounts: the ad ("Wobblo", a made-up product) and its tune are made in the page.

- **Where:** after a tap on any Start button (the workout begins once the ad closes), and in strength sessions at each change from one pair to the next. Nowhere else: not on Resume, in circuits, or between free Strength moves done one at a time. A plan session has 4 pairs, so 4 ads.
- **The ad:** 30 seconds at most. A 27 s countdown, then a close button; it closes itself 3 s later (`AD_LEN`, `AD_AUTO`). The coach and beeps are silent, and no set or run can start behind it.
- **Change of pair:** a 60 s break (`AD_BREAK`) in place of the 30 s rest, running behind the ad. Then the next pair, its weights and the bench are shown and said, with the usual countdown.
- **A new Start button** must be added to `AD_STARTS`, or it won't show an ad.
- **Home** has an "Ad version" label and a button to the page without ads.

**One log.** Both pages use the same saved data in the same browser. iPhone gives each Home Screen icon its own data, so use one icon: the ad version's, which can open the other page inside itself. On both pages, coming back to one after the other has changed the data reads it in again (or, mid-workout, adds the other's workouts), so an old open page can't save over them.

Saved data: no names or fields changed.

## Home, Plan, Free workout and Activities (v2, 16 Dec)

- **Home:** Sub-41, the week ("Week 5 of 10") and today's sessions as you've arranged the week, with their details and Done ✓ (tap to open). On a rest day, or once today is done, it says so and shows the next session and its day. Unfinished notices stay at the top. Then two big buttons, **Continue with plan** and **Free workout**, a smaller **Activities** link, and the version line.
- **Plan** (was Workouts): **Start today's activity** opens the start screen of the first session today not done yet, in the day's order (strength before a run on the same day, so it starts one, then the other). Padel is left out (it has Mark done). On a rest day, a padel-only day, once today is done or after the plan, it's greyed out and says why. Under it, the Run and Strength choices for any other plan session, then **This week** as before (Edit week, drag, Undo, Reset to plan, warnings, ticks, Mark done).
- **Free workout:** **Run**, **Strength** (then **Strength** or **Circuits**) and **WattBike**. Saved to Activities; never tick off or change a plan session. (Until 28 Dec: Free run and Free weights.)
- **Activities:** the list from home (by plan week, newest first, open and delete), with **Your data** (back up and restore) under it. Free workouts show as "Free run · …", "Free strength · …" and "Free circuit · …" (circuits were called "Free strength" until 28 Dec; the old ones show as "Free circuit", with their saved data unchanged).
- Back links: Plan, Free workout and Activities go to Home; Run and Strength setup go to Plan; Run (free) goes to Free workout; free Strength and Circuits go to the page that offers the two. An activity goes back to where it was opened (Activities, or home).

Saved data: nothing changed. No saved names or fields are new or re-written.

## Calories (v2, 28 Dec, stage 1)

A card on home (eaten, target, left) opens the **Calories** page: dinner, food, burned, weight and the week. It only reads saved workouts; it never changes them.

- **Target** = burned − the day's gap, never under 1,900 kcal. Burned = resting (Mifflin-St Jeor, men) + 30% for everyday movement + exercise. From 29 Dec 2026 a session only counts once it's added on the Calories page with its Oura calories; planned and saved workouts are offered as buttons. Earlier days keep their estimates.
- **Gap**, for 7 lb in 6 weeks: about 450 on interval and long-run days and 640 on others, following the week as arranged. Where the 1,900 minimum stops a day having its full gap, the ordinary days take the rest, then the hard days (up to 600). Other goals scale from these. Outside the start and end dates: maintenance.
- **Exercise, above resting (est.)**: runs 0.95 kcal per kg per km; strength 3.5, circuits 5 and padel 4.5 kcal per kg per hour; rides use their saved calories less resting, otherwise target watts and time. Padel is 90 minutes unless changed for that game.
- **Oura**: each session has its own calories (`sess` in `sub41-cal-v1`). A typed whole-day total replaces the sessions and the everyday allowance. They're never added together.
- **Weight**: the same saved weight as the WattBike climbs. A weigh-in updates it. With 2 weeks of weigh-ins, a weekly check may suggest up to 100 kcal a day more or less.
- **Dinners** come from the meal planner's `meals.js` (`kcal` and `prot` per portion) and its private `plan.json`, read with a read-only key typed in on the phone. Copies are kept for when there's no signal.
- Until the plan covers weeks 11 to 15 (stage 2), weeks 10 on count as normal weeks in the "adds up to" figure.

Saved data, new names only: `sub41-cal-v1` (details, food, favourites, Oura, padel lengths, accepted changes), `sub41-weight-v1` (weigh-ins), `sub41-dinners-v1` (copies of the dinners and plan). All are in backups, and restoring an older backup leaves them alone. The key is saved as `calories-plan-key`, so it's never in a backup.

### Carbs, fat, breakfasts and lunches (29 Dec)

- The planner's `meals.js` now also gives `carb` and `fat` per portion, and `MY_MEALS` (standard breakfasts and lunches), shown as one-tap buttons. Nothing is logged until it's tapped.
- Tonight's planned dinner shows by itself, with what the day would have left after it. It's only logged by **Log dinner**.
- Carbs and fat are optional when typing food and are kept in favourites. If a food has none entered, the day's total says it's incomplete. There are no carb or fat targets, and the calorie target is unchanged.
- New optional fields only: `carb`, `fat`, `c1`, `f1`, `own` on foods, `carb` and `fat` on favourites, and `own` in `sub41-dinners-v1`. Food already logged isn't re-written, and older backups still restore.

No weight, food or health figures belong in this repo: it's public.

## Free Strength: sets and reps (v2, 28 Dec)

**Free workout → Strength → Strength**. Choose the total time (15–90 min, with the 3-minute warm-up) and the areas. The app builds 3 exercises for each area, 3 sets of each, and never drops any to fit.

- Never more than 12 reps in these sessions (a range that started at 12 becomes 10–12). The plan's own sessions keep their ranges.
- Length = warm-up, get-ready, every set to the top of its reps at its tempo (both sides), changeovers and rests: what the voice actually runs.
- Uses the first that fits: sets with 60–90 s rest; rests down to 30 s; supersets of different areas (15 s changeover, 30 s or more after each pair; an odd one out is done alone; never with one area). If none fits, it shows the time needed and Start is off. With 90 s rests and 2 minutes or more spare, it says you'll finish early.
- Bigger lifts first, core last, fewest bench moves; one calf move at most. **Shuffle** gives another mix. Moves from your last free Strength session are less likely to come up.
- Runs on the plan's strength engine, so the coaching, swaps, pause and resume are the same.
- Weights start from the last time you did the move in a strength session (plan or free), never a circuit. The plan's suggestions never look at free sessions.

Saved data: nothing existing is changed. Sessions are under their own key, `sub41-strength-free-v1` (`items`, `last`, `current`), and are in backups. Restoring a backup made before free Strength or circuits existed leaves the ones on the phone.

## Rep check (v2, 30 Dec)

After every set (plan and free Strength), the rest or changeover screen shows the reps counted for that set with large − and + buttons, and the set before it underneath. The finish screen shows the last set, and **Change reps** under each exercise opens all its sets.

- Each tap changes that set's `reps` by 1 (0 to 99) and saves at once. Left alone, the counted number stands. The timer, voice and counting are unchanged.
- Everything that shows or uses reps reads the same number: Activities, the summary, Copy summary (to paste into Strava) and the plan's next weights.
- The number is per leg or arm where the move is done one side at a time ("reps per leg"), and the total for alternating moves. Timed holds have no check.
- Only the session in progress, or just finished, can be changed. Workouts opened from Activities are read-only.

Saved data: no names or fields changed.

## Circuits (v2, was Free strength)

A circuit outside the plan. **Free workout → Strength → Circuits**.

From 28 Dec you choose the **total time** (10–60 min), **work** (20–60 s) and **rest** (10–60 s), in steps of 5. It starts at 30 min, 40 s and 20 s, then remembers your last choices (`last`: `mins`, `work`, `rest`). Exercises = total time ÷ (work + rest), rounded down. Each saved circuit already had its own `work` and `rest`. Where the notes below say 30 exercises, 40 s or 20 s, that's the starting setting.

- Pick **Whole body**, or any mix of legs, chest, back, shoulders, biceps, triceps and core. The last pick is remembered.
- 30 exercises, 40 s work and 20 s rest each (no rest after the last), after a 15 s get-ready: 29:55 in all. Dumbbells and a bench only (37 moves, each counted under one main area).
- No exercise comes up twice if the areas picked have 30 or more moves between them (whole body has 37). Otherwise every move comes up the same number of times, or one more (biceps only: 4 moves, 7 or 8 times each), never twice in a row. Areas take turns, so the same muscles don't come back to back. A new mix every time, or tap **New mix**.
- Weights (15 Dec): every move starts at a weight from your earlier sessions: the weight you last used for it in Free strength; if you've never done it in Free strength, your plan sessions' latest weight for it, 20% lighter to the nearest 2 kg (40 s non-stop is more reps than a plan set); if neither, you choose. They're shown on the setup list, said in each rest, and can be changed with − and + (or typed in a rest). The weight used is saved with each move, so the next Free strength starts from it.
- Coaching: the next exercise and its weight (with "switch legs halfway" for one-sided moves) at the start of each rest; "Go"; "Switch legs/arms/sides" at 20 s on one-sided moves; "10 seconds"; 3, 2, 1 at the end of every move and rest; "Halfway" and "Last one". Pause, Start now (in a rest) and Next exercise (in a move: logged with the time done).
- End part-way: Save and finish keeps what you did (a move 5 s or more in counts, with its time). If the page closes part-way, home shows **Unfinished: Free strength** with Resume (carries on at the move you were on, after a get-ready) or Save and close.
- Saved in Activities as "Free strength · Whole body" (or the areas), with every move, its weight and time, Copy summary (to paste into Strava) and Delete. It doesn't tick off a plan session, and its weights are kept with the Free strength sessions, so the plan's own weight suggestions don't change.

Saved data: nothing existing is changed. Free strength is saved under its own name, `sub41-circuit-v1` (`items`: the sessions, `last`: your last pick, `current`: one in progress), so the original page never sees it. It's included in backups. From 15 Dec each move done has a `kg` (null for bodyweight or no weight set); sessions saved before then have none and show as before.

## Back up and restore (v2)

At the bottom of the **Activities** page, under **Your data** (on home until 16 Dec). After a restore the page reopens on Activities.

- **Back up my data** saves everything the app keeps on the phone (every `sub41-…` item: runs, strength, padel, week changes, routes) into one file, `sub41-backup-YYYY-MM-DD.json`. On iPhone the share sheet opens so you can tap Save to Files; elsewhere the file downloads.
- **Restore from backup** reads a backup file, shows what's in it next to what's on the phone, and only replaces your data after you confirm.

## Treadmill runs (v2)

Every run type (easy, intervals, long, race) has an **Outdoor / Treadmill** choice on its start screen; Outdoor is the default.

- No GPS, route map or GPX on the treadmill. The screen stays awake as outdoors.
- Each pace becomes a treadmill speed in km/h, rounded to 0.1. A pace range uses the middle speed (easy 5:15–5:45/km = 10.4–11.4 km/h, aim 10.9). Recoveries between intervals are 8.0 km/h; strides are at interval speed.
- Coached by time: the speed to set is shown large and said at the start of each part, with a call 10 seconds before every change. Distance reps become a time at their speed (800 m at 15.2 km/h = 3:09).
- Km calls, the halfway call and encouragement use the estimated distance (speed × time), marked "~" on screen.
- At the end you're asked for the treadmill's distance (filled in with the estimate) and, optionally, its time.

Saved data: no names changed. Treadmill runs add new fields only (`env: "treadmill"`, `tm`, and `kmh` on reps and blocks). Runs without `env` are outdoor runs and are never re-written.

## Mark done (v2)

For a run or strength session you did without the app. **Mark done** sits beside each session not yet done on today or an earlier day in **This week** (as padel already had), and under the Start button on the Run and Strength screens ("Done it without the app? Mark done").

- Runs: date, Outdoor / Treadmill, distance and time. The plan's distance and time are filled in to change; the average pace updates as you type.
- Strength: date and how long it took. No weights are logged, so weight suggestions still come from your last session in the app.
- The date starts as the day the session is planned for, or today if that's later. Future dates aren't allowed.
- It ticks off the session, counts towards the week, and shows in Activities and Recent runs marked "Manual". Open it to see its numbers, copy a summary or delete it.

Saved data: no names changed. Logged sessions are saved like ones done in the app, with one new field, `src: "manual"`; strength has no sets.

## Free run (v2)

A one-off run outside the plan. **Free workout → Run**.

- Type: Easy, Tempo, Threshold, Intervals or Race. Distance: quick picks (3, 5, 8, 10, 12 km; 5K, 10K, half, marathon) or type any distance. Intervals: reps, rep length (distance or time) and jog recovery.
- Every pace comes from **your current 10K time** (default 40:45, the plan goal; change it on the screen and it's remembered). With P = 10K pace: easy P + 70–100 s/km, tempo P + 20–30, threshold P + 10–15, intervals P − 10 to −5. Race: Riegel, 10K time × (distance ÷ 10)^1.06, at even pace. At 40:45 these are the plan's own paces.
- Shape: easy all at easy pace; tempo and threshold have an easy warm-up and warm-down counted in the total (1.5 km each, 1 km each under 6 km); intervals have the plan's 12 min warm-up with strides and 8 min warm-down; race holds the first km back 2 s/km, like the plan race. The screen shows the breakdown, target paces and estimated finish before you start.
- Coaching: the plan's engines. Intervals run on the plan's interval engine (so later changes to interval calls apply to both). Tempo and threshold blocks are judged with the on-pace window and a call every 500 m, like race-pace blocks. Race (outdoors): a pace check every 250 m against that stretch's target (4:02 for the hold, 2 s/km slower in the first km), within ±3 s/km. Silent when on pace; otherwise a short call, e.g. "Too fast, 3 55. Target 4 02. Ease off." Outdoor or Treadmill, as for plan runs.
- Saved in the activity log and Recent runs as "Free run · Tempo 8 km" etc., with the same summary, route map and GPX. It never ticks off a plan session (here or on the original page).

Saved data: no names changed. Free runs are saved with the other runs, as `kind: "free"` plus a `free` field (type, name, the 10K time used). Your 10K time and the last free run you set up are under their own key, `sub41-free-v1`, and are included in backups.

## Quarter calls (v2)

A voice call at 25%, 50% and 75% of the main part of every run (plan and free runs), with the average pace for the main part so far: "Quarter way. Average 5 28. On pace." / "Halfway. …" / "Three quarters. …".

- Main part: each interval on interval runs (rests get none); on every other run, the whole run except a free run's warm-up and warm-down. Warm-ups and warm-downs keep their calls exactly as before.
- Distance runs and distance reps go by GPS distance (8 km: 2, 4, 6 km; 800 m: 200, 400, 600 m); time reps go by time (6 min: 1:30, 3:00, 4:30). The average is always the GPS distance since the main part started, leaving out pauses.
- Intervals under 400 m or 90 s get the halfway call only. Under 100 m in, no average is given.
- The on-pace word judges the average on the usual window (easy keeps 5:15–5:45; races are judged on race pace). Runs with blocks at different paces (long runs with steady, build or race-pace blocks) get the average with no word; the block calls still do the pace checks.
- Intervals: the quarter calls replace the spoken 250 m calls (the 250 m splits are still saved and shown). No call in the last 4 s of an interval.
- Other runs: the 50% call is the halfway call, so it keeps the distance and time, the projected finish on races and the turn-round point. Km calls and 250 m off-pace checks stay; on the same spot as one of them (or a race-pace 500 m check) it's one combined call.
- Late calls and GPS gaps as before: on easy, long, race and free runs a missed call is said once coaching resumes ("You passed halfway 200 metres ago. …"); inside intervals it isn't said late. Quarter calls wait for strides to pass, and never cut into a block change or the start or end of an interval.
- On screen: the latest call ("Halfway · avg 5:31/km · 23:10"), coloured by its on-pace word.
- Treadmill: the same points by time, with the time to go and no pace ("Halfway. 12 minutes to go."); within 14 s of an interval's end (where the 10-second speed call comes) there is none.
- Finish screen, Copy summary and Recent runs: the average at 25%, 50% and 75% for the run or each interval, plus the overall pace. Runs saved before this show as they did.

Saved data: no names changed, nothing re-written. New runs add new fields only: `qs` on easy, long, race and free runs (`avg`: the three averages in s/km, `all`: the main part's overall pace, `name`: the block's name if there was a warm-up), and `q` (the three averages) on each interval. The halfway record `mid` is kept as before.

## Swap a strength move for today (v2)

On the screen before each set, **Swap this move for today** offers three moves that work the same muscles, using dumbbells and a bench only, and none already in that session. Picking one changes that move for the rest of today's session only; the programme is unchanged, so the original is back next time. The activity log records the move you actually did, with its own weights and history. Exercises with no matches show no swap link.

- The new moves (front raise, upright row, Arnold press, bent-over row, pullover, hammer and concentration and standing curls, dumbbell crunch, lying triceps extension, kickback, bench dip, seated, standing and single-leg calf raises, floor press, squeeze press) borrow the figure of the closest existing move until their own figures are drawn. Each shows its cue on the swap list.
- Retired moves (split squat, Romanian deadlift, hip thrust, chest-supported row, suitcase march) can be swapped in too.

Saved data: no names changed, nothing re-written. Sessions can carry an optional `swaps` list while in progress; logged sets just show the move done.

## Strength layout of 23 Nov (v2)

From the updated programme (`claude/strength-programme.md`, action A8):

- 30 s rest after every round in both sessions; the 20 s changeover inside a pair is unchanged.
- Rounds per pair are set per session: Strength 1 is 3/2/3/2 (pairs A–D), Strength 2 is 3/3/2/2. Weeks 4, 9 and 10 do 2 rounds of every pair.
- Strength 1: A step-up + single-arm row · B standing dumbbell shoulder press + chest-supported rear-delt row (new) · C lateral raise + incline curl · D dead bug + side plank.
- Strength 2: A single-leg RDL + bench press · B incline press + calf raise (bench at 30°) · C incline dumbbell fly (new) + overhead triceps extension, now standing · D bird dog + side plank. Dead bug is Monday only.
- Slowest case (top of every range): Strength 1 29:18, Strength 2 27:57; weeks 4 and 9 23:31 and 22:43.
- The three new moves have 3D and stick figures. The stick figures for them are drawn from the front, since a side view can't show the arms going out wide.

Saved data: no names changed. Logged sessions and weights carry over. Sessions started from now on have one new field, `lv: 2` (the layout). An unfinished session started before the update can't resume on the new layout: home and the Strength screen offer **Save and close** instead (Discard if nothing was logged), and its sets still count towards the next weights.
