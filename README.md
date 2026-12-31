<div align="center">

![SHADOWFRAG’s staged rooftop fight at Cloud Dojo in Vulkan, a warship breaking apart in RiftFracture, a mounted archer in Legends of Kingdoms, a shrine duel in Kuzaki and orbital flight in Cosmic Interlopers.](marketing/screenshots/game-showcase.png)

# SHADOWENGINE

**Build high-performance multiplayer games for desktop, mobile and the web.**

![One C++20 codebase builds native games for Windows, macOS, Linux, Android and iOS, plus a WebAssembly version for browsers.](marketing/infographics/build-targets.svg)

Build native apps with **Vulkan or Metal**. Upload a **WebAssembly** build via FTPS or SFTP and share a playable link.

| [Multiplayer](#browser-play-and-multiplayer) | [Native performance](#native-performance) |
| :---: | :---: |
| Desktop and browser players can **join the same match**. A **CPU-only server** checks hits and enforces the rules. | Steering **10,000 characters** took **3.56 ms** per update in a CPU benchmark (median, excluding rendering). |

[Shadow Studio](#shadow-studio) · [Web hosting](#browser-play-and-multiplayer) · [AI agents](#building-with-ai-agents) · [Quickstart](#quickstart) · [Skills](#engine-skills)

</div>

## Shadow Studio

Edit a map, fit an outfit and cut a trailer in one native workspace. We built **Shadow Studio** and **Shadow Wiki** with **Nuski**. An agent can script the same edits you make by hand.

| Shadow Studio | Shadow Map Editor |
| :---: | :---: |
| ![Cloud Dojo in the Studio viewport with tabs for a character, a material, an animation and an announcer cue.](marketing/screenshots/shadow-studio.png) | ![Shogun Castle in the World editor with its pagoda, courtyard and mountain backdrop.](marketing/screenshots/shadow-map-editor.png) |
| Switch between the arena, its materials and its characters without closing the scene. | Fly through Shogun Castle, place objects and check sightlines across the courtyard. |

| Character | Animation |
| :---: | :---: |
| ![A SHADOWFRAG fighter wearing a turquoise dragon hood, scales and tail over a crimson suit in the Character editor.](marketing/screenshots/character.png) | ![A blue fighter in a red straw hat raises a fist during a victory cheer on the Animation timeline.](marketing/screenshots/animation.png) |
| Fit the dragon hood and tail, change the suit colors and check the outfit in motion. | Scrub through a victory cheer and adjust the pose, gaze and hand position at each beat. |

| Shadow Voice Editor | Timeline |
| :---: | :---: |
| ![The Prepare announcer cue with the original and edited waveforms, trim points and gain controls.](marketing/screenshots/shadow-voice-editor.png) | ![The Oath shot in a SHADOWFRAG campaign edit with adjacent shots on the timeline.](marketing/screenshots/timeline.png) |
| Trim the announcer’s “Prepare” cue and compare it with the original recording. | Arrange campaign shots and choose the exact frame for each cut. |

| Material Workshop | VFX |
| :---: | :---: |
| ![The stone paving texture above a row of SHADOWFRAG surface swatches in Material Workshop.](marketing/screenshots/material-workshop.png) | ![A blue and violet variation of the orbit effect with separate layers on the VFX timeline.](marketing/screenshots/vfx.png) |
| Compare paving, gravel and sand before applying a surface to the arena. | Scrub through an effect and isolate the arcs, sparks and glow. |

| Gameplay Graph | Interface Designer |
| :---: | :---: |
| ![An example scoring graph with live values flowing from a frag event to the score and HUD.](marketing/screenshots/gameplay-graph.png) | ![The HUD editor with the minimap selected over a first-person view of the arena.](marketing/screenshots/interface-designer.png) |
| Step through a scoring example and watch one frag update the HUD. | Anchor the minimap over a first-person view and check it at different resolutions. |

| Notices | Shadow Wiki |
| :---: | :---: |
| ![A draft Rooftop duel announcement in the Notices editor with the full article preview open.](marketing/screenshots/notices.png) | ![Shadow Wiki showing the Studio tools, their integration guides and related chapters.](marketing/screenshots/shadow-wiki.png) |
| Preview a draft for a rooftop duel as a feed card or a full article. | Press F1 on a Studio control to open its guide in the searchable handbook. |

Each project profile selects the tools and tasks for that game. Run `shadow-editor --project /path/to/game --guide` for its commands.

[Compare captures in Profiler](#profiler) · [See all engine features](#what-the-engine-provides)

## Native performance

| Crowd steering | Input response |
| :---: | :---: |
| ![Brute force and parallel grid search making the same movement decisions for 10,000 characters.](marketing/infographics/03-crowd-performance.png) | ![Two ways to pace a frame at 60 fps, with input sampled before or after waiting.](marketing/infographics/04-input-response.png) |
| **961.37 ms → 3.56 ms** | **48.79 ms → 33.91 ms** |
| Parallel grid search steered **10,000 characters** with the same decisions as brute force. Medians of seven runs on the same CPU, excluding rendering. | Waiting before reading input cut the median time from input to presentation by **14.88 ms**. Both modes ran at **60 fps** in a light native Metal test. |

### Profiler

Check frame timing in Studio, then drag the divider across two captures to see what changed. Here the left side shows the empty arena and the right side shows the fight.

![Studio Profiler comparing an empty Cloud Dojo with the same view during combat using a split-screen divider.](marketing/screenshots/profiler.png)

The handbook explains how to reproduce these measurements in **Maintenance** and how to profile your own scene in **Rendering**.

## Browser play and multiplayer

| Static web hosting | Dedicated multiplayer |
| :---: | :---: |
| ![Export the browser package, upload the files to a static host and share an HTTPS link.](marketing/infographics/02-web-hosting.png) | ![A native client sends inputs to a CPU-only game server and receives confirmed game state.](marketing/infographics/05-native-server.png) |
| **Upload and play** | **Host matches without a GPU** |
| Unpack the tested web build. Upload the files to your host with **FTPS or SFTP** and share the HTTPS link. A standalone game needs only a WebGL 2 browser. | Each client predicts movement and draws the world. The server checks actions against the same game rules you test locally. Online play and cloud saves need separate services. |

Use the **shadowengine-web-deploy** [skill](#engine-skills) to check the browser package and publish it.

## Building with AI agents

**Give your agent the plain-text brief** (`docs/SHADOWENGINE.txt`) and describe the change from the player’s point of view. With project access, the agent can find existing systems, run the game and show you the result.

> Add a pause menu that works with a controller. Reuse the existing controls, remember the volume after a restart and show me the result at phone and desktop sizes.

| Find the right instructions | Share the improvement |
| :---: | :---: |
| ![Looking up three pause-menu guides with the skill selector versus browsing the full index.](marketing/infographics/06-ai-context.png) | ![A single upstream fix with tests and documentation replaces separate game patches.](marketing/infographics/07-shared-code.png) |
| **26% fewer instruction tokens** | **[Fix it once](#one-shared-implementation)** |
| Finding and reading the same three pause-menu guides used **8,031 tokens** with the selector and **10,883** through the full index. | Every game sends reusable improvements upstream with tests and documentation. The next agent can reuse the fix while each game keeps its own rules, art and tuning. |

```sh
python -B tools/skills.py recommend --files src/ui/menu.cpp --intent "styled pause menu"
```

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

When `sim` passes, the game has advanced its first tick. Open the Start chapter in Shadow Wiki to render the first frame or connect an existing CMake game.

![Shared C++20 game logic compiles into native desktop and mobile apps or a WebAssembly and WebGL 2 browser build.](marketing/infographics/01-native-builds.png)

[Engine features](#what-the-engine-provides) · [Shared code](#one-shared-implementation) · [Developer resources](#developer-resources)

<a id="shared-workflows"></a>
## Engine skills

Use the same workflow in each project. The skill reader combines the shared method with that game's rules and tasks.

```sh
python -B tools/skills.py list
python -B tools/skills.py --project /path/to/game show shadowengine-contribute
```

<details>
<summary>Browse all engine skills</summary>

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

SHADOWENGINE grew out of **SHADOWFRAG**, a competitive arena shooter with a 128 Hz simulation. It is the **flagship game**, currently in development.

Work on SHADOWFRAG's macOS renderer also gave rise to
HedgehogWSI, our standalone
first-party SDK for low-latency presentation, frame pacing and raw mouse input.
We bring improvements from SHADOWENGINE into HedgehogWSI and carry advances
from HedgehogWSI back into the engine.

## Developer resources

<details>
<summary>Build, edit and test a game</summary>

### Choose a starting point

| Goal | First step | How to check it |
| --- | --- | --- |
| Build a playable scene | Open a Studio project, then connect gameplay graphs and shots | Run the fixed-tick graph and replay the sequence |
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

**Proprietary and closed source** · [Studio gallery](#shadow-studio) · [Back to top](#shadowengine)
