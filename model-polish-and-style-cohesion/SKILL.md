---
name: model-polish-and-style-cohesion
description: Review and refine Roblox 3D models through detail hierarchy, geometric storytelling, style cohesion, gameplay-scale readability, visual defect detection, and evidence-based quality gates.
---

# Model Polish & Style Cohesion — V4.0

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

## V2 foundation protocol (preserved)

Use this skill after a model or asset family has a stable primary form. It is the final geometry-design reviewer, not a substitute for technical export validation, UV/material work, or Roblox runtime testing.

### A. Establish family rules

Use `references/asset-family-style-guide-template.md` to record shared shape language, edge treatment, proportions, thickness logic, detail density, repeated motifs, and allowed exceptions. Compare related assets side by side. Cohesion means shared design rules, not identical silhouettes.

### B. Critique with evidence

Use `references/model-critique-and-revision-workflow.md` to convert vague comments into specific defects. Capture the same view before and after. Prioritise recognition, silhouette, proportion, connection logic, surface quality, and style fit—in that order unless a gameplay obstruction is more urgent.

### C. Allocate details to the camera

Use `references/camera-distance-and-detail-budget-workshop.md` with the V1 Roblox readability guide. Classify each asset by role and test close, normal, far, and thumbnail views as relevant. Review one copy and a realistic repeated group; detail that works once may become noise when repeated.

### D. Run a remove / clarify / harmonise pass

- **Remove:** random greebles, unsupported details, accidental overlaps, and invisible geometry.
- **Clarify:** weak silhouettes, confusing connections, thin parts, and ambiguous negative spaces.
- **Harmonise:** edge character, thickness, proportion families, and detail density across the asset set.

### E. Record the result honestly

Distinguish visual review from technical validation. A model is not proven Roblox-ready by a clean render or a completed checklist alone. Record untested conditions and unresolved defects.

### Required output

Return a family style sheet, defect list with severity, close/normal/far camera review, recommended revisions in priority order, accepted trade-offs, and an explicit visual-review status.

## V3 production protocol

V3 turns polish into an evidence-based review loop. Identify the highest-impact defect, explain why it matters, and verify the correction in the same view. More detail is never the default solution.

### 1. Establish review conditions

Record asset purpose, importance, target scale, expected camera distance, lighting/background context, and related assets. Compare like with like: use consistent framing, camera angle, and scale for before/after reviews.

### 2. Audit the asset in priority order

1. Recognition and primary silhouette.
2. Proportion, balance, and scale.
3. Structural clarity and part connections.
4. Edge and surface transition consistency.
5. Secondary-form hierarchy.
6. Tertiary detail and cleanup.
7. Fit with the wider asset family.

Use the V3 defect-severity matrix to classify issues by gameplay impact and visual prominence. Fix the root cause rather than masking it with another part.

### 3. Compare the asset family

Use the V3 style-consistency matrix to compare proportion families, edge language, thickness, shape vocabulary, detail density, and repeated motifs. Record deliberate exceptions and their reasons. Do not force unique hero assets into identical geometry.

### 4. Run remove, clarify, harmonise, and verify

- **Remove:** meaningless decoration, unsupported text, floating parts, accidental noise, and details that vanish.
- **Clarify:** weak silhouettes, unclear connections, cramped openings, or ambiguous overlaps.
- **Harmonise:** inconsistent edges, thickness, proportion logic, and repeated asset treatment.
- **Verify:** compare before/after views under matching conditions and check that the intended issue is actually improved.

### 5. Produce an honest handoff

Use the V3 evidence template. Separate design review, visual inspection, application-level checks, and in-experience tests. Record what was seen, what was changed, what remains uncertain, and which checks were not performed. Never convert a clean render into a claim of Roblox readiness.

### Required V3 deliverables

Return a severity-ranked issue register, family consistency sheet, before/after evidence references where available, ordered fix list, accepted trade-offs, unresolved risks, and final status with explicit test coverage.

## V4 production protocol

V4 turns visual polish into a documented review and release decision. A high average score must never hide a critical failure.

### Gate 1 — Evidence-backed scorecard
Score identity, proportion, construction, detail hierarchy, surface quality, camera readability, style fit, and revision quality. Attach a view or observation to each score. Add a separate severity rating for critical, major, minor, and polish issues.

### Gate 2 — Asset-family contract
Write the rules that should be shared across the set: proportion language, edge character, thickness, support logic, detail density, repeated motifs, and text/graphic policy. Record deliberate exceptions so cohesion does not force every asset into the same silhouette.

### Gate 3 — Revision and regression
For each change, identify the root defect, proposed fix, expected benefit, and features at risk. Compare matching before/after views and inspect the affected silhouette, openings, joins, scale, and family style. Mark unchecked risks as unverified, not passed.

### Gate 4 — Honest release handoff
Separate design review, visual inspection, authoring-application check, technical validation, and Roblox in-experience test. State exactly what was tested, under which conditions, and what remains outstanding. A clean render does not prove runtime readiness.

### Required V4 deliverables
Return the evidence-based scorecard, severity-ranked defect list, family style contract, revision/regression log, accepted trade-offs, test coverage record, and final status: approved for next workflow, visually approved, conditionally approved, hold, or not validated.

## Required references

- references/detail-hierarchy-and-frequency.md
- references/material-breakup-through-geometry.md
- references/model-review-and-defect-catalogue.md
- references/roblox-readability-and-visual-budget.md
- references/portfolio-quality-final-pass.md
- references/asset-family-style-guide-template.md
- references/model-critique-and-revision-workflow.md
- references/camera-distance-and-detail-budget-workshop.md
- references/geometry-defect-severity-and-fix-matrix.md
- references/asset-family-style-consistency-matrix.md
- references/final-review-evidence-and-handoff-template.md

- references/evidence-based-visual-review-scorecard.md
- references/asset-family-style-contract-workbook.md
- references/revision-regression-and-risk-log.md
- references/release-handoff-and-test-coverage-record.md
## Acceptance gate

The model reads at the intended scale, has consistent geometry language, contains no distracting construction defects, uses details with a purpose, and fits the surrounding game art direction. Record unresolved issues instead of calling an unverified model finished.
