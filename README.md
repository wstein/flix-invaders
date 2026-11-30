# flix-invaders

[![Build and Test](https://github.com/wstein/flix-invaders/actions/workflows/build-and-test.yaml/badge.svg?branch=main)](https://github.com/wstein/flix-invaders/actions/workflows/build-and-test.yaml)
[![Latest release](https://img.shields.io/github/v/release/wstein/flix-invaders?display_name=tag&sort=semver)](https://github.com/wstein/flix-invaders/releases/latest)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.md)

A **Flix creative-coding pilot on Swing and Java2D**: an arcade game where the rules are a
pure function, the tests never open a window, and the effect system marks exactly where the
outside world begins.

It is not a Flix dialect and not a game engine. It exists to answer one question: *does
Flix's effect system make creative coding clearer?*

There is **no Java in this repository** and no dependency outside the JDK. Flix subclasses
`JPanel`, installs AWT's listeners, and draws through `Graphics2D` directly.

Want to participate? Read the [contribution guide](CONTRIBUTING.md),
[code of conduct](CODE_OF_CONDUCT.md), and [security policy](SECURITY.md).

![The attract screen: a computer player working through level 3 while the title sits over it](docs/media/demo.gif)

*Attract mode — nobody is playing. The demo is
[an ordinary pure function](src/Invaders/Demo.flix) of the world, and the same one the balance
tests drive.*

## Play it without building it

```sh
curl -fsSLO https://github.com/wstein/flix-invaders/releases/latest/download/invaders
chmod +x invaders
./invaders
```

That script is the whole download. On first run it fetches the game into
`~/.cache/flix-invaders`, checks it against a pinned SHA-1, unpacks the arcade font and plays;
after that it runs offline. Java 21 and nothing else. `./invaders --where` prints the cache
directory and `--clean` removes it — nothing is installed anywhere else.

## Quickstart

You need **Java 21+** and nothing else — the Flix compiler downloads itself on first use.

```sh
git clone https://github.com/wstein/flix-invaders
cd flix-invaders

./flixw check       # type-check; the fast feedback loop
./flixw test        # 501 tests -- no window, no audio device, no filesystem
./flixw metrics report --format md # review-ready code metrics and findings
./flixw run         # play
bin/bench          # measure the demo bot over ten seeds
bin/bench --wide   # sixty seeds instead; the only sample that settles a close call
bin/bench --recalc # search for better bot numbers and save them
```

## Developing it

Changes to game behaviour follow Red-Green-Refactor: write a focused failing test, make the
smallest change that passes it, then refactor with the suite still green. Before committing,
run:

```sh
./flixw check
./flixw test
./flixw metrics report --format md
```

Formatting is done by Prettier with the Flix plugin
([`prettier-plugin-flix`](https://github.com/wstein/prettier-plugin-flix), `printWidth` 100) and
checked by the separate Format workflow. The formatter is configured for Flix 0.80.0, matching
the compiler lock. It needs Node.js 22:

```sh
npm ci
npm run format:check   # or ./flixw task fmt-check
./flixw task fmt       # rewrite src/ and test/ in place
```

The tasks come from [`.flixw/tasks.toml`](.flixw/tasks.toml). They are not called `format`:
`./flixw format` is the Flix compiler's own formatter, which this project does not use.

Metrics 0.6.0 lists Flix up to 0.77.0 and does not support the pinned 0.80.0 compiler:
`./flixw metrics` prints `the pinned compiler has no supported engine API` and exits 2 without
a report (see the [plugin's supported compilers](https://github.com/wstein/flixw-metrics#supported-compilers)).
Until a plugin release lists 0.80.0, say in the commit or pull request that no report could be
produced; an empty run is not a clean result.

The metrics report is a review aid, not a score to optimise. Fix real findings or explain why a
contextual one is intentional. Keep commits focused and use Conventional Commit subjects such
as `fix(input): preserve an edge until a simulated tick`.

For a focused production-code review, use `./flixw metrics report --file "src/**" --format md`.
This is a presentation filter: it narrows the rendered findings without changing measurements,
comparisons, quality gates, or the project-wide summary. Use the unfiltered report before a
commit; combine `--file` with `--rule` or `--severity` when inspecting one category.

**Controls:** `1` or `2` at the title screen picks one or two players; arrows move, space
fires, enter moves on, **F3** shows stats for nerds. With two players, player one plays their
whole game before player two starts, after a `PLAYER 2 / GET READY` count — the arcade
original hands over on each destroyed cannon, and this deliberately does not.
Shelter behind the bunkers — they stop bombs but wear away. Shoot the saucer for points *and*
a temporary shield — a dome over the cannon that flashes for its last couple of seconds, so you
can see it going. Every 2500 points buys a life. Clearing the formation starts a harder
level; there is no winning, only surviving longer.

Leave it alone at the title and it plays itself, and it is meant to look like a person doing
it: [the bot](src/Invaders/Demo.flix) misjudges a shot and lives with the misjudgement for a
beat, needs a real reason to turn the cannon round, and now and then stops watching. All of
that is still pure -- it threads a `Hand` the way the game threads its `Rng` -- and it is the
same code the balance test drives, good enough to reach about level seven.

The table keeps **twelve places**, and a qualifying score asks for three initials. It lives in
`~/.config/flix-invaders/scores.txt` (or `$XDG_CONFIG_HOME`). Delete it to start over; it is
a text file, and a damaged one costs you the table, not the game.

---

## For students: read it in this order

This codebase is meant to be read, not just run. Each step adds exactly one idea.

Steps 1 to 5 build the game: a picture, then state, then rules, then the one place Java
appears. Steps 6 and 7 are the parts that are *Flix* rather than functional programming in
general — logic programming embedded in the language, and effects tracked well enough that a
benchmark can play thousands of games without a window.

```mermaid
flowchart LR
    subgraph build["the game"]
        direction LR
        A["1 · Still<br>a fixed picture"] --> B["2 · Animation<br>state and time"]
        B --> C["3 · Collide, Sprites<br>small pure functions"]
        C --> D["4 · Game.step<br>rules plus Sound"]
        D --> E["5 · Sketch.flix<br>where Java begins"]
    end
    subgraph flix["what makes it Flix"]
        direction LR
        F["6 · TestScreenGraph<br>Datalog, in the language"] --> G["7 · Tuning, Bench<br>configuration and measurement"]
    end
    E --> F
```

| # | Read | Run | The one new idea |
| --- | ------ | ----- | ------------------ |
| 1 | [Sketches/Still.flix](src/Sketches/Still.flix) | `bin/sketch static` | Drawing is a sequence of operations. A window is only one way to interpret them. |
| 2 | [Sketches/Animation.flix](src/Sketches/Animation.flix) | `bin/sketch animation` | A world, and a pure `step` that advances it. No clock, no frame counter. |
| 3 | [Invaders/Collide.flix](src/Invaders/Collide.flix), [Sprites.flix](src/Invaders/Sprites.flix) | `./flixw test` | Ordinary functions, tested directly. Pixel art is data written as text. |
| 4 | [Invaders/Game.flix](src/Invaders/Game.flix) | `./flixw run` | The rules are a compact function of world and input; sound is the one concrete effect. |
| 5 | [Runtime/Sketch.flix](src/Runtime/Sketch.flix) | — | Where purity stops and Java starts. One file. |
| 6 | [TestScreenGraph.flix](test/TestScreenGraph.flix) | `./flixw test` | Datalog is *in the language*. Three rules prove no screen can trap the player — and the facts are discovered by running the real code, not typed out. |
| 7 | [Tuning.flix](src/Tuning.flix), [Bench.flix](src/Bench.flix) | `bin/bench` | JSON configuration makes a search an ordinary loop; a headless benchmark plays ten games — or sixty, with `--wide` — and reports the result. |

**Your first change**, in under a minute: open [Still.flix](src/Sketches/Still.flix), change a
colour or move the sun in its `Canvas.ellipse` call, then `bin/sketch static` again.

**Your first real change:** in [Animation.flix](src/Sketches/Animation.flix) set `gravity()`
to `0.15f32` and watch the balls fall. You changed a pure function; nothing else moved.

**Your first measured change:** run `bin/bench`, raise `dangerWidth` in
`~/.config/flix-invaders/tuning.json` from 60 to 90, and run it again. You have just changed
how the computer plays and can say by how much — which is step 7's whole point.

---

## Architecture

Everything in the top box is pure — no `IO`, no window, no device. It can all be tested
headlessly, and it is.

```mermaid
flowchart TB
    subgraph pure["PURE - no IO, no window, no device"]
        direction LR
        cab["Invaders/<br>Session · Screens · Demo<br>the cabinet around the game"]
        model["Invaders/<br>Game · View · Bunkers<br>Collide · Types · Sprites"]
        demos["Sketches/<br>Still · Animation"]
    end

    subgraph seam["THE BOUNDARY - three effects"]
        direction LR
        canvas["Canvas<br>effect"]
        input["Input<br>effect"]
        sound["Sound<br>effect"]
    end

    subgraph java["TOUCHES THE OUTSIDE WORLD"]
        direction LR
        sketch["Runtime/Surface.flix<br>sheet · window · keys"]
        audio["Runtime/Audio.flix<br>synthesis · clip pool"]
        main["Main.flix<br>the high-score file"]
    end

    ext["Swing · Java2D<br>javax.sound.sampled<br>~/.config"]

    cab --> model
    cab --> canvas
    model --> canvas
    model --> sound
    demos --> canvas
    input --> model
    canvas --> sketch
    sound --> audio
    sketch --> ext
    audio --> ext
    main --> ext
```

Exactly **two** files in `src/` reach for a toolkit: one for the window, one for the sound
card. [`Sketch.flix`](src/Runtime/Sketch.flix) sits between them and the effects, and the only
Java it names is `System.nanoTime`. A fourth file, [`Main.flix`](src/Main.flix), can reach a
filesystem — for one text file, on the way in and the way out. Everything else cannot open a
device or a file even by accident, because the types forbid it.

## The frame loop

A Swing timer calls the frame on AWT's event dispatch thread. The runtime turns each call
into a whole number of simulation steps, so behaviour never depends on frame rate.

```mermaid
sequenceDiagram
    autonumber
    participant P as AWT<br/>Event Dispatch Thread
    participant S as Sketch.drawFrame
    participant G as Game.step<br/>(\ Sound)
    participant A as Audio
    participant V as View.render<br/>(\ Canvas)

    P->>S: Timer fires
    S->>S: nanoTime into accumulator<br/>(clamped to 5 steps)
    S->>S: freeze one Input.Snapshot
    S->>S: Input.ticksDue decides N,<br/>Input.acrossTicks gives the edges<br/>to the first tick only
    loop N ticks
        S->>G: step(world, snapshot)
        G->>A: Sound.play, handled as Clip.start()
        G-->>S: next world
    end
    Note over A: Clip.start() returns at once,<br/>so the frame never stalls
    S->>V: render(world)
    V-->>P: fill · rect · text<br/>onto the back buffer
    S->>P: present: blit the buffer
```

Two properties fall out of this shape:

- **Frame-rate independence.** A slow frame runs *more* steps, not bigger ones. Every step
  covers exactly 1/60 s.
- **The keyboard is read once per frame.** Every step in that frame sees the same keys *held*,
  so holding a direction moves the cannon through all of them. Only the first step sees the
  *edges*: a press is a transition, and handing it to three catch-up steps would fire a one-off
  action three times. Together those make a recorded run replay exactly.

## The rules, as a pipeline

`Game.step` is a deterministic function with a concrete `\ Sound` effect, built from small
named stages, each readable and tested on its own.

```mermaid
flowchart TB
    subgraph intent["intent"]
        a1[movePlayer] --> a2[fire]
    end
    subgraph motion["motion"]
        b1[moveBullets] --> b2[moveBombs] --> b3[marchInvaders] --> b4[moveMystery] --> b5[invaderFire]
    end
    subgraph contact["contact"]
        c1[ageShield] --> c2[resolveBunkers] --> c3[resolveBullets] --> c4[resolveMystery] --> c5[resolveBombs]
    end
    subgraph books["bookkeeping"]
        d1[awardBonusLife] --> d2[ageBlasts] --> d3[trackHiScore] --> d4[checkEnd]
    end
    intent --> motion --> contact --> books
```

Order carries meaning. Bunkers resolve *before* invaders, so a bunker genuinely stops a shot.
The saucer resolves *after* the formation, so a bullet must pass everything below it first.
The shield ages *before* anything can grant one, so a new shield lasts its full duration.

## Phases

There is no winning. Clearing the formation starts a harder level; the only ending is losing.

```mermaid
stateDiagram-v2
    [*] --> Playing
    Playing --> Cleared: last invader destroyed
    Cleared --> Playing: after a beat - next level,<br/>faster, more bombs, fresh bunkers
    Playing --> Lost: lives exhausted or<br/>invaders reach the line
    Lost --> Playing: Enter (hi-score survives)
```

## One effect, three interpretations

This is the idea the whole project exists to demonstrate. `View.render` says *what* to draw
and never learns *where*. `Sound` works the same way: `runWithClips`, `runWithCollector`,
`runWithNoOp`.

```mermaid
flowchart LR
    R["View.render(w)<br/>uses only the Canvas effect"]
    R --> H1["runWithSurface"]
    R --> H2["runWithCollector"]
    R --> H3["runWithNoOp"]
    H1 --> O1["a window on screen"]
    H2 --> O2["List of DrawCmd<br/>headless tests"]
    H3 --> O3["nothing<br/>benchmarks"]
```

Adding a fourth — a draw-call counter, an SVG exporter — means adding a function to
[Canvas.flix](src/Runtime/Canvas.flix), not touching the runtime.

`Game.step` has a concrete `\ Sound` effect because of the JVM callback, not because Flix
requires effects to be rigidly isolated. The frame is compiled into a fixed method on an
anonymous `ActionListener` and therefore cannot be generic over an effect variable; the
handlers themselves remain effect-polymorphic, so they can run in a larger effect context. The
runtime installs the concrete `Sound` handler inside the frame, where the JVM boundary permits
it.

---

## Design notes

- **Sound is an effect, like drawing.** `Game.step` says *what* should be heard;
  the runtime plays it onto a clip pool, the tests collect it into a list, and a machine with
  no sound card discards it — all three running the identical simulation.
- **Randomness is data, not an effect.** An `Rng` threads through `step` like any other part
  of the world, so determinism is structural rather than depending on which handler someone
  installed. See [ARCHITECTURE.md](docs/ARCHITECTURE.md#sound-data-or-effect) for why sound
  went the other way.
- **Pixel art, no image files.** Sprites are rows of `#` and `.` in
  [Sprites.flix](src/Invaders/Sprites.flix), parsed once by `Sprite.of` into horizontal runs.
  A full frame with 55 invaders and four bunkers costs about 2 ms, most of it drawing —
  roughly an eighth of the 16.7 ms a frame is given.
- **Colours are checked, not eyeballed.** [TestContrast.flix](test/TestContrast.flix) asserts
  WCAG 2.1 ratios for the whole palette — 4.5:1 for text, 3:1 for shapes.
- **Balance is a test.** [TestDifficulty.flix](test/TestDifficulty.flix) drives the real game
  with [the same bot that plays the attract screen](src/Invaders/Demo.flix), asserting it
  clears level one on every seed, reaches about level four, and still eventually loses. It
  caught a regression a human had reported.
- **No `@DefaultHandler` on `Canvas` or `Input`, deliberately.** A silent default would let a
  test that forgot to choose an interpretation compile and assert on a frame nobody drew.

## Testing

501 tests, none of which open a window, an audio device, or the real filesystem — CI enforces
all three with greps. The rasteriser is checked against real pixels all the same:
`Surface.offscreen` hands out a sheet with no window behind it, so what Java2D actually
painted can be read back and asserted on a machine with no screen.

| Area | Tests | What it pins down |
| --- | --- | --- |
| [TestGame](test/TestGame.flix) | 131 | every rule, hit boxes, levels, shield, bonus lives |
| [TestSession](test/TestSession.flix) | 57 | screens, taking turns, typed initials |
| [TestDemo](test/TestDemo.flix) | 36 | the computer player: aim, dodge, when to fire, narrowing the block, and not shooting its own cover |
| [TestAnimation](test/TestAnimation.flix) | 27 | elastic collisions; conservation of momentum and energy |
| [TestBunkers](test/TestBunkers.flix) | 27 | damage, absorption, erosion, camping behind a drilled slit |
| [TestCollide](test/TestCollide.flix) + [TestInput](test/TestInput.flix) | 26 | overlap convention, input edges, one frame across many ticks |
| [TestBench](test/TestBench.flix) | 19 | the benchmark's own arithmetic — rates, worst cases, cut-short runs, counters that cannot go negative |
| [TestSprites](test/TestSprites.flix) | 19 | run-length decomposition of the pixel art |
| [TestSketch](test/TestSketch.flix) | 24 | the frame loop's arithmetic: rate clamping, tick length, keeping the display on target, and what a key event does to the held set |
| [TestScores](test/TestScores.flix) | 16 | the table's format and ordering, with no handlers at all |
| [TestStats](test/TestStats.flix) | 15 | the telemetry overlay, and that showing it changes nothing |
| [TestCanvas](test/TestCanvas.flix) | 14 | the effect and its interpretations |
| [TestTuning](test/TestTuning.flix) | 13 | the tuning file: round trip, overrides, clamping |
| [TestView](test/TestView.flix) | 12 | banner placement against the attract panel, and the countdown |
| [TestReplay](test/TestReplay.flix) | 11 | identical input replays to an identical world *and* an identical soundtrack |
| [TestSurface](test/TestSurface.flix) | 11 | what Java2D actually painted: the corner a rectangle starts at, the centre an ellipse is measured from, sub-pixel coverage, translucency |
| [TestContrast](test/TestContrast.flix) | 10 | WCAG contrast of every palette colour |
| [TestRng](test/TestRng.flix) | 10 | determinism, range, distribution |
| [TestScoresFile](test/TestScoresFile.flix) | 8 | saving and loading, on a filesystem that does not exist |
| [TestDifficulty](test/TestDifficulty.flix) | 6 | the game is winnable, not trivial, and the demo reaches about level seven |
| [TestStill](test/TestStill.flix) | 5 | the teaching sketch draws what it says it draws |
| [TestScreenGraph](test/TestScreenGraph.flix) | 4 | no screen traps the player — reachability, in Datalog, over injected facts |

## Stats for nerds

`F3` puts the runtime's own telemetry in the corner, in the style every game with one of these
uses:

```
FPS      59.9          SCREEN   Attract
SIM      0.13 MS       TICK     900  LEVEL 1
DRAW     1.74 MS       INVADERS 10 / 55
BUDGET   1.87 / 16.67  SHOTS    1 UP  1 DOWN
STEPS    1  CATCHUP 0  BUNKERS  262
FRAMES   1             DIGEST   Playing|t=900|x=288.0|..
```

Two things about it are worth knowing. The timings bracket the **work**, not the frame: the
timer paces the loop to the target rate, so a stopwatch around a whole frame measures the
pacing and reports ~16ms whatever the sketch costs. And `DIGEST` is the same
fingerprint [the replay tests](test/TestReplay.flix) compare, so two runs that should be
identical can be checked against each other by eye.

The frame loop is the only thing that can measure any of this and the view is the only thing
that can show it, so it travels between them as an ordinary value — nothing in between learns
that a clock exists. Switching it on cannot change what the game does, and
[a test holds it to that](test/TestStats.flix).

## Building a release

```sh
./flixw build-jar                  # -> artifact/, about 12 seconds
```

Two things to know about it.

**Clean first.** `build-jar` packages whatever is sitting in `build/class`, and Flix does not
remove the classes of earlier builds — a working copy built a few dozen times accumulates over
a million class files and several gigabytes, and every one of them lands in the jar. `rm -rf
build` before building a release; `./flixw clean` does not get all of it.

**The jar carries no dependency.** It holds this project's classes and its own font, and
needs nothing beside it — the window is Swing and the sound card is `javax.sound.sampled`,
both of which are in the JDK. The release build also strips the compiled test suite, which
Flix packages along with everything else and which is half the artifact's size — 13 MB down to
6.5 MB:

```sh
java -cp flix-invaders.jar Main
```

The release workflow runs exactly that, under Xvfb, for 120 frames. Grepping the jar for a
library it must not carry would only prove it does not have one; starting it with nothing else
on the classpath proves it does not need one.

Releases are cut by tagging. [`release.yaml`](.github/workflows/release.yaml) checks, tests,
builds the jar, runs it headless under Xvfb for 120 frames, stamps
[the launcher](packaging/invaders) with the tag and the jar's SHA-1, and publishes both:

```sh
git tag v0.2.0 && git push --tags
```

## Non-goals

Deliberately out of scope: image and audio assets, networking, a game engine, and a browser
playground. Sprites are text in the source and sounds are arithmetic —
the arcade font is the only binary the *game* loads. (The recording above is documentation; it
is never read at runtime.)

Persistence *was* on this list. It came off for the high-score table, and stayed as small as
it could: one text file, written by [`main`](src/Main.flix) alone, on the way out. Nothing
else in the project can reach a filesystem, and [`Scores`](src/Runtime/Scores.flix) decides
what the table contains with pure functions that need no handler to test.

## Remix it

The game is one possible outcome, not the point. Roughly in order of effort: change the
[palette](src/Runtime/Palette.flix) (the contrast tests keep you honest); retune the
[rules](src/Invaders/Types.flix) — march speed, fire rate, formation shape; give the invaders
a different movement grammar in `marchInvaders`; change the win condition in `checkEnd`. Each
is a pure function with tests around it.

## Documentation

- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) — module graph, threading, determinism, and
  why each boundary sits where it does
- [docs/spike-result.md](docs/spike-result.md) — what the integration spike proved, and the
  non-obvious thing that nearly blocked it
- [docs/SMOKE-CHECKLIST.md](docs/SMOKE-CHECKLIST.md) — the manual per-platform test
- [docs/METRIC-SMELLS.md](docs/METRIC-SMELLS.md) — how to interpret metric findings without
  distorting the game to satisfy them
- [AGENTS.md](AGENTS.md) — working notes and the gotchas that cost real time

## Author

Werner Stein — <werner.stein@gmail.com>.

## License

[MIT](LICENSE.md). Links against nothing but the JDK, and bundles the Press Start 2P font
(SIL OFL 1.1) — see [THIRD-PARTY.md](THIRD-PARTY.md).
