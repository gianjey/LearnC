# LearnC

**English** | [Italiano](README.it.md)

<img src="docs/img/book-cover.jpg" width="180" align="right" alt="Cover of the ebook Learn C Games Programming for Beginners by David Bolton">

Source code and resources of the ebook [Learn C Games Programming for Beginners](https://www.amazon.co.uk/Learn-C-Games-Programming-Beginners-ebook/dp/B07MZG5H29/ref=sr_1_3?s=digital-text&ie=UTF8&qid=1548195742&sr=1-3&keywords=learn+c+programming) by David H. Bolton, which teaches C by building an Asteroids-style game with SDL2, step by step.

The code is by David H. Bolton, under the MIT license (file `LICENSE`); this repository is a copy of [David-H-Bolton/LearnC](https://github.com/David-H-Bolton/LearnC). The cover is a small reproduction, shown only to identify the ebook; it belongs to its author.

![The game grows one chapter at a time (labels in Italian)](docs/img/capitoli.png)

## The game running

Screenshots taken on 30 December 2026 from the windows of the programs built from the archives (see [Verification](#verification)).

<table>
<tr>
<td align="center"><img src="docs/img/ch48-high-scores.jpg" width="400" alt="High score table in red on a starfield, with the line Press space to start"><br>Chapter 48: the high score table shown at the start</td>
<td align="center"><img src="docs/img/ch48-gameplay.jpg" width="400" alt="The player ship in the middle of small asteroids, with an alien ship at the top right"><br>Chapter 48: the ship among the asteroids and an alien ship</td>
</tr>
<tr>
<td align="center"><img src="docs/img/ch48-explosion.jpg" width="400" alt="The player ship, asteroids and an explosion"><br>Chapter 48: an explosion</td>
<td align="center"><img src="docs/img/ch48-debug-view.jpg" width="400" alt="Ship, alien ship and asteroids framed by red boxes with coordinates and speeds"><br>Chapter 48: debug view (Tab key)</td>
</tr>
<tr>
<td align="center"><img src="docs/img/ch36-asteroids.jpg" width="400" alt="The player ship among asteroids of several sizes, with the three lives and the score at the bottom left"><br>Chapter 36: asteroids, lives and score</td>
<td align="center"><img src="docs/img/ch27-random-rectangles.png" width="400" alt="Window filled with coloured rectangles"><br>Chapter 27: random rectangles</td>
</tr>
</table>

## What it contains

All the material is in zip archives.

| Archive | Content |
| --- | --- |
| `Examples.zip` | 26 small C programs from the first part of the book: variables, loops, pointers, functions |
| `asteroids_ch27.zip` … `asteroids_ch48.zip` | The game as it is at the end of each chapter (14 archives) |
| `genmask_ch38.zip` | Program that generates the masks used for collisions |
| `graphics.zip` | Images: asteroids in four sizes, player ship, alien ship, bullet, explosions |
| `sounds.zip` | Sounds: cannon, two explosions, thrust |

Each game archive is a Visual Studio project (`asteroids.sln`) with the C sources, the images and, in the `Debug` folder, the executable already compiled with the SDL2 DLLs.

## The game chapter by chapter

| Archive | What it adds | Lines of the main source |
| --- | --- | --- |
| `asteroids_ch27` | SDL window, game loop, random rectangles | 132 |
| `asteroids_ch28` | Loading images, text on screen, events | 228 |
| `asteroids_ch29` | Player ship: rotation and thrust | 355 |
| `asteroids_ch30` | Moving asteroids | 512 |
| `asteroids_ch31` | Bullets | 638 |
| `asteroids_ch34` | Same game with the code tidied up | 619 |
| `asteroids_ch35` | Pause, jump, score and lives | 694 |
| `asteroids_ch36` | Explosions; asteroids that are hit are destroyed | 839 |
| `asteroids_ch37` | Sounds | 892 |
| `asteroids_ch42` | Collisions: screen divided into cells and mask comparison | 1251 |
| `asteroids_ch44` | Check for free space, debug view of the cells | 1306 |
| `asteroids_ch45` | Temporary messages on screen | 1376 |
| `asteroids_ch46` | Levels | 1499 |
| `asteroids_ch48` | Complete game: alien ships, shield, high score table | 2185 |

In the archives up to chapter 46 the main source is numbered, from `asteroids1.c` (chapter 27) to `asteroids13.c` (chapter 46); in chapter 48 it is `asteroids.c`. The archives of chapters 27 to 31 also contain a second file called `asteroids.c`, which the project does not compile.

From chapter 29 the archives also contain `lib.c` (error log and random numbers) and `levels.c` (definition of the levels).

## Controls of the complete game

| Key | Action |
| --- | --- |
| Q, W | Rotate counterclockwise, clockwise |
| Left Ctrl | Thrust |
| Space | Fire |
| S | Shield |
| J | Jump |
| B | Bomb |
| Pause | Pause |
| Esc | Quit |
| A | Adds an asteroid |
| Tab | Debug view |

## Building

You need Visual Studio with the C++ tools and the development libraries of SDL2, SDL2_image and SDL2_mixer.

1. Extract the archive of the chapter.
2. Open `asteroids/asteroids.sln`.
3. In the project properties set the folders of the SDL2 headers and libraries installed on your computer: the projects point to `d:\sdl2\include` and `d:\sdl2\lib`.
4. Build and run.

The projects target the v141 toolset (Visual Studio 2017): a newer version of Visual Studio offers to upgrade them.

The game sources are saved in UTF-16: some editors and command line tools show them wrongly if they do not recognize the encoding.

## Verification

On 29 December 2026 the archives were extracted into a temporary folder and their Visual Studio solutions were built with MSBuild from Visual Studio 2026 (Debug, x86). Some settings were overridden on the command line, because the computer used has neither the v141 toolset, nor the Windows SDK versions the projects ask for, nor a `d:\sdl2` folder: the v143 toolset (MSVC 14.44) and the installed Windows SDK were used instead, with the headers and the x86 libraries of the official development packages of SDL2 2.28.5 and SDL2_mixer 2.6.3. SDL2_image is not installed on that computer, so its header and x86 library were taken from the `External` folder of the gameprogcpp_code repository (SDL2_image 2.0.0). The archives themselves were not changed.

- The game compiles and links without errors in 13 of its 14 archives (chapters 27, 28, 30, 31, 34 to 37, 42, 44, 45, 46 and 48), and so does `genmask_ch38`.
- `asteroids_ch29` does not build: its project lists only `hr_time.c`, so the link step finds no `main`. Its four sources compile by hand, but they do not link together, because `asteroids3.c` and `lib.c` both define `errorCount`, `Random`, `LogError` and `LogError2`.
- The project in `Examples.zip` compiles only `decnot.c`. The 26 example sources were also compiled one by one with the same compiler: 24 compile; `HelloWorld.c` does not (the `\n` is written outside the string) and neither does `scope.c` (it uses variables outside their scope).

On 30 December 2026 four of the programs built the day before were started (chapters 27, 30, 36 and 48), each from its extracted project folder, and the screenshots above were taken from their windows.

- Chapters 27, 30 and 36 start with the DLLs found in the `Debug` folder of their archive. Chapter 27 fills the window with random rectangles; chapters 30 and 36 show the ship on the starfield, and the A key adds asteroids.
- The program of chapter 48 built on 29 December does not start with the DLLs of its archive (error 0xC0000139, entry point not found), because it was linked against the newer SDL2 2.28.5 and SDL2_mixer 2.6.3; it starts once `SDL2.dll` and `SDL2_mixer.dll` are replaced by the x86 DLLs of those versions. It shows the high score table, the space bar starts the game, asteroids and alien ships move, explosions are drawn and Tab switches the debug view on.

The sound was not checked (SDL was run with its dummy audio driver). The other built programs and the already compiled executables in the archives were not run. The chapter table comes from comparing the functions present in the sources of each archive; the controls come from the key definitions in `asteroids.c` of chapter 48.
