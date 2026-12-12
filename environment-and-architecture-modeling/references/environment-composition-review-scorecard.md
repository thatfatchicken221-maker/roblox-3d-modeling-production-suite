# Environment Composition Review Scorecard — V4

## Purpose

Assess whether an environment has a coherent hierarchy and useful player-facing composition. This review focuses on spatial form and geometry, not lighting, UI, scripting, or texture authoring.

## Score each category from 1 to 5

Include one visible piece of evidence for every score. A score without evidence is only an opinion.

| Category | 1 | 3 | 5 |
|---|---|---|---|
| Spatial hierarchy | No clear zones | Main zones are distinguishable | Zones and transitions are immediately legible |
| Landmark clarity | No useful focal cue | Some cues work | Critical landmarks guide the player from the route |
| Route readability | Confusing or blocked | Mostly understandable | Route choices and destinations are clear |
| Player scale | Repeated awkward proportions | Mostly plausible | Spaces support the intended avatar and camera |
| Modular coherence | Inconsistent joins | Kit mostly aligns | Reusable connections and exceptions are controlled |
| Detail distribution | Uniform clutter or emptiness | Some hierarchy | Focal areas are deliberate; quiet areas remain quiet |
| Silhouette variety | Forms blend together | Some distinction | Major masses are recognisable and composed |
| Visual cohesion | Unrelated shape language | Partial consistency | Architecture and set pieces share clear rules |

## Review in three scales

1. **Overview:** inspect the full environment layout and major masses.
2. **Player route:** inspect from the expected approach, turns, and objective positions.
3. **Local detail:** inspect critical joins, openings, transitions, and nearby forms.

A high overview score cannot cancel a blocked route. Treat access, player clearance, and important landmark visibility as critical checks.

## Severity rules

- **Critical:** blocks the intended route, hides a required objective, or makes a key space unusable.
- **Major:** damages orientation, player scale, or the identity of a focal area.
- **Minor:** local visual inconsistency that does not affect the player's understanding.
- **Polish:** optional refinement with limited gameplay impact.

Fix critical issues first. Do not spend time varying trim while a route remains unclear.

## Review output

Return:
- Category scores and evidence.
- Critical and major issues.
- Route positions or views where issues occur.
- Three highest-priority corrections.
- Accepted trade-offs.
- Items that require in-experience testing.

## Acceptance gate

The composition has a readable route, distinguishable zones, useful landmarks, and player-appropriate scale. Any access or camera claim not tested with the actual experience must be labelled as visual review or unverified.
