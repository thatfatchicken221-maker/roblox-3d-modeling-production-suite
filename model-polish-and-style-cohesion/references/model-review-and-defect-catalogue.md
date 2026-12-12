# Model Review and Defect Catalogue

## Purpose

Identify modelling defects systematically and prioritise fixes by visual impact. Avoid vague feedback such as "looks off" without naming the cause.

## 1. Silhouette defects

- **Unclear identity:** overall outline does not communicate the object.
- **Tangency:** unrelated outlines nearly touch and merge visually.
- **Weak landmark:** defining feature is too small or hidden.
- **Uneven mass:** one region dominates without design intent.
- **Unwanted thin feature:** an important part becomes a fragile line at gameplay scale.

## 2. Construction defects

Floating details with no visible connection; inconsistent thickness between related parts; unsupported overhangs; panel seams that stop arbitrarily; openings with unclear depth or edge treatment; overlapping forms that create unintended lumps; and supports that do not meet the part they appear to support.

## 3. Surface defects

Pinching, unexpected shading patches, jagged or noisy contour, inconsistent bevel width, sliver faces or awkward transitions, uneven facet scale, and flat surfaces subdivided without reason.

## 4. Style defects

Mixed edge language, inconsistent detail density, random decorative parts, too many unrelated shape motifs, overly realistic detail in a simplified game style, and inconsistent proportions across a set.

## 5. Gameplay defects

Unreadable model at normal camera distance, important feature hidden from common views, model blending into the background, scale conflict with avatar or surrounding props, decorative geometry blocking navigation or interaction, or small interaction features too tiny to recognise.

## 6. Prioritise defects

1. Gameplay obstruction or major readability issue.
2. Silhouette and proportion.
3. Structural construction.
4. Surface transitions and shading.
5. Style consistency.
6. Tertiary detail cleanup.

## 7. Defect report template

~~~text
ASSET / VERSION:
VIEW / CAMERA:
DEFECT CATEGORY:
LOCATION ON MODEL:
OBSERVED PROBLEM:
WHY IT MATTERS:
PROPOSED REVISION:
EXPECTED VISUAL CHANGE:
RETEST VIEW:
STATUS:
~~~

A useful defect report is specific, reproducible, and connected to the asset's intended use.
