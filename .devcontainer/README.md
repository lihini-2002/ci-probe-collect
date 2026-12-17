# Dev container configs for Codespaces collection

These configs let us collect probe traces from **legitimate, containerized
developer environments** (GitHub Codespaces / dev containers) — the overlap
case with analysis sandboxes.

Two base images to pick from when creating a Codespace:

- **probe-javascript-node (Debian)** — `mcr.microsoft.com/devcontainers/javascript-node:22`,
  Node preinstalled, default user `node`.
- **probe-ubuntu-node (Ubuntu + node feature)** — `mcr.microsoft.com/devcontainers/base:ubuntu`
  with Node 22 added via the devcontainers Node feature, default user `vscode`.

## How to collect

1. On the repo, **Code → Codespaces → New with options…**
2. Under **Dev container configuration**, pick one of the two above.
3. When the Codespace opens, run in the terminal:
   ```
   npm run collect
   ```
4. Download the generated `env-probe-trace.tgz` (right-click it in the Explorer
   → Download), then delete the Codespace.

The trace output (`trace/`, `env-probe-trace.tgz`) is git-ignored.
