# Retrievr Box

Modular cargo box mounted on the Unitree Go2 for secure item delivery across campus.

> **Development status:** Early design. The lock-controller schematic is in progress; the PCB, firmware, and system validation are not complete.

## Project overview

Retrievr Box is a project to design a secure, modular cargo enclosure for a Unitree Go2 quadruped robot. The intended system combines a mechanical enclosure and robot mounting interface with an electronically controlled lock, an ESP32-C3-based controller, and a communication interface for integration with Rivo.

### Goals and planned capabilities

- Carry and secure small items during campus deliveries.
- Mount the enclosure to the Unitree Go2 without obstructing the robot's operation.
- Control and monitor the enclosure lock through dedicated electronics.
- Define electrical and communication interfaces that can be integrated with Rivo.
- Document manufacturing, assembly, and verification as the design matures.

These are project goals, not claims that the functions are implemented or validated.

## System architecture

The planned system is organized into four areas:

1. **Mechanical:** cargo enclosure, internal layout, and Go2 mounting hardware.
2. **Electronics:** power and lock-control circuitry, connectors, wiring, and PCB.
3. **Firmware:** an ESP32-C3 target for lock control and system communications.
4. **Integration and validation:** Rivo-facing interfaces, assembly, and test procedures.

The architecture and interfaces are still drafts. See [system architecture](docs/01-system-architecture/system-architecture.md) and [hardware revision management](docs/08-maintenance/hardware-revision-management.md).

## Hardware and development status

| Area | Current status |
| --- | --- |
| Robot platform | Unitree Go2 is the intended host platform. |
| Lock controller | KiCad project [`LOCK-CTRL-01`](hardware/electronics/schematic/kicad/LOCK-CTRL-01/README.md) exists; its schematic is being developed. |
| PCB | The board is an empty starting point; footprints have not been assigned. |
| Firmware | ESP32-C3 is the planned target; the firmware scaffold is not yet buildable. |
| Mechanical enclosure | Design and verification are pending. |
| Integration and tests | No verified system test results are recorded yet. |

Do not treat draft documentation or the current CAD files as released manufacturing data.

## Reproduce the current design environment

1. Clone the repository:

   ```sh
   git clone https://github.com/RetrievrGo/retrievr-box.git
   cd retrievr-box
   ```

2. Install **KiCad 10.0** and open `hardware/electronics/schematic/kicad/LOCK-CTRL-01/LOCK-CTRL-01.kicad_pro`. The project was generated with KiCad 10.0; use that version to avoid file-format incompatibilities.
3. Firmware builds are not reproducible yet: the ESP-IDF project files are placeholders, and no ESP-IDF version or dependency lock is defined.

KiCad local project state and autosaves are intentionally excluded from version control. The schematic, board, project settings, and project-owned libraries remain versioned.

## Repository map

```text
docs/                 Engineering documentation, architecture, validation, and decisions
hardware/
  electronics/        KiCad design, BOM, datasheets, and wiring
  mechanical/         CAD sources, assemblies, exports, and materials
  assembly/           Assembly and inspection documentation
  manufacturing/      Manufacturing outputs and release locations
firmware/esp32-c3/     ESP32-C3 firmware project scaffold
interfaces/            Electrical maps and Rivo communication schemas
tests/                 Electronics, firmware, integration, and mechanical test areas
tools/                 BOM, CAD, and firmware utility areas
.github/workflows/     Repository automation
```

## Documentation

Documentation is labeled **Draft**, **Under Review**, **Verified**, or **Released**. Only verified or released documents should be used as approved procedures or design references.

- [Project overview](docs/00-project-overview/project-overview.md)
- [System architecture](docs/01-system-architecture/system-architecture.md)
- [Electrical design](docs/02-electronics/electrical-design.md)
- [Mechanical design](docs/03-mechanical/mechanical-design.md)
- [Firmware architecture](docs/04-firmware/firmware-architecture.md)
- [Rivo communication protocol](interfaces/rivo-communication/protocol.md)
- [Verification plan](docs/06-validation/verification-plan.md)
- [Hardware revision management](docs/08-maintenance/hardware-revision-management.md)
- [Changelog](CHANGELOG.md)
- [Contribution guide](CONTRIBUTING.md)

## License

The repository includes a `LICENSE` file, but it is currently empty. No license has been established; check with the maintainers before reusing or distributing project materials.
