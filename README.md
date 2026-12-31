# Collaborative Tower Defense

An endless, physics-based defense game for the OBcade, developed in Godot with Oreet. Incoming entities approach a protected target from multiple directions. Players draw barriers to redirect them before they reach the target. Drawing consumes limited ink.

The visual identity is still in design: “balls” and “tower” are placeholders. Oreet leads the creative direction for the entities, target and world. The team will agree on gameplay rules, visuals and interface before implementation.

## Development hierarchy

Work is organized into three **parent issues**, one for each development phase. Individual work items are **child issues** linked from their parent and back to it. The `[PARENT]` and `[CHILD]` prefixes make the hierarchy visible in the issue list.

| Phase | Parent issue | Child issues |
|---|---|---|
| 1 — Design | [#15 — Design](https://github.com/Yang-128/Towerdefense-2026/issues/15) | [#2 Gameplay rules](https://github.com/Yang-128/Towerdefense-2026/issues/2), [#3 Visual direction](https://github.com/Yang-128/Towerdefense-2026/issues/3), [#4 Drawing and ink experience](https://github.com/Yang-128/Towerdefense-2026/issues/4) |
| 2 — Implementation | [#16 — Implementation](https://github.com/Yang-128/Towerdefense-2026/issues/16) | [#5 Physics and entities](https://github.com/Yang-128/Towerdefense-2026/issues/5), [#6 Drawing and barriers](https://github.com/Yang-128/Towerdefense-2026/issues/6), [#7 Ink system](https://github.com/Yang-128/Towerdefense-2026/issues/7), [#8 Spawning and difficulty](https://github.com/Yang-128/Towerdefense-2026/issues/8), [#9 Visual assets and UI](https://github.com/Yang-128/Towerdefense-2026/issues/9), [#14 Responsive portrait scaling](https://github.com/Yang-128/Towerdefense-2026/issues/14) |
| 3 — Debugging and validation | [#17 — Debugging](https://github.com/Yang-128/Towerdefense-2026/issues/17) | [#10 Gameplay and physics tests](https://github.com/Yang-128/Towerdefense-2026/issues/10), [#11 Performance and bug fixing](https://github.com/Yang-128/Towerdefense-2026/issues/11), [#12 Final playtesting](https://github.com/Yang-128/Towerdefense-2026/issues/12) |

### Phase completion procedure

1. Work on child issues individually, using a focused branch and pull request where code changes are involved.
2. A child issue is closed only after its deliverables are complete, relevant evidence or test results are recorded, and its pull request is merged when applicable.
3. The parent issue remains open while any child issue is open.
4. Close a phase parent only after **all** its child issues are closed and the parent's definition of done is satisfied.
5. Do not start treating the next phase as complete until its own parent and child issues have passed the same process.

Issue #1 records the original planning decision. The parent issues are the phase-level source of truth; child issues are the actionable tasks.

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
