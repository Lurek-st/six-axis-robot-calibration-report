# Six-Axis Robot Offline Kinematic Parameter Calibration v2.0

A self-contained web presentation for a six-axis industrial robot calibration project, covering:

- Standard DH forward kinematics
- Effective TCP measurement-target modeling
- Kabsch / SVD rigid registration
- Bounded nonlinear least-squares identification
- A 14-parameter model with one-way J5 → J6 coupling correction
- Holdout validation, repeated splits, stability, and identifiability analysis
- Windows GUI packaging, portable deployment, and v2.0 software freeze
- A complete real-robot CR56 field-validation plan

## Online Presentation

https://lurek-st.github.io/six-axis-robot-calibration-report/

## Current Project Status

```text
SOFTWARE_FROZEN
ROBOT_CONTROLLER_VALIDATION_PENDING
```

The frozen offline candidate under the current software sign convention is:

```text
CR56 = 1.064007983 (displayed as 1.064008)
```

This value is **not yet a controller-certified parameter**. The presentation explicitly separates offline internal validation from real-robot A/B laser-tracker verification.

## Main Offline Results

| Metric | Result |
|---|---:|
| Full-data RMS | 0.420879142 mm |
| Fixed holdout RMS | 0.544083365 mm |
| 20-split validation RMS median | 0.476300758 mm |
| 20-split validation RMS maximum | 0.832005198 mm |
| Nominal-model full-data RMS | 77.492816 mm |
| Candidate CR56 | 1.064007983 |

Offline acceptance status: `PASS_OFFLINE_INTERNAL_COUPLING`.

The mathematically mirrored value near `0.935992` under the opposite sign convention is not an alternative value to try. The actual controller input may only be determined after the manufacturer formula, axis directions, and parameter definition are confirmed.

## Field-Validation Plan

The final part of the presentation defines the on-site workflow:

1. Confirm the controller's CR56 formula and J5/J6 positive directions.
2. Back up all original controller parameters and verify rollback.
3. Perform supervised low-speed, small-angle direction checks.
4. Freeze 20～30 new validation poses that were not used by the offline model.
5. Run A1 baseline (`CR56 = 1`), B candidate, and A2 rollback measurements.
6. Compare RMS, mean, median, maximum, P95, improved-point ratio, and workspace-region behavior.
7. Accept, roll back, repeat, or defer the candidate based on the pre-agreed criteria.

## Deployment

This is a dependency-free static presentation deployed with GitHub Pages from the repository root. Open `index.html` directly or serve the repository with any static HTTP server.

## Interaction

- Desktop: sidebar navigation, previous/next section, presentation mode, theme switch, fullscreen, and print/PDF.
- Mobile: slide pager, drawer navigation, theme, presentation mode, fullscreen, and print/PDF.
