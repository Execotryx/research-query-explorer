# RQE SOARS — OpenSpec change bundle

The archive is a portable OpenSpec `spec-driven` change, not implemented software. It contains 14 capability specs, 64 requirements, 132 scenarios and 62 unchecked implementation tasks.

## Import

Copy the folder `openspec/changes/add-research-query-explorer-soars` into the target repository's `openspec/changes/`. If OpenSpec has not been initialized, install its official CLI and initialize it for Codex first (check installed CLI help for the supported options):

```powershell
npm install -g @fission-ai/openspec@latest
openspec init --tools codex
openspec validate add-research-query-explorer-soars --strict
openspec status --change add-research-query-explorer-soars
```

Then in Codex use `$openspec-apply-change add-research-query-explorer-soars` (or the apply skill name installed by your OpenSpec version). Read the change's source reference and design before implementing. Never overwrite an existing project config or change folder blindly. This bundle assumes a new RQE capability baseline; reconcile if current specs already define these capabilities.

`validation-report.json` records local structural validation. The official CLI was not available and npm registry DNS failed in the authoring environment; run the official strict validator locally before apply. No code implemented, paid requests made, repository edited or target hardware tested.

The original v2 plan is included byte-for-byte, with a requirement/task traceability matrix. Source is Russian; OpenSpec artifacts are English for Codex. The source plan's assumptions, optional capabilities, and P0 verification obligations remain.

Format reference: https://openspec.dev/docs/schemas/spec-driven
