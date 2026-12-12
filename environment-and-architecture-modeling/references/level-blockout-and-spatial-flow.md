# Level Blockout and Spatial Flow — V2.0

## Goal

Design an environment that communicates where players can move, what matters, and how spaces connect before detailed architecture or set dressing is modelled.

## 1. Define gameplay zones

List each zone and its purpose:
- Arrival or spawn.
- Main activity space.
- Transition or corridor.
- Landmark or objective.
- Optional exploration space.
- Exit or return route.

For each zone, record player count, interaction points, common camera view, and whether the space is playable or decorative.

## 2. Create a top-down flow sketch

~~~text
           [LANDMARK]
                |
[ENTRY] -> [MAIN HUB] -> [ACTIVITY]
                |
          [SIDE SPACE]
                |
             [EXIT]
~~~

This is a simple relationship diagram, not a fixed level layout. Add alternate routes, loops, vertical movement, and locked paths only when they support the game design.

## 3. Check spatial readability

From a player's likely position, ask:
- Can the next useful destination be seen or understood?
- Does the space communicate which routes are open?
- Are doorways and stairs visually distinct?
- Does a landmark provide orientation?
- Are interaction spaces large enough?
- Does the camera have room to show the intended information?

## 4. Block out with large volumes

Use floor, wall, ceiling, platform, and landmark masses. Keep surface details absent. Walk through the space at avatar scale and test turning, jumping, interaction distance, and camera movement as relevant.

## 5. Use height changes deliberately

Steps, ramps, platforms, balconies, and vertical landmarks should have a clear role. Avoid height changes that create accidental dead ends or hide essential routes from the camera.

## 6. Protect circulation

Define minimum clear areas for player paths, doors, interactions, and multi-player gathering points. The exact dimensions depend on movement mechanics and avatar scale; test in the actual experience.

## 7. Spatial-flow defect guide

| Symptom | Likely cause | Revision |
|---|---|---|
| Hub feels confusing | No clear orientation landmark | Strengthen a focal direction |
| Corridors feel cramped | Width/camera not checked at avatar scale | Increase usable clearance |
| Large room feels empty | No hierarchy of activity zones | Add meaningful spatial grouping |
| Players miss an entrance | Opening lacks visual emphasis | Improve framing and sightline |
| Decoration blocks movement | Set dressing placed before route design | Remove/reposition props |

## Approval gate

A greybox can be navigated, the main activity is clear, landmarks support orientation, and camera/player-scale issues are documented before detail work starts.
