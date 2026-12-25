# Brief: RunDate (meet runners in Istanbul: dates and run buddies)

Read AGENT_BRIEF.md first: its tools, rules and final report all apply.

This build talks to a separate TEST backend with fake data only. The other runners
you see are fake profiles; nobody real is on the other side.

## Your account
- Sign up with e-mail only. Address: `tester-<your persona id>-<4 random digits>@example.com`
  (e.g. `tester-elif-4821@example.com`). Password: `RunDateTest-2026!`
- No e-mail confirmation is needed in this test build.
- Never use Google or Apple sign-in.

## What to do, as your persona
1. Sign up and finish the profile: name, birth date (you are an adult), gender, who you
   want to meet, run level, pace, distances. Skip the photo if adding one is hard.
2. Permissions: follow your persona. Decline Health (Apple Health / Health Connect is
   not on this phone). If you decline location, check that the app explains why it needs
   it and lets you continue, then allow it later from the app if it asks again.
3. Discover: look at at least 10 runners. Like some, pass some. Some runners already
   liked you: liking them back should make a match.
4. Matches: open a match and propose a run plan (day, time, route). The other side is a
   fake profile and will not answer: chat stays locked until a plan is approved. That
   is expected; report it only if the screen does not explain it.
5. Gold / premium: open the paywall, read it, compare plans. Never buy. If prices or
   plans do not load, report it once and move on.
6. Settings and profile: change one thing that matters to your persona (language, text,
   who can see you, hidden mode, distance). Hidden mode needs Gold: check the app says so.
7. Profile details: in Edit profile, enter your height, pick up to 3 profile questions,
   answer them and save. Check that they show on your Profile and that the "complete your
   profile" card updates. Try a height of 300 and an empty answer: the app should stop
   you with a clear message. The best times card should explain how to get a time (you
   have no runs).
8. Quiet screens: look at Matches, Likes and Events while they are empty, and at the
   token store and the paywall header. Report cut or overlapping text, and motion that
   stutters or never stops on a screen you are reading.

## Out of scope: do not report
- Purchases failing or no products (store keys are not set in this build).
- A blank or grey map on Android (no map key in this build).
- No Health data.
- Account deletion (not set up on the test backend): do not try it.
