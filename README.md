<p align="center">
  <a href="https://iantutunaru.itch.io/frogxel-2d"><img src="docs/banner.png" width="100%" alt="The Frogxel logo beside a stone road. Four rats of different colours set off up the road, with a bat, a ghost and a fly around them. Play the game in your browser."></a>
</p>

# Frogxel 2D: lane-crossing arcade game for up to four players

Hop a rat across a road of dungeon monsters and a river of logs and piranhas, into one of five gates. A round
lasts 120 seconds. Up to four players share one screen: the keyboard is one player, and each gamepad adds one
more.

**[Play it in your browser](https://iantutunaru.itch.io/frogxel-2d)** (on a computer with a keyboard; each extra
player needs a gamepad)

<p align="center">
  <a href="#what-is-in-it">What is in it</a> ·
  <a href="#what-i-wrote">What I wrote</a> ·
  <a href="#what-is-not-done">What is not done</a> ·
  <a href="#where-things-are">Where things are</a> ·
  <a href="#credits">Credits</a>
</p>

<p align="center">
  up to <b>4</b> players · <b>2</b> versions, 2024 and 2025 · team of <b>4</b> on the second · <b>871</b> of its 1,975 lines of C# mine
</p>

<p align="center">
  <a href="https://iantutunaru.itch.io/frogxel-2d"><img src="docs/gameplay.gif" width="216" alt="Six seconds of play. A rat hops up the road between the monsters, and the score goes from 0 to 80. The picture links to the game."></a>
  <img src="docs/shot-1-title.png" width="216" alt="The title screen. The Frogxel logo, with a rat on top of it, above the line PRESS SPACE OR START TO PLAY.">
  <img src="docs/shot-2-four-players.png" width="216" alt="The start of a round with four players. Four rats stand at the bottom of the road. Above them are five lanes of monsters, five lanes of logs and piranhas on the water, and five purple gates. Each of the four scores is 0.">
  <img src="docs/shot-6-two-gates.png" width="216" alt="A round for one player. The score is 1310 and two of the five gates are taken.">
</p>

I am Ianis Tutunaru. I started Frogxel in 2023 and published it in April 2024, and that game is the one the play
link opens. I built it on the code of [Zigurous's Frogger tutorial](https://github.com/zigurous/unity-frogger-tutorial):
122 of its 417 lines of code are still the tutorial's. I added the rest, and
[What I wrote](#what-i-wrote) lists it. In December 2025 three friends joined me for a Christmas sprint: Ivan
Tutunaru, Gleb Nazarov and Lut Lat Aung. We reworked the game in Unity 6.3 with a 3D cat and rat on the 2D
lanes. That version is the code on `main`, and it is not finished. The sprites come from Pixel Dungeon and the
tutorial, and the logo was made with ChatGPT. No AI tool wrote any of the 2024 game's code, nor my part of the
2025 rework. I do not know whether the others used one. In December 2026 an AI coding agent took the player's Mixamo files, which also held the cat and rat
models, and two winter sprite packs out of the repo's history. It also drafted this page, and I checked it.

Frogxel, a couch party brawler for the browser from 2026, is a different game. It is at
[iantutunaru.itch.io/frogxel](https://iantutunaru.itch.io/frogxel).

## What is in it

In the 2024 game:

- Press Space to join on the keyboard, or Start on a gamepad. Up to four players can join, also in the middle
  of a round.
- You hop one tile for each press: W, A, S, D or the arrow keys, or the d-pad.
- The road has five lanes of monsters: ghosts, wraiths, bats, flies and pairs of skeletons. Touch one and you
  start again from the bottom.
- The river has five lanes of logs and piranhas. Both carry you. Land in the water and you start again.
- A new row is worth 10 points and a gate 500. Whoever takes the last of the five gates gets 1,000 more.
- When all five gates are taken, the round ends and the screen names the player with the highest score.
- When the 120 seconds run out first, the round ends with GAME OVER.
- Two rats cannot stand on one tile, so players can block each other.
- Every round deals the lanes again: which monster crosses which lane of the road, which log or shoal of
  piranhas floats on which lane of the river, and how many monsters a lane has, from two to four.

## What I wrote

**The 2024 game** is six scripts with 1,099 lines, all in one commit of 14 April 2024. Without comments, blank
lines and lone braces they hold 417 lines of code. I compared them with the tutorial's five scripts as they
stood in November 2023, and 122 lines are the same. The hop and its glide come from the tutorial. So do the
checks for a wall, a platform or a monster on the next tile, the death and the respawn, the gates, the timer
and the wrap-round movement. This is what I added:

- Up to four players join through Unity's Input System and its `PlayerInputManager`. The tutorial has one frog
  and reads the keys itself. `PlayerManager` hands each new player to `GameManager`, which keeps the list and a
  score on screen for each. Each player gets a rat of a different colour.
- `PlayerController` hops once for each press. The Input System keeps reporting a key while a player holds it,
  so the script waits for the key to come up before the next hop.
- The move checks a fourth layer, the players' own, and stops if a rat is on the tile.
- `LaneController` deals the lanes, and it is mine apart from 5 of its 95 lines of code. For each lane it draws
  one of five prefabs without putting it back, picks how many to place, and spaces them over the width of the
  camera's view. It clears them when the round ends.
- `GameManager` finds the highest score after the last gate and shows "PLAYER 1 WON!" with the score. Space or
  Start begins a new round.

**The December 2025 rework** has 40 scripts with 1,975 lines. `git blame` gives me 871 of them, Ivan Tutunaru
926, Lut Lat Aung 163 and Gleb Nazarov 15. My part:

- I moved the project to Unity 6.3.
- I split the 383-line `GameManager` into managers for the game, the score, the time, the pause state, the UI
  and the players. `TimeManager` and `PauseManager` are mine whole. Of the 153 lines of the new `GameManager`,
  151 are mine.
- I took `PlayerAnimator` and `PlayerStats` out of `PlayerController`. 267 of that script's 303 lines are mine.
- I brought in the 3D cat and rat, built their Animator Controller, added the Universal Render Pipeline and
  changed the controller's rotations so that a 3D model turns the right way on the 2D lanes.

Ivan Tutunaru wrote the lanes, which are now built from `ScriptableObject` configuration, the level manager and
the pause menu. Gleb Nazarov made the title screen, the credits scene and Quit. Lut Lat Aung wrote the pickups
and the powerups.

## What is not done

The 2024 game:

- **No sound.** The game has no music and no sound effects.
- **The level does not fill a wide screen.** The build in this repo is 960 x 600, so it leaves black margins on both
  sides, and you can see the logs and the monsters wrap round in them. The copy on itch.io is sized to the level, so
  it shows plain black beside it in full screen. The rework closed the sides with brick walls.
- **One player on the keyboard.** A second player needs a gamepad. Only the d-pad moves a rat. The sticks do
  nothing.
- **No pause and no menu.**
- **No winner when the time runs out.** GAME OVER names nobody, also with four players.
- **No touch controls.** It does not play on a phone.
- **No automated tests.**

The December 2025 rework, the code on `main`:

- **It stopped after two weeks.** The last commits, of 22 December 2025, add a basic level manager, a basic
  game level and a basic pause menu.
- **It is not published.** A web build runs, and the players hop, pause and restart. The browser shows an error
  box when the game locks the mouse pointer.
- **The credits scene lists invented names.** They are placeholders.
- **The pickups are in no level.** There is code for a health, a score and an invincibility pickup. They are
  placed only in a test scene that is not in the build, and the spawner was never merged.
- **The lanes are no longer shuffled.** They come from a fixed configuration.
- **The winter look was only started.** One of the 33 winter sprites is used.
- **No sound here either.**
- **A clone does not open complete.** The player's four Mixamo files, which also hold the cat and rat models,
  and the winter sprites are not in the repo, see Run it locally. So the player has no model. I have not opened
  the project from a fresh clone without them.

## Where things are

| Path | What it holds |
| --- | --- |
| `Assets/Scripts/` | the rework's 40 scripts, in the folders `Player`, `Managers`, `Lanes`, `Levels`, `Menus`, `Items`, `CapturePoint` and `Animation` |
| `Assets/Config/` | the lanes' configuration assets |
| `Assets/Scenes/` | `TitleScreen`, `MainScene` (the level) and `Credits`; `MainScene-Clone-PickupTest` is a test scene |
| `Assets/Prefabs/` | the player, the lanes, the monsters, the logs and piranhas, the gates, the pickups, the managers and the UI |
| `Assets/Input/` | the Input System actions |
| `Assets/Imports/` | the Pixel Dungeon and tutorial sprites, the logo, the font, the player's textures and the Santa hat |
| `WebGL Builds/` | the web build of the 2024 game, the one on itch.io |
| the tag [`2024`](https://github.com/iantutunaru/frogxel/tree/2024) | the 2024 game's code: six scripts in `Assets/Scripts` |
| `docs/` | the pictures on this page |

<details>
<summary><b>Run it locally</b></summary>

<br>

**The rework** needs Unity 6000.3.0f1 (Unity 6.3). The packages install themselves from
`Packages/manifest.json`.

1. Clone the repo and add its folder in Unity Hub.
2. Open `Assets/Scenes/TitleScreen.unity`.
3. Press Play.

Two sets of files are not in this repo, because their licences do not allow it.

The player's model and animations are four FBX files made with Adobe's [Mixamo](https://www.mixamo.com): Death,
Idle, Jump and Leap, in `Assets/Imports/Animations/Player`. Each holds the cat and rat model with one animation.
The player prefab takes its model from `Idle.fbx`, and its Animator Controller takes clips from three of them.

The winter sprites are 33 files in `Assets/Imports/New Sprites`. They come from
[Ed's Pixel Winter Pack](https://the-great-and-almighty-ed.itch.io/winter-rpg-pack) (the free version) and from
[Gherwit's winter tiles](https://gherwit.itch.io/winter-tiles). The level uses one of them.

**The 2024 game** needs Unity 2022.3.14f1. Check out the tag `2024` and open `Assets/Scenes/SampleScene.unity`.
To play its web build without Unity, serve the folder `WebGL Builds` with a web server that sends the `.br`
files with the header `Content-Encoding: br`.

</details>

## Credits

The people:

- **Ianis Tutunaru:** the 2024 game. In the rework: the player, the managers and the move to Unity 6.3.
- **Ivan Tutunaru:** in the rework, the lanes, the levels and the pause menu.
- **Gleb Nazarov:** in the rework, the title screen, the credits scene and Quit.
- **Lut Lat Aung:** in the rework, the pickups and the powerups.
- **Rain (Enola Harribey):** the cat and rat models and the Santa hat. The models are not in this repo.

Everything else:

- **Engine:** Unity 2022.3.14f1 for the 2024 game. Unity 6000.3.0f1 with the Universal Render Pipeline for the
  rework. Both use the Input System.
- **Tutorial:** the [Frogger tutorial](https://www.youtube.com/watch?v=GxlxZ5q__Tc)
  by Zigurous, with its [repo](https://github.com/zigurous/unity-frogger-tutorial). The 2024 game is built on
  its code, and the log and road sprites are the tutorial's.
- **Inspired by** Frogger (Konami, 1981).
- **Rats, monsters, piranhas, tiles and water:** from [Pixel Dungeon](https://github.com/watabou/pixel-dungeon)
  by watabou, under the [GPL-3.0](https://github.com/watabou/pixel-dungeon/blob/master/LICENSE.txt).
- **Logo:** made with ChatGPT in 2024.
- **Font:** Bit5x3 by Matt LaGrandeur, under the SIL Open Font License, as his
  [page](https://mattlag.com/bitfonts/) says.
- **The player's rig and animations:** from Adobe's [Mixamo](https://www.mixamo.com). The files, which also hold
  the models, are not in this repo.
- **Winter sprites in the rework:** [Ed's Pixel Winter Pack](https://the-great-and-almighty-ed.itch.io/winter-rpg-pack)
  by The Ed, the free version, for non-commercial use, and [winter tiles](https://gherwit.itch.io/winter-tiles)
  by Gherwit. The files are not in this repo.
