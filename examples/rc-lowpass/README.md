# Example: RC low-pass

A toy board: a single-pole RC low-pass filter.

**The files in this directory are hand-written illustrations. They are not the output of any tool.**

## Circuit

- J1: input connector. Pin 1 is the signal, pin 2 is ground.
- R1: 10 kOhm, in series with the signal.
- C1: 15.9 nF, from the output node to ground.
- J2: output connector.

Cutoff: fc = 1 / (2 * pi * R * C) = 1 / (2 * pi * 10000 * 15.9e-9), about 1001 Hz.

Nets:

- `IN`: J1.1, R1.1
- `OUT`: R1.2, C1.1, J2.1
- `GND`: J1.2, C1.2, J2.2

## Files

- `circuit.json`: the graph, valid against `../../schemas/circuit.schema.json`. The three pinout entries are shared; each part refers to one by `pinoutId`.
- `netlist.json`: the connectivity view with `source` set to `graph`, valid against `../../schemas/netlist.schema.json`.
- `rc-lowpass.cir`: a plain ngspice netlist with an AC sweep from 10 Hz to 100 kHz. It has no control block and no model files.
- `finding.sample.json`: two ERC findings, valid against `../../schemas/erc-drc-finding.schema.json`.

## About the sample findings

The two findings are illustrations, written by hand. The first is a library-symbol warning on R1. The second is a similar warning on C1, marked excluded with a comment. The circuit itself has no unconnected pins. The check types are written to look like kicad-cli ERC types but were not produced by it. Excluded findings are kept in the report but are not counted as failures.

The UUIDs in `circuit.json` are made up and are not real KiCad identifiers.
