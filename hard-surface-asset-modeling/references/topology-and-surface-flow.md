# Topology and Surface Flow

## Purpose

Judge the geometry beneath the visible surface. Topology should support the intended shape, hold the surface cleanly, and avoid unnecessary complexity. The best topology depends on the form and whether it will deform.

## 1. Start from the surface problem

Ask:
- Is the surface flat, curved, cylindrical, tapered, or blended?
- Does the shape need a clean hard edge?
- Will it deform later, or remain rigid?
- Which silhouette regions are visible?
- Where will shading reveal surface defects?

Do not use one topology recipe for every model.

## 2. Surface flow principles

- Keep edge flow aligned with the form's direction.
- Add geometry where the silhouette or surface curvature needs it.
- Avoid dense geometry on broad flat areas without a reason.
- Maintain deliberate support around openings and sharp transitions.
- Avoid long, thin, distorted faces that create unstable shading.
- Keep intersections and joins understandable.

## 3. Flat and curved surfaces

Flat areas usually need less geometric density than curved surfaces. Curved areas may need more evenly distributed geometry to avoid visible faceting or uneven shading at the intended scale.

Use the least complexity that preserves the required contour and surface behaviour.

## 4. Openings and cutouts

Openings need controlled boundaries. Review:
- Edge thickness.
- Corner shape.
- Surrounding surface flow.
- Whether the opening is large enough to read.
- Whether adjacent geometry becomes pinched.
- Whether the hole is actually visible from the game camera.

Do not create complicated internal geometry for an opening that is hidden in normal play unless it is needed for function or close inspection.

## 5. Non-planar faces and shading

Large non-planar faces can produce unexpected shading when treated as one flat region. Inspect the result from multiple angles. Split or redirect geometry where required by the intended surface. Do not add supporting edges blindly; diagnose the shading source first.

## 6. Deformation is a separate requirement

Rigid props and deforming meshes have different topology needs. If a model will be rigged or animated, coordinate with the rigging/animation pipeline rather than assuming a rigid-prop topology is suitable. This skill does not replace the separate rigging workflow.

## 7. Geometry efficiency

Count geometry where it contributes:
- Silhouette.
- Curvature.
- Opening shape.
- Structural transition.
- Deformation requirement.
- Required close-up detail.

Remove geometry that only subdivides an invisible flat area. Do not set a universal polygon target without considering asset role, screen size, and project constraints.

## 8. Review checklist

- Silhouette is clean.
- Curved regions have adequate, reasonably even support.
- Flat surfaces are not pointlessly dense.
- Openings have controlled boundaries.
- No visible pinching or unexpected shading.
- Intersections are deliberate.
- Geometry serves shape or behaviour.
