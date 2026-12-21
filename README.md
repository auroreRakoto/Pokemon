# Pokémon Ecology

> A long-term Unity project exploring a living Pokémon-inspired world, procedural planet generation, and autonomous ecosystem simulation.

**Pokémon Ecology** is an independent game-development project built around the idea of a world that exists beyond the player. The long-term goal is to create a large spherical planet where environments and creatures form an ecosystem that can be observed, explored, and eventually influenced by the player.

The project is under active development. This repository currently contains an early technical foundation and supporting tools; it is **not yet a playable, feature-complete game**.

---

## Project vision

The intended experience combines two complementary ways to interact with the world:

- **Observe the ecosystem:** explore how the world and its inhabitants behave autonomously.
- **Play as a trainer:** travel through regions, encounter Pokémon, and interact with the ecosystem.

The world is designed as a large spherical planet. The camera is planned around a third-person Pokémon-style perspective, with an adjustable distance and angle. The target experience includes subtle curvature near the ground and clearly visible planetary curvature at higher altitude.

These points describe the project direction, not features that are all implemented today.

## Current development status

The repository is in an early foundation and architecture phase.

### Implemented foundation

The current repository includes an initial data pipeline with:

- A canonical data area outside Unity's Assets directory.
- Example JSON definitions and schemas for world, biome, and Pokémon data.
- A deterministic Python generator for four continuous float32 map layers.
- A Python validator for definitions, references, and generated map files.
- C# data-transfer types and Unity runtime loading code for JSON and supported grid data.
- Bilinear sampling for continuous environment grids.
- Unity Editor commands to synchronize source data into StreamingAssets and generate derived ScriptableObject projections.

The initial implementation report records successful data-generation, validation, schema-example, Python syntax, reproducibility, and negative-validation checks in its preparation environment.

### Not yet verified or implemented

The current implementation report records Unity compilation and Play Mode validation as **blocked** because the Unity Editor was unavailable in that environment.

The data foundation is not a visual world generator. The following systems are not established as complete by the current implementation report:

- A finished spherical terrain and planetary traversal system.
- Final biome classification and biome-driven terrain generation.
- Procedural placement of environmental assets.
- Autonomous Pokémon populations and complete ecosystem simulation.
- A complete trainer gameplay loop.

The repository documentation and work-package reports should be consulted for the latest implementation and verification status. A source file being present does not, by itself, prove that its behaviour has been validated in Unity.

## World design direction

The current design direction establishes four initial land biomes:

| Biome | Design direction |
| --- | --- |
| Plains | Open, relatively gentle landscapes |
| Forest | Woodland environments |
| Desert | Arid environments |
| Mountains | Primarily classified through altitude and slope |

The initial world-generation target is approximately **65% ocean coverage**. This is a configurable surface-coverage target, not a fixed sea-level value.

These are approved design constraints for future world-generation work; they should not be read as proof that all four biomes or the ocean distribution are already generated in-game.

## Technical overview

| Area | Technology / approach |
| --- | --- |
| Game engine | Unity 6 |
| Runtime and tooling | C# |
| Data generation and validation | Python |
| Data definitions | JSON |
| Map data | Continuous single-channel float32 grids (initial pipeline) |
| Rendering pipeline package | Universal Render Pipeline (URP) |

The Unity project currently targets **Unity 6000.4.11f1**. Package versions are defined in Packages/manifest.json.

### Data pipeline

The initial data workflow is designed around a clear distinction between source data and generated Unity assets:

1. Author canonical definitions and map data in Data/.
2. Generate deterministic demonstration maps with the Python tool.
3. Validate definitions, references, and binary grids.
4. Synchronize source data into Unity's StreamingAssets.
5. Optionally generate ScriptableObject projections from the JSON definitions.

The generated ScriptableObjects are derived assets; the JSON data remains the source of truth for this pipeline.

See [README_INSTALLATION.md](README_INSTALLATION.md) for the current setup and usage instructions.

## Repository structure

The repository is organized around the Unity project, source data, tools, and project documentation.

| Path | Purpose |
| --- | --- |
| Assets/ | Unity assets, scripts, and project resources |
| Packages/ | Unity package manifest and lock information |
| ProjectSettings/ | Unity project settings |
| Data/ | Canonical data definitions and generated map inputs |
| Tools/ | Python data-generation and validation tools |
| Blender/ | Blender-related project resources and pipeline work |
| Documentation/ | Architecture, governance, decisions, and work-package documentation |

For the authoritative module boundaries and current work status, refer to the documents under Documentation/.

## Getting started

### Requirements

- Unity **6000.4.11f1**
- Python 3 for the data-generation and validation scripts

### Open the Unity project

1. Clone this repository.
2. Open the repository root using Unity Hub with the Unity version above.
3. Allow Unity to resolve packages and import project assets.
4. Review the project documentation before changing canonical data or generated assets.

### Generate and validate demonstration data

From the repository root:

```bash
python Tools/generate_demo_maps.py --output Data
python Tools/validate_data.py --data Data
```

The installation guide documents optional resolution and seed arguments, Unity synchronization commands, ScriptableObject projection generation, and the current limitations of the loader.

> The data tools can be validated independently, but this does not replace opening and testing the project in the Unity Editor.

## Roadmap

The project is being developed incrementally, with explicit work packages and verification gates.

Broad areas of future work include:

- Validate and stabilize the existing Unity data foundation.
- Establish the spherical world and terrain representation.
- Generate and classify the initial world biomes.
- Audit environment prefabs and assets before deterministic placement.
- Build the autonomous ecosystem and Pokémon simulation.
- Connect exploration and trainer gameplay to the simulated world.
- Profile and optimize against the development machine as systems become measurable.

The near-term environment-placement scope starts with deterministic placement for **Plains** and **Forest**. Desert, Mountains, full tree-canopy systems, streaming, and advanced vegetation optimization are intentionally deferred from that initial scope.

For detailed status, approved decisions, and acceptance criteria, use the project work-package documentation rather than treating this high-level roadmap as a delivery commitment.

## Project workflow

This project uses a documented development workflow:

- Work is organized into scoped work packages.
- Substantial work follows planning and implementation milestones.
- Verification results must be reported honestly as PASS, FAIL, or BLOCKED.
- QA review and project-owner approval are required before a work package is considered accepted.

See [Documentation/00_GOVERNANCE/GIT_WORKFLOW.md](Documentation/00_GOVERNANCE/GIT_WORKFLOW.md).

## Current limitations

This is a work in progress. In particular:

- The repository does not yet demonstrate a complete playable game.
- Unity Editor compilation and Play Mode validation must be completed for the current foundation.
- The initial grid loader supports a limited continuous-grid format; categorical grids, masks, compression, and chunk streaming are not part of the initial implementation.
- Terrain representation and several larger gameplay and simulation systems remain future work.

The goal of this README is to describe the actual state and direction of the project without presenting planned systems as finished features.

---

*Pokémon Ecology is an independent, Pokémon-inspired project and is not affiliated with or endorsed by Nintendo, The Pokémon Company, or Game Freak. Pokémon and related names and assets are the property of their respective owners.*
