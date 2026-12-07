> **This is a curated showcase.** It mirrors selected material from FENRIR's private development repository, for demonstration purposes. The full platform — attachment spec, printable modules, SDK — will be released openly at launch.

# Project FENRIR

[![kinematics](https://github.com/vardrlabs/fenrir-showcase/actions/workflows/kinematics.yml/badge.svg)](https://github.com/vardrlabs/fenrir-showcase/actions/workflows/kinematics.yml)

FENRIR is a quadruped robot you can take apart **while it is running**. Every
leg is a hot-swappable module that detaches with two connectors and four
bolts; every actuator is a self-announcing node on the bus; every component's
health lives in one seven-state machine that the bay LEDs render in light.
Pull a leg mid-operation and its bay goes red while the robot keeps its feet.
Plug it back in and you can watch discovery bring it home: red, amber pulse,
green. All of the AI — vision, voice, command understanding — runs locally on
the robot. It is built by [Vardr Labs](https://vardrlabs.com) as the
reference platform for an open modular-robotics SDK.

## The paper and its data

**Present, Punctual, and Wrong: Silent Telemetry Faults in a Commercial Robot
Actuator, and the Limits of Presence-Based Trust.**

What the bench found is now written up and published with everything behind
it. I measured three faults in a commercial actuator that arrive on time, well
formed and with no error flag, and are not true, and I built a validator that
checks the device's own statements against each other. The paper says what
that validator catches and, just as plainly, what it cannot see.

- **Read it:** [the paper, PDF, 27 pages](https://vardrlabs.com/assets/research/present-punctual-and-wrong_v1.0.pdf),
  and [the page that walks through it](https://vardrlabs.com/research).
- **The record:** [doi:10.5281/zenodo.23776996](https://doi.org/10.5281/zenodo.23776996)
  on Zenodo, version 1.0, published 2026-10-29. It holds the CAN captures, the
  ground-truth records, the recordings, the bench logs, the validator and the
  analysis: 221 files in five archives, and one command reruns the results.
- **The record's licences:** code Apache-2.0, data and documents CC BY 4.0.

If you use the data, please cite the record.

## Latest from the bench

![One power-up, three actuators: READY before the restore](docs/media/boot_restore.svg)

*One real power-up of three actuators, drawn from the recorded session. Each says it is still
booting for exactly 1.5 seconds, goes idle, and only then does its power-on restore move the
reported position by whole motor turns. Our controller had already called every one of them
ready.*

| Newest first | What happened | What it found |
|---|---|---|
| **2026-10-09** · [Ready, before it was](docs/bringup/2026-10-09-ready-before-it-was.md) | The robot's own controller runs the bus: three actuators, twelve clean minutes, an emergency stop and its recovery | Readiness was declared 1.5 s before the position was real, the same at every power-up. A dying joint does not reliably announce itself. The noise floor sits 45x under the fault threshold |
| **2026-10-08** · same note | First run with three actuators on one bus | 200 heartbeats a second each, no frame lost while connected, every question answered within 2 ms |
| **2026-09-10** · [Two lies and a workaround](docs/bringup/2026-09-10-two-lies-and-a-workaround.md) | Asking the device directly instead of listening | a correct value under a lying broadcast, and a second fault of the same kind |

## Status — what provably works today

Hardware is on the bench and out of its factory state: four actuators
received, all four read, and all four **configured on 2026-09-03** — the
first writes we have made to this hardware. Position recovery across a power
cycle is verified; the limit that came with it is published too.

**There is a working CAN bus.** On 2026-09-04 two actuators talked on it for
348,000 frames with zero errors, and the 5 ms telemetry heartbeat was measured
on the wire at 4.999 ms mean. The shipped 100 ms default was twice our own
50 ms fault threshold, which means the safety rule could never have fired
correctly on a factory-configured unit — the kind of thing you only find by
measuring.

**Then the emphasis changed from *does it work* to *can it be believed*.**
The actuator has now shown several silent faults: values that arrive on time,
correctly formed, with no error flag, and are simply not true. One telemetry
message reports all zeros while the same device reports the truth over USB at
the same instant; that one matches a regression publicly reported against the
upstream open-source firmware in 2023, still present in this commercial
derivative. A position restore came back internally inconsistent by 275 encoder
counts where a healthy read agrees to within about two. And a health register we had
designed around turns out not to exist, which we found by provoking a fault and
watching it stay at zero. **The value faults are caught by checking the device's
own statements against each other**, not against anything external, which is
the whole idea behind how FENRIR will decide whether to trust a leg you just
plugged in. Read
[two lies and a workaround](docs/bringup/2026-09-10-two-lies-and-a-workaround.md).

**One actuator has moved under power.** In early November I drove it with
ODrive's own tool, odrivetool, over USB, with the robot's controller out of
the loop, and I did not log that run. Nothing has moved under FENRIR's own
software yet, and getting it there is what I am building now. No gait has run
on hardware. There is no leg yet. These are
individual actuators clamped to a bench. Follow the
[bring-up log](docs/bringup/) for what each session measured. Everything below
is simulation and CI, real and current — the badge above runs the production
kinematics test suite on every push:

- **Closed-form leg kinematics**, verified at machine precision: 10,000
  round trips at ~3×10⁻¹⁶ m, analytic Jacobian against finite differences,
  closed-form determinant, statics against hand calculation. The exact
  production module and suite are in [`kinematics/`](kinematics/).
- **Full-quadruped simulation that walks**, generated from the robot's
  single source-of-truth configuration. Simulated foot positions match the
  analytic solution to 4.7×10⁻¹⁶ m before any gait is trusted.
- **Trot and crawl on flat ground**, open-loop, with per-leg liveness
  assertions in CI — a foot that drags instead of stepping fails the build.
- **Motor-envelope validation on every rollout** (torque-velocity
  containment, thermal budget, cost of transport), which caught two
  overload conditions in simulation before the remaining actuators were
  purchased.
- **Firmware skeleton for the real-time layer**: 16 hardware-free native
  tests and a compiling embedded target, in CI.

**Trot** (12 color-coded joints, fixed + tracking cameras) —
[full-quality mp4](docs/media/trot.mp4):

![Trot](docs/media/trot.gif)

**Crawl** (statically stable gait, lateral body-shift choreography) —
[full-quality mp4](docs/media/crawl.mp4):

![Crawl](docs/media/crawl.gif)

Motor operating region, every joint, full rollout — the trajectories stay
deep inside the actuator envelope:

![Trot MOR](docs/media/trot_mor.png)

**First hardware contact, 2026-08-11** — [what the actuator actually said](docs/bringup/2026-08-11-first-contact.md): the shipped firmware reports a version that does not mean what it says, and the encoder resolution question is settled.

**The deck, the operator's screen** (2026-10-22): every actuator the robot's configuration describes,
its state in the one seven-state vocabulary, its angle, and, in words, what has not been checked yet.

![The deck's stage: twelve simulated actuators, spread edge to edge](docs/media/deck/stage-fleet-2560.webp)

*A simulated fleet with invented readings, laid out from the robot's configuration. Every actuator says what it
has not verified: its wrap boundary is assumed and its direction unchecked.*

![The bench leg's three actuators, the firmware running in simulation](docs/media/deck/stage-bench-sil-2560.webp)

*The bench leg's three actuators through the real firmware, compiled to run in simulation. The amber arc on U3 is
the wrap band measured on the bench; U1 and U2 still show the assumed boundary.*

![The robot drawn from its configuration, the bench leg at the front left](docs/media/deck/robot-bench-sil-2560.webp)

*The body is a placeholder until the CAD exists. The bench leg is drawn where it will mount, and the three legs
that do not exist yet say so.*

## How this gets built

FENRIR is developed by one engineer working with Anthropic's Claude as a
day-to-day engineering partner: Fable 5 in design sessions, Claude Code at
the keyboard for implementation. The derivations, the specs, the firmware,
and most of the code in this repository were produced inside that
collaboration. Nothing here is trusted because of who wrote it, human or
AI. Every artifact runs the same gauntlet before it lands: closed-form hand
checks, symbolic re-derivation, finite-difference validation, per-leg
liveness assertions in simulation, and a 69-item repository audit. The
architecture, the decisions, the hardware, and the mistakes are mine. The
rigor is the point; authorship is a detail.

## Dig deeper

- [Architecture](docs/ARCHITECTURE.md) — three layers, two CAN buses, four
  hot-swap bays, one health vocabulary, local-first AI stack.
- [Bill of materials](docs/BOM.md) — every component, exact variants,
  quantities, and status, down to the fuses.
- [Milestones](docs/MILESTONES.md) — dated, verified results from the
  build log.
- [Bring-up log](docs/bringup/) — dated notes from hardware sessions: what
  was measured, what it corrected, and what is still untested.
- [`common/component_state.h`](common/component_state.h) — the seven-state
  health enum, as it ships.

## The open platform

At launch, FENRIR releases as an open platform: the attachment spec, the
printable module designs, and the SDK that makes a third-party attachment a
config entry plus a driver node. The robot is the demo; the SDK, protocols,
and modularity are the product. Follow along at
[vardrlabs.com/fenrir](https://vardrlabs.com/fenrir).

## License

No license is granted yet. All rights reserved during development. The
platform releases under open licenses at public launch (software:
Apache-2.0 planned; hardware: CERN-OHL-P planned).

---

*This repository is manually curated from the private development repo at
milestones. Last updated: 2026-12-06.*
