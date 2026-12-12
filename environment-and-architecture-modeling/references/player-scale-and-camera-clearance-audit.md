# Player Scale and Camera Clearance Audit — V3

## Purpose
Review an environment for player-scale readability and camera space. This is a design checklist; actual movement and collision require testing in the target experience.

## 1. Choose scale references

Use a supplied Roblox avatar, project-standard character, known doorway, or established environment module. State which reference was used. Do not assume real-world dimensions automatically fit Roblox movement or the project's camera.

## 2. Audit critical spaces

| Area | Questions |
|---|---|
| Doorways | Can the avatar pass without clipping? Is the opening obvious? |
| Corridors | Is there enough turning space for intended movement? |
| Stairs/ramps | Is the rhythm readable? Are transitions clear? |
| Rooms | Is there space around important interactions? |
| Platforms | Are edges and height changes readable? |
| Furniture/props | Do they block routes or camera views? |
| Landmarks | Can players see them from decision points? |

Use project-specific movement settings when available. Do not declare numeric clearance values universal.

## 3. Camera review

At important route positions, inspect the player's forward view, camera obstruction from walls/ceilings/props, visibility of the next objective or route cue, oversized nearby forms, landmark visibility during turns, and framing of intended interactions. Check both standing still and moving when the target experience allows it.

## 4. Identify risk zones

Mark pinch points, low ceilings, narrow turns, obstructed interaction points, blind corners, and confusing route choices. Separate intentional challenge from accidental obstruction.

## 5. Validation status

- Planned: considered in layout, not built.
- Visually reviewed: checked in screenshots or renders.
- Walked: traversed in the target application.
- Tested: checked with relevant player/camera behaviour.
- Unverified: not yet checked.

## Output
Return a marked-up route plan, scale reference, risk-zone list, camera-view notes, and validation status. Never claim a corridor is traversable or collision-safe solely from a static image.
