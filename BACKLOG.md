# Boost Yard: backlog

Updated 2026-12-31. BC decides the order.

## Done

- 0.1.0 The Yard (2026-12-10): one arena, the rocket car (drive, boost, slide, jump, double jump, dodge), the ball, goals, kickoffs, boost pads, a 3 minute clock, Ball cam, keyboard, controller and touch, ten achievements, stats and the start screen.
- 0.3.0 The rival (2026-12-11): Teal, the computer's car, at Easy, Normal and Hard. Overtime on a tie, Win or Loss at full time, four more achievements, win and loss stats.
- 0.3.1 The new icon (2026-12-15): Sunset launch, BC's pick, on the phone, the game page and the browser tab.
- 0.4.0 Feel fixes and landscape only (2026-12-18): the roof beams no longer stripe the pitch, the headless checks exit clean, a speed readout in Tester tools for the phone test, landscape only with the kit turn card (`STANDARDS_OVERRIDES.md` row 3), kit 1.33.0.
- 0.5.0 New cars and yard (2026-12-30): new toy car bodies for you and Teal, a scrapyard of floodlights, cranes, crushers, stands, car towers and tires around the walls, notes that wait for the big banner, browser saves of the game's own, kit 1.35.1.
- 0.5.1 Teal waits for you (2026-12-31): at a kickoff Teal waits for a player who has not moved, then starts with a soft hit. Near the goals the camera keeps your car in view.

## Now

- 0.6.0 Goal replay (idea 2, BC's pick of 2026-12-18): after each goal a slow look at the last few seconds from a side camera. Skip with one press. A Goal replays switch in Settings. The brief is written and a first part is built. Waits for BC's go.
- Four more car bodies are made and not in the game yet: scrapper truck, bubble car, muscle car and van. They fit ideas 6 and 9. The muscle car still needs rocket nozzles.
- The start screen still shows the old painted scene. It could show the new cars.
- Speed on a real phone: 0.5.0 holds 60 frames a second on a Retroid Pocket Flip2. A phone is still to be measured. A slow phone gets its own release.
- Teal's kickoff on Hard: at a level score with 3 seconds left, a player who never drives can win, because the ball ends up in Teal's own goal (0.5.1 review).
- Teal's kickoff on Easy: waiting a few seconds and then boosting straight still scores on two of its three kickoff moves, until you lead (0.5.1 review).
- Look: the top rim of the walls still throws one thin dark line across the pitch near each end at sunset (seen in the 0.4.0 look check). The same fix as the beams would remove it, if BC wants it gone.
- Camera by the other walls: with its back to a wall away from the goals, the car can still drop partly off the screen. The view turn made for the goals in 0.5.1 could cover it.

## Ideas to choose from (BC picks by number)

1. Done in 0.3.0: the rival.
2. In 0.6.0: goal replay.
3. Wall driving: drive up the curved walls and along them.
4. Air roll and air boost control for aerial hits.
5. 2v2: you and a teammate bot against two computer cars.
6. A cup ladder with named rival cars, each with its own style.
7. Shot puzzles: set pieces with one to three stars.
8. Match twists: big ball, low gravity, small goals.
9. Car parts to unlock by playing: bodies, paint, wheels and boost trails.
10. Demolitions: hit a car at top speed to knock it out for 3 seconds.

## Waiting on BC

- Should Restart match while behind count as a loss or end the win streak?
- A tamper check for backup codes in the shared kit (G5.19). It affects every kit game.
- Is Hard too strong? Is Easy too soft?

## Later

- A second arena, only after BC says the gameplay feels right (G4.13).
- The title track from three Patch.gg options and the title font from three options (decision pages).

## Not planned (they break the pillars)

- Online play.
- Loot boxes or paid items.

## Decisions from BC

- 2026-12-09: the brief is approved with the name Boost Yard, 1v1, full 3D with a chase camera, the art style block and 3 minute matches with 2 and 5 as options.
- 2026-12-10: release 0.1.0 to the game page and The Game Shelf.
- 2026-12-10: E5.5 override approved: up to 6 catch-up steps a frame.
- 2026-12-10: start 0.3.0, the computer rival, ahead of the 0.2.0 feel fixes.
- 2026-12-15: the APK icon is Sunset launch (option B on https://bclark10121-cloud.github.io/bc-decisions/2026-12-15-boost-yard-icon/): the giant ball soars over a sunset sun as the orange car leaps below.
- 2026-12-17: landscape only (orientation review of every Shelf game, "Yes, as listed").
- 2026-12-18: 0.4.0 is Feel fixes, riding with landscape only.
- 2026-12-18: goal replay is next, then paused.
- 2026-12-30: reopened ("boost yard, then scenic route"). 0.5.0 is the new art, and goal replay moves to 0.6.0. BC: "Yes, release it".
- 2026-12-31: fix both problems of the Odin 3 test of 0.5.0, and "release 0.5.1 when it passes on the odin".
