# Roblox Readability and Visual Budget

## Purpose

Evaluate model complexity through the Roblox player's view and the asset's role in the experience. This is a modelling-side visual and complexity guide, not a substitute for technical mesh export or engine optimisation.

## 1. Decide the asset's visual importance

Classify assets by role:
- **Hero/focal asset:** frequently seen or central to the experience.
- **Interactive asset:** players need to identify or use it.
- **Supporting prop:** contributes to the scene but is not the main focus.
- **Background asset:** establishes world context at distance.
- **Repeated set dressing:** appears many times and should remain economical.

A hero asset may justify more geometry than a distant background object. Repeated set dressing can create significant total scene complexity even when each piece is simple.

## 2. Allocate detail by view distance

| View distance | Prioritise |
|---|---|
| Close | Clean transitions, important attachments, readable construction |
| Normal gameplay | Silhouette, primary/secondary forms, distinctive landmarks |
| Far | Overall mass, outline, large contrast regions |
| Thumbnail | One or two identity features |

Do not add geometry that cannot be seen or does not affect the intended experience.

## 3. Use a modelling visual budget

For each asset, decide which silhouette regions need more support, which curved surfaces need smooth contours, which openings must remain readable, which details can be represented without separate geometry, which invisible surfaces can be simplified, and which repeated assets need reduced complexity.

This is a relative budget, not a universal polygon-count target.

## 4. Roblox scale and camera review

Place the asset in a representative Roblox scene beside an avatar or known scale reference. Test common camera angles, typical player distance, and actual screen size. A close-up viewport can hide the fact that thin pieces or small details vanish in game.

## 5. Repetition matters

Extra geometry on one focal object may be acceptable. The same detail repeated hundreds of times may be wasteful. Review both per-asset complexity and total scene repetition.

## 6. Simplification options

Remove hidden internal geometry when it has no purpose; merge visually continuous forms where separate parts add no value; simplify repeated background shapes; reduce tiny bevels that vanish at normal distance; preserve focal silhouette detail while simplifying low-priority surfaces; and replace noisy surface geometry with a broader clean plane.

## 7. Review checklist

Is geometry visible at its expected distance? Does every detail support shape or function? Are repeated assets reasonably simple? Does simplification preserve identity? Is the asset clear at thumbnail size? Have actual project constraints been checked separately?

Use the dedicated Blender/export workflow and Roblox project settings for technical limits. Do not infer a hard polygon allowance from this visual guide.
