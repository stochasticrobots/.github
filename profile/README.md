<img src="https://stochasticrobots.com/favicon.svg" width="64" alt="Stochastic Robots">

# Stochastic Robots

Small ESP32 robots, from the desk to the lake, and the off-grid radio network that lets them talk. Each one is designed in CAD, simulated before you solder, driven by an AI agent, and tested with evals, because the agent never does the same thing twice.

## What's here

- The site and the write-ups: https://stochasticrobots.com
- Public build repos. They will appear here as each build ships, with the CAD, firmware and sim files to make it yourself.
- The series is called Agent Navy: a fleet of small vehicles on one mesh, built one at a time.

## How results are labelled

Every result says where it came from:

- **SIM ONLY**: simulation, no hardware.
- **REAL ROBOT**: a real robot did it.
- **BENCH**: a measurement on the bench, such as a link test.
- **FIELD**: a measurement outdoors.

A pass rate always comes with its run count. "9 of 10" is a result. "It works" is not.

## Licences

- CAD: CC BY 4.0
- Code: Apache-2.0

## Safety and contact

Firmware keeps a heartbeat, a kill switch and clamped limits. See [SECURITY.md](https://github.com/stochasticrobots/.github/blob/main/SECURITY.md) to report a problem: security@stochasticrobots.com

By JD. https://stochasticrobots.com
