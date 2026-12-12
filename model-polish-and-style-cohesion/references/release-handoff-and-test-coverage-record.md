# Release Handoff and Test Coverage Record — V4

## Purpose

Provide a truthful final record of what is complete, what was inspected, and what still needs technical or in-experience validation. This handoff prevents a polished image from being mistaken for a fully tested Roblox asset.

## 1. Identify the deliverable

Record:
- Asset or asset-set name.
- Revision identifier.
- Intended Roblox experience and role.
- Source reference set.
- Authoring file or handoff location, when available.
- Responsible person or agent, when known.

## 2. Separate review levels

Use the correct status for each level:

| Review level | What it establishes | Status |
|---|---|---|
| Design review | Brief, reference, form, and proportion decisions were assessed | Done / Not done |
| Visual inspection | Supplied views or renders were inspected | Done / Not done |
| Authoring-app check | The model was opened and inspected in the relevant application | Done / Not done |
| Technical validation | Relevant structure, transforms, naming, geometry, or asset constraints were checked | Done / Not done |
| Roblox in-experience test | The asset was tested in the target experience under relevant conditions | Done / Not done |

Never imply a later level from an earlier one.

## 3. Record test coverage

For every completed check, state:
- What was tested.
- Under which conditions.
- Which views or test cases were used.
- Result.
- Known limitations.

For every untested item, write **Not tested** or **Unverified** rather than leaving a blank that could be mistaken for a pass.

## 4. Outstanding issue register

| Issue | Severity | Owner / next workflow | Required evidence to close |
|---|---|---|---|
| | Critical / major / minor / polish | | |

Keep unresolved critical and major issues visible at the top of the handoff.

## 5. Final status

Choose one:
- **Approved for next workflow:** design review is accepted; technical checks may still remain.
- **Visually approved:** reviewed images meet the stated design criteria; runtime and technical validation are separate.
- **Conditionally approved:** specific named issues or assumptions remain.
- **Hold:** critical issues or missing evidence block progression.
- **Not validated:** insufficient evidence to make a completion claim.

## 6. Handoff summary

Use this compact statement:

- **Completed:**
- **Reviewed:**
- **Not tested:**
- **Known issues:**
- **Accepted trade-offs:**
- **Next owner / workflow:**
- **Final status:**

## Acceptance gate

The handoff distinguishes design quality, visual inspection, authoring-tool checks, technical validation, and actual Roblox experience testing. No unperformed check is described as complete.
