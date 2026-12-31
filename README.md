# SHADOWENGINE

A **C++20 game engine** for desktop, mobile and the web, with built-in workflows for AI coding agents.

**[Quickstart](#quickstart)** · [Web hosting](#browser-play-and-multiplayer) · [Performance](#native-performance) · [AI agents](#building-with-ai-agents) · [Skills](#engine-skills) · [Handbook](docs/README.md) · [API](docs/Reference.md) · **[Agent brief (.txt)](docs/SHADOWENGINE.txt)**

![Shared C++20 game logic compiles into native desktop and mobile apps or a WebAssembly and WebGL 2 browser build.](marketing/infographics/01-native-builds.png)

## Quickstart

Create a game and test its simulation without a window or GPU. On Linux, [check the prerequisites](docs/Start.md) and run these commands from the engine root with an unused `build/first-light` directory.

```sh
export SHADOWENGINE_ROOT="$PWD"
python3 -B tools/new_game.py --name "First Light" --slug first-light \
    --dest build/first-light --analytic-ui
cd build/first-light
cmake --preset headless
cmake --build --preset headless --parallel 4
ctest --preset headless --no-tests=error
```

When `sim` passes, the game has advanced its first tick. **[Render your first frame](docs/Start.md#build-and-see-a-frame)** or [connect an existing CMake game](docs/Start.md#connect-an-existing-cmake-game).

## Browser play and multiplayer

[<img src="marketing/infographics/02-web-hosting.png" width="420" alt="Export the browser package, upload its files to a static host and share an HTTPS link.">](marketing/infographics/02-web-hosting.png)
[<img src="marketing/infographics/05-native-server.png" width="420" alt="The native game client sends player input to a CPU-only server and receives confirmed game state.">](marketing/infographics/05-native-server.png)

**[Send a playable link](docs/Release.md#static-browser-releases)** · Extract the tested web build and upload its contents via **FTPS or SFTP**. A standalone game runs in a WebGL 2 browser without an installer, database or server application.

**[Host a match without a GPU](docs/Networking.md)** · The client predicts movement and draws the world. The dedicated server confirms actions using the same rules you test locally. Online play and cloud saves need their own services.

[Build for WebGL 2](docs/Effects.md#shadowgl-on-webgl-2) · [Test the web package](docs/Builds.md#check-a-browser-release) · [Connect browser and desktop players](docs/NativeWebSockets.md)

## Native performance

[<img src="marketing/infographics/03-crowd-performance.png" width="420" alt="Crowd steering benchmark comparing brute force with parallel grid search.">](marketing/infographics/03-crowd-performance.png)
[<img src="marketing/infographics/04-input-response.png" width="420" alt="Frame pacing comparison showing how waiting before sampling input shortens the delay to presentation.">](marketing/infographics/04-input-response.png)

**[Steer 10,000 characters in 3.56 ms](docs/Systems.md#solve-crowd-avoidance-before-recording)** · Parallel grid search produced the same movement decisions as brute force, which took 961.37 ms. These are medians of seven runs on the same CPU, excluding rendering.

**[14.88 ms less input delay](docs/Runtime.md#choose-where-to-wait)** · Waiting before reading input cut the median time from input sampling to frame presentation from 48.79 to 33.91 ms. Both modes displayed 60 fps in a light native Metal test.

[How the benchmarks work](docs/WhyShadowEngine.md#what-native-performance-means-for-players) · [Reproduce the measurements](docs/Maintenance.md#keep-historical-examples-reproducible) · [Profile your own scene](docs/Rendering.md#diagnose-a-regression)

## Building with AI agents

**[Give your agent one text file](docs/SHADOWENGINE.txt)** and describe what the player should see and do. With project access, the agent can find existing code, test a change and show you a playable draft.

> Add a pause menu that works with a controller. Reuse the existing controls, remember the volume after a restart and show me the result at phone and desktop sizes.

[<img src="marketing/infographics/06-ai-context.png" width="420" alt="The skill selector finds the same pause-menu guides using 8,031 tokens instead of 10,883.">](marketing/infographics/06-ai-context.png)
[<img src="marketing/infographics/07-shared-code.png" width="420" alt="Individual patches compared with one shared engine fix that teams can adopt.">](marketing/infographics/07-shared-code.png)

**[26% fewer instruction tokens](docs/WhyShadowEngine.md#where-the-token-savings-come-from)** · Finding and reading the same three pause-menu guides took 8,031 tokens with the skill selector and 10,883 through the full index. Try the lookup from the engine root.

```sh
python -B tools/skills.py recommend --files src/ui/menu.cpp --intent "styled pause menu"
```

**[Fix it once](#one-shared-implementation)** · Each reusable improvement goes upstream with a regression test and documentation. The next agent can reuse the fix while the game keeps its own rules, art and tuning.

## What the engine provides

| Area | Capabilities |
| --- | --- |
| [Runtime](docs/Runtime.md) | Fixed-step clocks, jobs, input, saves, frame pacing and [gameplay graphs](docs/GameplayGraphs.md) |
| [Graphics](docs/Rendering.md) | 2D canvases, parallax scenes, 3D materials, [lighting and effects](docs/Effects.md), terrain, oceans and GPU particles |
| [Simulation](docs/Systems.md) | Character animation, [mounted characters](docs/MountedCharacters.md), crowds, Jolt 3D and Box2D physics |
| [Multiplayer](docs/Networking.md) | QUIC, prediction, replication, rewind and [WebSocket sessions](docs/NativeWebSockets.md) for native and browser clients |
| [Interface and audio](docs/Interface.md) | Skinned controls, text, spatial mixing, reverb and music streaming |
| [Production](docs/Content.md) | Asset cooking, automated captures, profiling and the [Shadow Studio editor](docs/ShadowStudio.md) |

Rendering paths include Vulkan on desktop and Android, Metal on macOS,
iOS and iPadOS, and [WebGL 2 in the browser](docs/Effects.md#shadowgl-on-webgl-2).
[Direct3D 12](docs/D3D12.md) is experimental. [OpenXR](docs/OpenXR.md) is optional.

Use `EffectRenderer` for 3D scenes and `Canvas2D` or the skinned UI APIs for interfaces. The legacy Raylib-style helpers are deprecated for consumers.

## Shadow Studio

[Open the sample project](docs/ShadowStudio.md#first-session) to edit worlds, materials, characters, audio, interfaces and gameplay graphs. Preview a change, compare it with the saved scene and [review the draft before saving](docs/studio/Transactions.md).

Each [project profile](docs/studio/Projects.md) selects the available tools and tasks. Run `shadow-editor --project /path/to/game --guide` for its command reference. Both [editor build targets](docs/ShadowStudio.md#build) are optional.

<a id="shared-workflows"></a>
## Engine skills

Use the same [workflow](docs/WorkflowSkills.md) in each project. The skill reader combines the shared method with that game's rules and tasks.

```sh
python -B tools/skills.py list
python -B tools/skills.py --project /path/to/game show shadowengine-contribute
```

<details>
<summary>Browse every engine skill and its reference guide</summary>

<!-- BEGIN AUTO:skills -->

| Skill (35) | Guide and references |
|---|---|
| [shadowengine-animated-popups](.agents/skills/shadowengine-animated-popups/SKILL.md) | [Animated HUD popups](docs/Reference.md#animated-popups) |
| [shadowengine-assets](.agents/skills/shadowengine-assets/SKILL.md) | [Author and deliver a visual asset](docs/Reference.md#assets) |
| [shadowengine-builds](.agents/skills/shadowengine-builds/SKILL.md) | [Validate build and release inputs](docs/Reference.md#builds) |
| [shadowengine-card-game](.agents/skills/shadowengine-card-game/SKILL.md) | [Shadow Engine card games](docs/Reference.md#card-game) |
| [shadowengine-characters-and-crowds](.agents/skills/shadowengine-characters-and-crowds/SKILL.md) | [Submit a crowd on the frontend](docs/Reference.md#characters-and-crowds) |
| [shadowengine-cinema-graphics](.agents/skills/shadowengine-cinema-graphics/SKILL.md) | [SHADOWENGINE Cinema and Ultra graphics workflow](docs/Reference.md#cinema-graphics) |
| [shadowengine-contribute](.agents/skills/shadowengine-contribute/SKILL.md) | [Contribute a shared engine change](docs/Reference.md#contribute) |
| [shadowengine-gpu-armies](.agents/skills/shadowengine-gpu-armies/SKILL.md) | [Integrate GPU simulation and indirect crowds](docs/Reference.md#gpu-armies) |
| [shadowengine-media](.agents/skills/shadowengine-media/SKILL.md) | [Prepare audio, timelines and exports](docs/Reference.md#media) |
| [shadowengine-motion](.agents/skills/shadowengine-motion/SKILL.md) | [Author, retarget and bake motion](docs/Reference.md#motion) |
| [shadowengine-mounted-characters](.agents/skills/shadowengine-mounted-characters/SKILL.md) | [Mounted characters in Shadow Engine](docs/Reference.md#mounted-characters) |
| [shadowengine-net-testing](.agents/skills/shadowengine-net-testing/SKILL.md) | [Check local transport behavior and reports](docs/Reference.md#net-testing) |
| [shadowengine-new-game](.agents/skills/shadowengine-new-game/SKILL.md) | [Start or connect a game](docs/Reference.md#new-game) |
| [shadowengine-offscreen-gallery](.agents/skills/shadowengine-offscreen-gallery/SKILL.md) | [Verify a game offscreen](docs/Reference.md#offscreen-gallery) |
| [shadowengine-parallax-25d](.agents/skills/shadowengine-parallax-25d/SKILL.md) | [SHADOWENGINE 2.5D Parallax Relief Workflow](docs/Reference.md#parallax-25d) |
| [shadowengine-performance](.agents/skills/shadowengine-performance/SKILL.md) | [Run matched performance comparisons](docs/Reference.md#performance) |
| [shadowengine-physics-heaps](.agents/skills/shadowengine-physics-heaps/SKILL.md) | [Integrate local physics and settled bodies](docs/Reference.md#physics-heaps) |
| [shadowengine-pipeline](.agents/skills/shadowengine-pipeline/SKILL.md) | [Import, condition and publish assets](docs/Reference.md#pipeline) |
| [shadowengine-presentation](.agents/skills/shadowengine-presentation/SKILL.md) | [Tune UI, effects and presentation](docs/Reference.md#presentation) |
| [shadowengine-realistic-characters](.agents/skills/shadowengine-realistic-characters/SKILL.md) | [ShadowEngine Realistic Character Workflow](docs/Reference.md#realistic-characters) |
| [shadowengine-realistic-weapons](.agents/skills/shadowengine-realistic-weapons/SKILL.md) | [ShadowEngine Realistic Hand-Fitted Weapons Workflow](docs/Reference.md#realistic-weapons) |
| [shadowengine-rigging](.agents/skills/shadowengine-rigging/SKILL.md) | [Fit a skeleton and diagnose deformation](docs/Reference.md#rigging) |
| [shadowengine-rigid-assemblies](.agents/skills/shadowengine-rigid-assemblies/SKILL.md) | [Assemble rigid equipment and local damage masks](docs/Reference.md#rigid-assemblies) |
| [shadowengine-shader-parity](.agents/skills/shadowengine-shader-parity/SKILL.md) | [SHADOWENGINE Shader Parity & ABI Workflow](docs/Reference.md#shader-parity) |
| [shadowengine-shadowforge](.agents/skills/shadowengine-shadowforge/SKILL.md) | [ShadowForge Tactical Character Compiler](docs/Reference.md#shadowforge) |
| [shadowengine-shadowmotion](.agents/skills/shadowengine-shadowmotion/SKILL.md) | [ShadowMotion and SFPS v2](docs/Reference.md#shadowmotion) |
| [shadowengine-space-vfx](.agents/skills/shadowengine-space-vfx/SKILL.md) | [SHADOWENGINE Space & VFX Workflow](docs/Reference.md#space-vfx) |
| [shadowengine-ui-audio-persistence](.agents/skills/shadowengine-ui-audio-persistence/SKILL.md) | [ShadowEngine UI, Audio, and Persistence](docs/Reference.md#ui-audio-persistence) |
| [shadowengine-ui-skinning](.agents/skills/shadowengine-ui-skinning/SKILL.md) | [SHADOWENGINE HD UI Skinning Workflow](docs/Reference.md#ui-skinning) |
| [shadowengine-visual-review](.agents/skills/shadowengine-visual-review/SKILL.md) | [Capture, compare and qualify visual output](docs/Reference.md#visual-review) |
| [shadowengine-wardrobe](.agents/skills/shadowengine-wardrobe/SKILL.md) | [Fit modular outfits and accessories](docs/Reference.md#wardrobe) |
| [shadowengine-weapons](.agents/skills/shadowengine-weapons/SKILL.md) | [Build and verify held, thrown and mounted props](docs/Reference.md#weapons) |
| [shadowengine-web-deploy](.agents/skills/shadowengine-web-deploy/SKILL.md) | [Ship a browser game](docs/Reference.md#web-deploy) |
| [shadowengine-world-and-vfx](.agents/skills/shadowengine-world-and-vfx/SKILL.md) | [ShadowEngine World and VFX](docs/Reference.md#world-and-vfx) |
| [shadowengine-worlds](.agents/skills/shadowengine-worlds/SKILL.md) | [Author and validate worlds](docs/Reference.md#worlds) |

<!-- END AUTO:skills -->

</details>

[Maintain the skill list](docs/Maintenance.md#maintain-the-readme) with `python -B tools/docs.py update`. The handbook checks this table against `.agents/skills/` and validates the links.

## One shared implementation

**Every game and application must contribute all reusable engine upgrades upstream to SHADOWENGINE.** This includes local prototypes. Keep [gameplay, content and tuning](docs/Architecture.md#place-a-change) in the consuming project. Never maintain a private engine copy or a permanent game-local engine patch.

1. Check the [capabilities matrix](docs/CapabilitiesMatrix.md) and [canonical APIs](docs/CanonicalApis.md) before adding a system.
2. Follow the [contribution skill](.agents/skills/shadowengine-contribute/SKILL.md) on a private `<game>/<topic>` branch from engine `main`. Include regression tests, updated skills and [handbook changes](docs/Maintenance.md).
3. Run the [engine checks](AGENTS.md#mandatory-shadowengine-ownership-rule), verify affected consumers and hand the branch to the owner for manual merge.

## Built with SHADOWENGINE

[Project directories](docs/Architecture.md#project-directories) · [Verify the engine checkout](docs/Architecture.md#check-a-local-binding) · [Engine architecture](docs/Architecture.md)

<details>
<summary>Engine origins, flagship and finished projects</summary>

SHADOWENGINE grew out of **SHADOWFRAG**, a competitive arena shooter with a 128 Hz simulation. It is the **flagship game**, currently in development.

Work on SHADOWFRAG's macOS renderer also gave rise to
[HedgehogWSI](docs/Architecture.md#shadowengine-and-hedgehogwsi), our standalone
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

The [project directory](docs/Architecture.md#project-directories) maps game
and application names to their local folders, including KuzkiPlay in
`devapps/nuskiplayer`. See [how to check a build's engine path](docs/Architecture.md#check-a-local-binding)
when switching between projects.

</details>

## Developer resources

<details>
<summary>Build, edit and test a game</summary>

### Choose a starting point

| Goal | First step | How to check it |
| --- | --- | --- |
| Build a playable scene | [Edit Lantern Point](docs/ShadowStudio.md#first-session), then connect [gameplay graphs](docs/studio/Graphs.md) and [shots](docs/studio/Cinematics.md) | Run the [fixed-tick graph](docs/GameplayGraphs.md) and replay the sequence |
| Share a game between browser and desktop | Set up [canvas input](docs/Runtime.md#cooperative-canvas-input), [ShadowGL](docs/Effects.md#shadowgl-on-webgl-2) and [NetWeb](docs/Networking.md#websocket-message-sessions) | Exercise the [loopback listener](docs/NativeWebSockets.md#build-and-verify) and [check the browser package](docs/Builds.md#check-a-browser-release) |
| Scale a scene across devices | Select [mobile shader layouts](docs/MobileShaders.md) and a [geometry budget](docs/GeometryStreaming.md) | Follow a [rendering regression](docs/Rendering.md#diagnose-a-regression) and record [qualification evidence](docs/Qualification.md) |
| Prepare a private release | Review [content channels](docs/ContentChannels.md) and [network qualification](docs/NetQualification.md) | Follow the [coordinated release procedure](docs/Release.md#qualifying-a-private-revision) |

### Bringing another wire format

Follow the [counter example](docs/Networking.md#bring-another-wire-format)
from a protocol definition to a local client and server.

### Local development

Use the [build matrix](docs/Builds.md) for prerequisites, isolated presets,
headless builds, offscreen verification and troubleshooting.

</details>

<details>
<summary>Read the handbook offline and search from the terminal</summary>

### Find the right guide

[Build Shadow Wiki](docs/ShadowWiki.md#build-the-reader) and run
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
[private release qualification](docs/Release.md#qualifying-a-private-revision).
The promotion tool verifies both against one engine revision and updates
their locks together. This pairing is independent of flagship status and
whether a project is finished.

### Refreshing HedgehogWSI

Follow the [first-party SDK update procedure](docs/Release.md#refreshing-hedgehogwsi).
Keep the SDK independent and pinned.

### Trusted CI and packaging

Use [approved private snapshots](docs/Release.md#trusted-ci-and-packaging) and
preserve the [dependency notices](docs/ThirdParty.md). SHADOWENGINE is
proprietary and closed source. Keep sources, snapshots, artifacts and results
private and local. Do not configure remotes or publish them.

</details>

**Proprietary and closed source** · [Engineering rules](AGENTS.md) · [Third-party notices](docs/ThirdParty.md) · [Back to top](#shadowengine)
