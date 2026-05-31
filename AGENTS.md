# AGENTS.md

Guidance for AI agents working in this repository.

## Project status

**Pa-learning** is a greenfield repository. As of the initial commit on `main`, the tree contains only `README.md`. There is no application source, package manifest, container definition, CI config, or test runner.

A related scaffold branch exists on the remote: `origin/cursor/initialize-project-6cdf` (adds `.editorconfig` and `.gitignore` plus an expanded README). It still has no runnable application.

## Cursor Cloud specific instructions

### Services

| Service | Required | Notes |
|---------|----------|-------|
| *(none)* | — | No dev servers, databases, or background workers are defined in this repo yet. |

### Update script (VM startup)

The registered update script is a no-op (`true`) because there are no dependency manifests to refresh. After adding `package.json`, `requirements.txt`, `pyproject.toml`, `go.mod`, etc., change the update script to the appropriate install command (for example `npm ci` or `pnpm install --frozen-lockfile`).

### Lint, test, build, run

No project-specific commands exist yet. Do not assume Node, Python, or Docker workflows until manifests and README sections are added.

When a stack is chosen, document commands here and in `README.md`, for example:

- **Install:** `npm install` / `pip install -r requirements.txt`
- **Dev:** `npm run dev`
- **Lint:** `npm run lint`
- **Test:** `npm test`
- **Build:** `npm run build`

### Git hooks

Only default sample hooks exist under `.git/hooks/*.sample`. No Husky, pre-commit, or lint-staged configuration is present.

### VM toolchain (available without repo setup)

The Cloud Agent VM typically provides Git, Node.js (via nvm), npm/pnpm/yarn, and Python 3. Use `which node python3 git` to confirm versions in a new session.

### Hello-world / E2E verification

Until an application is added, “environment working” means:

1. Repository clones and `git status` is clean on `main`.
2. Expected files are present (`README.md` on `main`).
3. Any new install/lint/test commands added in a PR actually run successfully.

Once a web or API app exists, extend this section with the URL, port, and a minimal user flow (for example sign-in and one core action).
