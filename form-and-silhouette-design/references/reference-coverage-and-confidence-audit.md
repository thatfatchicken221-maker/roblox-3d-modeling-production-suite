# Reference Coverage and Confidence Audit — V4

## Purpose

Use this audit before committing to a model whose reference set is incomplete, inconsistent, or made from several views. The goal is not to collect the largest number of images. It is to know which design decisions are supported, which are inferred, and which remain unresolved.

## 1. Build a reference register

Create one row per source image or supplied asset:

| Field | Record |
|---|---|
| Reference ID | Short stable name such as REF-01 |
| Intended use | Overall shape, proportion, surface language, construction, scale, or mood |
| View | Front, side, rear, top, three-quarter, close-up, gameplay view, or unknown |
| Visible evidence | Features that can actually be seen |
| Limits | Occlusion, perspective distortion, crop, lighting, stylisation, or missing view |
| Confidence | High, medium, or low |
| Decisions supported | Specific design decisions this source can justify |

Do not silently treat a perspective image as a dimension drawing. Do not infer hidden construction from a single exterior view.

## 2. Separate observation, inference, and unknown

Use three explicit labels:

- **Observed:** directly visible in the supplied reference.
- **Inferred:** a plausible interpretation needed to complete the design.
- **Unknown:** not established by the supplied evidence.

Example:

| Question | Status | Record |
|---|---|---|
| Main body is wider than tall | Observed | Clear in front view |
| Rear panel uses the same edge treatment | Inferred | Rear not shown |
| Interior mechanism exists | Unknown | No internal view |

Only observed information should be presented as a fact about the source. Inferences should be labelled and kept reversible until approved.

## 3. Measure coverage by decision, not image count

For each important decision, ask whether the references adequately cover it:

- Overall silhouette and major mass relationships.
- Width, height, depth, and thickness.
- Attachment locations and contact surfaces.
- Openings, gaps, negative spaces, and clearances.
- Back, underside, and concealed areas that affect construction.
- Intended camera distance and player-relative scale.
- Style, edge character, and detail density.

Mark each as **covered**, **partially covered**, or **not covered**. A missing view is not automatically a blocker; it becomes a blocker when it affects a high-impact design decision.

## 4. Assign confidence and risk

Use this simple decision scale:

| Confidence | Meaning | Action |
|---|---|---|
| High | Multiple clear views or explicit dimensions agree | Proceed |
| Medium | One clear source or a consistent inference | Proceed with a recorded assumption |
| Low | Ambiguous, conflicting, or heavily obscured evidence | Create alternatives or request clarification |

A low-confidence decision with high visual or functional impact must be resolved before detailed modelling. Low-impact uncertainty may be documented and revisited later.

## 5. Resolve conflicting references

Do not average contradictory shapes blindly. First determine whether the images show different versions, different cameras, different scales, or intentional design variants. Record which source governs each decision. If the conflict cannot be resolved, prepare two controlled interpretations and state the trade-off.

## 6. V4 audit output

Deliver a compact evidence sheet containing:
1. Reference register.
2. Observed / inferred / unknown table.
3. Coverage status for each major design decision.
4. Confidence and impact rating.
5. Assumptions that can safely remain provisional.
6. Questions or missing views that block approval.

## Acceptance gate

The design is ready to progress when every high-impact feature has adequate evidence or an explicitly approved assumption. No hidden feature, dimension, logo, text, or mechanism should be invented and then described as reference-accurate.
