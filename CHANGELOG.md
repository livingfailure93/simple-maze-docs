# Changelog: Simple Maze

All notable changes to this package.

---

## [1.1.0]

### Changed

- **A new look for the demo.** The player is a beach ball that really rolls, in a maze of cream stone walls on a lawn. The
  menus are cream panels on green, and real stars show the difficulty and the rating. The models were made in Blender and
  are low poly: a ball is 528 triangles, and the 50 pack levels run from about 2,300 triangles to 20,700. Mazes, seeds and
  saved level progress are unchanged.
- **Every model is a prefab too.** There are 46 in `Prefabs`, in every colour and pattern the demo uses. Their materials
  switch to your render pipeline on their own. The demo doesn't depend on them.
- **The view is easier to move.** Drag the board to move it, and use the new buttons on the card to turn, zoom and reset.
  The keys, the right-drag and the mouse wheel work as before.
- **More room to roll.** The walls are thinner, and the ball goes through the middle of every opening, so it no longer cuts
  a corner on circular mazes.
- **Players can share a cell.** Balls that meet on one cell move apart and get a little smaller, so you see all of them.
- **Nothing relies on colour alone.** A key has the same shape on it as its door (a disc, square, triangle, diamond, star
  or cross), and a switch the same as its gates (a heart, clover, hourglass or house). Each player's ball has its own
  pattern: panels, stars, dots or a swirl.
- **The generator's pictures match.** The window, the inspectors, the coloured PNG and SVG exports and the demo's mode
  cards draw the same stone walls and lawn with the same shapes, and the hover text names them. Printable and Answer key
  are still black on white.
- **The Tower card shows its floors as a stack,** big enough to see.
- **For your code:** the generator, solver, rules and saved assets keep every name. `PairShapes` gives the shapes and their
  names. Only the demo's drawing code changed: `DemoModels` loads the models and replaces `DemoLook.Prim`,
  `DemoLook.GemMesh`, `DemoLook.SpikeMesh`, `DemoLook.Border` and the mesh builder's `Box` and `Facet`.
  `MazeView3D.WallHeight` is 0.3, down from 0.55, and `WallThickness` is 0.1, down from 0.12. `MazeGame.Drag` is new.

### Fixed

- **Routes that share a path all show.** In the coloured pictures the last player's route covered the others.
- **Each player's own goal has its colour and number in the pictures.** They were all the same red.
- **The whole maze is in view.** In the Generate window the picture could be taller than the space for it. It now fits the
  height too, and Zoom still enlarges it.
- **You can always reach the next maze.** In a narrow Inspector or window a long title could push the ▶ button out of view.
- **A long race keeps its card steady.** With four players the moves could wrap onto a second line in the middle of a race.
- **A message stays with its maze,** and one move reads "1 move".
- **The demo no longer turns white in HDRP.** If its scene had been open in the editor before you pressed Play, HDRP had
  already made the light far too bright, and the demo made it brighter still. The demo now sets the light's brightness
  itself. Built-in and URP were never affected.
- **A long re-roll no longer locks the editor.** Hard settings could take 20 seconds or more; the puzzle and pack
  inspectors now show a progress bar with Cancel, and Cancel keeps the old maze. In code, `MazeAudit.Reroll` also takes a
  CancellationToken.
- **Verify All has a progress bar with Cancel too.**
- **The Generate window fits its space.** The settings column was wider than the window had planned for, which could push
  the right edge of the puzzle, with its Copy seed button, out of view.
- **The box for a typed shape grows with it.** It showed only the first few rows of a bigger shape.
- **Verify and Re-roll in the puzzle inspector leave the layout alone.** Their dialog or progress bar could make Unity log
  a layout error.
- **An M looks like an M.** In a word-shaped maze its strokes came apart and were bridged back together, so MAZE could read
  as HAZE. M and N are now whole at every size, and the Word: MAZE preset has a bigger board that draws every letter
  evenly. Only new mazes with an M or N in the word come out differently for the same seed.
- **An empty custom shape says so.** The whole board was used without a word; the maze's notes now mention it.

---

## [1.0.1]

### Fixed

- **The demo no longer draws pink in URP and HDRP builds.** The demo makes its materials in code, and a build strips a
  shader that only code uses. Before every build, Simple Maze now writes a small material,
  `Runtime/Demo/Resources/SimpleMazeLook.mat`, with the active pipeline's lit shader, so the build keeps it. It changes
  no project settings, and the next build writes it again if you delete it. Checked with a URP Windows build of the
  demo scene, which drew every maze surface pink before the fix.
- **MazeView3D no longer leaks meshes.** Each rebuild made new floor and wall meshes and never freed the old ones, because
  Unity doesn't free a mesh made in code when its GameObject is destroyed. `Clear()` and a rebuild now free them, and so
  does destroying the view in play mode. Measured: 30 rebuilds went from 11 to 127 meshes in memory, and now stay at 11.

---

## [1.0.0]

First release.

### Boards

- **Four grids:** Square, Hex (pointy-top), Triangle (alternating up and down) and Circular (a centre cell inside rings
  that split as they grow). Square, Hex and Triangle go from 2 to 64 a side, and Circular from 2 to 40 rings, with a
  choice of 3 to 12 cells in the first ring.
- **Floors:** any grid stacked 2 to 8 times, joined by 1 to 4 spiral stairs between each pair of floors. The first stair
  goes where the floor's maze is farthest from the stairs you arrived by, so every floor gets crossed.
- **Shapes:** cut any board to a circle, ring, heart, star, diamond or cross, a word in the built-in 5 by 7 font, or a
  custom mask. A mask can be typed as rows or made from any picture, using its dark, light or opaque areas. When a shape
  falls apart into pieces, the pieces are joined by the shortest bridges or only the largest is kept.
- **Carving:** six algorithms (Recursive Backtracker, Prim, Kruskal, Wilson, Hunt and Kill, and Growing Tree with a
  branchiness setting), plus braid (dead-end removal), extra loops, up to 12 open rooms, holes that never split the
  board, and weave crossings on Square boards.
- **Start and goal:** farthest apart, centre out, outside in, or fixed cells, with an optional entrance and exit cut in
  the outer wall for printed mazes.

### Players and movement

- **Step:** one cell per move on every grid, including through tunnels and up and down stairs.
- **Roll:** every player slides in a straight line until a wall, a locked door, a shut gate, a one-way side, the border
  or another player stops it (Square and Hex, one floor). Players picking things up share them.
- **Up to 4 players,** racing to one goal or each heading to its own. Race starts are picked so every player's par is
  exactly the same. With gimmicks, the other players' starts are chosen after the gimmicks are placed, using each cell's
  real par.

### Gimmicks

- Up to 6 **keys and doors**, 4 **switches** with up to 3 **gates** each (decoys included), 8 **gems**, **traps**, 24
  **one-way sides** and 4 **portal pairs**.
- Placed one type at a time and proven after each, so a type that can't fit is dropped with a note and never drags the
  others down.
- By default every door and every switch's first gate is truly in the way. **Shortcut doors** allows ones a player can
  walk around.
- **No soft-locks** only accepts mazes where no player can reach a position it can't finish from.

### Solving and rating

- An exact solver over every reachable position (where the players are, who is home, the keys held, the gems taken and
  the switches flipped). It gives the **proven par**, the number of best solutions with a completeness flag, whether the
  best solution is **unique**, a best solution, and whether anyone **can get stuck**.
- A state budget (500,000 positions by default, up to 5,000,000). A maze that runs past it is reported as not verified,
  never guessed.
- A **1 to 5 star rating** from the par, the real decisions on the way (forks whose wrong way runs 3 or more cells deep)
  and the gimmicks, calibrated on a sweep of 576 Step and 288 Roll boards so each star covers about a fifth of everyday
  mazes.

### Generation

- `MazeGenerator.Generate`, `GenerateVerified` (keeps trying seeds until a maze meets the target stars, coverage, no
  soft-locks and a fair race) and `GenerateBatch`, each with a background-thread `Async` version that can be cancelled.
- Deterministic: the same settings and seed always give the same maze, and every maze stores the seed that made it.
- Every adjustment is written to the maze's notes. Nothing is quietly downgraded.
- 19 presets, and **Auto**, which fixes settings that fight each other and says what it changed.

### Playing

- `MazeRules`: the play rules your game uses, the same ones the solver counted with. It covers stepping, rolling, gates,
  hints from any position (`Hint`), the win check and a data validator.

### Editor

- The **Maze Generator** window: every setting with tooltips, presets, Auto, a seed you can keep, batches of up to 20
  generated on a background thread with progress and Cancel, and Save as a maze or a pack.
- The **analysis pane**, in the window and in both inspectors: the verdict, a picture of the maze with a legend and a
  tab per floor, hover to see what is in a cell, a slider that steps through the solution, the move list with Copy
  solution, the facts, and the generation report.
- **Export** as PNG or SVG: a printable sheet, an answer key, or the full colour view. A pack exports every maze with
  its answer key in one go.
- **Inspectors** with Verify (solve again and restamp the verdict) and Re-roll (a new maze from the same settings),
  including re-rolling every maze in a pack that missed its request.

### Demo

- One scene and one component, `MazeDemo`, which builds everything in code with no prefabs, models, textures or audio
  files.
- A welcome screen, then five modes: Classic, Dungeon, Roll, Tower and Race. Each has Endless mazes built to your choice
  of grid and difficulty, and a level pack. The demo ships with 50 levels.
- Undo, restart, hints, an auto-solver, moves against par with a rating, turn-based races, stairs, and a camera you can
  turn, tilt and zoom that follows the player and the floors.
- Sounds and effects made in code, the same in every render pipeline.
- Works in URP, HDRP and the Built-in pipeline. On HDRP a small volume gives it the same look.

### Documentation

- Offline HTML documentation (Home, Quick Start, Generating, API Reference, Demos, Troubleshooting and About, plus a
  single-page version), opened from **Window > Living Failure > Simple Maze > Documentation**.
