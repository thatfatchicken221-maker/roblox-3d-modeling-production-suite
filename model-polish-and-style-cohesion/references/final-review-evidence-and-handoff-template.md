# Final Review Evidence and Handoff Template — V3

## Purpose
Make the final modelling handoff clear about what exists, what has been inspected, and what remains unverified.

## 1. Separate review layers

| Layer | What it can establish | What it cannot establish by itself |
|---|---|---|
| Design review | Brief fit, proportion, silhouette, style | That geometry exists in the target application |
| Visual inspection | Visible form, joins, detail, camera readability | Collision, runtime behaviour, export integrity |
| Application check | File opens and model displays in authoring tool | In-game behaviour under real conditions |
| Experience test | Player scale, camera, route, interaction in target experience | Unchecked performance or all device configurations |

Only report checks actually performed.

## 2. Capture comparable evidence

For before/after comparisons, preserve the same view and camera angle, object scale and framing, background/environment context, distance category, and a clear pointer to the issue being evaluated.

Useful evidence views include front, side, three-quarter, gameplay camera, thumbnail, and asset-family comparison. Use only those relevant to the asset.

## 3. Handoff template

### Asset
- Name and intended role:
- Project/style family:
- Target scale and camera:
- Supplied references:

### Design and modelling
- Approved design direction:
- Main forms:
- Important connections:
- Selected details and why:
- Deliberately omitted features:

### Review
- Critical/high issues:
- Medium/low issues:
- Before/after evidence:
- Accepted trade-offs:
- Unresolved assumptions:

### Validation
- Design review:
- Visual inspection:
- Application open/display check:
- In-experience scale/camera check:
- Other tests performed:
- Tests not performed:

### Final status
Choose one and explain:
- Draft: major design decisions remain.
- Modelled: a 3D asset exists, but review is incomplete.
- Visually reviewed: the listed views were inspected.
- Application checked: it was opened and inspected in the target authoring application.
- Experience tested: the specified in-game checks were actually performed.

Do not use "finished", "perfect", or "Roblox-ready" as a substitute for evidence.

## 4. Final handoff discipline

List the next action, not just the remaining problem. "Rework the doorway width, then repeat the avatar-scale camera view" is more actionable than "fix scale".

A clean handoff should let another creator continue without guessing what changed or what remains uncertain.
