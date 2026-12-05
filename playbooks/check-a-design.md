# Playbook: check a design

Draft: describes the intended behavior of a service that does not exist yet.

For an agent using a Copperleaf-style service. Tool names are in `docs/mcp-tools-draft.md` and are placeholders.

## Steps

1. **Read the graph slice first.** Use `query` and read the full pinout of every part in the slice before you edit. Do not guess pin numbers or pin names.
2. **Edit.** Use `edit`. Read the structured check findings and the new revision it returns. Work from the new revision from here on.
3. **Generate.** Use `generate` for that revision. It is asynchronous: wait for the artifact references. If it is refused because board rules are unset, tell the human; do not invent rules.
4. **Read the ERC and DRC findings.** Look at these fields of each finding:
   - `severity`, `checkType` and `findingCategory`
   - `componentRefs` and `pinNumbers`
   - `excluded`, and `commentText` if present
   - `graphRev` and `kicadCliVersion`

   Rules for reading them:
   - Excluded findings are kept, with their comment, but are not counted as failures.
   - Unconnected items and schematic-parity errors are their own categories. Report them as such.
   - A missing or empty report is a failure, never a pass.
   - A result is stale when its `graphRev` or `kicadCliVersion` differs from the current values. Do not rely on a stale result; run again.
5. **Run the declared simulation checks.** Only the checks in the job's check plan count. See `docs/sim-check-notes.md`.
6. **Report only what was checked.** Never claim a pass beyond the declared checks. A run with no declared checks proves only that it finished (`executedOnly`).
7. **Report retry passes as retry passes.** A `passedOnRetry` result is not a clean pass. Say which attempt passed and what changed.

## Stop and ask the human

- Before any irreversible step, such as sending a design to fabrication.
- Before accepting a re-import proposal that you did not expect.
- For a custom footprint: never confirm it on the human's behalf. The human checks the preview and the key dimensions and confirms.

## Report

End with a short structured summary: the revision, the `kicad-cli` version, counts of findings by category (excluding excluded ones), the declared checks and their results, and anything stale or missing.
