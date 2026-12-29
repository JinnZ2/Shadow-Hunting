# Rosetta link

**PROPOSED**, 2026-12-29. Written by Claude for the owner. No second model family has reviewed it.
Read at: this repo [`d9f0510`](https://github.com/JinnZ2/Shadow-Hunting/commit/d9f0510d973736383c315d6ad5fc93f0b43f5ee6), Rosetta-Shape-Core [`8306c18`](https://github.com/JinnZ2/Rosetta-Shape-Core/commit/8306c186277cc5a122bd1e5f2fe0946ccd21cd27).

[Rosetta-Shape-Core](https://github.com/JinnZ2/Rosetta-Shape-Core) already points to this repo. This page is the link back.

Rosetta-Shape-Core is the system of relations itself. [Geometric-to-Binary-Computational-Bridge](https://github.com/JinnZ2/Geometric-to-Binary-Computational-Bridge) explains how to run it with feedback and control. A shape there is what comes out of the relations. It is not a fixed box to sort things into, and the number of corners is not set in advance. (The owner's framing, 2026-12-29, recorded in Rosetta's [draft pull request 61](https://github.com/JinnZ2/Rosetta-Shape-Core/pull/61), not merged when this was written.)

## How the two connect

Both look for the term an equation leaves out. This repo starts from what a model calls waste or noise and asks where that energy went. Rosetta records where each relation stops holding. A shadow found here is a candidate edge there, and an edge recorded there is a place to look here.

This is a coupling, not an arrow: a change on either side should be readable on the other.

| what they share | here | in Rosetta | carried by code today? |
|---|---|---|---|
| the missing term | the boundary questions in `README.md` | `scope`, in `src/rosetta_shape_core/entry.py` | no. PROPOSED |
| the detectors | `shadow_hunting/` | described in `bridges/shadow-hunting-bridge.json`; Rosetta has its own `hunt_shadows` | labels only: the detectors here are not called. OBSERVED |

## EXPLANATION GAP?

Rosetta's bridge narrows this repo to four detectors, all looking for golden-ratio or Fibonacci patterns, and five kinds of boundary. `README.md` here lists seven boundaries, and starts from an energy question that needs no special ratio.

PROPOSED reading: the idea is larger than either file shows. These are traces already in this repo, quoted as they stand and not filled in:

| where | commit | the words |
|---|---|---|
| `README.md:328` | [`c4bd4205`](https://github.com/JinnZ2/Shadow-Hunting/commit/c4bd4205), 2025-11-27 | `- **Energy that didn’t disappear** (it went somewhere - where?)` |
| `README.md:316` | [`c4bd4205`](https://github.com/JinnZ2/Shadow-Hunting/commit/c4bd4205), 2025-11-27 | `1. **Energetic Boundary** - Single currency or multiple?` |
| `README.md:192` | [`20f423f5`](https://github.com/JinnZ2/Shadow-Hunting/commit/20f423f5), 2026-04-09 | `1. **Some “waste” energy may serve unmeasured functions** (hypothesis requiring experimental validation)` |
| `README.md:194` | [`20f423f5`](https://github.com/JinnZ2/Shadow-Hunting/commit/20f423f5), 2026-04-09 | `**Whether these reflect a single underlying mechanism or separate phenomena with superficial similarities is an open question.**` |

## What does not line up today

- Rosetta's bridge says of photosynthesis that coupling "gives 82-100% real efficiency". `README.md` here calls the 82 percent figure a speculative upper bound and not a measured value. The hypothesis is this repo's; the certainty was added on the way. OBSERVED.
- Rosetta's bridge calls the brain's overhead "unmeasured EM field computation". `README.md` here says it is largely accounted for by ion pumps and housekeeping. OBSERVED.

Nothing above was corrected in either repo.

## Open (VOID)

- An energy balance, in joules, for any one of the example systems, with the missing term named.
- Whether the connection stated here holds. That is for a reviewer from another model family, and then the owner.

No `.fieldlink.json` was changed or added. Rosetta's own count of one-way links reads those files, so it will still list this repo until one is.
