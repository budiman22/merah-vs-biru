# Merah vs Biru — a soccer game (no point-and-click)

A complete, original 5-a-side soccer game that runs in a desktop or mobile browser from
a single static file. No network requests, no libraries, no build step.

## The story

A friendly match under the lights: **Tim Merah** (you, red, attacking left to
right) against **Tim Biru** (the computer, blue). Five players a side on a
striped pitch with penalty boxes, a centre circle and two goals. Score more
than the computer before the clock reaches 00:00 — the match ends with a
Full Time result.

## How to play

- **Move:** WASD or arrow keys (the player you control has a gold ring).
  Control switches automatically to the home player nearest the ball; press
  **Q** to switch manually.
- **Shoot:** hold **Space** to charge, release to shoot (harder = faster).
- **Pass:** **X** passes to the best-placed teammate.
- **Sprint:** hold **Shift**.
- **Pause:** **P** · **Restart:** **R**.
- Mouse and touch buttons work too (click the on-screen buttons; touch
  devices get a D-pad plus OPER / TEMBAK buttons).
- A goal is scored when the ball crosses the goal line between the posts.
  After a goal, play restarts with a kick off. When the clock hits 00:00 the
  match ends and the Full Time overlay shows the result.
- Match length (1, 2, 3 or 5 minutes) and difficulty (Mudah / Sedang / Sulit)
  are chosen on the toolbar before kick off.

## What is in the game

- A striped pitch with marked lines, penalty boxes, goals with nets and
  posts, and a simple crowd in the stands.
- Two teams of five (goalkeeper, two defenders, midfielder, forward) with
  readable red and blue kits and shirt numbers.
- A ball with friction, bounces off the posts and the goal frame, and
  dribbling, tackling, passing and shooting.
- A TV-style scoreboard (scores, clock, half, status line), possession bar,
  and match statistics (shots, possession, goals).
- Generated WebAudio sounds (kick, goal chime, whistle) — no audio files.
- A goal flash ("GOL MERAH!"), a 3-2-1 kick-off countdown, a pause screen,
  and a Full Time overlay with the final score.

## Files

- `main.ts` — hands the game in (copies `game/` and `screenshots/`, writes
  `dossier.json` with the vendored make.fun library).
- `serve.ts` — tiny static server for local play-testing.
- `vendor/makefun-game.ts` — the kit's library, unchanged.
- `game/index.html` — the whole game: one self-contained page (inline CSS
  and JS). Open it in desktop Chrome and play. The `?shot=` scenes
  (`start`, `play`, `goal`, `end`) stage a moment of the game for
  screenshots; normal play without `?shot` is untouched.
- `screenshots/` — 4 real renders of the game: title, mid-play, a goal, and
  Full Time. The first by name is the cover.
- `shots.json` — the screenshot scenes and their `?shot=` queries.
- `LICENSE` — MIT.

## How to run

**Prerequisites:** Node.js 22+ (needed to run `serve.ts` and `main.ts`).

```sh
node serve.ts        # then open http://localhost:8080
```

Or open `game/index.html` directly in desktop Chrome. No internet needed.
Screenshot scenes: append `?shot=start|play|goal|end&seed=1` to the URL.

## Build the dossier (as the grader does)

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/dossier.json
```
