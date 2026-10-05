# QXW Merger

**Since 1.9 the QXW Merger is part of the [[Function Porter]].**

What it did — copy fixtures, fixture groups and functions from another workspace — the Porter does, and more: in step 2 tick **Fixtures and groups to copy into the target** (and/or functions, with everything they need), then **✓ Apply to the show** puts them into the [[Show in Progress]].

Differences from the old Merger:
- copied fixtures keep their address when it is free, otherwise they move to the first free block (reported) — the Merger never checked;
- groups are rebuilt on the copied fixtures (the Merger lost their members on files saved by QLC+);
- the Doctor checks the result, and the step can be undone.

An old session (`.qsk`) with a Merger source opens it as the Porter's source.

Since 2.3 the old `/api/merger/*` routes and `core/merger.py` are removed; use the Porter.
