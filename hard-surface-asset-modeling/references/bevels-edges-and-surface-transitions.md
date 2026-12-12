# Bevels, Edges, and Surface Transitions

## Purpose

Edge treatment strongly influences whether a hard-surface model feels sharp, soft, heavy, manufactured, toy-like, or unfinished. Use transitions as part of the design language.

## 1. Choose an edge vocabulary

| Transition | Visual effect | Good use |
|---|---|---|
| Crisp | Clear, sharp separation | Cut plates, hard corners, graphic low-poly style |
| Small chamfer | Thin highlight plane | Manufactured edges, readable panel breaks |
| Broad bevel | Softened corner | Friendly, chunky, molded, handled objects |
| Rounded transition | Continuous soft form | Organic-mechanical or toy-like designs |
| Stepped transition | Layered construction | Covers, shells, housings, trim |
| Recess | Inset plane | Controls, panels, sockets, openings |

These choices should follow the style, not be applied uniformly to all assets.

## 2. Bevel hierarchy

Use a limited set of edge widths:
- Large transition for the main silhouette.
- Medium transition for secondary components.
- Small transition for selected detail edges.

A model with hundreds of equally small bevels often looks noisy. Large and medium transitions usually contribute more to perceived form.

## 3. Bevel readability

A bevel should be visible enough to justify its existence at the expected camera distance. If it disappears in gameplay, it may not need separate geometry. If it dominates every edge, the object may lose its crisp character.

Check the bevel in neutral lighting and the actual game view.

## 4. Transition consistency

Look for:
- Sudden changes in corner softness.
- Mismatched radii on parts that should belong together.
- Inconsistent chamfer widths.
- Pinched corners.
- Flat surfaces interrupted by accidental bumps.
- Thin slivers where two bevels meet.

Use a consistent transition family unless a different treatment communicates a distinct material or function.

## 5. Hard edges versus soft edges

A hard edge can define a manufactured plane or separate two faces. A soft edge can indicate rounding, handling, or a molded object. Avoid turning every transition into a decorative groove.

Ask whether the edge should communicate:
- Form change.
- Material thickness.
- Assembly boundary.
- Wear or handling.
- Silhouette softness.

If it communicates none, simplify it.

## 6. Surface-transition review

Inspect under:
- Neutral broad lighting.
- Side lighting that reveals the profile.
- Three-quarter view.
- Intended in-game lighting.

Do not rely on one dramatic light setup to hide bad geometry. A clean model should maintain coherent surfaces across ordinary views.

## 7. Acceptance checklist

- Main silhouette edges are deliberate.
- Edge widths follow a small hierarchy.
- Adjacent parts use compatible edge language.
- No accidental pinching or sliver faces draw attention.
- Bevels remain readable at useful distances.
- Sharp and rounded transitions support the design rather than conflict.
