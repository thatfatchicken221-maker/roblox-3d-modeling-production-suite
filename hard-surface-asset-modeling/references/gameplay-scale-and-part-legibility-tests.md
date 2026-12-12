# Gameplay-Scale and Part-Legibility Tests — V4

## Purpose

Check whether a hard-surface model communicates its shape and construction at the scale where Roblox players actually see it. Close-up quality is not enough.

## Test setup

Prepare consistent views:
- Close inspection.
- Normal gameplay distance.
- Far or background distance when relevant.
- Thumbnail or inventory-size preview.
- Three-quarter view showing major interfaces.

Use the intended camera and a neutral, readable background. Include a Roblox avatar or known scale object when scale matters.

## Test A — Primary form survives

Hide small accents and reduce visual emphasis on secondary parts.

**Pass:** the dominant mass and intended object category remain clear.

**Fail:** return to silhouette and proportions. Do not compensate with text, logos, glow, or colour.

## Test B — Part boundaries survive

Inspect covers, panels, handles, openings, feet, supports, and attachments.

**Pass:** important functional or structural parts can be distinguished at their intended viewing distance.

**Fail:** adjust the part's mass, spacing, overlap, or contrast of form. Remove boundaries that do not communicate anything.

## Test C — Contact and support read clearly

Inspect the model from front, side, and three-quarter angles.

**Pass:** major parts appear attached, supported, mounted, or intentionally separated.

**Fail:** repair the visible interface. A join that works only from one flattering camera angle needs revision.

## Test D — Detail density is appropriate

Compare one asset alone and a realistic group of repeated assets.

**Pass:** small details support identity without merging into visual noise.

**Fail:** remove, enlarge selectively, or simplify details. Do not add more small accents to restore a crowded appearance.

## Test E — Scale and use

Place the model beside the expected avatar, floor, wall, or interaction object.

**Pass:** contact areas, openings, and player-facing features appear appropriately sized for the intended use.

**Fail:** revisit proportions or record a required implementation question. This visual test does not prove collision, scripting, or physical behaviour.

## Result sheet

| Test | Close | Gameplay | Far / thumbnail | Notes |
|---|---|---|---|---|
| Primary form | | | | |
| Part boundaries | | | | |
| Attachments | | | | |
| Detail density | | | | |
| Scale / use | | | | |

Use **PASS**, **PASS WITH NOTES**, **HOLD**, or **REVISE** for each test.

## Acceptance gate

Critical identity and construction features must survive the intended gameplay view. Any issue that affects collision, physical interaction, or runtime performance must be handed to the appropriate technical workflow rather than marked visually passed.
