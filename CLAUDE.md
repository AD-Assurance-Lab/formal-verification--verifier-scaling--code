# CLAUDE.md - read this before doing anything


> **PENDING — CARLA determinism defect.** Read `CARLA_DETERMINISM_PENDING.md`
> before running or trusting any closed-loop measurement in this repo. Two defects
> found on 2026-08-28 affect every CARLA study in the lab; the rework is queued
> behind Town06 and must not be started without talking to Zach.

New repository. Verifier scaling study on the RTX 5090. See `README.md`.

**This is a measurement, not research.** The output is a curve and an honest ceiling, not a
method. Resist turning it into a method.

## Rules specific to this repository

- **Report the ceiling.** If we top out at N parameters, that number goes in the deck as a
  stated limit with a roadmap to raise it. A limit we published is credibility; a limit a
  customer finds during technical due diligence is not.
- **No quality trades to make the curve look better.** No CPU fallback, no reduced precision
  that is not itself the variable under test, no shortened branch-and-bound budget chosen
  after seeing the result. Fix the protocol first, then run it.
- **Separate the two axes.** Network size and perturbation dimension are different variables
  and the interaction between them is the interesting part. Do not sweep them together and
  report one number.
- **Record VRAM as a first-class result**, not a footnote. On the parent study, forcing dense
  matrix mode exhausted 12 GB and that single fact determined which formulations were
  available. If 32 GB changes that answer, say so loudly, because it reopens formulations we
  closed.

## Inherited standing rules that still apply

- **Do not vendor `auto_LiRPA`.** Depend on upstream `Verified-Intelligence/auto_LiRPA` via
  pip.
- **A result that contradicts a pre-registered expectation is a bug until proven otherwise.**
- **Verifiable networks stay ReLU-only**, no BatchNorm or Dropout, when the point is to
  measure our own pipeline's ceiling. If a sweep deliberately includes architectures we do
  not verify today, label it as such so it is not read as our operating envelope.
- **Never trade experimental quality for speed.** Warn before runs over 1 h.

## Context you need

The reason this study is cheap is a specific property of our formulation: **cost scales with
network size, not with perturbation dimension.** The disturbance enters as a single
`nn.Linear` mapping a scalar to flattened pixels, so a production-scale network on a 1-D
physical family may be affordable when the same network on a pixel-space ball is hopeless.
Nobody has measured where that falls over.

Read `formal-verification--automated-driving--code/docs/CONSTRAINTS.md` item 8, which
explains why width rather than resolution was the capacity lever under pixel-space
verification, and why that reasoning no longer applies under a physical parameterization.
That refinement is reasoned, not measured. **Measuring it is partly what this repo is for.**

## Related

- `formal-verification--sensor-degradation--code` phase 2 is what first raises perturbation
  dimension, and is the natural source of non-trivial test cases.
- `lab--future-plans--docs/RESEARCH_DIRECTIONS.md`, entries Q3, P1 and R2.
