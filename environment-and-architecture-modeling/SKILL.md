---
name: environment-and-architecture-modeling
description: Model coherent Roblox environments, buildings, rooms, streets, modular architecture, terrain forms, and set pieces using spatial planning, player scale, massing, modular logic, navigability, and composition.
---

# Environment & Architecture Modeling — V2.0

## Mission

Create environments that feel like coherent places rather than collections of unrelated assets. This skill owns spatial form, architectural massing, room proportions, modular construction logic, terrain shapes, and environmental landmarks.

Model for the player's experience: where they move, what they notice, what they understand, and what spaces feel distinct.

## Phase 1 — Define the place

Record:
- Environment type, theme, mood, and time/lighting context.
- Player route and important gameplay spaces.
- Camera perspective and typical viewing distance.
- Main landmarks and points of orientation.
- Required rooms, paths, entry points, and interaction spaces.
- Existing environment style and asset scale.
- Which areas are background scenery and which are playable.

Do not build inaccessible detail with the same priority as a focal area. Identify what players can approach, touch, enter, or see from a distance.

## Phase 2 — Plan the spatial structure

Create a simple top-down plan or spatial diagram. Define:
- Main route and alternate paths.
- Room or zone boundaries.
- Entry and exit relationships.
- Sightlines and focal destinations.
- Player clearance and interaction areas.
- Height changes, platforms, stairs, ramps, and vertical landmarks.
- Areas intentionally blocked from navigation.

Keep the path understandable without making every space identical. Use framing, lighting context, scale, and unique forms to guide the player.

## Phase 3 — Establish architectural massing

Build large volumes first:
- Building footprint.
- Floor-to-floor relationships.
- Roof profile.
- Major façade divisions.
- Window and opening rhythm.
- Structural supports.
- Large overhangs, balconies, arches, pillars, and stairs.

Use a consistent proportion system. Openings should relate to surrounding wall thickness; pillars should feel appropriate to the mass they support; roofs should have a clear relationship to the building footprint.

## Phase 4 — Create modular logic

Design a kit around repeated dimensions and compatible connection points. Define:
- Common wall and floor module sizes.
- Corner, end, and transition pieces.
- Door and window openings.
- Pillars, trim, stairs, railings, and roof modules.
- Reusable façade patterns.
- Rules for variation without breaking alignment.

Modularity should simplify construction while preserving variety. Avoid visible repetition caused by identical windows, roof segments, or wall patterns placed without rhythm.

## Phase 5 — Model interiors for player scale

Check room height, corridor width, doorway clearance, furniture scale, stair rhythm, and camera movement. Use a Roblox character or known avatar reference when deciding proportions.

Place large furniture and structural masses before small décor. Protect navigation and interaction areas. Avoid blocking a route with a visually attractive but oversized prop.

## Phase 6 — Shape terrain and natural transitions

Use terrain forms to support the environment's composition:
- Large slope and elevation first.
- Mid-size ridges, banks, cliffs, and platforms second.
- Rocks, plants, and surface accents last.

Avoid noisy terrain with no large-scale direction. Cluster natural forms with variation in size and angle, but keep a consistent overall language.

## Phase 7 — Compose landmarks and visual rhythm

Create one or a few strong landmarks per important zone. Use changes in height, silhouette, colour grouping, framing, and spacing to make areas distinguishable. Repeat motifs to establish identity, then introduce controlled variation.

## Phase 8 — Review the space

Inspect from player eye height and the actual game camera. Check:
- Route clarity.
- Sightline and landmark visibility.
- Scale consistency.
- Collision/navigation implications.
- Repetition and modular seams.
- Overly dense or empty regions.
- Whether background forms distract from playable spaces.
- Whether focal spaces are visually distinct.

## V2 production protocol

Use this skill for rooms, buildings, streets, modular architecture, playable spaces, natural set pieces, and cohesive environment structures. Prioritise player navigation and spatial composition before façade decoration.

### A. Plan the player journey through space

Use `references/level-blockout-and-spatial-flow.md` to define entry, activity zones, transitions, landmarks, alternate routes, and exits. Create a top-down relationship sketch and identify the likely camera views. Separate playable space from background scenery.

### B. Greybox the major masses

Build floor, wall, ceiling, platform, roof, terrain, and landmark volumes. Walk the layout at Roblox avatar scale. Check turning space, door/corridor clearance, interaction zones, sightlines, and camera obstructions before detailing.

### C. Design a complete modular kit

Use existing V1 modular-kit guidance, then `references/modular-kit-variation-cookbook.md` to define connection units, corners, openings, roof transitions, and controlled variants. Test a small sample build before expanding the kit. Do not solve every gap with a random filler prop.

### D. Control the visual density

Use `references/environment-detail-density-map.md` to assign focal, playable-support, atmospheric, transition, and quiet zones. A hero entrance may warrant more refinement than distant background buildings. Repetition multiplies detail and visual noise.

### E. Review in the actual route and camera

Inspect important player positions, not only a free-flying overview. Confirm that landmarks guide rather than compete, entrances are legible, and set dressing does not obstruct movement. Record issues by location and view.

### Required output

Return a spatial plan, player route, zone purpose list, massing and landmark plan, modular-kit contract, detail-density map, avatar-scale checks, and unresolved navigation questions. Mark decorative-only regions clearly so they are not overbuilt.

## Required references

- references/modular-kit-and-grid-planning.md
- references/architectural-massing-and-facades.md
- references/interior-space-and-player-scale.md
- references/terrain-rocks-and-natural-clusters.md
- references/environmental-composition-and-landmarks.md
- references/level-blockout-and-spatial-flow.md
- references/modular-kit-variation-cookbook.md
- references/environment-detail-density-map.md

## Acceptance gate

The environment has a readable spatial plan, intentional massing, consistent module logic, player-appropriate scale, understandable routes, and distinctive landmarks. The player should be able to read the space before inspecting its small details.
