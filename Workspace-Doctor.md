# Workspace Doctor

A read-only health check for QLC+ workspaces (`.qxw`). It never changes your file.

**Where it runs**
- **Before every export** of [[Quick Start]] and [[Function Porter]]: errors stop the export (nothing is written), warnings are listed in the result and the port report. The Porter only blocks on errors the target didn't already have.
- In the [[Show Book]] as the optional *Doctor summary* section.
- From the command line, on any file:

```bash
python -m core.doctor Show_v41.qxw                 # text report, exit code 1 if there are errors
python -m core.doctor Show_v41.qxw --all           # every finding, not only the first 10 per code
python -m core.doctor Show_v41.qxw --qxf ~/fixtures
python -m core.doctor Show_v41.qxw --json          # machine-readable
python -m core.doctor Show_v41.qxw --allow-fx 401,602 --min-severity warning
```

Fixture definitions (`.qxf`) next to the workspace are always loaded; add more with `--qxf`. Without a definition the channel-aware check D006 is skipped for that fixture (info I003).

## Checks

| ID | Severity | Check |
|---|---|---|
| D001 | error | File is not a valid QLC+ workspace: no XML declaration, no `<!DOCTYPE Workspace>`, not well-formed, wrong root |
| D002 | error | Duplicate fixture / fixture-group / function / VC-widget ID (widgets across all pages) |
| D003 | error | Dangling reference: step/bound scene/show/script → missing function; scene → missing fixture; RGB Matrix → missing group; button/slider → missing function; CueList with no chaser or a non-chaser |
| D004 | warning | Empty scene, degenerate chaser (0–1 steps), empty collection |
| D005 | warning | Scene sets some but not all channels of a fixture (LTP bleed) |
| D006 | warning | Strobe (Shutter) or internal-program (Effect) channel at a non-neutral value in a scene that is not intentional FX |
| D007 | warning | Same scene on a VC button and in a chaser step (latch conflict) |
| D008 | warning | No PANIC RESET function, or it is not on a VC button |
| D009 | warning | DMX address overlap |
| D012 | warning | VC input bindings on a universe whose input device is not patched (saved as None) |
| D015 | info | Unnamed function (`[NNN] Scene - Unassigned`) |
| D016 | warning | Function not used by any function or VC widget |
| I001 | info | Button with no function (label use) — StopAll/Blackout buttons excluded |
| I002 | info | VC pages in order |
| I003 | info | No fixture definition loaded — channel checks skipped |

**Intentional FX (D006).** A scene is FX when its own name or the name of any function that contains it (transitively) matches *strob, flash, `*`, punk, macro, program, audio, fx*, or when its ID (or a container's) is allow-listed. A value is neutral when it falls in a capability labelled *No function / No flash / Open / Off / DMX mode* or with preset `ShutterOpen`; without capabilities only 0 is neutral.

Findings are deterministic: checks run in ID order, items in document order.


## Coming next

Auto-fixes (renumber duplicates, complete scenes, create a PANIC RESET, …) arrive in v1.5. They will always write a new file (`<name>_doctor.qxw`) with a fix report — never overwrite yours.
