# Contributing

## Before making a change

- Check the relevant project documentation and open issues before changing an interface or design.
- Keep changes focused and use descriptive branches and commits.
- Update affected documentation alongside design changes. Engineering documents must include one of the lifecycle labels defined in [hardware revision management](docs/08-maintenance/hardware-revision-management.md).

## Hardware and CAD changes

- Preserve the stable design identifiers and native source files.
- Do not commit KiCad local state (`.kicad_prl`, lock files, autosaves, or `.history`).
- Record tool versions and verification evidence for changes that affect manufacturing or safety.
- Do not overwrite a released design. Follow the [hardware revision and release process](docs/08-maintenance/hardware-revision-management.md).

## Firmware and software changes

- Keep changes within the existing project structure and document any new toolchain or dependency requirements.
- Run the relevant build and tests when they are available, and report commands that could not be run.
- Do not describe a feature as implemented or verified unless there is corresponding code or test evidence.

## Documentation status

Use **Draft** for incomplete material, **Under Review** for material awaiting review, **Verified** when evidence supports the documented guidance, and **Released** for approved, traceable release documentation. Drafts are not approved manufacturing or operating instructions.