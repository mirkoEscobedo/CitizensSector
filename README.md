# CitizensSector

Private Windows ship-sprite experiments and a shared Codex/Claude workflow. The lab and original inputs remain in [ship-sprite-lab](ship-sprite-lab/README.md). Historical tooling provenance is in [vendor/README.md](vendor/README.md).

## Clone the project

Install Git for Windows, GitHub CLI (`gh`) and **Windows x64 Node.js 24 LTS with npm** on PATH. Install and authenticate your chosen Codex or Claude Code client separately. Each contributor needs their own GitHub account with repository access; agent subscriptions/login and GitHub authorization are separate.

Run in Command Prompt, under any parent directory (spaces are supported):

```bat
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git
gh auth status
git clone https://github.com/mirkoEscobedo/CitizensSector.git
cd CitizensSector
```

The root npm scripts require no npm dependency installation. In PowerShell, use `npm.cmd` to preserve `--` argument forwarding. The [issue #1 verification record](docs/ONBOARDING-VERIFICATION.md) describes the retired tooling setup.

## Set up the Python lab separately

For lab tasks, install **Python 3.12+ with pip/venv** on PATH. From the repository root, using Windows PowerShell 5.1 or later:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\ship-sprite-lab\scripts\setup.ps1
npm.cmd run lab -- doctor
npm.cmd run check
```

The setup script creates an isolated `ship-sprite-lab/.venv`, installs the lab, checks its dependencies and runs `doctor`. Pip needs access to `setuptools>=68` (build backend), `Pillow==12.3.0` and `numpy==2.3.5`. Later runs can still contact PyPI for build dependencies. Offline Python setup requires a separately prepared compatible wheelhouse.

If `python` is unavailable or selects the wrong interpreter, append `-Python 'C:\path with spaces\Python312\python.exe'`. A failed dependency install can be repaired by rerunning setup. An old shared-runtime lab `.venv` is preserved and rejected: move it aside before setup (do not reuse its machine-specific bundled Python). All new dependencies stay local; activation is optional.

## Checks and art inputs

Run commands from the repository root:

| Command | Purpose |
| --- | --- |
| `npm.cmd run check` | After lab setup: seven math/image/data checks, independent of private outputs and game |
| `npm.cmd run lab -- doctor` | After lab setup: Python dependencies and optional local capabilities |
| `npm.cmd run lab -- validate --ship idris` | After lab setup: art gates and export checks; requires generated candidates/raw input/export |

Onboarding needs no private game art, model, generated provider response, Blender or API key and makes no image-provider calls or game launches. Supplied reference PNGs are already tracked in `ship-sprite-lab/docs/references`; their presence does not grant redistribution rights. Full `run --methods available` needs the authorized cached provider PNG at `ship-sprite-lab/outputs/idris/raw/M4-attempt-01.png` (not in Git). Obtain that exact original and provenance from the human owner; do not substitute an image or invoke a provider during setup. `compare`/`validate` require candidate outputs; export validation also needs `outputs/idris/export/idris_lab/data/hulls/idris_lab.ship`. Missing outputs are actionable prerequisites, not a software-check failure.

For native-reference discovery, set `$env:STARSECTOR_HOME = 'C:\your game path\Starsector'` in your own session. Export currently reads `game_install` in `ship-sprite-lab/experiment.json` separately; review that local setting before an explicit export. Never commit another contributor's absolute game path. Native assets stay in ignored `reference-private/`; generated outputs stay in ignored `outputs/`. Read the lab README and [manual game smoke test](ship-sprite-lab/docs/SMOKE_TEST.md) before any explicit game run. M2/M3 additionally need an authorized genuine mesh/Blender; onboarding does not acquire them.

## Start an agent and first task

Start a **new session at the repository root** with `codex` or `claude`. Shared rules live in root `AGENTS.md`; regular root `CLAUDE.md` contains the literal `@AGENTS.md` import, with no Windows symlink.

- Codex: ask “Which instruction files are active, and what CitizensSector checks and asset ownership rules apply?” Confirm the root `AGENTS.md` rules are reported. [Official instruction discovery/verification guidance](https://developers.openai.com/codex/guides/agents-md).
- Claude Code: inspect `/context` to confirm `CLAUDE.md` and imported `AGENTS.md` are loaded; ask the same question. [Official import guidance](https://code.claude.com/docs/en/memory#share-one-file-with-other-coding-tools).

Each contributor should verify instruction loading in a fresh session on their own machine and run the setup and checks above for lab work.

Choose a scoped issue for the first implementation task. Have the maintainer assign exactly one human owner (self-assign requires repository permission). Record assistant, branch/current commit, dependencies and acceptance criteria using the issue template before implementation. Multi-session work is issue-scoped.

Start from a clean checkout. Confirm that `origin` points to this repository and that the issue is assigned to you. Fetch the tip of `master` into `FETCH_HEAD` without switching to or updating local `master`. If the remote tip changes during verification, fetch and verify it again before creating the branch.

```powershell
git remote get-url origin
gh issue list --state open
$issue = Read-Host 'Assigned implementation issue number'
$slug = Read-Host 'Short branch slug (lowercase words with hyphens)'
gh issue view $issue
$branch = "task/$issue-$slug"
$changes = git status --porcelain
if ($LASTEXITCODE -ne 0 -or $changes) { throw 'Start in a clean worktree.' }
git fetch --no-tags --refmap= origin refs/heads/master
if ($LASTEXITCODE -ne 0) { throw 'Could not fetch master.' }
$base = git rev-parse --verify 'FETCH_HEAD^{commit}'
if ($LASTEXITCODE -ne 0) { throw 'Fetched base is not a commit.' }
$remote = git ls-remote --exit-code origin refs/heads/master
if ($LASTEXITCODE -ne 0 -or ($remote -split '\s+')[0] -ne $base) { throw 'Fetch and verify master again.' }
git switch --no-track -c $branch $base
if ($LASTEXITCODE -ne 0) { throw 'Could not create a fresh task branch.' }
git rev-parse HEAD
codex
# Or run: claude
# For lab work, run the separate lab setup above before checking:
npm.cmd run check
git diff --check
git status --short
git add --interactive
git commit -m "Describe the completed task"
git push -u origin $branch
gh pr create --base master --fill
```

Fill the PR template and include `Closes #<issue-number>` only when its scope is complete. An independent human reviewer must approve the current PR head and all required checks must pass. Merge into `master` through the PR using **Create a merge commit** (non-fast-forward). Do not self-approve or bypass review or checks.

Before editing a shared sprite, explicitly agree on one active editor; comments are not an atomic lock. Hand off with completed work, exact commit, changed assets/interfaces, checks/visual evidence, remaining work, blockers and next human owner. Keep credentials out of instructions and commits.
