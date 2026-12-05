# MCP tools (draft)

> **DRAFT. Names, arguments and limits below are placeholders and will change. No server exists yet.**

## Planned tool groups

| Tool | Purpose |
| --- | --- |
| `query` | Read bounded slices of the circuit graph, with the full pinout of every part in the slice. |
| `edit` | Apply a graph edit. Returns structured check findings and the new revision. |
| `generate` | Pin a graph revision, project it to KiCad files, run ERC and DRC, and return artifact references asynchronously. Refused while board rules are unset. |
| `render` | 3D PNG on request only, asynchronous. |
| `reimport_upload` | Bring edited KiCad files back as a proposal. |
| `reimport_decide` | The owner or an editor accepts or rejects a re-import proposal. |
| `source_upload` | Upload a large input once and reference it by id. The agent's HTTP client moves the bytes, not the model's context. |
| `artifact_get` | Fetch an artifact by id. The agent's HTTP client moves the bytes, not the model's context. |
| `library_submit` | Propose a part entry. |
| `library_status` | Read the qualification state of a proposed part entry. |
| `footprint_params` | Create, update or confirm a custom footprint. The user checks a preview and key dimensions; the agent never confirms for the user. |
| `share` | Grant or revoke access. Owner only. |
| `report_wrong_entry` | Report a library entry that looks wrong. |
| `design_export` | Git-friendly export of a design. |

## Principles

- Remote HTTP transport only.
- One logical server.
- Every call carries an agent key. No keys or accounts are in this repository.
- Inputs are uploaded once and referenced by id, never inlined.
- Every tool returns structured findings, not prose.
- No internal session identifier ever appears in tool output.
