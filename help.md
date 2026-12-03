# Fitreya help & FAQ

_Last updated: 3 December 2026_

Fitreya is a free personal app for tracking food, water, supplements and workouts on iPhone and Android, and on the iPhone also lab results and medicines. Your health data stays on your phone. **Support:** [fit.atreya@gmail.com](mailto:fit.atreya@gmail.com), for questions not answered here, problems and suggestions.

## Getting started

**How do I install Fitreya?**
Fitreya is free on the App Store (iPhone) and on Google Play (Android).

**Which phones does it work on?**
iPhone, and Android 12 or later.

**What should I set up first?**
Fill in your body details and goal in Settings. Fitreya uses them for your daily calorie and protein targets. Then allow access to Apple Health (iPhone) or Health Connect (Android) so steps, active energy, sleep and workouts can come in.

## Connections

**Apple Health and Health Connect**
Fitreya reads steps, active energy, workouts, sleep, weight, resting heart rate, VO₂ max and similar data you allow. If something is missing, check the permissions: on iPhone in **Settings › Apps › Health › Data Access & Devices › Fitreya**; on Android in the **Health Connect** app under app permissions.

**Garmin**
Garmin data reaches Fitreya through Apple Health or Health Connect (turn on sharing in the Garmin Connect app), or through Strava if your Garmin uploads there. Garmin's own app decides what it shares and when, so some values can arrive later than on your watch.

**Strava**
Connect Strava in Fitreya's Settings to import your activities. Before Strava's sign-in page opens, Fitreya shows what it reads and keeps (on your phone only, for 7 days, shown on a share card only when you make one and share it yourself, and never given to the on-device AI) and connects only if you tap Continue. You can disconnect at any time from the same place. Strava activities are kept on your phone for 7 days; Disconnect deletes everything from Strava and shows when it did. Strava limits how many people a small app like Fitreya can connect; if connecting fails with a capacity message, everything else still works and Apple Health, Health Connect and Garmin still import.

**The same workout appears in two sources. Is it counted twice?**
No. When recordings overlap, Fitreya uses the more complete one for time, distance and calories together and says which source it used.

## Calories and targets

**How is my calorie target worked out?**
Your target is a base amount from your profile and goal, plus the active energy you burn that day. Tap the information button on Today's calorie card to see the sum. Workout calories are already part of active energy, so they aren't added a second time. On the iPhone since 1.5 (29) a workout's own figure (on Today, in Workouts, on its screen and its card) is its total: the active calories plus the resting energy for the workout's time, the way a watch reports a workout; your day's target and "Burned" still count only its active part, so nothing is counted twice, and the information button on the workout's screen shows the two parts and where each came from. On Android a workout's figure is still its active calories.

**Why does my target change during the day?**
It rises as your active energy comes in from your phone, watch or imported workouts.

**What does "Burned so far" mean?**
An estimate of the energy you've used since midnight, including resting energy. It keeps rising through the day, so it's shown separately from your target.

**Is there a minimum target?**
With a "lose weight" goal Fitreya doesn't go below a safe minimum. You can set your own target in Settings.

**Values marked "~" or "estimate"**
These are calculated by Fitreya, not measured. Values from Apple Health, Health Connect, Garmin or Strava show their source.

## Food and water

**How do I log food?**
Use the Food tab or the add button on Today. You can search foods (including Indian dishes from Indian food tables), use your favourites and recent meals, describe a meal in words, or take a photo of your plate. Always check the portions before saving.

**Photo meals** (iPhone)
Fitreya suggests dishes and portions from the photo; you confirm or correct them. Food photos are read and discarded: they're used only to make the suggestion and aren't kept. Since 1.7 a food counted in pieces (idli, dosa, paddu and the like) starts at the count seen in the photo, "From the photo: 2 idli"; when your usual portion differs, "Your usual" is under it with **Use my usual** (and then **Use the photo's** to go back). When the photo was hard to judge, it starts at your usual portion, if you have one. A plate with several dishes may still give fewer rows than it holds: add what's missing with the search.

**A food I eat is missing.**
Add it as your own food, or email us its name so it can be added for everyone.

**Water**
Use the water button on Today. The hydration total includes water from drinks and an estimate of water in food.

## Workouts

**Recording**
Fitreya records runs, walks and rides with your phone's GPS. Workouts from your watch or other apps are imported automatically. On Android, a recording keeps going with the screen off; if Battery Saver or a battery setting for Fitreya could stop GPS when the screen is off, the Record screen says so, with the way to Fitreya's battery settings.

**Tennis**
Record tennis on Apple Watch (Workout app) or Garmin; on Android, on your watch (Garmin, Wear OS or Samsung). Fitreya imports it. The court map needs GPS: the positions come from the Garmin .fit file or from the route a watch app saved to Apple Health (iPhone) or Health Connect (Android) with the workout. For the court map from an Apple Watch, record an Outdoor Walk (the Workout app's tennis session saves no route) and open it in Fitreya: "Mark as tennis" (iPhone, under "Recorded as Walk") makes it a tennis session everywhere in Fitreya (Today, Workouts, the cards, the tennis history, with its court map) and takes it out of your walking bests; Apple Health keeps it as a walk; "Not tennis" puts it back. Since 1.7 Android offers "Mark as tennis" on a Health Connect walk too ("Recorded as Walk"), with the same effect. "Place the court" (iPhone): drag the map until the court's outline lies on the real court, pinch to zoom the map under the outline, turn it with the direction slider, then Save; the session's positions are moved onto it, and later sessions played there match it by themselves.

**Why does a workout's card show a different average heart rate from before?**
Since 1.2 (26) a card shows the average and maximum your watch's app worked out (Apple Health's, Health Connect's, the .fit file's, or the connected service's) whenever it gives one, the same figure Today and the workout's screen show; Fitreya's own time-weighted figure only when it gives none.

**My run is listed twice. / My run is listed once, though two apps recorded it.**
Since 1.3 (27) a workout that two apps recorded (your watch's app and Garmin Connect, say, or two uploads of one run) is listed once on Today, in Workouts and on the day's card: the copy with heart rate, else the longer one. The other copy is only left off the list, never deleted; if you delete the listed one in Apple Health or Health Connect, the other appears. Two separate workouts close together (a warm-up and a race) stay two.

**Races** (iPhone since 1.4 (28), Android since 1.5 (29); redesigned in 1.6 (30))
Workouts › Races keeps your official results and the races you plan. At the top: "Search races" (a name, a year or a place) and three filters (Sport, Distance: 5K, 10K, Half marathon, Marathon, Ultra or Other; Status: Upcoming, Completed, Did not finish). **Next** is the soonest race you haven't run yet, with the days to go and your target time and pace. Under it: how many races you finished and the official distances you raced (these never count in your workout totals, the week review or Burned); **Official bests** at each distance (the chip time, or the gun time where there is none, marked so); and every race by year, with a star where it is an official best. + opens "Add a race": "Plan an upcoming race" (the date, the distance and a target) or "Enter by hand". The distances: 1 mile, 5K, 5 miles, 10K, 10 miles, half marathon, 25K, 30K, 32K, marathon, 50K and 100K, each at its exact official length, or a custom distance in km or miles. The race form starts with the name, the date, the distance and the sport; a name like "Bengaluru Half Marathon" fills in the distance and the sport for you ("Distance from the name" until you choose another). For a race on or before today it then asks for the **result**: the chip time on wheels, "Add gun time", your bib, your overall, gender and category rank with the total finishers, the category's name and how it ended (Finished, Did not finish, Did not start). For a later date it asks for a **target** instead: a time and a pace that follow each other over the official distance. Place, the results link (the timing company is named from it, on your phone) and a note are under More. A name and a date are enough to save. Delete a race with a swipe; "Undo" brings it back. **Linking a workout:** a race's page shows a run of its day that fits the distance as a suggestion ("Link it" or "Not this one", which is never offered again), and "Link a workout" lists your phone's own workouts from the race's day and a day either side (fits first, each with its distance and the race's; Strava-only activities aren't offered); a workout that reached Apple Health days later is found when you open Races or after a sync ("A workout to link" under the race). Unlink keeps everything you typed. One workout serves one race: a workout that has a race shows "Open the race" where "Mark as race" was. When you finish a recording, its "Workout saved" screen offers "Save as race" (the form with the run's date, sport and distance; you type the official result), or "Link to [race]" when you planned a race for that day. **Plans:** an activated plan offers "Add this race to Races" (its date, distance and goal as the target); the result you enter after the race is the race's chip time in Races (one value, change it in either place); a race's page links to a plan of its day and distance and shows its progress, and a race not run yet offers the plans for its distance. **Export and restore:** Races › ⋯ › "Export races" shares a spreadsheet (CSV, one row per race, the official fields) or a Fitreya backup (.fitreyaraces, opens on iPhone and Android) through the share sheet; "Include files" (off) adds the kept certificates and journal photos (a certificate can show your name). Strava data and a recording's figures are never in an export. "Restore from a backup…" (or opening a .fitreyaraces file) adds the races you don't have, skips the ones that are the same, and asks before replacing each that differs; links to workouts and plans are kept only on the same kind of phone. A backup from a newer Fitreya asks you to update first. **Sharing a race:** Share on a race's page makes a race card (Classic, Photo band or Corner; square or story): the name, date, official time, distance, pace, how it ended and "Official best" with "2:10 faster than 2025" when true. Bib, Ranks, Place, Category and Your recording are off each time until you switch them on; your name is never on the card, and a Strava workout's figures (Your recording) carry Strava's logo. **History:** Races home › Official bests › a distance lists each race that set a new best and by how much; a race's page lists its editions (the same race in other years). **Journal:** a race's page › Journal keeps how hard it felt (1 to 10), fuel, gear, lessons and photos, on this phone only (Storage used counts the photos with the certificates; clearing them keeps the words). **Plan your next race:** a finished 5K, 10K, half, 25K, 32K or marathon opens "Create a plan" with that distance and "Improve previous result" from its time (and your next race's date, when one is planned; Fitreya says when that race is closer than a plan usually is). **Training report:** a race linked to a plan shows "Plan: … · 31 of 36 sessions (86 %)" under Training; tap it for the report, worked out on your phone when you open it (never stored): the sessions completed (by a workout on your phone, by one no longer here, or marked by you), partly done (30–69 % of the planned distance run that day, not counted as completed), skipped, missed and rescheduled; the same by kind (long, tempo, intervals, easy); planned and recorded kilometres per week; the weeks at 85 % or more (the coach's threshold) and your goal against the result. The percentage is completed ÷ sessions due before race day, the same number the coach uses for a week; with fewer than four sessions there is no percentage, only the counts. Runs recorded only on Strava leave Fitreya after 7 days, and the session they completed opens again. Mark it done if you ran it. On a session's screen, "Change the matched workout" lists that day's runs on your phone (not Strava-only ones); a run already completing another session asks before it moves, and your choice stays (Fitreya doesn't match that session again by itself, nor one you marked not done after a run had completed it). **Certificates:** + › "Scan or import a certificate" (or "Add certificate" on a race's page) reads a finisher's certificate from the camera, Photos or Files on your phone: the event, date, distance, chip and gun times, bib, positions and category. "Check the certificate" shows every field to change before anything is saved, with "Check this" where something needs a look (two times found, a time without a chip or gun label, a printed pace that doesn't fit, a date or distance that differs from the race, its plan or its workout); a field not found stays blank. Your name on the certificate is never read into a field. When a race of that day already exists, Fitreya asks "Update [race] instead?" and shows your values beside the certificate's: only the ones you tick are replaced. "Keep the certificate" keeps the file on this phone only (Data & storage › Storage used › "Clear certificates and journal photos" removes them all and keeps every result); the race's page then shows "View the certificate", and its result reads "Read from your certificate, checked by you." Share a certificate's photo or PDF, or a results page, into Fitreya and choose "Race certificate": a results page keeps only its address. **The race's page:** its status, the official time and its pace over the official distance, and marks such as "Official best", "2:10 faster than 2025" (the race of the same name a year before) or "Target 1:55:00 met"; then the official result, your recording (its own distance and pace, separate from the official ones) and the plan. Open a workout and tap "Mark as race" to start a race from it: its date and, when the figures are the phone's own, its sport and distance are filled in. Fitreya doesn't fetch results: every figure is typed by you or read from your certificate and checked by you, and nothing is taken from a Strava activity (its form starts with today's date and nothing else). A marked workout's rows carry a "Race" badge, and Workouts' Races row shows the next race's countdown. A race's page shows "Official result" beside "Your recording" (the workout's own figures; tap it to open the workout); "Results" opens the link in a browser inside Fitreya (http and https links only; on Android your phone's browser as a Custom Tab); Edit is at the top of the page and Delete race at the bottom. Deleting the workout keeps the race and what you typed (its page then shows the official result alone; a race marked on a Strava activity loses its link to it 7 days after it was linked, or at Disconnect); deleting the race keeps the workout. On Android a race is keyed to Fitreya's own copy of the workout (or to its Health Connect record until the copy is kept), and a copy swept or deleted clears only that link. **On Android** (since 1.6 (30)) Races works the same way,
with these differences: a time is typed as hours, minutes and seconds; a race is deleted from its page (Races home offers "Undo" for a
few seconds after); "Export races" is at the top of Races home and "Restore from a backup" opens Android's file picker; certificates come
from Files, photos or Google's document scanner (which needs Google Play services); journal photos are added one at a time from the photo
picker; a photo or PDF shared into Fitreya asks "Recipe or race certificate?" (since 1.8 (33); lab reports are iPhone only). Data &
storage › "Keep original report file" (off unless you switch it on) decides where "Keep the certificate" starts.

**Race Mode** (since 1.7)
On a race's day, an upcoming race on foot (a run or a walk) with an official distance, no result and no linked workout shows **Start the race** on its page; a race without a distance isn't offered it (every Race Mode figure needs the distance). It opens the recorder titled "Race" with the race in it: the name, the distance, your target and its pace band (2 % either side of the target pace), "Auto-pause when you stop" (off for races until you turn it on: the official clock doesn't stop when you do; your choice is kept for races) and Spoken updates. While you run, the race block shows how far ahead of or behind your target you are (an arrow and words, never colour alone), the projected finish, the next checkpoint (every 5 km, and the finish) with the distance to go, and the last one passed; the clock is the elapsed time, and each pace says whether it is in the band. With Spoken updates on, each checkpoint (and each "Spoken updates" interval) is spoken ("25 kilometres in 2 hours 28 minutes. 1 minute 20 seconds ahead of target. Projected finish 4 hours 10 minutes."). Past the official distance it shows "Official distance reached". When you save, the workout is linked to the race as your recording; add the official result when you have it (Fitreya never fills it from the recording). A race that already has a workout keeps it, and the saved screen says so. If Fitreya closes during the race, the recording is recovered and linked the same way; Discard links nothing. On the iPhone a heart-rate sensor you paired in Settings › Workouts is read during a race, as on a ride, and saved with the workout; on Android Race Mode shows no heart rate, keeps recording with the screen off and shows a notification while it does.

**Why do time figures differ between apps?**
Some apps show total (elapsed) time and others moving time, which leaves out pauses. Fitreya labels which one it shows. Since 1.7 a run or walk that two apps recorded shows its moving time when one is known, marked "Moving time" when it is a minute or more shorter than the elapsed time, as a Strava-only run does.

**My step count looks too low.**
Steps come from Apple Health or Health Connect. If your watch's steps don't appear, check that your watch app shares steps with Apple Health or Health Connect. When two sources count steps, Apple Health's source order (on Android, Health Connect's app priority) decides which one counts; the ⓘ beside Today's steps says so.

## Mind & Body

**Breath meditation** (both phones, since 1.5 (29))
Today › Mind & Body › "Breath meditation" plays a guided session: a computer-generated voice reads a few lines at the start, a short reminder now and then, and a closing line, with silence between; a bell ends it. Choose the length (5 to 30 minutes in steps of 5; the last choice is remembered) and tap Start. The screen shows the time left, with Pause/Resume and End; at the bell, "5 more minutes" (while under 30) or Done. On the iPhone the session plays on with the screen locked, with pause and resume on the lock screen; a call pauses it, and so does taking the headphones out. On Android the screen stays on and dimmed while the voice plays; a call, another app's sound, taking the headphones out or leaving Fitreya pauses it, and Resume plays on. A session that ends after at least a minute of playing time is saved to Apple Health as mindful minutes, or to Health Connect as a mindfulness session (the start, the minutes played, pauses left out, and the note "Breath meditation"), through the Health access you have already given; it then appears in Mind & Body's list like any session. Under a minute, nothing is saved, and the screen says so. Fitreya keeps no record of its own. The lines describe natural breathing only and make no health claims; stop if you feel dizzy or uncomfortable.

Breath meditation's voice is computer-generated with Kokoro-82M by hexgrad, used under the Apache License 2.0. Its training data includes the Koniwa (CC BY 3.0) and SIWIS (CC BY 4.0) speech sets. The clips are files inside the app: nothing is generated, recorded or fetched while you use it. The credit and the licence are under Settings › Privacy & app › About › "Voice credits" on both phones.

## Records (iPhone only)

Records, lab reports and Medicines are on the iPhone only. Fitreya on Android had them up to 1.8 (32); since 1.8 (33) it no
longer shows them, and what they kept stays on the phone as it was, unseen and never sent (deleting the app deletes it).

On the Records list, a result outside your lab's reference range shows in orange with **High** or **Low** beside it; a test entered in two units charts the latest result's unit and lists the others under "In other units".

**A report's date** (since 1.7). Reading a lab report, Fitreya takes the date the sample was collected (else the date it was reported, else registered); a print, download or "last updated" date and a date of birth are never used. When no date was found and you haven't set one, Save asks whether to use today's date ("Use today" or "Set the date"). On a saved report's page "Report date" can be changed: the results with the report's date move to the new one (a result with its own date keeps it), and if Fitreya saved the report's glucose readings to Apple Health it asks first and writes them again with the new date. If that fails, nothing is changed.

**Sharing a lab report into Fitreya** (since 1.7). Share a report's PDF or photo to Fitreya from another app and choose **Lab report**: it opens the same check screen as importing from Files, and you check every value before anything is saved.

## Supplements

Add the supplements you take, with their dose and schedule (daily, weekly, monthly or when needed). Today shows the ones due that day; tick them when taken. Nutrients from supplements are shown separately from food.

Fitreya records what you take; it doesn't advise on doses.

On Android (since 1.8 (33)) the words are a supplement's own: "Supplements today" with "1 left today" on Today, and a **serving** ("One serving, e.g. 1 tablet", "One serving contains") where the iPhone says dose; there is no "Prescribed by my doctor" switch, and a nutrient above its upper limit reads "Above the upper limit". A supplement marked prescribed on the iPhone or in an earlier Android version keeps the mark in its data.

## Medicines (iPhone only)

Records › **Medicines** (iPhone since 1.7; on Android from 1.7 to 1.8 (32), see Records) keeps the medicines you take: the name, strength (as printed, "500 mg"), form, amount per dose ("1 tablet"), how often (every day, chosen weekdays, every 2 to 30 days, or as needed), one to six dose times, a start and an optional end date, and notes. **Fitreya records what you take. It never suggests a dose.** Not medical advice.

Today shows **Medicines due today** under the supplements whenever an active medicine has dose times (on a day with none due it says "Nothing due today"): each dose with its time, **Taken** and **Skip**, and **Undo** after either; a dose you don't mark is never counted as taken. A medicine taken "as needed" has **Took a dose** on its page. Pause a medicine to stop it showing on Today; an ended one is listed under Paused with its end date. Fitreya sends no reminders or notifications for medicines. Medicines stay in the app's storage on your phone: they aren't written to Apple Health and never count in your nutrient totals or supplement warnings.

## Sharing

Share is on Today and on every workout's screen; it makes a card or story image of your day or a workout. You choose what's on it. A workout's card has four layouts (on the iPhone since 1.1, on Android since 1.3 (27)): Classic, Photo band (the figures on a band at the bottom, the route's shape small), Route art (the route's shape large, three figures under it; the court for a tennis session) and Corner (a small block in a corner, the photo left clear); the day's cards have Classic, Photo band and Corner (on Android since 1.7). The choice is remembered under "Template". Weight, health readings (iPhone only) and route maps are off unless you turn them on — a route map can show where you started, such as home. A workout's card says when it started. A card can include workouts and figures from Strava; the share screen says so when it does, and such a card carries the "Powered by Strava" logo. Nothing is shared unless you send it. **Map background** (since 1.7, both phones): a switch under "Route map", off until you turn it on, that puts a map of where you went behind the whole card, with the route on it (a photo you pick goes in front); never on a tennis card. **Tennis cards** (since 1.7, both phones): "Court heat map" (off until you turn it on) draws the court on your phone with your positions on it, across, with "Positions are approximate (watch GPS)." under it: large on Classic and Route art, small on Photo band and Corner; "Court colour" chooses Fitreya green, Hard, Clay or Grass. No card has a satellite picture any more, and the court drawing has no map and no place; the court's name is on a card only if you switch on "Court on the card" for that share (iPhone). **A Strava workout's route on a card** (Android since 1.7, as on the iPhone): when you turn "Route map" on for it, Fitreya asks "Does your Strava hide the start and end of your activities?"; with "No" the route is drawn as any other workout's; with "Yes" without its start and end (200 m, or the distance set in Settings); with the whole map hidden, or an activity marked "Only You", no route; closing the question saves nothing, and the answer is the setting "What Strava hides on your maps" under Settings › Strava. A Strava tennis session's court is drawn like any other. A note of your own (up to 50 characters: how it felt, where, the weather) goes under the workout's name or the day's header; it is kept with that workout or day on your phone (a workout's note is deleted with the workout; a day's stays on your phone for 90 days, or until you clear it that day or delete the app), and nothing is drawn when it is empty. On Android, the map shows the whole route with the map's credit, the line is broken where the GPS had a gap, and a track with too many gaps shows no map.

## Support, feedback and problems

**How do I report a problem or suggest something?**
Email [fit.atreya@gmail.com](mailto:fit.atreya@gmail.com) (Settings › Privacy & app › Send feedback opens a blank email). Say which phone you use and, if possible, attach a screenshot. Please don't include medical documents or other personal health records.

## Privacy

Your health, food and workout data stays on your phone. There are no Fitreya accounts and no adverts. Only feedback you send and crash reports come to us. Full details: [Privacy policy](privacy).

## Important

Fitreya is for personal tracking and general information. It isn't medical advice and doesn't diagnose or treat any condition. Talk to a healthcare professional before changing your diet, exercise or supplements (or, on the iPhone, your medicines), especially if you have a health condition.
