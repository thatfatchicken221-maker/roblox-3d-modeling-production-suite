# Bevels, Edges & Surface Transitions

## Edge vocabulary
- **Crisp:** deliberate sharp plane break.
- **Small chamfer:** catches light and separates planes.
- **Broad bevel:** creates a soft, friendly, chunky, or manufactured edge.
- **Rounded / blended:** merges connected surfaces.
- **Stepped:** separates layered shells or raised modules.
- **Recessed:** creates a protected inset or cavity.

Choose a small vocabulary and reuse it consistently.

## Transition hierarchy
Define primary silhouette edges, secondary part boundaries, and tertiary accents. Primary edges must remain readable at the target camera distance. Do not bevel every edge by default.

## Surface flow
Keep transitions coherent around corners, intersections, holes, and curved surfaces. Avoid pinched corners, sudden width changes, sliver faces, bevel collisions, and lumpy highlights. Simplify a transition if it weakens the silhouette.

## Shading and topology review
Inspect front, side, three-quarter, and close views for stretched surfaces, irregular widths, shading breaks, and intersections. Technical mesh cleanup and Blender modifier settings belong to the separate Blender workflow.

## Common failures
Micro-bevel noise; inconsistent widths across related parts; bevels that erase the primary form; recesses too shallow to read; and sharp/soft treatment mixed without intent.

## Gate
Edge treatment should reinforce the shape language and remain legible in gameplay. Prefer fewer consistent transitions over decorative bevels everywhere.
