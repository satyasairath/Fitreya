# Fitreya help & FAQ

_Last updated: 29 November 2026_

Fitreya is a free personal app for tracking food, water, supplements and workouts on iPhone and Android. Your health data stays on your phone. **Support:** [fit.atreya@gmail.com](mailto:fit.atreya@gmail.com), for questions not answered here, problems and suggestions.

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

**Photo meals**
Fitreya suggests dishes and portions from the photo; you confirm or correct them. Food photos are read and discarded: they're used only to make the suggestion and aren't kept.

**A food I eat is missing.**
Add it as your own food, or email us its name so it can be added for everyone.

**Water**
Use the water button on Today. The hydration total includes water from drinks and an estimate of water in food.

## Workouts

**Recording**
Fitreya records runs, walks and rides with your phone's GPS. Workouts from your watch or other apps are imported automatically. On Android, a recording keeps going with the screen off; if Battery Saver or a battery setting for Fitreya could stop GPS when the screen is off, the Record screen says so, with the way to Fitreya's battery settings.

**Tennis**
Record tennis on Apple Watch (Workout app) or Garmin; on Android, on your watch (Garmin, Wear OS or Samsung). Fitreya imports it. The court map needs GPS: the positions come from the Garmin .fit file or, on iPhone, from the route a watch app saved to Apple Health with the workout. For the court map from an Apple Watch, record an Outdoor Walk (the Workout app's tennis session saves no route) and open it in Fitreya: "Mark as tennis" (iPhone, under "Recorded as Walk") makes it a tennis session everywhere in Fitreya (Today, Workouts, the cards, the tennis history, with its court map) and takes it out of your walking bests; Apple Health keeps it as a walk; "Not tennis" puts it back. "Place the court" (iPhone): drag the map until the court's outline lies on the real court, pinch to zoom the map under the outline, turn it with the direction slider, then Save; the session's positions are moved onto it, and later sessions played there match it by themselves.

**Why does a workout's card show a different average heart rate from before?**
Since 1.2 (26) a card shows the average and maximum your watch's app worked out (Apple Health's, Health Connect's, the .fit file's, or the connected service's) whenever it gives one, the same figure Today and the workout's screen show; Fitreya's own time-weighted figure only when it gives none.

**My run is listed twice. / My run is listed once, though two apps recorded it.**
Since 1.3 (27) a workout that two apps recorded (your watch's app and Garmin Connect, say, or two uploads of one run) is listed once on Today, in Workouts and on the day's card: the copy with heart rate, else the longer one. The other copy is only left off the list, never deleted; if you delete the listed one in Apple Health or Health Connect, the other appears. Two separate workouts close together (a warm-up and a race) stay two.

**Races** (iPhone since 1.4 (28), Android since 1.5 (29))
Open a workout and tap "Mark as race" on its screen: the race form opens with the workout's date and, when the figures are the phone's own, its sport and distance filled in. A name and a date are enough to save; the rest is the official result as you read it from the results: the place, the chip time and the gun time, your bib, your overall, gender and category positions (with the field's size and the category's name) and the results link (the timing company is named from it, on your phone). Fitreya doesn't fetch results: every figure is typed by you, and nothing is taken from a Strava activity (its form starts with today's date and nothing else). A race you ran without a recording: Workouts › + › "Add race…". A marked workout's rows carry a "Race" badge, and Workouts has a "Races" row under the running section: your races by year, with a distance filter, and "Best official times" above the list (the best chip time at each standard distance; the gun time where there is none, marked so). A race's page shows "Official result" beside "Your recording" (the workout's own figures; tap it to open the workout); "Results" opens the link in a browser inside Fitreya (http and https links only; on Android your phone's browser as a Custom Tab); Edit and Delete are at the bottom of the page. Deleting the workout keeps the race and what you typed (its page then shows the official result alone; a race marked on a Strava activity loses its link to it after Strava's 7 days or at Disconnect); deleting the race keeps the workout. On Android a race is keyed to Fitreya's own copy of the workout (or to its Health Connect record until the copy is kept), and a copy swept or deleted clears only that link.

**Why do time figures differ between apps?**
Some apps show total (elapsed) time and others moving time, which leaves out pauses. Fitreya labels which one it shows.

**My step count looks too low.**
Steps come from Apple Health or Health Connect. If your watch's steps don't appear, check that your watch app shares steps with Apple Health or Health Connect.

## Mind & Body

**Breath meditation** (both phones, since 1.5 (29))
Today › Mind & Body › "Breath meditation" plays a guided session: a computer-generated voice reads a few lines at the start, a short reminder now and then, and a closing line, with silence between; a bell ends it. Choose the length (5 to 30 minutes in steps of 5; the last choice is remembered) and tap Start. The screen shows the time left, with Pause/Resume and End; at the bell, "5 more minutes" (while under 30) or Done. On the iPhone the session plays on with the screen locked, with pause and resume on the lock screen; a call pauses it, and so does taking the headphones out. On Android the screen stays on and dimmed while the voice plays; a call, another app's sound, taking the headphones out or leaving Fitreya pauses it, and Resume plays on. A session that ends after at least a minute of playing time is saved to Apple Health as mindful minutes, or to Health Connect as a mindfulness session (the start, the minutes played, pauses left out, and the note "Breath meditation"), through the Health access you have already given; it then appears in Mind & Body's list like any session. Under a minute, nothing is saved, and the screen says so. Fitreya keeps no record of its own. The lines describe natural breathing only and make no health claims; stop if you feel dizzy or uncomfortable.

Breath meditation's voice is computer-generated with Kokoro-82M by hexgrad, used under the Apache License 2.0. Its training data includes the Koniwa (CC BY 3.0) and SIWIS (CC BY 4.0) speech sets. The clips are files inside the app: nothing is generated, recorded or fetched while you use it. The credit and the licence are under Settings › Privacy & app › About › "Voice credits" on both phones.

## Records

On the Records list, a result outside your lab's reference range shows in orange with **High** or **Low** beside it; a test entered in two units charts the latest result's unit and lists the others under "In other units".

## Supplements

Add the supplements you take, with their dose and schedule (daily, weekly, monthly or when needed). Today shows the ones due that day; tick them when taken. Nutrients from supplements are shown separately from food.

Fitreya records what you take; it doesn't advise on doses.

## Sharing

Share is on Today and on every workout's screen; it makes a card or story image of your day or a workout. You choose what's on it. A workout's card has four layouts (on the iPhone since 1.1, on Android since 1.3 (27)): Classic, Photo band (the figures on a band at the bottom, the route's shape small), Route art (the route's shape large, three figures under it; the court for a tennis session) and Corner (a small block in a corner, the photo left clear); the day's cards have Classic, Photo band and Corner on the iPhone. The choice is remembered under "Template". Weight, health readings and route maps are off unless you turn them on — a route map can show where you started, such as home. A workout's card says when it started. A card can include workouts and figures from Strava; the share screen says so when it does, and such a card carries the "Powered by Strava" logo. Nothing is shared unless you send it. On a tennis card (iPhone), "Satellite court picture" (on unless you turn it off) puts the court's satellite picture under the heat map; the request to Apple's map service carries only the map area, never your positions or figures, and the heat map is drawn on your phone. A Strava workout's route or court on a card (iPhone): the first time such a card opens (for a route, when you turn "Route map" on), Fitreya asks "Does your Strava hide the start and end of your activities?"; with "No" the route and the satellite court are drawn as any other workout's; with "Yes" the court drawing only and the route without its start and end (200 m, or the distance set in Settings); with the whole map hidden, or an activity marked "Only You", the court drawing only and no route; closing the question saves nothing, and the answer is the setting "What Strava hides on your maps" under Settings › Strava. A note of your own (up to 50 characters: how it felt, where, the weather) goes under the workout's name or the day's header; it is kept with that workout or day on your phone (a workout's note is deleted with the workout; a day's stays on your phone for 90 days, or until you clear it that day or delete the app), and nothing is drawn when it is empty. On Android, the map shows the whole route with the map's credit, the line is broken where the GPS had a gap, and a track with too many gaps shows no map.

## Support, feedback and problems

**How do I report a problem or suggest something?**
Email [fit.atreya@gmail.com](mailto:fit.atreya@gmail.com) (Settings › Privacy & app › Send feedback opens a blank email). Say which phone you use and, if possible, attach a screenshot. Please don't include medical documents or other personal health records.

## Privacy

Your health, food and workout data stays on your phone. There are no Fitreya accounts and no adverts. Only feedback you send and crash reports come to us. Full details: [Privacy policy](privacy).

## Important

Fitreya is for personal tracking and general information. It isn't medical advice and doesn't diagnose or treat any condition. Talk to a healthcare professional before changing your diet, exercise or supplements, especially if you have a health condition.
