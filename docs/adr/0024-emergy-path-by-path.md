# ADR 0024 — Emergy is followed path by path from each source

- **Status**: accepted
- **Date**: 2026-12-30
- **Depends on**: [ADR 0018](0018-giannantoni-test-protocol.md) — oracles are equations or printed
  numbers; [ADR 0023](0023-heat-transformity-and-the-projection.md) — what carries emergy
- **Records**: srs.md FR-EM-011; amends FR-EM-003, NFR-LIM-001

## Context

Rule 4 says emergy in a feedback is not counted twice. The engine applied it by dropping one pathway from
each loop: the one that a depth-first walk, starting at the first component in the file, found closing it.
ADR 0023 recorded two consequences. Networks whose paths cross inside a loop gave a different number from
the published one, and listing the same components in another order could change the answer.

### What the sources say

- **Le Corre and Truffet (2012, J. Environ. Inform. 20(2):75, doi 10.3808/jei.201200222)** define the
  emergy on an arc from the paths that lead to it from each source and repeat no node. Shares multiply
  along a path. Paths that part at a split add, paths that part at a co-product take the maximum, and
  sources add. They print results for five networks.
- **Brown and Herendeen (1996)** compute by hand the case of a split that feeds back (Fig. 8b). Sources of
  400 and 100 enter two processes, and the second returns 60% of its output to the first. The final
  product has 200.
- **Tennenbaum (2015, Ecol. Modell. 313:333)**, a reply, gives 500 for the same product by a different
  method, emergy/co-emergy. That method solves a linear system and assigns the final product all the
  source emergy.

- **Tennenbaum (1988, M.S. thesis, University of Florida), Appendix II, pp. 122-127**, read after this
  was decided, prints a BASIC program that reports two numbers for each component: "acyclic" and "total"
  source requirements. For the Fig. 8b network they are 200 and 500 for the final product, so both
  answers are in the thesis. The program has splits only, no co-products.

### What was not read

Only Appendix II of Tennenbaum's 1988 thesis was available, not the chapters that define the method.
Tennenbaum's 2015 "Emergy and co-emergy" (abstract only) and Le Corre, Truffet and Lahlou (2015) are
known only through the papers above.
Brown and Herendeen (1996) and Le Corre and Truffet (2012) were read as text extracted from the PDFs, not
from the page images. The method here is Le Corre and Truffet's. On
networks of splits it is Tennenbaum's acyclic source requirement, with the difference below.

## Decision

1. **Follow every path from each source that visits no component twice.** A split passes on its share of
   the products, with fed-back branches counted as products. A co-product passes on the whole. Where
   paths part at a split their contributions sum; where they part at a co-production the largest counts;
   sources sum.
2. **Every emergy output derives from that one pass.** `gia_emergy_at`, `gia_emergy_carried`,
   `gia_transformity_at` and the excess now agree on a split that feeds back, which they did not.
3. **Follow all paths only inside loops.** A path that leaves a strongly connected component cannot
   return, so what lies beyond it is computed once and reused. A network without loops costs no more
   than its size.
4. **Refuse a model with too many paths.** The number of paths can grow exponentially with the size of a
   loop. Past `GIA_MAX_TRACK_STEPS` the pass returns `GIA_E_LIMIT` (NFR-LIM-001). The count uses the
   structure, so a model is refused at every time or at none. Eight components each feeding every other
   are followed; nine are refused.

## Consequences

- **This chooses a convention.** For Brown and Herendeen's Fig. 8b the final product has 200 and not 500.
  Emergy fed back stays with the loop and does not reach the final product, so when a split feeds back,
  the emergy of the final products adds up to less than the emergy of the sources. That is what track
  summing means, and it is the main objection of those who prefer the other method.
- Only models with loops change. No output of the five example seeds does, trajectory or generated graph.
- The generative step maximises total empower, so in other models it may choose a different pathway.
- The limits of 64 inflows, and of 64 components with a co-production, belonged to the old pass. They are
  kept here so that this change does not also widen what is accepted.

## Where this differs from Tennenbaum's 1988 program

Transcribed and run on random networks of splits, the program agrees with the engine on every network of
three to five components. From six components it can give more. Line 3500 removes routes that return to
their starting component, but not routes that pass twice through a component in the middle, and it
follows routes of up to N - 1 steps, where N is the number of components. So its answer can change when a
component connected to nothing is added: for `a -> b <-> c -> d -> e` with half of c fed back, e has 50,
and 75 once two idle components are present. The engine gives 50 both times.

Whether the program was meant to do this cannot be said from the appendix. The engine keeps the strict
rule, which is the one Le Corre and Truffet state and their printed numbers confirm (VAL-13).

## Verification

| Le Corre and Truffet 2012 | Printed | Before | Now |
|---|---|---|---|
| Sec 5.1, arc [4;5] | 200 | 200, or 40 with source 2 and node 4 listed first | 200 in either order |
| Sec 5.2, arc [6;5] | 500 | 500 | 500 |
| Sec 5.3, arc [9;13] | 734.44 | 616.67 | 734.44 |
| App. A, arc [6;5] | 35 | 10 | 35 |
| App. B, arc [6;5] | 100 | 100 | 100 |

VAL-13 checks these *published numbers*. T-EM-11 follows the *published definition* on random networks: a
plain walk of every path, which shares no partial results and knows nothing of loops, has to agree, and
reordering the model has to change nothing. VAL-14 checks the engine against Tennenbaum's *published
program*, and pins the difference described above.
