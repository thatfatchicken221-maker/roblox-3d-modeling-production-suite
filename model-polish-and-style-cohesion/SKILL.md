---
name: model-polish-and-style-cohesion
description: Review and refine Roblox 3D models through detail hierarchy, geometric storytelling, style cohesion, gameplay-scale readability, visual defect detection, and evidence-based quality gates.
---

# Model Polish & Style Cohesion — V1.0

## Mission

Make a model feel complete, coherent, and intentional. This skill reviews the quality of geometry and the consistency of an asset set. It is not a UV, material-authoring, rigging, animation, or export skill.

Polish is not the same as adding more detail. It is the disciplined removal of weak decisions, inconsistent forms, accidental geometry, and visual noise.

## Phase 1 — Understand the target

Record the asset's role, focal importance, target camera distance, intended scale, visual style, and neighbouring assets. Identify which parts should attract attention and which should remain quiet.

## Phase 2 — Audit the detail hierarchy

Review:
- Primary forms: overall mass and recognition.
- Secondary forms: construction, function, and structure.
- Tertiary forms: small accents and surface breaks.

Check that primary forms dominate. Secondary forms should clarify the design; tertiary details should not compete with the silhouette or focal point.

## Phase 3 — Add geometric storytelling

Use shape and construction to communicate:
- How an object is held, opened, mounted, carried, or used.
- Where it touches the ground or another object.
- Which pieces are structural versus decorative.
- Whether a form is soft, rigid, heavy, fragile, manufactured, grown, or worn.
- Which parts are old, repaired, reinforced, or custom-built—when the brief supports that story.

Do not add arbitrary scratches, labels, bolts, pipes, vents, or panels as generic "detail".

## Phase 4 — Check consistency across an asset set

Compare models side by side. Look for:
- Shared scale assumptions.
- Similar bevel and corner language.
- Consistent thickness and support logic.
- Compatible silhouette complexity.
- Repeated design motifs used with restraint.
- Similar detail density for assets with similar importance.
- A coherent balance of rounded and angular forms.

Do not force every model into identical geometry. Style cohesion comes from shared rules, not copy-pasted shapes.

## Phase 5 — Find visual defects

Inspect for:
- Accidental intersections and visible gaps.
- Floating details without a connection.
- Inconsistent panel thickness.
- Unsupported overhangs or visually impossible supports.
- Awkward tangencies where two outlines nearly touch.
- Unintentional symmetry or asymmetry.
- Inconsistent edge softness.
- Repeated micro-details that create noise.
- Silhouette breaks that look accidental.
- Parts that disappear at gameplay distance.
- Forms that look detached because their connection is unclear.

## Phase 6 — Review in context

Inspect the model in a neutral view and in the intended Roblox scene. Review against a player/avatar scale reference. Check the model against the real camera distance and background. A beautiful close-up can become unreadable in gameplay.

## Phase 7 — Prioritise revisions

Fix issues in this order:
1. Recognition and primary silhouette.
2. Proportion and mass distribution.
3. Major construction and connection logic.
4. Secondary form hierarchy.
5. Edge and surface transition consistency.
6. Tertiary detail.
7. Minor cleanup.

Do not spend time polishing tertiary detail while a primary proportion problem remains.

## Required references

- references/detail-hierarchy-and-frequency.md
- references/material-breakup-through-geometry.md
- references/model-review-and-defect-catalogue.md
- references/roblox-readability-and-visual-budget.md
- references/portfolio-quality-final-pass.md

## Acceptance gate

The model reads at the intended scale, has consistent geometry language, contains no distracting construction defects, uses details with a purpose, and fits the surrounding game art direction. Record unresolved issues instead of calling an unverified model finished.
