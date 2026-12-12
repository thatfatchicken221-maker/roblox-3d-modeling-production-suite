# Interior Space and Player Scale

## Purpose

Design rooms and interior structures that feel comfortable to navigate and visually appropriate for Roblox characters and camera behaviour.

## 1. Start from player movement

Record:
- Avatar height and width.
- Camera type and typical field of view.
- Whether the player can jump, crouch, sprint, or interact.
- Doorway and corridor needs.
- Interaction distance.
- Whether multiple players occupy the space.

The room should support the actual game controls, not only look correct in a static render.

## 2. Establish spatial hierarchy

A room needs:
- Entry and exit.
- Primary activity area.
- Main focal object or landmark.
- Secondary furniture and props.
- Circulation and clearance areas.

Keep routes clear. Do not let furniture placement become an obstacle course unless that is intentional gameplay.

## 3. Proportion relationships

Check the relationship between:
- Ceiling height and floor area.
- Door height and avatar.
- Corridor width and player count.
- Stair rise/run and movement style.
- Counter height and interaction.
- Furniture size and nearby circulation.
- Camera clearance and wall depth.

Use a character-scale proxy or known avatar reference while shaping the room. Avoid assuming one real-world dimension fits every stylized experience.

## 4. Avoid dead space and overfilling

An empty room can feel unfinished, but filling every wall and floor with props can make it difficult to read and navigate. Use focal clusters, wall rhythm, and controlled negative space.

Create large furniture masses first. Add smaller set dressing only after the main route and interaction areas work.

## 5. Camera-aware architecture

Check whether:
- The camera clips through walls.
- Door frames obscure important views.
- Low ceilings compress the camera.
- Tall props block navigation or line of sight.
- Important objects are visible when entering the room.
- The player can see where to go next.

A room that works in a front orthographic preview may feel confusing from the actual third-person camera.

## 6. Interior review pass

Walk the space at player scale. Test entry, turning, moving around furniture, interacting with important objects, and leaving. Record the tightest clearance and any visual obstruction.

## 7. Acceptance

The room has a clear purpose, a readable route, appropriate proportions, visible landmarks, usable interaction space, and no accidental collision between décor and player movement.
