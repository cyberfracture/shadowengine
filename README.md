# SHADOWENGINE

A **C++20 game engine** for desktop, mobile and the web, with built-in workflows for AI coding agents.

**[Tool gallery](#shadow-studio)** · [Quickstart](#quickstart) · [Web hosting](#browser-play-and-multiplayer) · [Performance](#native-performance) · [AI agents](#building-with-ai-agents) · [Skills](#engine-skills) · [Shared code](#one-shared-implementation) · [Developer resources](#developer-resources)

![Shadow Studio with the lighthouse gallery selected in the 3D viewport, the scene hierarchy on the left and object controls on the right.](marketing/screenshots/shadow-studio.png)

**[Shadow Studio](#shadow-studio)** · Edit a level, wire up its gameplay and cut a cinematic in one workspace. Your agent can run the same editor actions from a script.

## Quickstart

The build tools, handbook and agent brief come with the private SHADOWENGINE checkout.

Create a game and test its simulation without a window or GPU. On Linux, check the prerequisites and run these commands from the engine root with an unused `build/first-light` directory.

```sh
export SHADOWENGINE_ROOT="$PWD"
python3 -B tools/new_game.py --name "First Light" --slug first-light \
    --dest build/first-light --analytic-ui
cd build/first-light
cmake --preset headless
cmake --build --preset headless --parallel 4
ctest --preset headless --no-tests=error
```

When `sim` passes, the game has advanced its first tick. **Render your first frame** or connect an existing CMake game.

![Shared C++20 game logic compiles into native desktop and mobile apps or a WebAssembly and WebGL 2 browser build.](marketing/infographics/01-native-builds.png)

## Browser play and multiplayer

[<img src="marketing/infographics/02-web-hosting.png" width="420" alt="Export the browser package, upload its files to a static host and share an HTTPS link.">](marketing/infographics/02-web-hosting.png)
[<img src="marketing/infographics/05-native-server.png" width="420" alt="The native game client sends player input to a CPU-only server and receives confirmed game state.">](marketing/infographics/05-native-server.png)

**Send a playable link** · Extract the tested web build and upload its contents via **FTPS or SFTP**. A standalone game runs in a WebGL 2 browser without an installer, database or server application.

**Host a match without a GPU** · The client predicts movement and draws the world. The dedicated server confirms actions using the same rules you test locally. Online play and cloud saves need their own services.

**Handbook** · Build for WebGL 2 · Test the web package · Connect browser and desktop players

## Native performance

[<img src="marketing/infographics/03-crowd-performance.png" width="420" alt="Crowd steering benchmark comparing brute force with parallel grid search.">](marketing/infographics/03-crowd-performance.png)
[<img src="marketing/infographics/04-input-response.png" width="420" alt="Frame pacing comparison showing how waiting before sampling input shortens the delay to presentation.">](marketing/infographics/04-input-response.png)

**Steer 10,000 characters in 3.56 ms** · Parallel grid search produced the same movement decisions as brute force, which took 961.37 ms. These are medians of seven runs on the same CPU, excluding rendering.

**14.88 ms less input delay** · Waiting before reading input cut the median time from input sampling to frame presentation from 48.79 to 33.91 ms. Both modes displayed 60 fps in a light native Metal test.

**Handbook** · How the benchmarks work · Reproduce the measurements · Profile your own scene

## Building with AI agents

**Give your agent one text file** (`docs/SHADOWENGINE.txt`) and describe what the player should see and do. With project access, the agent can find existing code, test a change and show you a playable draft.

> Add a pause menu that works with a controller. Reuse the existing controls, remember the volume after a restart and show me the result at phone and desktop sizes.

[<img src="marketing/infographics/06-ai-context.png" width="420" alt="The skill selector finds the same pause-menu guides using 8,031 tokens instead of 10,883.">](marketing/infographics/06-ai-context.png)
[<img src="marketing/infographics/07-shared-code.png" width="420" alt="Individual patches compared with one shared engine fix that teams can adopt.">](marketing/infographics/07-shared-code.png)

**26% fewer instruction tokens** · Finding and reading the same three pause-menu guides took 8,031 tokens with the skill selector and 10,883 through the full index. Try the lookup from the engine root.

```sh
python -B tools/skills.py recommend --files src/ui/menu.cpp --intent "styled pause menu"
```

**[Fix it once](#one-shared-implementation)** · Each reusable improvement goes upstream with a regression test and documentation. The next agent can reuse the fix while the game keeps its own rules, art and tuning.

## What the engine provides

| Area | Capabilities |
| --- | --- |
| Runtime | Fixed-step clocks, jobs, input, saves, frame pacing and gameplay graphs |
| Graphics | 2D canvases, parallax scenes, 3D materials, lighting and effects, terrain, oceans and GPU particles |
| Simulation | Character animation, mounted characters, crowds, Jolt 3D and Box2D physics |
| Multiplayer | QUIC, prediction, replication, rewind and WebSocket sessions for native and browser clients |
| Interface and audio | Skinned controls, text, spatial mixing, reverb and music streaming |
| Production | Asset cooking, automated captures, profiling and the Shadow Studio editor |

Rendering paths include Vulkan on desktop and Android, Metal on macOS,
iOS and iPadOS, and WebGL 2 in the browser.
Direct3D 12 is experimental. OpenXR is optional.

Use `EffectRenderer` for 3D scenes and `Canvas2D` or the skinned UI APIs for interfaces. The legacy Raylib-style helpers are deprecated for consumers.

## Shadow Studio

Shadow Studio and Shadow Wiki are native desktop tools built with **Nuski**. Follow the same island scene from terrain painting to the final cut. Select any screenshot to open it at full size.

### Map and voice editors

**Shadow Map Editor** · Paint the shoreline and sculpt terrain in **World**. **Shadow Voice Editor** · Trim a radio call, match its level and compare the edit with the original in **Sound**.

[<img src="marketing/screenshots/shadow-map-editor.png" width="420" alt="Shadow Map Editor in World with a terrain brush over the shoreline and the island viewed from above.">](marketing/screenshots/shadow-map-editor.png)
[<img src="marketing/screenshots/shadow-voice-editor.png" width="420" alt="Shadow Voice Editor in Sound showing the original radio call, trim handles, gain and the edited waveform.">](marketing/screenshots/shadow-voice-editor.png)

### Shadow Wiki and Profiler

**Shadow Wiki** · Press F1 on a Studio control to open its guide. **Profiler** · Drag the divider across two captures to see exactly where a change affected the frame.

[<img src="marketing/screenshots/shadow-wiki.png" width="420" alt="Shadow Wiki showing the Studio tool guide with search, chapter navigation and related reading.">](marketing/screenshots/shadow-wiki.png)
[<img src="marketing/screenshots/profiler.png" width="420" alt="Profiler comparing blue and orange versions of a signal flare with a movable divider.">](marketing/screenshots/profiler.png)

### Materials and effects

**Material Workshop** · Compare tile patterns before assigning a surface. **VFX** · Scrub through a signal flare and isolate its sparks, glow or arcs.

[<img src="marketing/screenshots/material-workshop.png" width="420" alt="Material Workshop previewing sea glass tiles above a palette of six surface textures.">](marketing/screenshots/material-workshop.png)
[<img src="marketing/screenshots/vfx.png" width="420" alt="VFX editor showing a signal flare with sparks and blue arcs above a layered timeline.">](marketing/screenshots/vfx.png)

### Characters and animation

**Character** · Inspect the keeper’s outfit over the skeleton in a running pose. **Animation** · Set a hand target and scrub through the keeper’s wave.

[<img src="marketing/screenshots/character.png" width="420" alt="Character editor with the skeleton overlaid on the keeper and outfit colors in the inspector.">](marketing/screenshots/character.png)
[<img src="marketing/screenshots/animation.png" width="420" alt="Animation editor with a raised hand target and the middle pose selected on the timeline.">](marketing/screenshots/animation.png)

### Gameplay and interface

**Gameplay Graph** · Step through the beacon logic and watch the counter change. **Interface Designer** · Anchor the route display to the corner and check it at different screen sizes.

[<img src="marketing/screenshots/gameplay-graph.png" width="420" alt="Gameplay Graph connecting a beacon pulse to a counter with live values at each node.">](marketing/screenshots/gameplay-graph.png)
[<img src="marketing/screenshots/interface-designer.png" width="420" alt="Interface Designer positioning the route display over a lighthouse scene with HUD anchors visible.">](marketing/screenshots/interface-designer.png)

### Cinematics and announcements

**Timeline** · Trim the approach to the pier and rearrange the shots. **Notices** · Preview an event announcement as a menu card or a full article.

[<img src="marketing/screenshots/timeline.png" width="420" alt="Timeline showing the pier at sunset with the Landfall shot selected in a four-shot sequence.">](marketing/screenshots/timeline.png)
[<img src="marketing/screenshots/notices.png" width="420" alt="Notices showing a full Lantern Night announcement alongside the feed order and text fields.">](marketing/screenshots/notices.png)

Open the sample project, automate an edit or review a draft with the guides in Shadow Wiki.

Each project profile selects the available tools and tasks. Run `shadow-editor --project /path/to/game --guide` for its command reference. Both editor build targets are optional.

<a id="shared-workflows"></a>
## Engine skills

Use the same workflow in each project. The skill reader combines the shared method with that game's rules and tasks.

```sh
python -B tools/skills.py list
python -B tools/skills.py --project /path/to/game show shadowengine-contribute
```

<details>
<summary>Browse every engine skill and its reference guide</summary>

<!-- BEGIN AUTO:skills -->

| Skill (35) | Guide and references |
|---|---|
| shadowengine-animated-popups | Animated HUD popups |
| shadowengine-assets | Author and deliver a visual asset |
| shadowengine-builds | Validate build and release inputs |
| shadowengine-card-game | Shadow Engine card games |
| shadowengine-characters-and-crowds | Submit a crowd on the frontend |
| shadowengine-cinema-graphics | SHADOWENGINE Cinema and Ultra graphics workflow |
| shadowengine-contribute | Contribute a shared engine change |
| shadowengine-gpu-armies | Integrate GPU simulation and indirect crowds |
| shadowengine-media | Prepare audio, timelines and exports |
| shadowengine-motion | Author, retarget and bake motion |
| shadowengine-mounted-characters | Mounted characters in Shadow Engine |
| shadowengine-net-testing | Check local transport behavior and reports |
| shadowengine-new-game | Start or connect a game |
| shadowengine-offscreen-gallery | Verify a game offscreen |
| shadowengine-parallax-25d | SHADOWENGINE 2.5D Parallax Relief Workflow |
| shadowengine-performance | Run matched performance comparisons |
| shadowengine-physics-heaps | Integrate local physics and settled bodies |
| shadowengine-pipeline | Import, condition and publish assets |
| shadowengine-presentation | Tune UI, effects and presentation |
| shadowengine-realistic-characters | ShadowEngine Realistic Character Workflow |
| shadowengine-realistic-weapons | ShadowEngine Realistic Hand-Fitted Weapons Workflow |
| shadowengine-rigging | Fit a skeleton and diagnose deformation |
| shadowengine-rigid-assemblies | Assemble rigid equipment and local damage masks |
| shadowengine-shader-parity | SHADOWENGINE Shader Parity & ABI Workflow |
| shadowengine-shadowforge | ShadowForge Tactical Character Compiler |
| shadowengine-shadowmotion | ShadowMotion and SFPS v2 |
| shadowengine-space-vfx | SHADOWENGINE Space & VFX Workflow |
| shadowengine-ui-audio-persistence | ShadowEngine UI, Audio, and Persistence |
| shadowengine-ui-skinning | SHADOWENGINE HD UI Skinning Workflow |
| shadowengine-visual-review | Capture, compare and qualify visual output |
| shadowengine-wardrobe | Fit modular outfits and accessories |
| shadowengine-weapons | Build and verify held, thrown and mounted props |
| shadowengine-web-deploy | Ship a browser game |
| shadowengine-world-and-vfx | ShadowEngine World and VFX |
| shadowengine-worlds | Author and validate worlds |

<!-- END AUTO:skills -->

</details>

Maintain the skill list with `python -B tools/docs.py update`. The handbook checks this table against `.agents/skills/` and validates the links.

## One shared implementation

**Every game and application must contribute all reusable engine upgrades upstream to SHADOWENGINE.** This includes local prototypes. Keep gameplay, content and tuning in the consuming project. Never maintain a private engine copy or a permanent game-local engine patch.

1. Check the capabilities matrix and canonical APIs before adding a system.
2. Follow the contribution skill on a private `<game>/<topic>` branch from engine `main`. Include regression tests, updated skills and handbook changes.
3. Run the engine checks, verify affected consumers and hand the branch to the owner for manual merge.

## Built with SHADOWENGINE

**Handbook** · Project directories · Verify the engine checkout · Engine architecture

<details>
<summary>Engine origins, flagship and finished projects</summary>

SHADOWENGINE grew out of **SHADOWFRAG**, a competitive arena shooter with a 128 Hz simulation. It is the **flagship game**, currently in development.

Work on SHADOWFRAG's macOS renderer also gave rise to
HedgehogWSI, our standalone
first-party SDK for low-latency presentation, frame pacing and raw mouse input.
We bring improvements from SHADOWENGINE into HedgehogWSI and carry advances
from HedgehogWSI back into the engine.

### Finished projects

| Projects | What they do |
| --- | --- |
| **Rosewater Bridge**, **Guandan** and **Preferans** | Contract bridge, partnership play and trick-taking against computer opponents |
| **Durak Online** and **Mochi Solitaire** | Multiplayer Durak and solo Klondike on desktop and in browsers |
| **Lantern Cribbage** and **Tidebound** | Six-card cribbage and a coastal voyage combining cribbage with backgammon |
| **Snake Eyes Saloon** and **Moonwhisker Tarot** | Western card and dice games, and story-driven tarot readings |
| **Shadow Mahjong** | Four mahjong variants at a 3D table |
| **UKLADANKA / HYPERBRICK 9999** | A collection of arcade games in one cabinet |
| **SHADOWSPACE** | A battleship defense game with a 2.5D view from the bridge |
| **WorldCenter** | A desktop dashboard with interactive instruments, maps and 3D plots |

### Other games and applications

CLOUD9001 uses the atmosphere and terrain systems for jet flight. Mongol
Survivors uses GPU crowds for large battles. GODMACHINE (Sector Defense)
renders a planetary strategy game through holographic instruments. ShadowTerm
uses the engine for a GPU-accelerated terminal.

The project directory maps game
and application names to their local folders, including KuzkiPlay in
`devapps/nuskiplayer`. See how to check a build's engine path
when switching between projects.

</details>

## Developer resources

<details>
<summary>Build, edit and test a game</summary>

### Choose a starting point

| Goal | First step | How to check it |
| --- | --- | --- |
| Build a playable scene | Edit Lantern Point, then connect gameplay graphs and shots | Run the fixed-tick graph and replay the sequence |
| Share a game between browser and desktop | Set up canvas input, ShadowGL and NetWeb | Exercise the loopback listener and check the browser package |
| Scale a scene across devices | Select mobile shader layouts and a geometry budget | Follow a rendering regression and record qualification evidence |
| Prepare a private release | Review content channels and network qualification | Follow the coordinated release procedure |

### Bringing another wire format

Follow the counter example
from a protocol definition to a local client and server.

### Local development

Use the build matrix for prerequisites, isolated presets,
headless builds, offscreen verification and troubleshooting.

</details>

<details>
<summary>Read the handbook offline and search from the terminal</summary>

### Find the right guide

Build Shadow Wiki and run
`shadow-wiki --project .` from a game to read its guides, rules and tasks
beside the shared handbook. In Studio, press F1 on a control to jump to
its explanation. Saving a new Markdown guide in `docs/` adds it to the
wiki automatically.

From the engine root, use Python 3.10+ to find a subject or build the offline reader.

```sh
python -B tools/docs.py search "frame permit"
python -B tools/docs.py where mixer.hpp
python -B tools/docs.py check
python -B tools/docs.py build
```

Open `build/handbook/index.html` locally. Both readers support plain text
and headings with the Python standard library. The optional Python-Markdown
package adds rich formatting.

</details>

<details>
<summary>Private releases, SDK updates and packaging</summary>

### Qualifying a private revision

SHADOWFRAG and Sector Defense are the two projects used for
private release qualification.
The promotion tool verifies both against one engine revision and updates
their locks together. This pairing is independent of flagship status and
whether a project is finished.

### Refreshing HedgehogWSI

Follow the first-party SDK update procedure.
Keep the SDK independent and pinned.

### Trusted CI and packaging

Use approved private snapshots and
preserve the dependency notices. SHADOWENGINE is
proprietary and closed source. Keep sources, snapshots, artifacts and results
private and local. Do not configure remotes or publish them.

</details>

**Proprietary and closed source** · [Back to the gallery](#shadow-studio) · [Back to top](#shadowengine)
