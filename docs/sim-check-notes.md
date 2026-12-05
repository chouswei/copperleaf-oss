# Simulation check notes (draft)

Public notes on how simulation checks are meant to work in a Copperleaf-style service. The service is being defined and does not exist yet. Nothing here has been run.

## Scope of a pass

- A pass covers only the checks declared in the job's check plan.
- A plan with no checks gives `executedOnly`. That proves the run finished and nothing else.
- Only nominal component values are used. Tolerance corners, Monte Carlo and temperature sweeps are out of scope for now and undecided.

## Engine

- The engine is a pinned, headless ngspice, run as a separate process.
- There are no solver-option retries unless the plan declares them.
- Every attempt is recorded.
- A pass reached on a retry is reported as `passedOnRetry`, never as a clean pass.

## Retry passes and requirements

- A retry pass verifies a requirement only if that requirement opted in. The default is off. The link notes the retry.
- Changing the opt-in marks every verify link to that requirement stale.
- Only the design owner, acting directly with a recorded approval, may turn the opt-in on. Any writer may turn it off.
- This rule cannot be enforced until the service can tell the owner from an agent key. That is an open item.

## Staleness

- Results are tied to a plan hash and a graph revision.
- A result goes stale when either changes.

## Projection check

- The projection check compares the kicad-cli netlist of the generated schematic with the graph's nets. See `schemas/netlist.schema.json` for the view used on both sides.
- Any mismatch blocks the preview or export.

## Vendor models

- Vendor simulation model files are private to the uploader. They are never in this repository.

## Example

`examples/rc-lowpass/rc-lowpass.cir` is a plain ngspice netlist for a single-pole RC low-pass. It is a hand-written illustration. It declares no checks, so a run of it alone would give `executedOnly`.

## Open questions

- Corners: whether and how tolerance corners are added.
- Whether an opt-in change should also mark ERC/DRC-derived links stale.
- Whether option lines inside vendor model files are refused, allowed or recorded.
- Net classes in the netlist compare.
- Checking the KiCad tokens against real kicad-cli 10.0.8 output. Nothing here has been run yet.
