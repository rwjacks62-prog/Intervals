# Intervals

Sub-41 10K training page (`index.html`).

`v2.html` is the same page plus a map of your route at the end of each run (pace-coloured line, km markers, GPX export). It shares saved runs and weights with `index.html`; `index.html` is unchanged.

The main link (`index.html`) now opens `v2.html`. To see the original page, open `index.html?v1`.

## Back up and restore (v2)

At the bottom of the v2 home page, under **Your data**:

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

For a run or strength session you did without the app. **Mark done** sits next to **Start** on today's sessions, beside each session not yet done on today or an earlier day in **This week** (as padel already had), and under the Start button on the Run and Strength screens ("Done it without the app? Mark done").

- Runs: date, Outdoor / Treadmill, distance and time. The plan's distance and time are filled in to change; the average pace updates as you type.
- Strength: date and how long it took. No weights are logged, so weight suggestions still come from your last session in the app.
- The date starts as the day the session is planned for, or today if that's later. Future dates aren't allowed.
- It ticks off the session, counts towards the week, and shows in Activities and Recent runs marked "Manual". Open it to see its numbers, copy a summary or delete it.

Saved data: no names changed. Logged sessions are saved like ones done in the app, with one new field, `src: "manual"`; strength has no sets.

## Free run (v2)

A one-off run outside the plan. **Workouts → Free run**.

- Type: Easy, Tempo, Threshold, Intervals or Race. Distance: quick picks (3, 5, 8, 10, 12 km; 5K, 10K, half, marathon) or type any distance. Intervals: reps, rep length (distance or time) and jog recovery.
- Every pace comes from **your current 10K time** (default 40:45, the plan goal; change it on the screen and it's remembered). With P = 10K pace: easy P + 70–100 s/km, tempo P + 20–30, threshold P + 10–15, intervals P − 10 to −5. Race: Riegel, 10K time × (distance ÷ 10)^1.06, at even pace. At 40:45 these are the plan's own paces.
- Shape: easy all at easy pace; tempo and threshold have an easy warm-up and warm-down counted in the total (1.5 km each, 1 km each under 6 km); intervals have the plan's 12 min warm-up with strides and 8 min warm-down; race holds the first km back 2 s/km, like the plan race. The screen shows the breakdown, target paces and estimated finish before you start.
- Coaching: the plan's engines. Intervals run on the plan's interval engine (so later changes to interval calls apply to both). Tempo and threshold blocks are judged with the on-pace window and a call every 500 m, like race-pace blocks. Outdoor or Treadmill, as for plan runs.
- Saved in the activity log and Recent runs as "Free run · Tempo 8 km" etc., with the same summary, route map and GPX. It never ticks off a plan session (here or on the original page).

Saved data: no names changed. Free runs are saved with the other runs, as `kind: "free"` plus a `free` field (type, name, the 10K time used). Your 10K time and the last free run you set up are under their own key, `sub41-free-v1`, and are included in backups.

## Strength layout of 23 Nov (v2)

From the updated programme (`claude/strength-programme.md`, action A8):

- 30 s rest after every round in both sessions; the 20 s changeover inside a pair is unchanged.
- Rounds per pair are set per session: Strength 1 is 3/2/3/2 (pairs A–D), Strength 2 is 3/3/2/2. Weeks 4, 9 and 10 do 2 rounds of every pair.
- Strength 1: A step-up + single-arm row · B standing dumbbell shoulder press + chest-supported rear-delt row (new) · C lateral raise + incline curl · D dead bug + side plank.
- Strength 2: A single-leg RDL + bench press · B incline press + calf raise (bench at 30°) · C incline dumbbell fly (new) + overhead triceps extension, now standing · D bird dog + side plank. Dead bug is Monday only.
- Slowest case (top of every range): Strength 1 29:18, Strength 2 27:57; weeks 4 and 9 23:31 and 22:43.
- The three new moves have 3D and stick figures. The stick figures for them are drawn from the front, since a side view can't show the arms going out wide.

Saved data: no names changed. Logged sessions and weights carry over. Sessions started from now on have one new field, `lv: 2` (the layout). An unfinished session started before the update can't resume on the new layout: home and the Strength screen offer **Save and close** instead (Discard if nothing was logged), and its sets still count towards the next weights.
