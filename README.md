# Collaborative Tower Defense

An endless, physics-based defense game for the OBcade, developed in Godot with Oreet. Incoming entities approach a protected target from multiple directions. Players draw barriers to redirect them before they reach the target. Drawing consumes limited ink.

The visual identity is still in design: “balls” and “tower” are placeholders. Oreet leads the creative direction for the entities, target and world. The team will agree on gameplay rules, visuals and interface before implementation.

## Development plan

- **Design:** define gameplay, drawing and ink rules, visual identity and interface (#2–#4).
- **Implement:** build physics, drawing, ink, endless spawning and integrate artwork and UI (#5–#9).
- **Debug:** test physics, gameplay, performance and usability; fix and verify bugs (#10–#12).

The initial planning decision is recorded in #1. These are planned features, not a claim that the prototype is complete.

## Assignment requirements

| Requirement | Approach and evidence |
| --- | --- |
| Team of 2–6 | Two-person team: Yang and Oreet. Agree on tasks together and help across roles. |
| Fork the teacher's project | Start from [Mr. Laird's example](https://github.com/jeffaroundtheworld/Towerdefense-2026/); retain the Godot project as the foundation. |
| Invite teacher | Invite `teachermanjeff` as a collaborator; verify the invitation in repository settings. |
| Plan and track work | Use [issues](https://github.com/Yang-128/Towerdefense-2026/issues) for planning, design, implementation and debugging. |
| Portrait OBcade/phone | Configure Godot's viewport and window for portrait play; use responsive portrait scaling, with 1080 × 1920 (9:16) as a provisional reference rather than a fixed resolution. Verify the assignment and OBcade dimensions and test on the target display ([#14](https://github.com/Yang-128/Towerdefense-2026/issues/14)). |

## Responsive display design

The game is planned to scale across portrait screen sizes, with the OBcade as the primary target. Use Godot viewport stretching and anchored UI; keep drawing input and physics in the same coordinate space. Place the target and spawn boundaries relative to the playable area. Test readability, clipping and gameplay at phone and OBcade sizes. The 1080 × 1920 reference is provisional, not a verified hardware requirement. Implementation and validation are tracked in [#14](https://github.com/Yang-128/Towerdefense-2026/issues/14).

## Rubric goals

- **GitHub & version control:** use focused branches, descriptive commits and reviewed pull requests linked to issues.
- **Presentation & playability:** build a readable portrait HUD, clear drawing feedback, restart flow and polished controls; playtest on the target display.
- **Game design & creativity:** combine freehand physics barriers, limited ink and endless incoming entities with a cohesive visual identity.
- **Teamwork & collaboration:** document decisions and responsibilities, review each other's work, and assist outside assigned roles.
- **Technical complexity:** implement collision-based redirection, resource management, spawning and difficulty scaling; test edge cases and performance.

## Roles

- **Yang:** gameplay logic and technical implementation.
- **Oreet:** creative direction, visual identity and assets.
- **Shared:** design decisions, integration, testing, reviews and polish.

## Running the project

Open the project in Godot 4 and run the main scene. The repository currently contains the starting template; the planned mechanics and final art are tracked in the issues above.
