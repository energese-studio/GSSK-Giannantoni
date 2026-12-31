# ADR 0023 — Heat carries no emergy, transformity is per unit of energy flow, and the projection keeps both inputs

- **Status**: accepted
- **Date**: 2026-12-30
- **Depends on**: [ADR 0011](0011-two-engines-declared-lossy-projection.md) — nothing is silently
  substituted; [ADR 0017](0017-what-a-control-input-is.md) — a module's `used` leg carries no emergy;
  [ADR 0018](0018-giannantoni-test-protocol.md) — oracles are equations or printed numbers
- **Records**: srs.md FR-EM-008, FR-EM-009, FR-EM-010

## Context

GSSK Studio's eight worked emergy networks were run through this engine. Four came out wrong, every
transformity was wrong, and a model converted from the GSSK schema had no emergy at all.

**Heat took a share.** `gia_emergy_at` divided a process's emergy among all its outflows, heat
included. ADR 0017 had exempted a module's `used` leg, but not heat leaving a storage for a `sink`. For
`sun -1000-> P -100-> C -10-> T` with the rest leaving as heat, C received 100 sej and T received 10.

**Transformity was divided by the stock.** `_Tr` was empower over quantity held, sej per time over
joules. Dividing every stock by ten, with the flows unchanged, multiplied it by ten.

**The projection dropped its inputs.** `gia_project` wrote neither `quality_input` nor `output_mode`,
and reported 100% coverage.

### What the sources say

- *Rule 1*, as quoted by Bastianoni et al. (2011, Ecol. Modell. 222:2903) from Brown and Herendeen
  (1996): "All source emergy of a process is assigned to process output." Heat is not an output.
- *Odum & Odum (2000), Modeling for All Scales*, p. 396, gives a storage with depreciation `K1*Q`:

  ```
  DQ  = Jin - Jout - K1*Q
  St  = Eq/Q
  DEq = Stin*Jin - St*Jout
  ```

  The product removes emergy and the depreciation removes none. `Eq/Q` is stored **emergy** over stored
  quantity. The old code put the emergy **flow** over the stock.
- *Odum (1988, Science 242:1132)*, Fig. 1, tabulates it: 2000, 2 and 0.002 E3 J/day, the same
  2000 E3 sej/day at each, transformities 1, 1000 and 1 000 000 sej/J.

## Decision

1. **Energy entering a `sink` is used energy.** It carries no emergy and takes no share of a partition,
   exactly as a module's `used` leg does. The sink symbol is Odum §V's heat sink and nothing else.
2. **A pathway's transformity is the emergy it carries over the quantity it carries**: `Em / (total
   split)` on a partition, `Em / F` on each co-product, the declared `quality_input` from a source.
3. **A component's transformity is the one its products share.** Unequal co-products have different
   transformities, so their process has no single one. A component with no product is storing, and has
   `Em / (inflow - heat)`. At steady state this is Odum's `Eq/Q` (VAL-10).
4. **Where there is none, the output says so.** `gia_transformity_at` returns a flag, the CSV cell is
   empty and the report prints `-`. NFR-NUM-003 rules out NaN, and a 0 would read as a result.
5. **The projection carries `quality_input` and `output_mode`.** A pathway's mode is its own, else its
   origin's, as `gssk.schema.json` defines it. When the pathway becomes a gate, the mode goes on the leg
   leaving the origin, because the co-production is the origin's.

## Consequences

- `_Em` of a sink is 0. Emergy downstream of any heat loss rises, so `emergy_excess` and total empower
  change, and the generative step, which maximises empower, may choose differently.
- **An export drawn to a `sink` is read as heat.** Draw it to a storage.
- `_Tr` cells can be empty. IF-OUT-001 says when.

## What this does not decide

The first two points below describe the engine as this ADR left it. [ADR 0024](0024-emergy-path-by-path.md)
decides both.

- **Networks where paths cross inside a loop.** The pass finds loops by a depth-first walk and drops the
  one edge that closes each. That is not the same as excluding repeated passes *path by path*, which is
  what Tennenbaum's track summing and Le Corre and Truffet do. On Le Corre and Truffet (2012, J.
  Environ. Inform. 20(2):75):

  | Network | Printed | This engine |
  |---|---|---|
  | Sec 5.1, arc [4;5] | 200 | 200 with their node order; 40 when source 2 and node 4 are listed first |
  | Sec 5.2, arc [6;5] | 500 | 500 |
  | App. B, arc [6;5] | 100 | 100 |
  | Sec 5.3, arc [9;13] | 734.44 | 616.67 |
  | App. A, arc [6;5] | 35 | 10 |

  So on such networks a result can depend on the order the file lists its nodes. This predates this ADR.
  Fixing it means tracking emergy per path, which is its own change.
- **Which convention a split that feeds back follows.** For the network of Sec 5.1 (Brown and Herendeen
  1996, Fig. 8b) the published answers for the final product differ: 200 sej by track summing, 500 by
  Tennenbaum's emergy/co-emergy method (2015, Ecol. Modell. 313:333). `gia_emergy_carried` gives the
  first and `gia_emergy_at` the second. `gia_transformity_at` follows `gia_emergy_at`, so on a split that
  feeds back it is not `gia_emergy_carried` over the flow.
- **Emergy stored over time.** `Eq` is not integrated. The transformity is that of the current flows.

## Verification

T-EM-08 to T-EM-10 follow published *rules*, on synthetic networks worked by hand. VAL-10 follows a
published *equation*. VAL-11 and VAL-13 match *numbers printed in peer-reviewed papers*. VAL-12 matches
numbers from Odum (2007) as redrawn in a preprint (Brown 2025), which is not peer-reviewed.

The figures of Odum (1988) and Le Corre and Truffet (2012) were read as text extracted from the PDFs, not
from the page images. Every value used was recomputed from the stated inputs and agrees.
