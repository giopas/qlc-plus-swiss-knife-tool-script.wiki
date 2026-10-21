# QXW Merger

> **In one minute.** The QXW Merger copied lights, groups of lights and functions from one show into another. It is now part of the [[Function Porter]], which does the same and more. Example: you want the six PARs of the pub show inside your festival show. Open the Porter, tick the PARs in step 2, and apply.

**Since 1.9 the QXW Merger is part of the [[Function Porter]].**

The Porter does what the Merger did (copy fixtures, fixture groups and functions from another workspace) and more. In step 2, tick **Fixtures and groups to copy into the target**, and/or the functions with everything they need. Then **✓ Apply to the show** puts them into the [[Show in Progress]].

Differences from the old Merger:
- Copied fixtures keep their address when it is free. Otherwise they move to the first free block, and the move is reported. The Merger never checked.
- Groups are rebuilt on the copied fixtures. The Merger lost their members on files saved by QLC+.
- The Doctor checks the result, and you can undo the step.

An old session (`.qsk`) with a Merger source opens it as the Porter's source.

Since 2.3 the old `/api/merger/*` routes and `core/merger.py` are gone, so use the Porter.
