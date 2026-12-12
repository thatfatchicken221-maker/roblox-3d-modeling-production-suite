# Form Deconstruction Workshop — V2.0

## Goal

Convert a reference image or concept into an ordered set of volumes that can be blocked out and tested. This workshop is deliberately software-agnostic. It describes design decisions, not application commands.

## 1. Identify the object grammar

Before drawing volumes, describe the asset in one sentence:

> A [main mass] with [defining secondary mass], [key opening/attachment], and [distinctive silhouette feature].

Examples:
- A compact storage case with a thick lower body, shallow lid, two front latches, and a broad handle.
- A stylized street kiosk with a tall sign canopy, open service window, deep counter, and narrow supporting frame.
- A rounded creature with a broad head, compact torso, short limbs, and a high curved tail.

If the sentence depends on tiny surface details, simplify the description until it refers to the main shape.

## 2. Build a volume inventory

For each volume, record its role, approximate shape family, relative size, orientation, and connection:

| Part | Role | Shape family | Relative scale | Relationship |
|---|---|---|---|---|
| A | Primary body | Box / cylinder / organic mass | 1.0 U | Main anchor |
| B | Secondary feature | Taper / slab / curve | 0.35 U | Attached to A |
| C | Support | Bar / column / limb | 0.12 U | Connects A and ground |
| D | Opening | Negative space | Defined by A | Cut through A |

This table prevents a common failure: modelling every visible line as a separate object.

## 3. Separate positive and negative forms

Positive forms are the visible solid masses. Negative forms are openings, gaps, cutouts, and spaces between parts.

Record both. A handle is defined as much by the hole inside it as by the material around it. An arch is defined by the opening it frames. A character pose is partly defined by the gaps between limbs.

## 4. Reduce the reference to three passes

**Pass A — Primary mass:** replace the object with 1–3 large volumes.

**Pass B — Secondary structure:** add only the parts needed to explain construction, function, and silhouette.

**Pass C — Identity features:** add the few details that distinguish this design from a generic object.

Do not progress to Pass C until Pass A reads from the target camera.

## 5. Use a view matrix

| View | What it reveals |
|---|---|
| Front | Width, symmetry, main openings |
| Side | Depth, taper, protrusion and balance |
| Top | Footprint, arrangement and spacing |
| Three-quarter | Volume relationships and overlap |
| Gameplay camera | Actual recognition and obstruction |
| Silhouette | Identity without colour or surface treatment |

If only one supplied view exists, mark the missing views as design decisions rather than pretending they are known.

## 6. Build a proportion statement

Describe relationships in plain language before choosing exact dimensions:
- The top mass is approximately half the width of the body.
- The support is thick enough to read from the gameplay camera.
- The opening is wide enough to remain a clear negative shape.
- The tail extends beyond the body without merging into the legs.

Use ratios after the relationships are understood.

## 7. Reject false detail

Do not model a line from a reference as a groove until you know whether it represents a seam, shadow, colour boundary, overlapping component, or illustration mark. A drawn contour is not automatically geometry.

## 8. Deconstruction handoff

Deliver the one-sentence object grammar, volume inventory, positive/negative form map, primary silhouette landmarks, missing-view assumptions, scale reference, and the first blockout test.

## Approval test

A second modeller should be able to build the primary blockout from the deconstruction without guessing which shapes matter most.
