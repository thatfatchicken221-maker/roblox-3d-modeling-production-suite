# Revision Regression and Risk Log — V4

## Purpose

Make sure a fix does not create a new problem elsewhere. Every meaningful revision should state the defect being corrected and the other features that may be affected.

## 1. Define the change

Record:
- Revision ID.
- Asset and current version.
- Defect being addressed.
- Root cause.
- Proposed change.
- Views or neighbouring assets affected.
- Expected benefit.

## 2. Predict regressions

Before editing, list what could be damaged by the change:
- Primary silhouette.
- Proportions or player scale.
- Required openings and negative spaces.
- Structural joins and supports.
- Other connected or repeated parts.
- Camera readability.
- Style consistency with the asset family.

This is a targeted checklist, not a demand to re-review every hidden detail after every minor edit.

## 3. Compare under matching conditions

Capture the same view, scale, camera angle, and background before and after. Include any additional view where the change has a secondary effect. State whether the target defect improved and whether a new issue appeared.

## 4. Risk rating

| Risk | Meaning | Response |
|---|---|---|
| High | Could affect identity, access, or a critical connection | Verify before accepting |
| Medium | Could alter local readability or family style | Review affected views |
| Low | Limited cosmetic effect | Record and inspect proportionally |

## 5. Regression log

| Revision | Intended fix | Regression checked | Result | Remaining risk |
|---|---|---|---|---|
| R01 | | | | |
| R02 | | | | |

Do not mark a regression check as passed when no comparable view or relevant evidence exists. Use "not checked" where appropriate.

## 6. Stop conditions

Reopen the design decision when a change:
- Removes a locked identity feature.
- Changes an approved primary proportion.
- Breaks a standard interface or module contract.
- Makes a required route or access space unclear.
- Causes a family-level style conflict.
- Depends on a new, unsupported assumption.

## Acceptance gate

The revision improves its stated target issue, affected critical features remain intact, and all unverified risks are visible in the handoff.
