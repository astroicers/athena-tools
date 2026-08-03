## Tool contribution checklist

- [ ] I have signed the **CLA** (required before merge — see CONTRIBUTING.md).
- [ ] `athena-tool.toml` validates against `schema/athena-tool.schema.json`.
- [ ] `techniques` are real MITRE ATT&CK IDs and accurately describe the tool.
- [ ] Phase 1: the tool is **targetless** (needs no victim-IP injection).
- [ ] `sensitive` is set correctly (`true` → gated/private catalog; ADR-172 D4).
- [ ] This tool is for **authorized** security use only (I understand the dual-use restrictions).
- [ ] The container builds and speaks FastMCP streamable-http on the declared port.

## What does this tool do?

<!-- Short description: what it does, which techniques, typical authorized use. -->
