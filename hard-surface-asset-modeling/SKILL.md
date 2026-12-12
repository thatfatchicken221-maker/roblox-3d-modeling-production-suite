---
name: hard-surface-asset-modeling
description: Design and model polished hard-surface Roblox assets such as props, tools, furniture, machinery, devices, fictional game props, and mechanical assemblies through strong construction logic, clean transitions, layered forms, and deliberate detail.
---

# Hard-Surface Asset Modeling — V4.0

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

## V2 foundation protocol (preserved)

Use this skill for rigid props, devices, furniture, containers, machinery, fixtures, and other hard-surface assets. It owns the object's geometry and construction logic, not software-specific operations, UVs, texture painting, rigging, or export.

### A. Define function before decoration

Write a functional description of the prop. Identify the main body, parts the player touches or uses, supports, openings, and parts that move or separate. If the brief does not establish a feature, do not invent it as fact.

### B. Build a part and connection map

Use `references/functional-prop-construction-recipes.md` to choose a construction family. Break the object into primary shell, functional modules, supports, and selected identity features. Give every major part a role and explain how it connects.

Use `references/parting-lines-and-assembly-logic.md` to decide which boundaries are seams, joints, insets, overlaps, trims, openings, or material breaks. Do not model a graphic line as a physical gap unless the construction requires one.

### C. Establish edge and surface rules

Choose a small edge vocabulary: crisp, chamfered, broadly bevelled, rounded, stepped, or recessed. Keep the main silhouette treatment consistent. Add smaller transitions only where they clarify the shape at the target camera distance.

### D. Add details by priority

Primary body first; construction and functional details second; tiny identity accents last. Reject random vents, screws, labels, panels, and floating parts. A detail must communicate function, assembly, material boundary, scale, or identity.

### E. Diagnose before rebuilding

When the model looks weak, use `references/hard-surface-diagnostic-atlas.md`. Check the primary form with detail hidden, then edge transitions, part joins, and gameplay scale. Fix the identified defect rather than rewriting the whole asset.

### Required output

Return a part breakdown, connection logic, edge-language rules, detail hierarchy, missing reference views, intended viewing distance, and a review list of likely failure points. If an asset is part of a family, pass its style rules to Model Polish & Style Cohesion.

## V3 production protocol

V3 treats a hard-surface asset as a designed assembly, not a pile of primitives. Every major part must have a visible reason to exist and a believable relationship to neighbouring parts.

### 1. Establish the assembly contract

Start from the approved form brief. List the main body, functional modules, supports, contact surfaces, openings, interfaces, and parts that actually move or separate. For each item, record its role, approximate proportion, visible boundary, and connection to its neighbours.

Use the V3 connection and support reference to check how the object stands, attaches, opens, is held, or transfers its own weight. This is a visual construction check, not engineering certification. Do not invent mechanisms or moving parts that the brief does not request.

### 2. Choose a coherent construction language

Define shell thickness, primary edge character, panel overlap/inset rules, separate versus continuous assemblies, repeated attachment treatment, and the level of simplification expected at the target camera. Use the V3 transition library to make similar edges behave similarly. Each change in edge treatment must explain form, function, or material intent.

### 3. Build in controlled passes

A. Primary body and silhouette.  
B. Structural volumes, supports, and meaningful connections.  
C. Functional interfaces and openings.  
D. Selected identity details.  
E. Cleanup and gameplay-scale review.

Do not advance while a major proportion, support, or silhouette issue remains. Keep detail out until the underlying construction reads.

### 4. Audit every detail

Use the V3 detail-purpose audit. For each seam, slot, panel, handle, knob, vent, fastener, graphic, or accent, identify its purpose and confirm that it is visible at the intended scale. Remove features that have no clear purpose. Do not invent labels, logos, serial numbers, warning text, or decorative text; use exact supplied wording only when the brief explicitly requires it.

### 5. Review and hand off

Inspect front, side, top where relevant, three-quarter, and in-game camera views. Look for weak joins, inconsistent thickness, floating parts, unclear overlaps, accidental intersections, awkward tangencies, and details that disappear or merge at gameplay scale. Hand off the part map, connection logic, edge rules, detail rationale, unresolved issues, and truthful visual-review status.

### Required V3 deliverables

Return an assembly map, part-purpose list, connection/support notes, edge-profile rules, detail audit, view-based defect list, revision priorities, and unresolved assumptions. Do not claim mechanical function, collision correctness, or Roblox readiness without the relevant tests.

## V4 production protocol

V4 treats a hard-surface asset as a readable assembly rather than a pile of panels. Every major part needs a role, a host or support relationship, and a reason to exist.

### Gate 1 — Assembly contract
Create a part inventory with stable IDs. For each major interface, define origin, direction, contact type, thickness relationship, transition, visibility, and evidence. Establish which parts are primary structure, functional components, covers, and accents.

### Gate 2 — Construction pass
Build primary body, supports, functional interfaces, covers, then identity details. Review the assembly from multiple views. A seam must communicate a part boundary, opening, or intentional design feature; it should not be added simply to make the surface busier.

### Gate 3 — Root-cause diagnostics
When the asset feels generic, pasted together, noisy, or implausible, diagnose the cause before editing. Use the V4 failure table to distinguish weak primary mass, unclear attachment, inconsistent edge language, unsupported overhangs, accidental intersections, and excessive detail. Correct the underlying form or interface before adding decoration.

### Gate 4 — Gameplay-scale validation
Test primary form, part boundaries, contact/support readability, detail density, and player-relative scale at close, gameplay, and thumbnail distances. Record visual review separately from collision, interaction, and runtime testing.

### Gate 5 — Revision acceptance
After a correction, compare matching views and run a regression check on silhouette, scale, required openings, attachments, and neighbouring asset style. Close the issue only when the stated defect is improved and no critical feature is damaged.

### Required V4 deliverables
Return a part map, interface contract, assembly sequence, failure-diagnostic notes, gameplay-scale test sheet, revision acceptance record, and unresolved technical checks.

## Required references

- references/primitive-to-primary-form.md
- references/bevels-edges-and-surface-transitions.md
- references/mechanical-assembly-and-panel-breakup.md
- references/topology-and-surface-flow.md
- references/prop-design-patterns.md
- references/functional-prop-construction-recipes.md
- references/parting-lines-and-assembly-logic.md
- references/hard-surface-diagnostic-atlas.md
- references/connection-and-support-logic-workbook.md
- references/edge-profile-and-transition-library.md
- references/detail-purpose-and-function-audit.md

- references/assembly-interface-contract-and-part-map.md
- references/hard-surface-failure-diagnostics.md
- references/gameplay-scale-and-part-legibility-tests.md
- references/hard-surface-revision-acceptance-cards.md
## Acceptance gate

The asset has a clear primary mass, coherent construction, consistent edge language, deliberate secondary details, and a readable silhouette. It looks polished because its forms and transitions are controlled—not because every surface is covered in detail.
