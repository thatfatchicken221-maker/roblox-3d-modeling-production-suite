# Route-First Spatial Validation Workbook — V4

## Purpose

Plan environments around what a player sees, understands, and can reach. A visually attractive overhead layout can still fail when the player enters it.

## 1. Describe the player journey

List the sequence of intended spaces or moments:

| Step | Player location | Intended action | What should be visible | Decision required |
|---|---|---|---|---|
| 1 | Entry | Orient | Main landmark | Choose route |
| 2 | Transition | Move | Next destination | Continue |
| 3 | Objective area | Interact | Goal feature | Act |
| 4 | Exit / return | Leave | Return cue | Navigate onward |

The sequence should match the actual gameplay brief. Do not invent gameplay systems simply to make the environment plan appear complete.

## 2. Draw the route before detailing

Create a simple top-down layout. Mark:
- Entry and exit points.
- Main route and optional branches.
- Critical interaction spaces.
- Sightline changes and turns.
- Vertical transitions.
- Landmark locations.
- Areas that are decorative or inaccessible.

Keep routes legible. If a path is intended to be traversable, represent its actual width and turning space rather than drawing only a centre line.

## 3. Test landmark visibility from player positions

For each route decision, mark where the player stands and what should guide them. Inspect the view from that position.

Ask:
- Is the next destination visible, or is there another intentional cue?
- Are two landmarks competing for attention?
- Does a wall, prop, height change, or camera angle block the intended cue?
- Can the player distinguish a route from background decoration?

A landmark that is visible only from an overhead editor view is not doing its in-game job.

## 4. Check spatial rhythm

Alternate open, narrow, low, high, quiet, and focal spaces only when they serve the intended experience. Avoid making every room the same size or filling every empty region with props. Empty space can support orientation and contrast.

## 5. Route validation cards

| Test | Pass condition |
|---|---|
| Entry orientation | Player can identify the main destination or first route cue |
| Turn clarity | Route choice is readable before the player reaches the turn |
| Landmark sequence | Important landmarks appear in a useful order |
| Interaction access | Required interaction area can be approached |
| Return / exit | Player can recognise the intended way onward or back |
| Camera view | Critical cues survive the target player camera |

## 6. V4 output

Return a top-down route plan, player-position view list, landmark sequence, access assumptions, inaccessible/decorative zones, and unresolved route risks.

## Acceptance gate

The environment is ready for detailed composition when the route can be explained from the player's perspective and every critical navigation cue has a defined viewing position.
