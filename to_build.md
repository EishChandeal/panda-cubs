# How pandas itself is layered

(BlockManager underneath, Series/DataFrame as the user-facing skin), so starting at the Array/Block level isn't just "harder mode," it's structurally correct. Here's how I'd sequence it.

**Phase 0** — Read before you write (short, don't skip) Skim pandas' actual internals structure once, just enough to steal the shape, not the code:
• pandas/core/arrays/ — the ExtensionArray interface
• pandas/core/internals/blocks.py — how they group same-dtype columns into blocks
• pandas/core/dtypes/ — how dtype is tracked separately from storage
You're not reading this to copy it. You're reading it to know what problems exist before you hit them yourself — null handling, dtype coercion, views vs copies. That's 1-2 hours, not a deep dive.

**Phase 1** — TypedArray (hand-written, solo) A single-dtype, 1D array wrapping a Python list or array.array/numpy buffer, with:
• dtype tracking + validation on insert
• null/missing value representation (this is the single hardest real design decision — decide early: sentinel value vs bitmask vs None-in-object-array)
• basic ops: indexing, slicing, **len**, **repr**, arithmetic with broadcasting
• copy vs view semantics on slicing (this is where most naive implementations get it wrong)

Write this fully by hand. No AI. This is the part that builds the instinct you're after.

**Phase 2** — Diff-check against your own design intent Before asking AI anything, write down (in a doc) what you intended: your null-handling choice, your view/copy contract, your dtype rules. Then have AI implement the same spec independently in a scratch file. Diff its version against yours. Where it diverges, ask: is it a bug, a different valid tradeoff, or did my spec leave a gap it filled arbitrarily? That log becomes your first practice run of the DataAnnotation-style skill, on your own code instead of a stranger's repo.

**Phase 3** — Block layer Group multiple TypedArrays by dtype into a Block, handle mixed-dtype storage, decide consolidation strategy (when do you merge blocks of the same dtype?).

**Phase 4** — Series, then DataFrame Only now, the user-facing layer on top — indexing (.loc/.iloc semantics are a rich source of edge cases), alignment on operations between two Series with different indices, groupby if you want to push further.

**Phase 5** — Production practice layer (parallel, not sequential) Once Phase 1-2 exist: property-based tests (hypothesis library — great fit here, since array-like invariants are easy to state as properties), benchmarks vs real pandas on the same ops, a CI config, type hints checked with mypy.
