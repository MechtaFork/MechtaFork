<div align="center">

<img src="avatar-mechtafork.png" width="140" alt="">

# MechtaFork

**Games, apps, AI games, mods and 3D-print models. Made by two: a person invents and tests, an AI writes the code and the tests.**

[Website](https://mechtafork.netlify.app/en/) · [Play in the browser](https://mechtafork.github.io/) · [YouTube](https://www.youtube.com/@MechtaFork) · [itch.io](https://mechtafork.itch.io/) · [Patreon](https://www.patreon.com/cw/MechtaFork)

<sub>Интерфейсы программ на русском и английском, README у каждого проекта на двух языках. Сайт со всеми проектами - <a href="https://mechtafork.netlify.app/ru/">mechtafork.netlify.app</a>.</sub>

[![Built with Claude Code](https://img.shields.io/badge/Built_with-Claude_Code-D97757?logo=claude&logoColor=white)](https://claude.com/claude-code)

Code, tests and docs are written by Claude (Anthropic) in Claude Code. Ideas, testing and decisions - Alexey.

</div>

## Open projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MechtaFork/AiWorkbench"><img src="cards/aiworkbench.webp" alt="AlexGPT"></a>
<br><b><a href="https://github.com/MechtaFork/AiWorkbench">AlexGPT</a></b> · Python, PyTorch, Qt
<br>A local AI workbench: chat through LM Studio, plus models trained from scratch (translator, named entities, sentiment, spam) and a canvas that reads what you draw.
</td>
<td width="50%" valign="top">
<a href="https://github.com/MechtaFork/Cursors"><img src="cards/cursors.webp" alt="MechtaFork Cursors"></a>
<br><b><a href="https://github.com/MechtaFork/Cursors">MechtaFork Cursors</a></b> · Python, skia-python
<br>24 cursor schemes in the Windows 11 style, drawn in code: 17 roles up to 256 px, animation, an installer with a choice of scheme, Linux, macOS and CSS versions.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://mechtafork.github.io/"><img src="cards/hub.png" alt="Hub"></a>
<br><b><a href="https://github.com/MechtaFork/MechtaFork.github.io">Hub</a></b> · HTML, Electron
<br>Our web games, programs and system demos in one place, each in its own tab, offline. <a href="https://mechtafork.github.io/">Open it</a> or install the Windows app.
</td>
<td width="50%" valign="top">
<a href="https://github.com/MechtaFork/LiquidGlass"><img src="cards/liquidglass.webp" alt="Liquid Glass"></a>
<br><b><a href="https://github.com/MechtaFork/LiquidGlass">Liquid Glass</a></b> · HTML, SVG filters, WebGL2
<br>The iOS 26 glass rebuilt on the web twice, with refraction, dispersion and live controls. <a href="https://mechtafork.github.io/LiquidGlass/">Open the demo</a>.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/MechtaFork/RailRunner"><img src="cards/railrunner.webp" alt="RailRunner"></a>
<br><b><a href="https://github.com/MechtaFork/RailRunner">RailRunner</a></b> · JavaScript, three.js, Electron
<br>An endless 3D runner on three railway tracks: hurdles, bars, oncoming trains, coins and power-ups. <a href="https://mechtafork.github.io/RailRunner/">Play online</a>.
</td>
<td width="50%" valign="top">
<a href="https://github.com/MechtaFork/SyncGlass"><img src="cards/syncglass.webp" alt="SyncGlass"></a>
<br><b><a href="https://github.com/MechtaFork/SyncGlass">SyncGlass</a></b> · Electron, C#
<br>Folder sync between a laptop and a PC on the network: preview first, moves recognised, and Stop undoes the whole run.
</td>
</tr>
</table>

| Tool | What it does | Stack |
| --- | --- | --- |
| [CalculatorPro](https://github.com/MechtaFork/CalculatorPro) | Three Liquid Glass calculators with their own parsers and no `eval`; the WPF one counts in `decimal`, so 0.1 + 0.2 is exactly 0.3 | C#/WPF, Electron |
| [SaltTranslator](https://github.com/MechtaFork/SaltTranslator) | Offline translator on NLLB-3.3B, on the CPU: 202 languages plus the languages of Uganda | Python, CTranslate2, Electron |
| [IntelligenceDrawer](https://github.com/MechtaFork/IntelligenceDrawer) | Draw with the mouse, a CNN reads digits, letters and maths signs, left to right, as numbers or words | PyTorch, tkinter |
| [InstallerModels](https://github.com/MechtaFork/InstallerModels) | Downloads ComfyUI models back from Hugging Face: resumable, size- and sha256-checked, your own models by link | Python, Qt |
| [SortDownloads](https://github.com/MechtaFork/SortDownloads) | Sorts the Downloads folder by category and type: plan first, undo always, rules editable from the window | PyQt6 |
| [WheelScript](https://github.com/MechtaFork/WheelScript) | A racing wheel as mouse, keyboard or a virtual Xbox gamepad, for games that do not understand a wheel | Python, Qt |
| [Checklist](https://github.com/MechtaFork/Checklist) | A checklist with a note on every item; each list is a plain JSON file | Python, Qt |
| [TimetableToPdf](https://github.com/MechtaFork/TimetableToPdf) | Turns a landscape A4 school timetable (.docx or .pdf) into a half-sheet PDF ready to print and cut | Python, Qt |
| [TokenCalc](https://github.com/MechtaFork/TokenCalc) | How many tokens a text, picture or file takes in different AI models | HTML |
| [WritingSpeed](https://github.com/MechtaFork/WritingSpeed) | A typing speed test: time, words, texts, zen; six languages and code; WPM, accuracy, mistakes by key. [Try it online](https://mechtafork.github.io/WritingSpeed/) | HTML, Electron |
| [Calibrate3dPrinter](https://github.com/MechtaFork/Calibrate3dPrinter) | Ready calibration G-code for any FDM printer, no slicer: ten tests, set up from a G-code you already printed. [Open in the browser](https://mechtafork.github.io/Calibrate3dPrinter/) | JavaScript, Electron, Python, Qt |
| [Slicer](https://github.com/MechtaFork/Slicer) | Slicer CC, a simple slicer for the Elegoo Centauri Carbon: three choices for beginners, every setting in Advanced | Electron |
| [AiFor3DPrinter](https://github.com/MechtaFork/AiFor3DPrinter) | A neural network watches the printer camera and sends a Telegram alert with a heat map on spaghetti, a detached part or a nozzle blob | Python, ONNX |
| [GcodeGallery](https://github.com/MechtaFork/GcodeGallery) | A gallery of 3D-print files with a 3D preview | Python, Qt |
| [MediaPlayer](https://github.com/MechtaFork/MediaPlayer) | A music and video player in one page with its own album, a 10-band equalizer and a visualizer. [Try it online](https://mechtafork.github.io/MediaPlayer/) | HTML, Web Audio, Electron |
| [FilesManager](https://github.com/MechtaFork/FilesManager) | A file explorer in one page: folder tree, tabs, two panels, search, preview. [Try it online](https://mechtafork.github.io/FilesManager/) | HTML, Electron |
| [ProjectScore](https://github.com/MechtaFork/ProjectScore) | A scorecard for these projects: tests, code and polish | C#, HTML |

## Games and web demos

Everything here runs in the browser, offline once loaded, with tests in headless Chromium.

| Project | What it is | Play |
| --- | --- | --- |
| [Compiler](https://github.com/MechtaFork/Compiler) | C, C++, Python, JavaScript, TypeScript, Lua, Ruby and SQL in the browser: Clang compiles C/C++ to WebAssembly | [open](https://mechtafork.github.io/Compiler/) |
| [AlexMine](https://github.com/MechtaFork/AlexMine) | A voxel sandbox: endless world, caves, water, day and night | [open](https://mechtafork.github.io/AlexMine/) |
| [BlockCity](https://github.com/MechtaFork/BlockCity) | A small place-based block platform: worlds, avatars, an editor | [open](https://mechtafork.github.io/BlockCity/) |
| [OperationPerimeter](https://github.com/MechtaFork/OperationPerimeter) | A tactical shooter against bots on a defuse map | [open](https://mechtafork.github.io/OperationPerimeter/) |
| [HopRally](https://github.com/MechtaFork/HopRally) · [Sandbox2D](https://github.com/MechtaFork/Sandbox2D) | A cartoon race of three frogs across roads and rivers; a 2D sandbox where light decides everything | - |
| [WindowsDemo](https://github.com/MechtaFork/WindowsDemo) · [MacOSDemo](https://github.com/MechtaFork/MacOSDemo) · [iOSDemo](https://github.com/MechtaFork/iOSDemo) · [AndroidDemo](https://github.com/MechtaFork/AndroidDemo) | Fan-made desktop and phone shells with working apps and the games inside | [Win](https://mechtafork.github.io/WindowsDemo/) · [Mac](https://mechtafork.github.io/MacOSDemo/) · [iOS](https://mechtafork.github.io/iOSDemo/) · [Android](https://mechtafork.github.io/AndroidDemo/) |
| [DinoRun](https://github.com/MechtaFork/DinoRun) · [JumpJump](https://github.com/MechtaFork/JumpJump) · [HotJungle](https://github.com/MechtaFork/HotJungle) · [SpaceGun](https://github.com/MechtaFork/SpaceGun) · [FallingBlocks](https://github.com/MechtaFork/FallingBlocks) · [SudokuGame](https://github.com/MechtaFork/SudokuGame) · [FlappyWings](https://github.com/MechtaFork/FlappyWings) | Small arcade and puzzle games, one HTML file each | [Dino](https://mechtafork.github.io/DinoRun/) · [Jump](https://mechtafork.github.io/JumpJump/) · [Jungle](https://mechtafork.github.io/HotJungle/) · [Space](https://mechtafork.github.io/SpaceGun/) · [Blocks](https://mechtafork.github.io/FallingBlocks/) · [Sudoku](https://mechtafork.github.io/SudokuGame/) · [Wings](https://mechtafork.github.io/FlappyWings/) |

## Paid games and apps

The code of these is closed: full versions will be paid, free demos are coming. Each one has a page on the website.

<a href="https://mechtafork.netlify.app/en/p/mudtrail/"><img src="cards/mudtrail.webp" width="49%" alt="MudTrail"></a>

- **Big games:** [MudTrail](https://mechtafork.netlify.app/en/p/mudtrail/) (off-road on Unity, [showcase](https://github.com/MechtaFork/MudTrail)), [RustFoundry](https://mechtafork.netlify.app/en/p/rustfoundry/) ([showcase](https://github.com/MechtaFork/RustFoundry)), [OrbitForge](https://mechtafork.netlify.app/en/p/orbitforge/) ([showcase](https://github.com/MechtaFork/OrbitForge)), [Crownport](https://mechtafork.netlify.app/en/p/crownport/) ([showcase](https://github.com/MechtaFork/Crownport)), [Horizon Drift](https://mechtafork.netlify.app/en/p/horizondrift/).
- **Apps:** [Paint Pro](https://mechtafork.netlify.app/en/p/paintpro/), [MechLab](https://mechtafork.netlify.app/en/p/mechlab/), [Selection](https://mechtafork.netlify.app/en/p/selection/).
- **Games that learn** - Windows games against an AI that taught itself: [SnakeAi](https://mechtafork.netlify.app/en/p/snakeai/), [ChessCheckersAi](https://mechtafork.netlify.app/en/p/chesscheckersai/), [AiBoy](https://mechtafork.netlify.app/en/p/aiboy/), [AiCar](https://mechtafork.netlify.app/en/p/aicar/), [DurakAi](https://mechtafork.netlify.app/en/p/durakai/), [RockPaperAi](https://mechtafork.netlify.app/en/p/rockpaperai/), [BlockDropAi](https://mechtafork.netlify.app/en/p/blockdropai/), [SaperAi](https://mechtafork.netlify.app/en/p/saperai/), [SeaWarAi](https://mechtafork.netlify.app/en/p/seawarai/), [2048Ai](https://mechtafork.netlify.app/en/p/2048ai/), [TicTacToeAi](https://mechtafork.netlify.app/en/p/tictactoeai/), [LabirinthAi](https://mechtafork.netlify.app/en/p/labirinthai/), [MiniRTSAi](https://mechtafork.netlify.app/en/p/minirtsai/), [PingPongAirHockeyAi](https://mechtafork.netlify.app/en/p/pingpongairhockeyai/), [RubiksCubeAi](https://mechtafork.netlify.app/en/p/rubikscubeai/), [TanksAi](https://mechtafork.netlify.app/en/p/tanksai/), [TennisAi](https://mechtafork.netlify.app/en/p/tennisai/), [NeonChaseAi](https://mechtafork.netlify.app/en/p/neonchaseai/) and the [AiGameRoom](https://mechtafork.netlify.app/en/p/aigameroom/) that holds them.

## Mods

- [ETS2Mods](https://github.com/MechtaFork/ETS2Mods) and [AmericanTruckSimulatorMods](https://github.com/MechtaFork/AmericanTruckSimulatorMods): single-player mods for Euro Truck Simulator 2 and American Truck Simulator, built from the games' own files.
- [MudRunnerMods](https://github.com/MechtaFork/MudRunnerMods): OpenTrail, gameplay mods for Spintires: MudRunner and the tools that build and check them.
- [TeardownMods](https://github.com/MechtaFork/TeardownMods): 17 mods for Teardown 2.x - catapult, earthquake, tsunami, tornado, camera drone and more.
- [MyCS2Map](https://github.com/MechtaFork/MyCS2Map): a Counter-Strike 2 map in white Backrooms-style corridors.
- [GarrysModMods](https://github.com/MechtaFork/GarrysModMods): Garry's Mod addons, planned.

## Other and planned

- [VideosAndMusicInCode](https://github.com/MechtaFork/VideosAndMusicInCode): videos and music made entirely in code - showreels, a crab story, pieces with notes on screen.
- [My3dModels](https://github.com/MechtaFork/My3dModels): 3D-printable models made in Blender, with sources and print settings.
- [Kits](https://github.com/MechtaFork/Kits): shared toolkits the projects are built on - ModelKit (Blender models built by scripts), TestKit, ReleaseKit, QtKit, SoundKit and more.
- [RocketYard](https://github.com/MechtaFork/RocketYard): a browser 3D rocket building and spaceflight game, the partner of OrbitForge. Planned.
- Started or planned: [PcInfo](https://github.com/MechtaFork/PcInfo) (PC hardware, temperatures and ports), [FormatBox](https://github.com/MechtaFork/FormatBox) (a converter for video, audio, images, documents and 3D), [VoxelBreak](https://github.com/MechtaFork/VoxelBreak) (a voxel world in the browser where everything breaks), [ProjectConstellation](https://github.com/MechtaFork/ProjectConstellation) (all projects as a 3D star map in VS Code), [GoingBoy](https://github.com/MechtaFork/GoingBoy) (human movement with joints and muscles), [InternetBrowser](https://github.com/MechtaFork/InternetBrowser) (a browser on Electron).

## How these are made

- **Tests state laws, not examples.** Most suites generate thousands of random inputs (hypothesis, fast-check, FsCheck) and check invariants after every step: a parsed expression prints back to the same tree, undoing everything returns the starting state, a download never leaves a wrong file under the real name. That is where most of the bugs in these repositories were found.
- **Screenshots are drawn by programs, never taken from the screen.** Each project has a script that opens the real app, clicks through it and renders the window itself.
- **Every release is a real build you can run**, a portable one and an installer, with notes that say what was wrong and why, not just what changed.
