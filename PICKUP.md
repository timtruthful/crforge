# Pickup notes: scenario mode (fm/crv-fork-scenario)

Fork-only work, never to be merged upstream. Paused on 2026-12-05 for the move to the new home.

## Done

- Scenario mode: hand-written battle files (`crforgeScenario` marker) played as a Ladder match with free plays. Code is in `core/.../battle/scenario/`, `Standard1v1Battle.startScenarioMatch`, `LadderMatch.freeGate`/`freePlay`, and the desktop replay viewer (`ReplayFile`, `ReplayPlayer`).
- The format reference, Windows run steps and the twenty Shorts scenarios are in `examples/scenarios/README.md`, with tests in `ScenarioScriptTest` (core) and `ExampleScenariosTest` (desktop).
- All 20 Shorts were recorded (1080x1920, 60 fps, with sound) into `/home/user/firstmate/data/crv-fork-scenario/shorts/`, which is outside the repo. `index.txt` there lists each result.

## Open

- `12-horde-vs-horde` goes into overtime, so its video runs 313.5 s, which is too long for a Short. It needs retuning if wanted.
- The branch's scenario commits have never been pushed to the old `scenario-mode` remote branch.

## Recording

- The recorder is outside the repo, in `/home/user/firstmate/data/crv-fork-scenario/recorder/`. `record-all.sh` records every numbered scenario that has no mp4 in `shorts/`, one at a time, and waits for 3 GB of free memory first. To re-record a Short, delete its mp4 and its line in `shorts/index.txt`, then run the script.
- The recorder runs on a frozen copy of the desktop classpath in `frozen/`, so a Gradle build can't break a recording. It also needs the crforge-render plugin jar in `rel/` and system ffmpeg.
- The tests need `JAVA_HOME=/home/user/tools/jdk-21.0.12.1+1` and `-Pcrforge.assetSource=cdn`.
