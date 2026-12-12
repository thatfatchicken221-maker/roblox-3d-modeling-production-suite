# Connection and Support Logic Workbook — V3

## Purpose
Make a hard-surface assembly visually understandable. This workbook checks how parts meet, attach, support, or interact. It is a design review aid, not engineering certification.

## 1. Create a part register

| Part | Role | Touches or connects to | Visible boundary | Review question |
|---|---|---|---|---|
| Main body | Primary identity and mass | Major modules | Shell edge | Does it carry the design? |
| Support | Holds or locates a mass | Body and ground/mount | Bracket or base | Does it appear connected? |
| Interface | Player-facing control or opening | Body and user/object | Recess or trim | Is its purpose readable? |
| Cover/panel | Protects or separates a zone | Body or frame | Seam/overlap | Is the boundary intentional? |

Adapt the register to the object. Do not add a part category just because the table contains it.

## 2. Choose the boundary type

- **Continuous surface:** no separate part is implied.
- **Seam:** two parts meet without a deliberate gap.
- **Overlap:** one part visibly sits over another.
- **Inset:** a feature sits inside a recess.
- **Joint:** two parts connect with a defined relationship.
- **Opening:** empty space is required for access, view, or passage.
- **Trim:** an edge is finished or framed.

Avoid using the same dark line or narrow gap for every type. Geometry should communicate the intended relationship.

## 3. Support and attachment review

Ask what prevents the main mass from appearing to float, where the asset touches the floor/wall/player/mount, whether supports align with the mass they support, whether attachments connect to meaningful surfaces, whether connections disappear from key views, and whether the part still appears attached without accent colour.

A toy-like design may simplify supports, but attachment logic should still look intentional.

## 4. Interaction and clearance

For any feature the player must reach, open, hold, or see, check that neighbouring forms do not block it. Keep handles, controls, openings, and access zones readable. Do not claim that a mechanism functions unless implemented and tested.

## 5. Common defects

- Floating attachment: add a clear mounting relationship or remove the part.
- Paper-thin support: adjust thickness or simplify the shape.
- Seam with no assembly logic: convert it to a surface break or remove it.
- Overlap in the wrong direction: clarify which part sits over the other.
- Confusing joint cluster: simplify the assembly hierarchy.
- Decorative mechanism: remove it unless it serves the brief.

## Handoff
Return a part register, connection map, support notes, boundary-type choices, blocked interaction zones, and unresolved assumptions.
