---
name: environment-and-architecture-modeling
description: Model coherent Roblox environments, buildings, rooms, streets, modular architecture, terrain forms, and set pieces using spatial planning, player scale, massing, modular logic, navigability, and composition.
---

# Environment & Architecture Modeling — V4.0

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

## V2 foundation protocol (preserved)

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

## V3 production protocol

V3 makes the player journey the organising structure of every environment. A room or building is not complete because its facade looks detailed; the space must read, connect, and support the intended play.

### 1. Convert the brief into a spatial contract

Record the environment's purpose, mood, player activities, entry and exit points, route sequence, focal destinations, playable boundaries, and expected camera positions. Mark what players can approach, touch, enter, or only see in the distance. Use the V3 layout workbook to make a top-down zone plan before modelling.

Identify the primary route, optional routes, choke points, decision points, dead ends, and sightline targets. Mark gameplay-critical clearance and interaction areas as constraints.

### 2. Establish massing and landmark hierarchy

Create a blockout of floors, walls, ceilings, terrain, platforms, roofs, and major landmarks. Each zone needs a clear identity and a reason to exist. Use a small number of strong landmarks; avoid making every object equally prominent.

Check the environment from the actual player approach, not only from overhead or free-flying views. A focal feature that cannot be seen from the route is not doing its navigation job.

### 3. Build a modular kit with explicit rules

Use the V3 modular connection specification. Define the repeat unit, compatible edges, corner and end pieces, openings, transition pieces, height changes, and allowed variants. Test a small assembly containing a straight run, corner, opening, and transition before expanding the kit.

Do not hide grid or connection problems behind random filler props. Fix the module or document the intentional exception.

### 4. Validate player scale and camera clearance

Use the V3 avatar-scale audit to check doorway access, corridor turns, stair rhythm, headroom, platforms, interaction zones, camera collision risk, and landmark readability. Check representative player positions through the route. Label decorative, non-traversable paths in the handoff.

### 5. Allocate detail by player attention

Prioritise entry points, objectives, route decisions, and focal spaces. Keep transition zones legible and background regions quieter. Review repeated modules as a group; small details that look fine on one module may become visual noise when repeated.

### Required V3 deliverables

Return a top-down spatial plan, route and zone map, massing views, landmark hierarchy, modular-kit contract, avatar-scale and camera-clearance review, detail-density plan, and location-based issue list. State which spaces were only visually reviewed and which were actually walked or tested in the target experience.

## V4 production protocol

V4 validates an environment from the player's route outward. An overhead composition is not sufficient evidence that a space is readable or usable.

### Gate 1 — Route-first plan
Write the intended player journey before detailing. Map entry, route choices, landmarks, interaction spaces, transitions, exits, and inaccessible decorative zones. For each critical position, state what the player should see and understand.

### Gate 2 — Minimum modular assembly
Define the kit's grid, connection faces, standard relationships, openings, transitions, and allowed exceptions. Test a compact assembly containing a straight run, corner, opening, height transition, and end condition before expanding the environment. Correct connection rules rather than hiding mismatches with filler geometry.

### Gate 3 — Player and camera review
Inspect doorways, narrow passages, turns, stairs or ramps, overhead elements, platforms, and camera-near-wall positions. Record clear, constrained, blocked, or unverified. A visual check is not proof of collision, traversal, camera-script, or multiplayer behaviour.

### Gate 4 — Composition scorecard
Score spatial hierarchy, landmark clarity, route readability, player scale, modular coherence, detail distribution, silhouette variety, and visual cohesion. Keep critical route or access failures visible even when other scores are strong.

### Required V4 deliverables
Return a route-first spatial plan, player-position view list, modular-kit contract and seam-test results, clearance/camera casebook, composition scorecard, exception register, and explicit list of checks not performed in the target experience.

## Required references

- references/modular-kit-and-grid-planning.md
- references/architectural-massing-and-facades.md
- references/interior-space-and-player-scale.md
- references/terrain-rocks-and-natural-clusters.md
- references/environmental-composition-and-landmarks.md
- references/level-blockout-and-spatial-flow.md
- references/modular-kit-variation-cookbook.md
- references/environment-detail-density-map.md
- references/environment-layout-and-landmark-workbook.md
- references/modular-architecture-connection-spec.md
- references/player-scale-and-camera-clearance-audit.md

- references/route-first-spatial-validation-workbook.md
- references/modular-kit-integration-and-seam-tests.md
- references/player-clearance-and-camera-casebook.md
- references/environment-composition-review-scorecard.md
## Acceptance gate

The environment has a readable spatial plan, intentional massing, consistent module logic, player-appropriate scale, understandable routes, and distinctive landmarks. The player should be able to read the space before inspecting its small details.
