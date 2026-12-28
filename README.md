# RISC-V Game of Life

> Conway's Game of Life in RISC-V assembly, played with buttons and LEDs on a simulated Gecko5 board.

![Button layout](docs/buttons.jpeg)

## Overview

This is a simplified version of [Conway's Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life) that runs on a multicycle RISC-V processor. Each cell follows four rules:

- **Underpopulation:** a live cell with fewer than two live neighbours dies
- **Overpopulation:** a live cell with more than three live neighbours dies
- **Reproduction:** a dead cell with exactly three live neighbours becomes alive
- **Stasis:** a live cell with two or three live neighbours survives

## Features

- Predefined and random starting seeds
- Adjustable speed and number of steps
- Pause and reset
- Walls defined by masks
- Output on LEDs and a seven-segment display

| Button | Action |
|---|---|
| **jc** | Cycle through the predefined seeds |
| **jr** | Start the game |
| **b0–b2** | Set the number of steps (hexadecimal) |
| **jt** | Generate a random seed |
| **jb** | Reset the game |

## Tech Stack

RISC-V assembly (RV32I), GNU RISC-V toolchain, Make

## How to Run

The `Makefile` expects the RISC-V GNU toolchain in `/opt/riscv/bin`. To assemble the game:

```bash
git clone https://github.com/nehachak1/a-game-of-life.git
cd a-game-of-life
make assembly_gol
```

This creates `out/gol` and `out/gol.bin`. To play it, load the program in the Gecko5 simulator, a VS Code extension provided by the course. The processor's Verilog files are not in this repository.

## Project Structure

```text
├── gol.s       the game
├── mmio.ld     linker script with the memory map
├── Makefile
└── docs/       button layout and course documents
```

## Course Context

Built for **CS-200 Computer Architecture** at EPFL.
