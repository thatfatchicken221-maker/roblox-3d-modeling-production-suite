# Model Critique and Revision Workflow — V2.0

## Goal

Turn subjective feedback into focused geometry improvements. Every revision should address a visible issue, preserve what works, and be checked from the same view.

## 1. Capture a baseline

Record asset version, target scale, camera/view, lighting, intended style, and current known limitations. Capture front, side, three-quarter, silhouette, and in-game context where relevant.

## 2. Classify feedback

Sort comments into:
- Recognition and silhouette.
- Proportion and balance.
- Construction and connections.
- Surface and edge transitions.
- Detail hierarchy.
- Style cohesion.
- Gameplay readability.

Do not treat all feedback as equal. A blocked interaction area matters more than a tiny decorative inconsistency.

## 3. Convert comments into defects

Weak: "The model looks weird."

Useful: "The handle merges into the body in the three-quarter view; increase its separation or change its mounting angle."

A useful defect statement names:
- Visible symptom.
- View where it occurs.
- Likely cause.
- Player/design impact.
- Proposed test.

## 4. Prioritise by impact

Use an impact score:
- **Critical:** identity fails, model obstructs gameplay, or major construction is unreadable.
- **High:** important proportion, silhouette, or connection issue.
- **Medium:** style inconsistency or detail hierarchy issue.
- **Low:** minor cleanup or optional polish.

Fix the highest-impact issue first.

## 5. Use controlled A/B revisions

Change one major factor where practical. Keep the same camera, size, lighting, and background. Compare the same view and state what became better or worse.

Do not keep a revision just because it adds work. Revert changes that weaken identity or readability.

## 6. Review the trade-off

A revision may improve the front view and weaken the side view. Test all required views. Record the trade-off and choose based on the asset's actual use and priority.

## 7. Revision log

~~~text
ASSET / VERSION:
ISSUE:
EVIDENCE VIEW:
PRIORITY:
CHANGE MADE:
EXPECTED IMPROVEMENT:
VIEWS RETESTED:
RESULT:
FOLLOW-UP:
~~~

## 8. Completion rule

A model is ready for visual approval when critical and high-impact issues are resolved, relevant trade-offs are recorded, and it reads at intended gameplay scale. Technical export and in-experience validation remain separate checks.
