## CitizensSector

- `ship-sprite-lab/` owns the Python experiment, editable `assets/idris/`, presets, CLI, and art documentation.
- Lab setup is separate: `powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\ship-sprite-lab\scripts\setup.ps1` (Python 3.12+ with pip/venv). See README.md for checks and missing inputs.
- After lab setup, run `npm.cmd run check` for software and data checks and `npm.cmd run lab -- doctor` for lab diagnostics.
- Art validation is separate: with authorized inputs and outputs available, use `npm.cmd run lab -- validate --ship idris`, inspect its gates and exact PNGs/report at 100/50/25%, silhouettes, openings, alpha edges, landmarks and component shape. A zero exit or structural pass does not prove visual quality or game readiness. Record missing evidence. Game loading is an explicit manual smoke test in `ship-sprite-lab/docs/SMOKE_TEST.md`.
- Preserve original inputs, source provenance, geometry, private references and generated-output ignores. Onboarding never generates provider images or launches games. No LoRA, animation, hardpoints or faction work under the setup issue.
- Work crossing sessions or contributors uses a scoped GitHub issue with one human assignee/owner, assistant, exact branch/commit, dependencies and acceptance criteria. Keep `master` and existing history; use one isolated `task/<issue>-<slug>` branch per implementation issue and a linked PR targeting `master`.
- One active editor per shared sprite asset. Agree on ownership before parallel edits; comments alone cannot atomically lock an asset. Do not overwrite another contributor's work.
- Before review, inspect the diff, run relevant checks and record visual evidence or unavailable checks. Request human review of the linked PR; merge after review/checks. Keep unrelated tasks out of the PR.
- A handoff records completed work, exact commit, changed assets/interfaces, checks and visual evidence, remaining work, blockers/dependencies and next human owner. Use the PR template. GitHub/agent authentication belongs to each contributor locally; never commit tokens.
