# Copperleaf (open files)

## What this is

Copperleaf is an MCP-only circuit service that is being defined. You would use it from your own AI agent over a remote MCP connection. A circuit is kept as a graph (parts, pins, nets) and projected to KiCad files. ERC, DRC, netlist export and renders run through the headless `kicad-cli` as a separate process. Simulation checks run on headless ngspice.

This repository holds the open parts of that definition: formats, notes, an example and a playbook. It contains no code and no client. The MCP transport is remote HTTP only; there is no local stdio helper planned.

## Status

- Stage: defining.
- There is no hosted service yet.
- There is no price and there is no sign-up.
- There is no release.
- Nothing in this repository is a product release, a promise or an offer. Everything here is a draft and may change or be dropped.

## What is open

- JSON Schemas (draft) for the circuit graph, the netlist view, the snapshot manifest and the ERC/DRC finding report.
- Public notes on simulation checks.
- A draft list of the planned MCP tool groups.
- A small worked example: an RC low-pass board, hand-written.
- A short playbook for an agent that checks a design with a Copperleaf-style service.

## What stays closed and why

These are not in this repository:

- the hosted gateway
- accounts and keys
- billing and metering
- run workers and orchestration
- the full internal design model

They are the operated service and they hold private data. Nothing more is said about them here.

## Licenses

- Code and schemas: Apache-2.0. See `LICENSE` and `NOTICE`.
- Documents, examples and playbooks (`docs/`, `examples/`, `playbooks/`): CC-BY-4.0. See `LICENSE-docs`.
- `kicad-cli` and ngspice are separate programs under their own licenses. They are only run as separate processes, never linked or bundled.
- No GPL or AGPL code is in this repository.

## Repository layout

```
LICENSE                              Apache-2.0 text
LICENSE-docs                         CC-BY-4.0 text
NOTICE                               notices
README.md                            this file
schemas/
  circuit.schema.json                circuit graph (draft)
  netlist.schema.json                netlist connectivity view (draft)
  snapshot-manifest.schema.json      snapshot manifest (draft)
  erc-drc-finding.schema.json        ERC/DRC finding report (draft)
docs/
  sim-check-notes.md                 notes on simulation checks
  mcp-tools-draft.md                 planned tool groups (placeholders)
examples/
  rc-lowpass/                        hand-written RC low-pass example
playbooks/
  check-a-design.md                  draft playbook for an agent
```

## Contributing

Issues are welcome at https://github.com/sysci-labs/copperleaf-oss (this repository). Comments on the formats and the open questions are the most useful. There is no promise of a response time, and no promise that a suggestion will be taken up.

## Operator

Operated by SysteMirage, a solo developer in Taiwan. Site: inkmirage.xyz
