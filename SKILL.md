---
name: game-ui-design
description: Design, critique or implement original game HUDs, menus, inventory, progression screens and interface artwork. Use for game UI art direction, layout exploration, game-specific assets, interaction polish or responsive in-game readability. Exclude ordinary websites, gameplay balance and unrelated game code.
---

# Game UI Design

Design around what the player needs to notice, decide and do. The interface should look like it belongs to this particular world, even with its title covered. Judge craftsmanship by how well that identity survives real play, small sizes and stressful states.

## 1. Read the game and the brief

- [ ] Establish the requested outcome. A critique, concepts, asset prompts, finished artwork and a working overhaul have different deliverables. Stay within the requested scope. Preserve gameplay, saves, input bindings and accessibility behavior unless a change is requested.
- [ ] Inspect the actual art, screen, controls, neighboring states and existing UI resources. Run the game when practical. Identify the camera, pace, mood, platform, supported inputs, smallest viewport and whether play continues behind the UI. For a new game, state assumptions.
- [ ] Write one player question and its first, second and optional reads. Mark areas needed for character movement, targeting, subtitles, hands or scenery. Record what stays visible, what appears on demand and what yields during a collision.
- [ ] Choose relevant precedents from [developer references and screen patterns](references/patterns.md). Pair a player problem with a transferable technique and a reason to adapt it. Keep the game's own silhouettes, symbols and artwork. Consult [the Bastion Rush example](references/bastion-rush.md) for that game or a worked comparison.

## 2. Spread out before choosing

For a new screen or overhaul, sketch three competing compositions with the **same content, viewport and difficult state**. Small annotated wireframes or precise spatial descriptions suffice unless visuals are requested. For a targeted fix, explore alternatives only for the affected component.

1. Start each from a different organizing idea drawn from the fiction or play loop. Change the dominant mass, reading path, anchor positions and use of empty space. If two sketches look identical in silhouette, redraw one.
2. Give each a distinctive motif, material and type treatment, an interaction cue, a narrow-screen adaptation and one tradeoff. Explore a restrained option where typography and space carry the identity. Recoloring one wireframe counts once.
3. Compare all candidates against immediate comprehension, playfield clearance or comparison speed, world fit, input reach, scaling and production cost. Reject any that hide a critical cue or break a required action. State which decision tips the balance.
4. Choose one underlying layout. Borrow compatible strengths with a reason, name what you discarded and resolve conflicts in lighting, geometry or attention. Show the tradeoffs briefly for substantial design work.

Invite the user's ideas and references early when the direction is open. If a substantial redesign hinges on a choice the user wants to make, wait for it while investigating independent issues. Silence does not select a direction. Honor an existing brief or delegated choice and proceed within it.

## 3. Establish a visual system

Specify enough to reproduce the screen on its neighbor. Capture actual palette values and roles, type metrics at target size, anchors, spacing, edge construction, icon treatment, light direction and motion behavior.

| Reject in the finished UI | Design instead |
| --- | --- |
| A stack of dark-slate dashboard cards, equal-weight tiles or a box around every label | Compose one dominant subject, a supporting group and a quiet area. Use alignment, open rows, cut lines and shared backplates. Reserve repeated slots for real comparison or spatial inventory. |
| Identical rounded boxes, pill labels everywhere, generic glass and floating shadows | Derive one edge profile and divider from a world object or graphic tradition. Show which layers overlap, attach or recess. Leave routine controls quieter than the focal frame. |
| Neon gradients, bloom and competing accent colors applied by default | Sample the world, separate values first and assign each signal a job. Reserve the sharpest local contrast for the current priority. Use shape or words alongside color. |
| Emoji as UI icons, mixed stock glyphs, tiny capitals or decorative body type | Design a related set of silhouettes on one optical grid. Preserve text alternatives. Pair expressive headings with readable labels and stable, aligned numerals. |
| Ornamental filler, fake metrics, repetitive bevels and generic motivational copy | Keep only marks that explain grouping, function, place or status. Use specific player verbs, costs and consequences. Protect quiet space around the subject. |

Test the composition with the texture layer off. If hierarchy disappears, repair scale, value and grouping first. Test it again with the title covered. If the interface could belong to any game, strengthen a world-specific structural feature.

## 4. Build and give feedback

- [ ] Reuse strong art already in the game. For missing backgrounds, frames, custom shapes, ornaments, emblems or textures, follow [the AI asset workflow and prompt recipes](references/assets.md). Keep changing text, meters, focus and hit areas live. Use project-native vectors or code for exact geometry.
- [ ] Prove one representative section in its quiet and busiest states before spreading it across screens. Use the project's rendering and component conventions. Use Figma when requested or authorized and useful for an editable design.
- [ ] Define how hover, keyboard or controller focus, press, selection, disabled, busy, success and failure differ where applicable. Keep focus distinct from selection. Align state changes with input and game events. Follow the [interaction and review checklist](references/review.md).
- [ ] Adapt the hierarchy for actual aspect ratios. Reflow secondary information before shrinking critical text or controls. Keep action positions predictable and preserve the route back.

## 5. Review and deliver

For concepts, show the recommendation, supporting tradeoffs, layout, state behavior, asset needs and checks still to run. For implementation, enter through normal controls, inspect real captures, exercise transitions and fix defects within scope. Use the [review checklist](references/review.md) on affected states. Report what changed, evidence, tested sizes and inputs, assumptions and unresolved limitations. Distinguish proposed behavior from verified results.
