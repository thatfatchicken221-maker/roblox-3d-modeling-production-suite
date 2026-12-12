# Player Clearance and Camera Casebook — V4

## Purpose

Review playable spaces from representative player positions. Environment modelling must account for the avatar's movement space and the camera's view, not only the dimensions of the static architecture.

## 1. Establish the project scale reference

Record the avatar or character scale used for the experience, expected movement type, camera perspective, and interaction style. Use the actual project's conventions where known. Do not insert arbitrary "standard" dimensions.

## 2. Select critical test locations

At minimum, inspect:
- Doorways and narrow passages.
- Corridor turns.
- Stairs, ramps, and changes in floor height.
- Low ceilings, overhead beams, and hanging props.
- Platforms, ledges, and jump or interaction areas when present.
- Areas where the camera approaches walls or large objects.
- Spaces where multiple players may gather, if relevant.

## 3. Clearance review

For each location, compare the avatar envelope with the available space. Check headroom, shoulder clearance, turning room, landing area, and access to the intended interaction. Review the route in the expected camera mode.

| Case | Visual question | Record |
|---|---|---|
| Doorway | Can the avatar pass without visually clipping the frame? | Width / height concern |
| Corridor turn | Does the player have room to turn? | Tight point |
| Stair or ramp | Is the transition visually continuous? | Rise / slope concern |
| Overhead element | Does it crowd the character or camera? | Clearance concern |
| Platform edge | Is the usable area readable? | Boundary concern |
| Camera near wall | Does the camera view become blocked or cramped? | Viewpoint concern |

## 4. Camera obstruction review

Stand at representative points along the route. Inspect whether walls, columns, ceilings, props, or terrain hide:
- The next route cue.
- Important interaction targets.
- The avatar when that visibility matters.
- The intended focal landmark.

Do not move a major architectural element solely to improve an editor screenshot. Check from the player's expected approach and camera height.

## 5. Case outcomes

Mark each location:
- **Clear:** no visible issue under the chosen review conditions.
- **Constrained:** tight but apparently intentional; needs the actual movement test where possible.
- **Blocked:** visible obstruction or access conflict.
- **Unverified:** not checked with the real avatar/camera in the target experience.

## 6. Important boundary

A visual clearance review is not proof of collision settings, character controller behaviour, camera scripts, or multiplayer flow. Hand those checks to the relevant technical and in-experience validation steps.

## Acceptance gate

All critical player locations have a recorded review state, and no known visual obstruction or inaccessible route is being described as tested and clear.
