# Environment Detail Density Map — V2.0

## Goal

Distribute environment detail according to player attention, camera distance, and gameplay importance. A polished environment is not uniformly decorated.

## 1. Define attention zones

Classify regions:
- **Focal:** objectives, entrances, landmarks, hero structures.
- **Playable support:** routes, cover, interaction spaces, useful props.
- **Atmospheric:** background buildings, skyline, distant scenery.
- **Transition:** corridors, thresholds, stairways, gates.
- **Quiet:** negative space that gives other forms room to read.

Each zone should have a planned detail density.

## 2. Detail-density map

| Zone | Primary focus | Detail approach |
|---|---|---|
| Focal | Recognisable silhouette | Strong primary and selected secondary forms |
| Playable support | Navigation and use | Clear openings, supports, readable props |
| Atmospheric | World depth | Broad masses; fewer small features |
| Transition | Direction and access | Framing, rhythm, clear edges |
| Quiet | Breathing room | Minimal forms and controlled contrast |

## 3. Compose in layers

- Foreground can frame the view but must not obscure essential play.
- Midground usually carries the main activity and recognisable architecture.
- Background establishes world scale and context.
- A distant skyline rarely needs the same geometry detail as a building the player can enter.

## 4. Avoid visual noise

Common causes:
- Too many unique props in one view.
- Every wall has the same amount of trim.
- Repeated small windows become a texture-like pattern.
- Rocks, plants, and debris fill all open space.
- Signs and labels compete with landmarks.
- All assets use similar silhouette complexity.

Remove or simplify the lowest-priority elements first.

## 5. Detail from camera distance

Check close, normal, and far views. A near object may need clearer construction, a normal-view object needs a readable silhouette, and a distant object needs only its large mass and outline.

## 6. Environment review

Capture the same camera angle before and after a detail pass. Ask whether the focal destination became clearer, whether the route is more readable, and whether the scene feels more coherent. If not, the added detail may be decoration rather than improvement.

## Acceptance

Detail density follows gameplay importance and viewing distance. Focal areas read clearly, atmospheric regions stay economical, and quiet space is preserved.
