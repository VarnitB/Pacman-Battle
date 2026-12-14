# Pac-Man AI Experiments

A collection of Python projects exploring artificial intelligence techniques through the classic Pac-Man environment.

This repository includes implementations and experiments covering Python fundamentals, search algorithms, reinforcement learning, multi-agent systems, and tournament-style competition.

## Setup

The projects use Python 3.8 or newer.

The key setup steps are:

1. Ensure Python 3.8+ is installed.
2. Create a Python virtual environment.
3. Install the dependencies from [requirements.txt](requirements.txt).
4. Install Tk for the graphical interface.
5. Clone the repository and run the project instructions below.

Example virtual environment setup:

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

## Projects

- [P0](p0/README.md) — Python and project environment fundamentals
- [P1](p1/README.md) — Pac-Man search algorithms
- [P2](p2/README.md) — Multi-agent decision making
- [P3](p3/README.md) — Reinforcement learning
- [P4](p4/README.md) — Capture-the-flag tournament agents

The underlying Pac-Man implementation is in the [pacman](pacman) directory. It provides the game engine, layouts, UI, agents, search utilities, and testing framework used by the experiments.

## Running the Projects

Detailed usage instructions, command examples, and project-specific notes are available in each project's `README.md` file.

For example, Pac-Man games can be launched from the repository root with:

```bash
cd pacman
python3 -m pacai.bin.pacman
```
