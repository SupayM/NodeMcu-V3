# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository is an **Eagle CAD library** for the NodeMCU V3 module — a Wi-Fi development board based on the ESP8266 chip. Eagle libraries define reusable schematic symbols and PCB footprints for use in Autodesk Eagle (now part of Fusion 360) PCB design projects.

## Repository State

The repository currently contains only:
- `LICENSE` — GNU General Public License v3
- `README.md` — Minimal project description

No Eagle library files (`.lbr`) have been committed yet. Future work involves adding the actual library file(s).

## Eagle Library File Format

Eagle library files use the `.lbr` extension and are XML-based. A single `.lbr` file typically contains:
- **Symbols** — schematic representations (under `<symbols>`)
- **Packages** — PCB footprints (under `<packages>`)
- **Devicesets** — logical devices linking symbols to packages (under `<devicesets>`)

The NodeMCU V3 pinout to capture includes: 30 pins (D0–D8, TX/RX, 3V3, GND, VIN, RST, A0, SD0–SD3, CMD, CLK, EN).

## Conventions

- Keep one `.lbr` file per module variant if multiple board revisions are added.
- Name the deviceset `NODEMCU-V3` and match pin names exactly to the silkscreen labels on the physical board.
- Commit `.lbr` files directly — no build step is required; Eagle reads them as-is.
