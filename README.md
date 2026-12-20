# Buggin' Out!

A bug-collecting puzzle game for the **Game Boy Advance**, written from scratch in C. Spray for bugs, catch them when they appear, and solve a nonogram (picross) puzzle to reveal each one. Find all 12 to win.

![Buggin' Out! title screen](images/title.png)

▶ **[Watch the demo video](https://youtu.be/8yu4KbJaNU0)** · 🎮 **[Download the ROM](BugginOut.gba)** and play it in any GBA emulator, such as [mGBA](https://mgba.io/)

Final project for Georgia Tech's *CS 2261: Media Device Architecture*. Note that the low-level helpers (`gba.c`/`gba.h`, `mode0.h`, `print.c`/`print.h`) are the course's starter library; the game itself and all associated assets are mine. 

---

## How to play

![Gameplay screens: the bug spray, a nonogram puzzle, the Bug Bible and the win screen](images/screens.png)

*A 10 × 10 nonogram, rendered from the game's own tile maps.*

1. **Explore your room.** Use the D-pad to look around. The room scrolls, and the city outside the window scrolls more slowly for a parallax effect.
2. **Use the bug spray.** Press **A** to point at the spray bottle, then **Start**. After a random 3–9 seconds, a **!** pops up somewhere on screen. Its color shows the bug's rarity.
3. **Catch it.** Press **A** within 3 seconds to catch the bug. If you miss, another bug is on its way.
4. **Solve its puzzle.** Every bug is a nonogram: the numbers beside each row and above each column give the lengths of the runs of filled squares in that line, in order. Fill in the right squares to reveal the bug's picture. Rarer bugs have bigger grids:

   | Rarity | Grid | Bugs |
   |---|---|---|
   | Common | 10 × 10 | Blue morpho, worm, bumble bee, praying mantis, violin beetle, leaf bug |
   | Uncommon | 12 × 12 | Green milkweed grasshopper, stag beetle, shield bug, dragon-headed caterpillar |
   | Rare | 14 × 14 | Acorn weevil, rosy maple moth |

5. **Collect all 12** to win

## Implementation

Everything runs directly on the GBA hardware with no game engine. The program relies on C, memory-mapped registers, and DMA.

- **Tile-based graphics (Mode 0) with three background layers.** One layer holds the menus, puzzles, and other UI; one is the scrolling room; and one is the city outside, which scrolls at ⅓ speed for parallax. Every screen was drawn in [Tiled](https://www.mapeditor.org/) (the `.tmx` files in [`visuals/`](visuals)) and exported to C arrays in [`bg/`](bg) and [`bugs/`](bugs).
- **Sprites through a shadow OAM.** Sprite attributes are updated in a RAM copy, then copied to the hardware with DMA during VBlank to avoid tearing. The selection arrow and spray bottle are frame-animated.
- **Interrupt-driven timing.** A hardware timer fires once per second; it's set to 16,384 ticks at the 1024-cycle prescaler, which is exactly one second at 16.78 MHz. It schedules when a bug appears and how long you have to catch it.
- **Direct Sound audio.** Background music and the "puzzle solved" sound play on the GBA's two digital sound channels at the same time. DMA streams the samples into each channel's FIFO, paced by its own timer. A VBlank interrupt counts frames to loop the music and stop the sound effect.
- **Puzzle logic.** Each bug's solution is stored as a grid of 0s and 1s ([`bugs.c`](bugs.c)). The player's grid is allocated when a puzzle opens and checked against the solution as they draw. Drawing writes tiles straight into the background's tile map.
- **State machines.** One for the game (menu, instructions, game, pause, win) in [`main.c`](main.c), and one inside the game (room, spray, puzzle, Bug Bible) in [`game.c`](game.c).
- **Randomness.** The random number generator is seeded by how long you wait on the title screen, so bug order and alert timing differ each run.

### Code map

| File | What it does |
|---|---|
| [`main.c`](main.c) | Hardware setup, top-level state machine, screen transitions |
| [`game.c`](game.c) | Room scrolling and parallax, item selection, in-game state machine |
| [`spray.c`](spray.c) | Spray screen, random bug selection, the catch window |
| [`puzzle.c`](puzzle.c) | Nonogram cursor, tools, drawing and solution checking |
| [`bugs.c`](bugs.c) | The 12 bugs: rarity, grid size and solution |
| [`bugs/`](bugs) | Each bug's puzzle screen (tile map exported from Tiled), one `.c`/`.h` pair per bug |
| [`bg/`](bg) | Every other background, exported from Tiled: menus, instructions, pause and win screens, the room, the city and the Bug Bible, plus the two background tilesets |
| [`interrupts.c`](interrupts.c) | Timer and VBlank interrupt handler, Direct Sound music and effects |
| [`visuals/`](visuals) | Tiled maps, tilesets, sprite sheet and palettes |
| `*.wav` | Music (`looping.wav`) and solve sound effect (`solve.wav`) |

## Building from source

The project builds with the course's Docker image, which includes devkitARM and the audio converter. From the repo folder:

```bash
docker run --rm -it -v "$PWD:/gba" aaaronic/gba-compiler:1.2
```

This converts the `.wav` files to C, compiles everything, and produces `BugginOut.gba`. Open it in mGBA or any other GBA emulator. In VS Code, the tasks in [`.vscode/tasks.json`](.vscode/tasks.json) run the same commands; set your own mGBA path in the "build run" task.
