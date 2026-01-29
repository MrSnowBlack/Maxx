# GitHub Copilot / AI-agent instructions for this repo 🧭

**Quick summary:** This repository is currently minimal (only `README.md` present). There are no detected build files, test suites, or CI workflows. Default branch is `main` and the dev container uses Ubuntu 24.04.3 LTS.

## Goal for the agent ✅
- Be conservative: when the repo lacks language or build files, ask a clarifying question before adding major new structure or a specific technology stack.
- When asked to implement a feature, propose a short plan (1–3 bullet points) and wait for confirmation.

## First steps an agent should take 🔎
1. Run a quick scan for common manifest/build files: `package.json`, `pyproject.toml`, `go.mod`, `Cargo.toml`, `Dockerfile`, `Makefile`, and files under `.github/workflows`.
2. Inspect `README.md` for any high-level hints or requirements.
3. If no language/build is detected, comment with two concise options (e.g., "Add Node + npm scripts" or "Add Python + poetry") and ask which to proceed with.

## When you add a new project/language 🧩
- Add a brief **README** section that explains how to build/run/test what you added and include the exact commands.
- Add basic CI workflows under `.github/workflows/ci.yml` covering install → build → test for the chosen stack.
- Add a minimal `.gitignore` and a small test suite that verifies the main functionality.
- Use clear, self-contained commits and a short PR description listing the added files and why.

## Commit / PR conventions ✍️
- Base branch: `main` (default). Create a topic branch for changes (suggested pattern: `feat/<short-desc>` or `fix/<short-desc>`).
- PR body should include: what changed, why, how to run locally, and a brief test plan.

## Priorities for maintainability 🔧
- Document every new top-level command in `README.md` (exact terminal commands).
- Keep changes small and reviewable — prefer multiple small PRs over a single large one.
- Add tests with each feature and ensure CI runs them.

## Examples (concrete snippets) 💡
- If adding a Node app, include at least: `package.json` with `scripts: {"start":"node index.js","test":"jest","lint":"eslint ."}` and a `README` snippet showing `npm ci && npm test`.
- If adding Python, include `pyproject.toml`/`requirements.txt`, a `Makefile` with `make test` and a `README` snippet showing the virtualenv and test commands.

## When you are uncertain ❓
- Open an issue instead of making major assumptions. In the issue: propose 2 options, list pros and cons, and include the minimal files needed to try each approach.

---

**If any of this is unclear or you want different defaults (e.g., prefer Node over Python), tell me which choices to make and I will update this file.**
