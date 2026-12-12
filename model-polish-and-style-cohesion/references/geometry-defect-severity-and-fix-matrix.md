# Geometry Defect Severity and Fix Matrix — V3

## Purpose
Turn vague polish feedback into a short, prioritised defect register. Fix the cause with the largest impact first.

## 1. Classify severity

| Severity | Meaning | Examples | Response |
|---|---|---|---|
| Critical | Breaks identity or intended use | Missing primary mass, blocked required opening, major scale error | Stop detail work and revise the base form |
| High | Strongly harms readability/construction | Floating major part, broken silhouette, obvious proportion issue | Fix before approval |
| Medium | Visible inconsistency or distraction | Uneven edge language, awkward seam, repeated noise | Fix in the next polish pass |
| Low | Minor close-up issue | Tiny alignment or non-critical transition | Fix only if visible and worthwhile |

Severity depends on asset role and camera distance. A defect on a hero prop may matter more than the same defect on distant scenery.

## 2. Record every issue

| Field | Required note |
|---|---|
| ID | Short unique label |
| View | Exact camera/view where it appears |
| Location | Part or region |
| Symptom | What is visibly wrong |
| Cause hypothesis | Most likely design/construction cause |
| Severity | Critical / High / Medium / Low |
| Proposed fix | One specific change |
| Verification | Matching view to compare after the fix |

Avoid "looks bad" or "needs polish". State the visible symptom.

## 3. Find the root cause

Ask whether the issue comes from the primary mass, unclear connection/overlap, inconsistent edge treatment, a detail that is too small or dominant, a revealing camera angle, or repeated assets that multiply the problem.

Fix the highest-level cause. Do not cover a bad joint with another decorative part.

## 4. Verify the revision

Use the same scale, view, lighting/background, and framing. Confirm the defect is reduced and no new issue was introduced. If evidence is unavailable, mark the fix as proposed rather than verified.

## Output
Return an ordered issue register, root-cause notes, proposed changes, verification evidence, accepted trade-offs, and unresolved defects.
