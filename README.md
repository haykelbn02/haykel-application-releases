# Haykel Application Releases

Public downloads for Haykel Ben Nasr's applications. The source code is private; this repository hosts release packages only.

## BenNasr RTU Simulator

Multi-protocol RTU simulator (Modbus TCP, ROC Plus, DNP3) with a web UI. Device logic in Structured Text (IEC 61131-3): calculations, conditions, loops, timers and counters. CSV import and export of points.

- **Download:** see [Releases](https://github.com/haykelbn02/haykel-application-releases/releases) (tags `rtu-simulator-vX.Y.Z`). Get the `-setup.exe` installer or the portable zip.
- **Requirements:** Windows 10/11, 64-bit.
- **License:** a license key is required. Instructions are in `CUSTOMER_GUIDE.md`, attached to each release.
- **Guides:** [Installation and user guide](docs/rtu-simulator/CUSTOMER_GUIDE.md) · [Scripting guide](docs/rtu-simulator/SCRIPTING.md) (device logic in Structured Text, with examples).

## BenNasr PAC

Edge gateway: reads field devices (Modbus TCP, ROC Plus, DNP3) and publishes their values to an OPC UA server such as Ignition. Web UI, alarms, write-back.

- **Download:** see [Releases](https://github.com/haykelbn02/haykel-application-releases/releases) (tags `bennasr-pac-vX.Y.Z`).
  - Windows 10/11 (64-bit): `-setup.exe` installer or the portable zip.
  - Docker: `docker-amd64.zip` for x86-64 PCs and servers, `docker-arm64.zip` for Raspberry Pi 3/4/5 (64-bit OS).
- **License:** a license key is required. Instructions are in `CUSTOMER_GUIDE.md`, attached to each release.

## Documentation

- **[System overview (PDF)](https://github.com/haykelbn02/haykel-application-releases/raw/main/docs/BenNasr-System-Overview.pdf):** how the RTU Simulator, the PAC, OPC UA and Ignition work together, with workflow diagrams and a step-by-step demo setup.
