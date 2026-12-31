
# Collaborative Tower Defense

A collaborative, physics-based tower defense game built with **Godot 4** for the OBcade platform.

## About the Game

In this game, the player must protect a central target from an endless stream of incoming entities approaching from multiple directions.

Instead of placing traditional towers or weapons, the player draws physical barriers on the screen to redirect incoming entities and prevent them from reaching the target.

Drawing barriers consumes a limited ink resource, so players must think strategically about where and when to draw. As time passes, the challenge increases, testing the player's ability to manage resources, react quickly, and protect the target.

The game's final visual identity—including the appearance of the incoming entities, protected target, and game world—will be developed collaboratively. Current balls and tower elements are placeholders rather than final artistic decisions.

## Core Gameplay Features

- **Endless enemy spawning:** Entities continuously approach the protected target from different directions.
- **Freehand drawing:** Players draw barriers directly on the screen.
- **Physics-based interactions:** Drawn barriers physically interact with incoming entities and redirect their movement.
- **Limited ink:** Drawing consumes a finite resource, requiring strategic decisions.
- **Increasing difficulty:** The game becomes progressively more challenging as the player survives longer.
- **Survival gameplay:** The objective is to protect the target for as long as possible.

## Responsive Screen Design

The game will support different portrait screen sizes rather than relying on one fixed resolution.

Our intended approach is to use a reference resolution of **1080 × 1920 pixels (9:16)** while allowing the game to scale and adapt to other screen dimensions and aspect ratios.

This includes:

- Scaling and positioning the user interface appropriately.
- Keeping drawing input accurately aligned with the game world.
- Adjusting the playable area and entity spawning positions to the available screen space.
- Maintaining readable text, controls, and gameplay elements.
- Testing on different portrait resolutions, including the actual OBcade display.

The 1080 × 1920 resolution is a provisional reference, not a confirmed hardware requirement. We will verify the actual OBcade display dimensions before final testing.

See [Issue #14 — Responsive Portrait Scaling](https://github.com/Yang-128/Towerdefense-2026/issues/14).

## Development Roadmap

Development is organized into three main phases.

### 1. Designing

Before implementation, we will establish the game's mechanics, visual identity, and user experience.

| Issue | Task |
|---|---|
| #2 | Define core gameplay rules |
| #3 | Establish game identity and visual direction |
| #4 | Design drawing mechanics, ink system, and player experience |

### 2. Implementing

Once the design decisions are established, we will implement the gameplay systems and integrate the visual assets.

| Issue | Task |
|---|---|
| #5 | Implement core physics and incoming entities |
| #6 | Implement freehand drawing and physical barriers |
| #7 | Implement the ink resource system |
| #8 | Implement endless spawning and difficulty progression |
| #9 | Integrate visual assets and user interface |

### 3. Debugging and Testing

After implementation, we will test the game, identify problems, improve performance, and polish the overall experience.

| Issue | Task |
|---|---|
| #10 | Test gameplay and physics |
| #11 | Test performance and fix bugs |
| #12 | Conduct final playtesting and validation |

The project roadmap and initial planning decisions are documented in [Issue #1](https://github.com/Yang-128/Towerdefense-2026/issues/1).

## Team Roles and Collaboration

This is a two-person collaborative project.

**Yang — Gameplay and Technical Development**
- Implement gameplay mechanics and systems.
- Develop physics interactions and drawing functionality.
- Manage the ink resource system and spawning logic.
- Handle technical integration and debugging.

**Oreet — Creative Direction and Visual Design**
- Develop the game's visual identity and artistic direction.
- Design the incoming entities and protected target.
- Create and integrate visual assets and animations.
- Contribute to the overall presentation and user experience.

**Shared Responsibilities**
- Discuss and make important design decisions together.
- Review each other's contributions.
- Test gameplay and identify improvements.
- Assist with implementation and debugging when needed.

## Assignment Requirements

Our development workflow is designed to address the assignment requirements.

| Requirement | Our Approach |
|---|---|
| Team collaboration | Work as a two-person team, sharing responsibilities and helping each other throughout development. |
| GitHub repository | Use GitHub to manage the project, source code, documentation, and collaboration. |
| Version control | Use branches and commits to organize development and track changes. |
| Issues and project planning | Track design decisions, implementation tasks, and debugging through GitHub Issues. |
| Pull requests | Submit changes through focused pull requests to support review and collaboration. |
| Portrait orientation | Design the game primarily for portrait displays, with responsive scaling across different screen sizes. |
| Playable game | Build and test the game on the intended OBcade platform. |

## Rubric Goals

We will use the assignment rubric to guide development and evaluate the final result.

### GitHub and Version Control
Use meaningful commits, organized branches, issues, and pull requests to demonstrate a clear development history and collaborative workflow.

### Presentation and Playability
Create an intuitive interface with readable information, responsive controls, clear gameplay feedback, and a polished overall presentation.

### Game Design and Creativity
Develop an engaging game concept using freehand drawing, physics-based barriers, limited resources, and endless enemy progression.

### Teamwork and Collaboration
Contribute actively to the project, communicate design decisions, review each other's work, and share responsibility for the final product.

### Technical Complexity
Implement physics interactions, collision detection, dynamic spawning, resource management, difficulty progression, and responsive screen behavior.

## Technologies

- **Godot 4:** Game engine.
- **GDScript:** Gameplay programming and game logic.
- **Git and GitHub:** Version control and collaboration.

## Running the Project

1. Install Godot 4.
2. Clone or download this repository.
3. Open the project in Godot.
4. Run the main scene using the Godot editor.

The project is under active development. Some visual elements and gameplay systems may still be placeholders or incomplete.

---

*Built collaboratively by Yang and Oreet.*
