# Hard-Surface Failure Diagnostics — V4

## Purpose

Diagnose visual and construction problems by their underlying cause. Fix the root form or interface rather than hiding the problem with extra parts.

## Diagnostic table

| Symptom | Likely cause | First correction | Recheck |
|---|---|---|---|
| Asset reads as a plain box | Primary mass has no hierarchy | Establish one dominant mass and a few meaningful secondary masses | Silhouette-only view |
| Parts look pasted on | No attachment or contact logic | Define host surface, overlap, recess, or support | Three-quarter view |
| Seams look random | Part boundaries lack a consistent rule | Align seams with assembly, opening, or shell logic | Front and side views |
| Edges feel inconsistent | Mixed edge language without hierarchy | Define primary, secondary, and protected edges | Asset-family comparison |
| Thin parts vanish | Detail is below useful screen scale | Simplify, enlarge selectively, or remove | Gameplay-distance view |
| Overhang looks unsupported | Visual support is missing or unclear | Clarify mount, bracket, thickness, or deliberate cantilever | Side view |
| Surfaces collide awkwardly | Poor intersection or overlap planning | Rework the joining volumes and visible contour | Close and three-quarter views |
| Too many tiny accents | Detail has no hierarchy | Remove low-value accents and restore quiet areas | Thumbnail view |
| Model feels generic | No specific silhouette or construction signature | Revisit design DNA and required landmarks | Neutral silhouette |
| Repeated parts feel noisy | Every module has equal detail density | Create a focal-to-background hierarchy | Group view |

## Root-cause sequence

For every defect:

1. Describe the visible symptom and the view where it appears.
2. Decide whether the cause is proportion, assembly, edge treatment, detail density, scale, or style mismatch.
3. Identify the smallest structural correction likely to solve it.
4. Change that cause before adding a new decorative element.
5. Compare under the same camera and framing.
6. Record whether the symptom disappeared, reduced, or remained.

## Edge-transition diagnosis

Inspect edges at three levels:

- **Primary edges:** define the overall silhouette and should receive the clearest treatment.
- **Secondary edges:** clarify construction and may be softer or less prominent.
- **Protected edges:** stay crisp because they define a slot, opening, thin flange, or intentional graphic break.

A bevel or rounded transition is not automatically an improvement. If it softens the silhouette, closes a gap, or makes a thin part disappear, reduce or remove it.

## Construction plausibility without overengineering

The goal is readable visual construction, not a mechanically complete engineering model. Add supports and interface details only where they improve the design's logic or satisfy the brief. Do not invent hidden machinery or unsafe real-world mechanisms.

## Acceptance gate

A diagnostic pass is complete when each high-impact issue has a stated cause, a correction, a comparable recheck, and a recorded result. "Added more detail" is not an acceptable root-cause explanation.
