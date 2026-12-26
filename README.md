# Shadow Engine

**Built for responsiveness. Designed for creative freedom.**

Shadow Engine pairs a native C++20 game engine with **Shadow Studio**, a complete visual production suite. It gives small teams direct control over the systems that make their games feel distinctive. Engineers can tune what happens between a button press and the next frame. Designers can change a level and launch a real match. Artists can try a new look across an entire game and undo it in one step.

We built Shadow Engine for **SHADOWFRAG**, a competitive arena shooter. Today it also powers high-speed flight, space combat and planetary simulation. **Change genres and keep the tools your team has mastered.**

## Shadow Engine vs. Unreal Engine, Unity and Godot

| Compare | Shadow Engine | Unreal Engine | Unity | Godot |
| --- | --- | --- | --- | --- |
| **Best fit** | Precision gameplay and reusable studio tools | Large 3D worlds and cinematic production | Multiplatform releases and C# teams | Open-source development and 2D games |
| **Gameplay** | Native C++20 with a game-defined simulation loop | [C++ and Blueprints][ue-code] | [C# components][unity-csharp] and [data-oriented systems][unity-dots] | [Nodes and scenes][godot-features] with [GDScript, C# or C++][godot-open] |
| **Graphics** | GPU-driven rendering on Vulkan and Metal | [Nanite and Lumen][ue-graphics] | [Built-in, URP and HDRP][unity-render] | [Forward+, Mobile and Compatibility renderers][godot-render] |
| **Visual tools** | Shadow Studio with project-specific editors and live previews | Unreal Editor, [Control Rig and Sequencer][ue-graphics] | Unity Editor, [Cinemachine][unity-camera] and [Timeline][unity-timeline] | [Scene editor][godot-features] and [AnimationPlayer][godot-anim] |
| **Multiplayer** | Replication, prediction, reconciliation and server rewind | [Server replication][ue-net] and [networked character movement][ue-move] | Netcode for [GameObjects][unity-go] or [Entities][unity-ecs] | [High-level multiplayer through the scene tree][godot-net] |
| **Automation** | Shared commands for the editor, scripts and AI agents | [Python editor scripts and commandlets][ue-tools] | [Custom editor tools][unity-editor] and [batch execution][unity-batch] | [Editor plugins][godot-tools] and [headless scripts][godot-cli] |

### Why choose Shadow Engine over Unreal Engine?

**Your players can feel a delay the frame counter can't explain.**

Unreal's [Character Movement Component][ue-move] gives teams a ready-made movement system with client prediction and server correction. Shadow Engine gives you prediction history, replication and rewind while your own simulation defines how a player moves and what counts as a hit.

A player fires a railgun while the GPU is busy, then turns before the next frame appears. **Which way did the shot go?**

In SHADOWFRAG, the shot retains the aim and timestamp of the original input. Prediction and networking can continue while rendering waits. The server checks the shot against recorded history using the game's own hit rules.

**HedgehogWSI** helps pace frames. Shadow Engine tracks when the CPU submits work, when the GPU finishes and, where the platform reports it, when the frame reaches the screen. Engineers can pinpoint a delay and tune input, simulation and rendering independently.

### Why choose Shadow Engine over Unity?

**You want direct control over what runs in each build.**

Unity's [Asset Store][unity-store] and [broad platform support][unity-platforms] make it attractive for teams taking one game to phones, PCs, consoles and headsets. With Shadow Engine, C++ teams choose which libraries to link for each game and each kind of build.

SHADOWFRAG runs a **128 Hz** simulation. Its dedicated server needs no window or graphics libraries. **GODMACHINE** runs a **60 Hz** planetary simulation and leaves networking out entirely. Teams can opt into audio and physics independently. Shadow Studio stays out of the games players install.

### Why choose Shadow Engine over Godot?

**You want artists to work in the language of each game.**

Godot combines an [open-source engine][godot-open], [dedicated 2D tools][godot-features] and a scene editor you can extend with plugins. Shadow Engine's proprietary suite puts each game's own objects and rules at the center of the editor. Define them once and they guide the inspector, automated checks and playtests.

Open the World Editor in SHADOWFRAG and place a flag, a spawn point or a wind lift. Open it in **CLOUD9001** and position a flight beacon inside a bank of storm clouds. Designers carry their terrain tools, lighting controls and shortcuts from one project to the next.

## Shadow Studio in action

**One material change. Twenty-four maps. A decision you can undo.**

A stone wall looks beautiful up close. From the far side of the arena, a rival running past it almost disappears.

An artist selects the wall in Shadow Studio's live viewport, tries a lighter stone and checks it through the game's own renderer. Now they can hand the repetitive work to a connected AI assistant.

> Try this finish in every arena that uses the stone wall material. Preserve team colors. Show me before and after from the same camera angles. Leave the originals untouched.

Shadow Studio checks SHADOWFRAG's 24-map catalog, stages the changes and renders comparisons for review. The artist can approve the batch, discard it or undo it later. A build script can repeat the process from the command line without opening a window. **Every edit goes through the same validation, history and recovery system.**

### From the first asset to the playtest

**Nuski**, our native interface framework, puts these tools in one dockable workspace around a live game viewport.

- **Worlds and materials.** Browse assets, sculpt terrain, adjust lighting and test a level in the actual game.
- **Characters and motion.** Fit equipment, check a rig and inspect an animation from the player's point of view.
- **Sound, UI and cinematics.** Audition a cue while the game runs, lay out the HUD and cut a replay on the timeline.
- **Profiling and review.** Inspect frame timing, compare captures and run the game's checks. The project handbook keeps the team's commands and examples alongside those workflows.

## What your next game inherits

**ShadowFrag Survivors** took SHADOWFRAG's ninja from a first-person shooter into a top-down action game. The character's wardrobe, animations and weapon grips came along. The two games share an effects renderer with CLOUD9001, where pilots skim the ocean and fly through towering storm clouds.

**SHADOWSPACE** uses layered 2.5D artwork, parallax and deep-space effects to put the player on the bridge of a battleship. Each project can draw on physically based lighting, GPU-driven character rendering and cinematic effects.

A better cloud renderer developed for one game becomes available to the next. A better editing control goes back into Nuski for every tool that uses it. **Every game leaves the studio better equipped to build the next one.**

**Ask for a live demo.** Trace a railgun shot through a busy frame. Change a material across an entire game. Launch a match, see the difference and undo the batch.

[ue-code]: https://dev.epicgames.com/documentation/en-us/unreal-engine/coding-in-unreal-engine-blueprint-vs-cplusplus
[ue-net]: https://dev.epicgames.com/documentation/en-us/unreal-engine/networking-overview-for-unreal-engine
[ue-move]: https://dev.epicgames.com/documentation/en-us/unreal-engine/understanding-networked-movement-in-the-character-movement-component-for-unreal-engine
[ue-tools]: https://dev.epicgames.com/documentation/en-us/unreal-engine/scripting-the-unreal-editor-using-python
[ue-graphics]: https://www.unrealengine.com/en-US/unreal-engine-5
[unity-csharp]: https://docs.unity3d.com/6000.0/Documentation/Manual/creating-scripts.html
[unity-render]: https://docs.unity3d.com/6000.0/Documentation/Manual/render-pipelines.html
[unity-camera]: https://docs.unity3d.com/6000.0/Documentation/Manual/com.unity.cinemachine.html
[unity-timeline]: https://docs.unity3d.com/6000.0/Documentation/Manual/com.unity.timeline.html
[unity-dots]: https://unity.com/dots
[unity-go]: https://docs.unity3d.com/6000.0/Documentation/Manual/com.unity.netcode.gameobjects.html
[unity-ecs]: https://docs.unity3d.com/6000.0/Documentation/Manual/com.unity.netcode.html
[unity-editor]: https://docs.unity3d.com/6000.0/Documentation/Manual/UIE-HowTo-CreateEditorWindow.html
[unity-batch]: https://docs.unity3d.com/6000.0/Documentation/Manual/EditorCommandLineArguments.html
[unity-store]: https://assetstore.unity.com/
[unity-platforms]: https://unity.com/features/multiplatform
[godot-features]: https://godotengine.org/features/
[godot-render]: https://docs.godotengine.org/en/stable/tutorials/rendering/renderers.html
[godot-anim]: https://docs.godotengine.org/en/stable/tutorials/animation/introduction.html
[godot-net]: https://docs.godotengine.org/en/stable/tutorials/networking/high_level_multiplayer.html
[godot-tools]: https://docs.godotengine.org/en/stable/tutorials/plugins/editor/making_plugins.html
[godot-cli]: https://docs.godotengine.org/en/stable/tutorials/editor/command_line_tutorial.html
[godot-open]: https://godotengine.org/
