# Acceptance status

Goal: host MCP Fundamentals in Icode's apps layout without weakening or rewriting the course's lessons, starter/solution TypeScript or assessment assertions. This branch stays unmerged unless the owner authorises a merge.

## Repositories

- Engine: `IcodeNet/Icode-workshop`, pinned in `icode/engine.json`.
- Course: `IcodeNet/mcp-fundamentals`, branch `feat/icode-workshop-host`, PR https://github.com/IcodeNet/mcp-fundamentals/pull/1.

## Acceptance

The course workflow (`.github/workflows/validate.yml`) is the acceptance gate. On the branch head it covers setup, source-integrity checks, all 26 variant outcomes matching the baseline, 38 instructional documents, a learner failing-to-passing edit, reset/restore/progress, browser navigation through 13 steps, a real official Inspector connection, restart and owned-port cleanup, the lesson `src/index.ts` link opening the playground file, and "Reload file" picking up an external edit.

The baseline is commit `9a5336cc825ae7f502bad57dcd3c89eb362bfe9b`: 13 failing starters and 13 passing solutions. Exported evidence is in `icode/baseline-results.json` and `icode/baseline-evidence.json`; regenerate it only when the baseline changes.

`icode/acceptance.mjs` also checks that the course lockfile holds no other workshop engine packages.

## Boundaries

Lesson video links are external and may require authorisation. General executable MDX, live tutor/Langfuse/Cosmos and an external assistant connection are out of scope. The learner's course MCP server is distinct from Icode's read-only assistant MCP.

Any change keeps the full workflow green and keeps the course's assertions unchanged. No force pushes.
