# Hardware Revision Management

**Status:** Draft

## Purpose

Keep each mechanical, electronic, and firmware design reproducible without creating manual copies of every revision. Git history records design changes; Git tags identify reviewed release points. A design is not released merely because a tag or identifier exists.

## Design identifiers

Use a stable identifier for each independently versioned design. The identifiers below are the proposed project naming scheme:

| Identifier | Design |
| --- | --- |
| `BOX-MECH-001` | Cargo box and enclosure |
| `LOCK-CTRL-01` | Lock controller |
| `PWR-MGMT-01` | Power management |
| `BOX-PCB-001` | Main PCB |
| `FW-ESP32-001` | ESP32 firmware |

Keep the identifier in the design directory and the native CAD or project filenames. Do not change an identifier to represent a revision; use Git history and release tags for revisions. Where a design has a dedicated KiCad project, keep its `.kicad_pro`, `.kicad_sch`, and `.kicad_pcb` files together.

## Development and release lifecycle

1. Make design changes on a branch and review them through normal Git changes.
2. Keep work-in-progress changes in the design's source directory. Do not overwrite or delete a previously released state.
3. Before release, review the design, verify the relevant checks, and record the results and tool versions.
4. Create an annotated Git tag for the verified commit, using `<design-id>/v<major>.<minor>.<patch>` (for example, `LOCK-CTRL-01/v1.0.0`).
5. Link manufacturing outputs to that exact commit and tag. Keep required fabrication and assembly deliverables in the existing manufacturing/release areas; do not make manual copies of source designs to simulate revisions.

Use semantic version components consistently: major for incompatible design changes, minor for backward-compatible functional changes, and patch for corrections that do not change the intended interface. If the project adopts a different convention, update this document before the first release.

## Release contents and traceability

A hardware release should identify:

- Design identifier, release tag, and full Git commit.
- KiCad or CAD tool version and any required project-owned libraries.
- Reviewed source files and the applicable BOM and datasheet references.
- Fabrication outputs (for a PCB, such as Gerber and drill files) and assembly outputs (such as placement data and assembly drawings), as applicable.
- Verification results, limitations, and known issues.

Generated release files are deliverables, not substitutes for native source. Keep them only when they are needed to reproduce or manufacture that release. Never publish unverified outputs as released manufacturing data.

## Status labels

Use one of these labels in engineering documents:

- **Draft** — incomplete or not yet reviewed.
- **Under Review** — submitted for review; not approved for implementation or manufacture.
- **Verified** — checked against the stated requirements and evidence is recorded.
- **Released** — approved, traceable to a tagged commit, and suitable for its stated release purpose.

## Current lock-controller state

`hardware/electronics/schematic/kicad/LOCK-CTRL-01/` is the current lock-controller design directory. Its schematic is work in progress. The PCB is only a starting file, footprints have not been assigned, and the design is not released for fabrication. Continue development in place and use Git commits for history; create the first release tag only after review and verification.
