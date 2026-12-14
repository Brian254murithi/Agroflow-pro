# SETUP_REPORT.md

## 1. Project overview

- **Project**: REA (Reverse Engineer Anything) / `rea-agents` v7.0.0
- **Repository**: https://github.com/morluto/rea (source checkout inspected locally)
- **Purpose**: Local-only reverse-engineering CLI and MCP server. It exposes shared CLI/MCP workflows for analyzing native binaries, JavaScript/Electron apps, .NET assemblies, web/runtime artifacts, etc., with evidence-oriented results. This is **not** a web frontend/backend app with a database.
- **Primary interfaces**: `rea` CLI (`scripts/rea.mjs` -> compiled `dist/`) and MCP server (`rea mcp` / stdio or HTTP).

## 2. Detected technology stack

| Area                     | Detected                                                                                                                                                                                             |
| ------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Language/runtime         | TypeScript (ESM), Node.js                                                                                                                                                                            |
| Package manager          | npm (`package-lock.json`, `packageManager: npm@11.21.3`)                                                                                                                                             |
| Build/orchestration      | TypeScript compiler, Turbo (`turbo.json`), custom scripts in `scripts/`                                                                                                                              |
| Tests                    | Vitest (`vitest.config.ts`, multiple test projects)                                                                                                                                                  |
| Lint/format              | oxlint, oxfmt, knip, jscpd                                                                                                                                                                           |
| Native/bridge components | Python bridges (`bridge/`, Hopper/IDA/mitmproxy/pwntools/agentenv), Java bridges (Ghidra/JADX), Swift/native helpers, Windows native addon (`native/windows/build/`, **missing in source checkout**) |
| Docs/site                | VitePress (`docs/`, `website/`), Python helper scripts                                                                                                                                               |
| Other ecosystems         | Optional Frida dependency; third-party submodules declared in `.gitmodules` (binwalk, unblob, wakaru, ghidra-nativeaot, jadx-headless-mcp, etc.)                                                     |

## 3. Dependencies installed

- Ran `npm ci --no-audit --no-fund` in `C:\Users\brian\Downloads\Compressed\rea-main\rea-main`.
- Result: **697 packages added**. `npm ci` completed; Husky prepare reported `.git can't be found` (expected: this checkout is not a git repo).
- `npm run deps:check` passed after install.
- Node 24.22.1 was downloaded from `https://nodejs.org/dist/v24.22.1/node-v24.22.1-win-x64.zip` to `C:\Users\brian\AppData\Local\Temp\opencode\rea-node-24\` and SHA256 verified against `SHASUMS256.txt` (`d2046d28c2c3dcd211ac5145c0bf30e2047ef9dfb306693c8c6e2eccd8b95fa5`). This was used for source build scripts because the repo's source loader requires the Node version pinned by `.nvmrc`.

## 4. Configuration completed

- No `.env`/`.env.example` files found; no database configuration required.
- No application config files overwritten.
- No global npm install performed. `install.sh` was inspected but **not executed** (it targets macOS/Linux and performs global npm install).
- Compiled runtime with Node 24.22.1: `npm run compile` completed (exit 0). `node scripts/generate-skill-metadata.mjs` generated `skills/reverse-engineer-anything/SKILL.md`.
- Verified a real MCP stdio handshake: `initialize` negotiated protocol `2025-11-25` with server `{"name":"rea","version":"7.0.0"}`, and `tools/list` returned 275 tools.
- Ran `rea doctor --json`: Node 24.22.1 and `win32 x64` checks passed; catalog identity reports 275 MCP tools / 218 CLI commands. `healthy` is false because no analysis providers, skill installation, or agent registrations are configured yet.
- Ran `rea setup --dry-run --all-detected --json` only (no changes applied). Plan detected Claude Code, OpenCode, Antigravity, and GitHub Copilot, plus skill installation and backups. Applying it would modify files outside this repository, so it was left for explicit approval.

## 5. Files modified

- `SETUP_REPORT.md` - created (this report).
- No existing source/config files modified.

## 6. Errors discovered and resolved

| Error                                                                                                                                            | Root cause                                                                                                                                                                                          | Fix                                                                                                                                                                                                                           | Verification                                                                                                   |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `npm run build:cached` failed: "This REA source loader requires the Node.js version pinned in .nvmrc..."                                         | Active shell Node was v26.13.1; repo source loader requires Node 24.22.1 (`.nvmrc`) because Node 26 removed `stripTypeScriptTypes` transform mode used by `scripts/lib/verifier-source-loader.mjs`. | Downloaded official Node 24.22.1 Windows x64 zip to temp, verified SHA256, prepended it to PATH for build commands.                                                                                                           | `node --version` reported v24.22.1; build scripts ran under Node 24.                                           |
| `build:cached` failed: "REA Windows native controls are unavailable: Missing packaged Windows native file native/windows/build/manifest.json..." | Source checkout lacks Windows native addon artifacts; `scripts/run-exclusive.mjs` requires them on Windows for artifact-lock ownership. CONTRIBUTING notes this is expected in source checkouts.    | Bypassed `run-exclusive` by running `npm run compile` and `node scripts/generate-skill-metadata.mjs` directly after the deps check. Did not build the native addon (requires Linux/MinGW-w64 per `native/windows/README.md`). | `dist/` and `skills/` generated; CLI version/help and MCP stdio handshake verified.                            |
| `node scripts/rea.mjs --version/--help` initially reported compiled runtime missing after interrupted build.                                     | Earlier turbo/build runs were interrupted/timed out before producing required runtime files (`dist/cli-runtime/*`, `dist/mcp/main.js`).                                                             | Re-ran full `npm run compile` to completion (exit 0) and regenerated skills.                                                                                                                                                  | Verified: `node scripts/rea.mjs --version` returns `7.0.0`; `node scripts/rea.mjs --help` prints command list. |

## 7. Remaining issues

- **Windows native addon not built**: `native/windows/build/manifest.json` and `rea-windows-x64.node` are absent. Windows workflows/tests that require native controls, including `run-exclusive`-guarded commands, are unavailable from this source checkout until built on Linux/MinGW-w64 per `native/windows/README.md`.
- **Not a git checkout**: no `.git` directory; submodules declared in `.gitmodules` are not initialized/verified. Husky hooks not installed.
- **npm version mismatch**: system npm 10.9.2; repo declares `packageManager: npm@11.21.3`. `npm ci` succeeded with npm 10.9.2.
- **Node version mismatch for default shell**: default Node is v26.13.1; source build/verifier scripts require Node 24.22.1 per `.nvmrc`/source loader. Use Node 24 for source scripts.
- **Full test suite not run**: `npm run check:pr`/full tests are expensive and may require native/provider fixtures not present on this machine. Only smoke CLI/MCP verification was performed.
- **No runtime provider configured**: Native reverse-engineering providers (Hopper/Ghidra/IDA/Kuna) and external tools were not installed/configured; this is expected and requires user-owned licenses/installations.
- **Agent registration/skill not installed**: `rea doctor` reports missing registrations for Antigravity, Claude Code, Copilot CLI, and OpenCode, and a missing installed skill identity. `rea setup --dry-run --all-detected` showed the planned changes; setup was not applied because it writes to user config outside the repo. Run `rea setup` (review the printed plan first) to apply.
- **Background compile log warning**: rolldown reported an ineffective dynamic import warning during bundling; compile exited 0 and smoke tests passed, but this should be considered a build warning.

## 8. Security observations

- **Inspected before execution**: reviewed `install.sh`, `scripts/prepare.mjs`, `scripts/prepack.mjs`, `scripts/rea.mjs`, `package.json`, and dependency-install checks before running commands.
- **Did not run `install.sh`**: it is a bash installer that resolves latest GitHub release and performs `npm install --global rea-agents@<version>`; not appropriate for this Windows source-audit/setup flow.
- **No hardcoded credentials found** in inspected source paths; grep hits for `SECRET/TOKEN/PASSWORD` were code identifiers/test fixtures, not exposed secrets.
- **No destructive commands run**. No files deleted; no existing config overwritten. No external accounts/authentication used.
- **Supply-chain note**: dependencies were installed from npm lockfile via `npm ci`. The package has many dependencies and optional native packages (e.g., Frida marked optional). A full dependency security audit was not performed.
- **Third-party submodules/tools**: `third_party/` contains upstream projects; submodule contents were not fetched/validated because this is not a git repo.

## 9. Exact commands to start the project

From `C:\Users\brian\Downloads\Compressed\rea-main\rea-main` (PowerShell):

```powershell
# Use Node 24.x for source scripts (repo .nvmrc pins 24.22.1)
$env:PATH='C:\Users\brian\AppData\Local\Temp\opencode\rea-node-24\node-v24.22.1-win-x64;' + $env:PATH

# CLI help/version
node scripts/rea.mjs --help
node scripts/rea.mjs --version

# MCP server (stdio) - waits for an MCP client on stdin
node scripts/rea.mjs mcp

# MCP server (streamable HTTP) - help lists --host, --port, --allowed-hosts
node scripts/rea.mjs mcp --http --help

# Readiness
node scripts/rea.mjs doctor --json

# Show planned agent/skill changes without applying them
node scripts/rea.mjs setup --dry-run --all-detected
# After reviewing the plan, apply it (writes outside the repo, with backups):
# node scripts/rea.mjs setup --all-detected
```

If rebuilding from a clean state:

```powershell
$env:PATH='C:\Users\brian\AppData\Local\Temp\opencode\rea-node-24\node-v24.22.1-win-x64;' + $env:PATH
npm ci
npm run deps:check
npm run compile
node scripts/generate-skill-metadata.mjs
```

> Note: `npm run build:cached` uses `run-exclusive` which requires Windows native controls in source checkouts; on this Windows source checkout, use the direct compile/skill-generation commands above unless native artifacts are built.

## 10. Localhost URL if applicable

- **Not applicable by default**. REA is a CLI/MCP tool, not a web UI.
- `rea mcp --http` serves the MCP catalog at `/mcp` on `127.0.0.1` by default, using an ephemeral port unless `--port`/`MCP_PORT` is set. The bound URL is logged as one JSON line on stderr.
- VitePress docs can be served locally with `npm run docs:dev` after docs generation prerequisites, but this was not started as part of setup.
