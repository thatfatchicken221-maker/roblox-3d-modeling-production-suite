# Assembly Interface Contract and Part Map — V4

## Purpose

Define how hard-surface parts relate before adding decorative panels. A convincing assembly has a clear hierarchy: main body, structural parts, functional interfaces, covers, and accents.

## 1. Create a part inventory

Give each distinct part a stable name and role.

| Part ID | Role | Parent / host | Contact or attachment | Visibility |
|---|---|---|---|---|
| P-01 | Main body | None | Primary mass | Dominant |
| P-02 | Support | P-01 | Broad mounting face | Secondary |
| P-03 | Cover | P-01 | Recessed perimeter | Secondary |
| P-04 | Accent | P-02 | Surface-mounted | Tertiary |

Use names that describe the form or role. Avoid invented mechanical functions.

## 2. Define each interface

For every important connection, record:

- **Origin:** where the part begins or attaches.
- **Direction:** the orientation of the connection.
- **Contact:** flush, overlapping, recessed, inserted, wrapped, or supported.
- **Thickness:** relative to the host part.
- **Transition:** sharp break, chamfered edge, rounded blend, or deliberate gap.
- **Visibility:** whether the join should be obvious or concealed.
- **Evidence:** reference, construction logic, or approved design assumption.

A connection should communicate whether parts belong together. A floating part is acceptable only when the brief or visual language clearly supports suspension or separation.

## 3. Establish assembly hierarchy

Build in this order:
1. Primary body and its dominant silhouette.
2. Supports, feet, mounts, and load-bearing-looking forms.
3. Major functional parts and openings.
4. Covers, shells, and protective layers.
5. Identity details and accents.

If the primary body changes, revisit the attachment positions of dependent parts.

## 4. Distinguish real seams from decorative lines

A visible line should communicate a part boundary, material transition, opening, or intentional graphic feature. Do not draw a seam where no assembly or design reason exists. Keep seam depth and spacing consistent across related assets.

## 5. Interface contract checklist

| Question | Decision |
|---|---|
| Which part owns this surface? | |
| What does the attached part connect to? | |
| Is there a visible support or insertion point? | |
| Are thicknesses compatible? | |
| Does the join survive three-quarter viewing? | |
| Does it create an accidental tangent or gap? | |
| Is the connection required by the brief? | |

## 6. V4 handoff

Return a labelled part map, interface notes for critical joins, assembly order, required and optional components, and unresolved construction assumptions.

## Acceptance gate

Every major component has a clear role and readable relationship to its host. The assembly should look constructed rather than decorated with unrelated shapes.
