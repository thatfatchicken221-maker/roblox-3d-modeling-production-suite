---
name: hard-surface-asset-modeling
description: Design and model polished hard-surface Roblox assets such as props, tools, furniture, machinery, devices, weapons-as-game-fiction props, and mechanical assemblies through strong construction logic, clean transitions, layered forms, and deliberate detail.
---

# Hard-Surface Asset Modeling — V1.0

## Mission

Create hard-surface models that feel designed, constructed, and visually intentional. This skill focuses on geometry decisions and form construction—not on software-specific shortcuts or the Blender production pipeline.

The asset should communicate what it is, how its parts relate, and which features matter. Avoid randomly stacking panels, bolts, bevels, and glowing elements.

## Phase 1 — Define the construction

Before modelling, identify:
- Main body and its dominant form.
- Functional parts such as grips, doors, lids, barrels, screens, feet, supports, hinges, or controls.
- Structural supports and contact surfaces.
- Part boundaries that should be visible.
- Areas that need smooth transitions versus crisp breaks.
- Viewing distance and the features that must remain readable.
- The target style: realistic, stylized, low-poly, chunky, clean, industrial, toy-like, or another described direction.

Do not invent extra mechanical functions just to make an asset look complicated.

## Phase 2 — Build the primary mass

Establish the main volume before panels and surface details. Check:
- Overall proportions.
- Thickness and structural plausibility.
- Corner radii and edge character.
- Part orientation and alignment.
- Whether the asset looks stable when placed in the world.
- Whether the silhouette reads from multiple views.

Use large bevels or softened transitions only where they support the form language. A bevel is not a substitute for a well-designed profile.

## Phase 3 — Construct the assembly

Break the asset into meaningful sub-forms:
- Main shell or chassis.
- Secondary modules.
- Supports and connection points.
- Functional openings and interfaces.
- Removable or contrasting panels.
- Small details that explain use or scale.

Every part needs a reason: structure, function, material change, assembly logic, interaction, or visual identity. If it has no role, question whether it belongs.

## Phase 4 — Control edge transitions

Choose edge treatment deliberately:
- Crisp edge: communicates a sharp break or manufactured corner.
- Small chamfer: catches light and separates adjacent planes.
- Broad bevel: communicates a rounded, friendly, worn, or manufactured edge.
- Fillet-like transition: blends connected surfaces.
- Stepped transition: separates layered shells or inset details.

Keep transitions consistent across related parts. Avoid tiny bevels on every edge when the intended style relies on bold, readable planes.

## Phase 5 — Add secondary construction

Use seams, inset panels, vents, handles, fasteners, rails, grips, or joints only when they explain construction or use. Keep their scale consistent. Place details along logical axes and ensure panel thickness and overlap are believable at the chosen art style.

## Phase 6 — Add tertiary details selectively

A detail must serve at least one purpose:
- Function or affordance.
- Material or manufacturing language.
- Scale cue.
- Silhouette recognition.
- Focal emphasis.
- Storytelling or world identity.

Avoid random greebles, meaningless labels, impossible floating pieces, inconsistent screws, decorative holes, and repeated micro-detail that becomes noise.

## Phase 7 — Review the asset

Inspect front, side, top, and three-quarter views. Then view it at gameplay scale. Check:
- No accidental intersections or gaps.
- No unsupported floating details.
- No inconsistent thickness.
- No distracting shading breaks caused by poor surface transitions.
- No fragile geometry that is invisible at the target distance.
- No functional feature hidden by decoration.
- No unnecessary complexity.

## Required references

- references/primitive-to-primary-form.md
- references/bevels-edges-and-surface-transitions.md
- references/mechanical-assembly-and-panel-breakup.md
- references/topology-and-surface-flow.md
- references/prop-design-patterns.md

## Acceptance gate

The asset has a clear primary mass, coherent construction, consistent edge language, deliberate secondary details, and a readable silhouette. It looks polished because its forms and transitions are controlled—not because every surface is covered in detail.
