---
name: stylized-organic-modeling
description: Design and model stylized characters, creatures, plants, and organic Roblox assets using proportion abstraction, anatomy landmarks, appealing silhouettes, volume flow, controlled asymmetry, and coherent low-poly or smooth surface rhythm.
---

# Stylized & Organic Modeling — V4.0

## Mission

Create appealing organic forms without losing structure, readability, or style consistency. This skill covers stylized characters, creatures, plants, food-like forms, natural props, and other non-mechanical assets.

Stylization is deliberate abstraction. Do not simply remove polygons from a realistic object; decide which forms, proportions, and landmarks carry its identity.

## Phase 1 — Establish the style

Record:
- Character, creature, plant, or object role.
- Personality, mood, and intended player relationship.
- Target camera distance and expected viewing angle.
- Existing character/environment style.
- Desired surface language: rounded, angular, faceted, soft, chunky, elegant, cute, eerie, or another specific direction.
- Which anatomical or organic landmarks must remain recognisable.

Use supplied references to establish design principles. Do not invent anatomy or features that change the character's intended identity without direction.

## Phase 2 — Design proportions and landmarks

Start with the major masses and their relationships. For characters, this may include head, torso, pelvis, limbs, hands, and feet. For creatures, include torso, head, neck, tail, limbs, wings, horns, or other defining structures as relevant. For plants, include stem, trunk, canopy, leaf masses, and roots where visible.

Choose a deliberate exaggeration strategy:
- Larger head or eyes for friendly readability.
- Broader body masses for weight and stability.
- Longer limbs for agility or elegance.
- Oversized hands, feet, ears, horns, or tails for silhouette identity.
- Simplified joints where tiny anatomy would disappear at gameplay scale.

Exaggeration must be consistent with the intended design, not random.

## Phase 3 — Build connected organic volumes

Construct major masses first and inspect how they connect. Avoid forms that look like disconnected balls unless the style intentionally uses toy-like segmentation.

Check:
- Clear volume transitions.
- Joint placement and limb attachment.
- Smooth or deliberate angular flow.
- Weight distribution and contact with the ground.
- Visible overlap where forms join.
- Readable negative spaces between limbs, tail, ears, and body.
- No accidental intersections that create confusing contours.

## Phase 4 — Control surface rhythm

Choose whether the model uses:
- Broad smooth planes.
- Large low-poly facets.
- Rounded, toy-like transitions.
- Tapered forms.
- Layered leaf or feather masses.
- A hybrid style with clear rules.

Keep facet sizes and curvature changes coherent. Avoid random polygon noise, inconsistent smoothness, or detail that disappears from the intended camera distance.

## Phase 5 — Design face and identity features

For characters and creatures, prioritise the features that communicate identity:
- Head silhouette.
- Eye spacing and orientation.
- Mouth or muzzle shape.
- Brow, ear, horn, crest, or hair mass.
- Major markings represented as form only when geometry is appropriate.

Do not add tiny facial geometry if the game camera cannot show it. A few well-placed landmarks are often stronger than many small parts.

## Phase 6 — Model plants and natural organic assets

Build the trunk/stem and main mass distribution before leaves, petals, or small branches. Use varied but related sizes and directions. Avoid identical repeated lobes or leaves that create a mechanical appearance. Keep the outer silhouette intentional.

## Phase 7 — Review from gameplay scale

Inspect front, side, three-quarter, and target camera views. Check:
- Character identity at thumbnail scale.
- Major proportions and pose-readiness without adding rigging.
- Joint and attachment clarity.
- Ground contact and balance.
- Surface rhythm.
- Whether forms remain distinct from the background.
- Whether details remain visible at real gameplay size.

## V2 foundation protocol (preserved)

Use this skill for stylized characters, creatures, plants, foliage, organic props, and non-mechanical forms. It owns proportion, organic volume, appendage design, surface rhythm, and silhouette—not rigging, deformation setup, animation, or texture authoring.

### A. Define identity before anatomy detail

Write a one-sentence description of the character or organic asset's role, body plan, main proportion, and signature feature. Use `references/character-form-deconstruction-workbook.md` to create a mass inventory and select a small number of identity landmarks.

Do not add anatomy or features that change the supplied design's identity without evidence or approval.

### B. Build the connected volumes

Establish primary body masses and attachment points. Check how head, torso, limbs, tail, shell, leaves, stems, or other forms transition. Use connected visual logic even when the art style deliberately uses segmented or toy-like pieces.

### C. Design appendages deliberately

Use `references/creature-appendage-and-attachment-design.md` for tails, wings, ears, horns, fins, crests, shells, and other extensions. Each appendage needs a clear origin, direction, thickness progression, and silhouette role. Review it from three-quarter and gameplay views to catch tangencies.

### D. Choose one surface family

Use the V1 low-poly surface guide together with `references/organic-surface-and-facet-recipes.md`. Decide whether the asset uses broad smooth volumes, large planar facets, layered masses, tapered forms, or a controlled hybrid. Facets should follow the direction of the form rather than appear random.

### E. Test identity at gameplay size

Review neutral pose or growth form, front/side/three-quarter, silhouette-only, thumbnail, and actual camera distance. Simplify features that vanish, but preserve the landmarks that establish identity.

### Required output

Return body/organic plan, proportion strategy, mass inventory, appendage attachment map, surface-family rules, silhouette checks, and features simplified for gameplay distance. State clearly when rigging or deformation work is outside this skill's scope.

## V3 production protocol

V3 treats stylisation as a consistent system of proportion, volume flow, and feature priority. The goal is an intentional character or organic asset, not a generic smooth shape or noisy low-poly approximation.

### 1. Define the identity anchors

Write a short identity statement and select a small set of features that must remain recognisable. These may include head-to-body ratio, body plan, posture, signature appendage, canopy outline, or distinctive organic cluster. Separate reference-observed anatomy from artistic interpretation.

Use the V3 identity worksheet to decide which landmarks carry recognition at the actual camera distance. Do not add features that change the subject's identity without instruction.

### 2. Build a connected volume plan

List the primary masses and their attachment zones. For each connection, define origin, direction, thickness, taper, overlap, and intended contour. Use the V3 volume-flow atlas to prevent disconnected-looking parts, accidental tangencies, and abrupt thickness changes.

For characters and creatures, inspect how head, torso, limbs, tail, wings, horns, ears, or shell relate as one readable silhouette. For plants, inspect trunk/stem, canopy, leaf groups, and roots as a coherent growth structure.

### 3. Choose one surface family

Select a clear surface language: broad smooth masses, deliberate planar facets, layered forms, tapered forms, or a controlled hybrid. Facets should follow the volume direction. Do not add random surface noise to make a model appear finished.

### 4. Compose repeated organic forms

For foliage, hair-like masses, petals, scales, feathers, or other repeated forms, use the V3 cluster recipes. Establish a dominant flow, vary size and angle within a controlled range, leave intentional negative spaces, and avoid identical copy-paste rhythm. Repeated forms should read as a designed group from gameplay distance.

### 5. Test identity before polish

Review front, side, three-quarter, silhouette-only, thumbnail, and gameplay-camera views. Check ground contact, balance, attachment clarity, and which features disappear at distance. Simplify low-value details while protecting identity anchors.

### Required V3 deliverables

Return an identity statement, landmark priority list, mass and attachment map, proportion strategy, surface-family rules, cluster plan where relevant, camera-view critique, and list of simplified or omitted features. State clearly when rigging, deformation, animation, or texture authoring is outside this skill's scope.

## V4 production protocol

V4 protects identity while controlling connected volumes, repeated forms, and surface rhythm. Stylisation must be deliberate and consistent rather than noisy or generic.

### Gate 1 — Identity map
Write an identity statement and map the subject's key landmarks, proportion relationships, attachment zones, and contact areas. Mark each feature as required, simplifiable, optional, or excluded. Separate visible reference evidence from inferred anatomy or growth structure.

### Gate 2 — Connected-volume review
For each major appendage or mass, define origin, direction, root thickness, taper, overlap, and intended contour. Diagnose detached-looking parts, abrupt thickness changes, accidental intersections, missing negative spaces, and near-tangencies before surface polish.

### Gate 3 — Surface and cluster system
Choose one dominant surface family: broad smooth volumes, deliberate facets, layered masses, tapered forms, or a controlled hybrid. For repeated organic details, define growth flow, size and angle ranges, spacing, overlap, and quiet areas. Variation should support a parent rhythm rather than look random.

### Gate 4 — Identity acceptance
Run the V4 test cards for silhouette identity, connected volumes, balance/contact, surface-family consistency, and gameplay-distance readability. After a major proportion change, repeat the identity comparison from the same views.

### Required V4 deliverables
Return an identity-landmark map, proportion audit, attachment diagnostics, surface-rhythm rules, cluster variation sheet where relevant, multi-view test results, and a list of technical work such as rigging or deformation that remains outside this skill.

## Required references

- references/stylized-character-proportions.md
- references/organic-form-and-anatomy-abstraction.md
- references/creature-and-fantasy-form-design.md
- references/foliage-and-natural-asset-clusters.md
- references/low-poly-surface-rhythm.md
- references/character-form-deconstruction-workbook.md
- references/creature-appendage-and-attachment-design.md
- references/organic-surface-and-facet-recipes.md
- references/organic-volume-flow-and-junction-atlas.md
- references/character-identity-and-feature-priority-workbook.md
- references/foliage-and-organic-cluster-composition-recipes.md

- references/identity-landmark-and-proportion-audit.md
- references/organic-volume-attachment-diagnostics.md
- references/surface-rhythm-and-variation-workbook.md
- references/organic-model-acceptance-test-cards.md
## Acceptance gate

The model has an intentional silhouette, coherent proportions, readable organic landmarks, controlled volume transitions, and a consistent surface language. It should feel stylized by design, not unfinished through lack of detail.
