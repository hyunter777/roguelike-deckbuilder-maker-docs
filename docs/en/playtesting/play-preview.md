# Play Preview

**Tools > Roguelike Deckbuilder Maker > Play Preview** (Maker window: **Play > Play preview ↗**)

Run the game with an automatic player to check balance: step through a run, play it to the end, simulate many runs or replay a list of commands.

![Play Preview](../../assets/images/play-preview.png)

## Setup

| Field | Use |
|---|---|
| Hero | The hero to play. |
| Challenge Tier | The tier, from 0 to the tier count. |
| Seed | 8 letters. Empty: a new random seed each start. The same seed and the same choices give the same run. |
| Player | **Simple**: fixed sensible choices. **Random**: random legal choices. **Careful**: plans its turns and picks rewards like a careful player; the closest to a real player for balance checks. |

The Hero Editor's **Play this hero** button opens Play Preview on that hero.

## Run buttons

| Button | What it does |
|---|---|
| Start | Starts a new run with the setup. |
| Step | The automatic player makes one choice. |
| Run to next room | Plays until the next room starts. |
| Run to end | Plays until the run ends. |
| Simulate 20 runs | Plays 20 runs and shows the results. |

## Panels

| Panel | Shows |
|---|---|
| Run | The state of the run. |
| Map | The current chapter map. |
| Combat | The current fight. |
| Log | What happened, step by step. |

If you change content, the status line says "The content changed. Start again to play with it."

## Replay

A list of commands, one per line: `Kind|Index|Target|Id|Picks`. A first line `# seed=… hero=… tier=…` sets the run.

| Button | What it does |
|---|---|
| Copy commands | Fills the box with the commands of the current run. |
| Replay | Plays the commands in the box. |

Use Replay to reproduce a run exactly, for example after you fix a card.

## Simulation

**Simulate 20 runs** plays 20 runs with the automatic player and shows:

- a summary of wins and how far runs got,
- **Deaths per encounter**: which encounters ended runs,
- **Runs**: one line per run. Click a seed to put it in the **Seed** field and replay that run.

The automatic players are bots, even the Careful one. Use the results to compare versions of your game, not as a final balance verdict.

## Project Overview's Simulate

[Project Overview](../editors/project-overview.md#playability) has a quicker **Simulate**: every hero, 3 runs each, at tier 0.
