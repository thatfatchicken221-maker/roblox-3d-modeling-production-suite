# Camera Distance and Detail Budget Workshop — V2.0

## Goal

Decide which geometry deserves time based on what players actually see. Use the camera and screen-space importance of an asset rather than a universal polygon or detail target.

## 1. Establish viewing conditions

Record:
- Common camera distance.
- Typical screen size.
- Whether the camera moves around the asset.
- Whether players inspect it closely.
- Whether it appears in an inventory/icon.
- Whether many copies are visible at once.
- Whether it is a gameplay-critical target.

## 2. Detail priority matrix

| Asset/view role | Geometry priority |
|---|---|
| Close-up hero prop | Clean transitions and distinct secondary construction |
| Normal gameplay prop | Strong silhouette and key functional features |
| Small collectible | One or two enlarged identity landmarks |
| Distant building | Roofline and major mass only |
| Repeated foliage | Readable cluster silhouette with restrained internal detail |
| Background set dressing | Broad shapes and low complexity |
| Interactive control | Shape and contact area must be easy to identify |

## 3. Screen-space test

If a part occupies only a few pixels at normal view, ask whether it still contributes. If it disappears entirely, it may not need separate geometry. If it flickers or merges into a noisy pattern, simplify or enlarge the meaningful feature.

This is a visual decision, not a strict engine budget.

## 4. Repetition multiplier

Review one asset and then a realistic group of copies. Small details that look fine on one model may become a dense repeated pattern across a level. Reduce complexity for repeated elements when the detail does not contribute at group scale.

## 5. Geometry allocation

Spend geometry where it changes:
- Silhouette.
- Important curvature.
- Structural transition.
- Key opening or attachment.
- Close-up focal feature.
- Deformation requirement coordinated with the rigging workflow.

Avoid spending geometry on invisible flat subdivisions or tiny features that do not survive the intended view.

## 6. Three-view budget review

Compare close, normal gameplay, and far views. State which details are essential at each distance and which are only visible in a close inspection. Do not let close-up beauty standards dominate an asset that is almost always viewed from far away.

## 7. Final budget statement

For each asset, record:
- Visual role.
- Main silhouette features.
- Essential secondary features.
- Details intentionally omitted.
- Effect of repeated instances.
- Required close-up features.
- Technical limits to verify separately.

## Acceptance

The model remains recognisable at normal game distance, detail density matches asset importance, repeated copies do not create unnecessary visual noise, and technical budgets are checked by the separate engine/export workflow.
