# Repository-specific Copilot instructions

## Current project shape

This repository is currently a minimal workspace for ad-hoc tasks. The root contains:

- `README.md`, which describes the repo as a workspace for ad-hoc tasks
- `test.txt`, which currently contains plain text rather than application code
- `.gitignore`, with basic ignores for `.env`, `node_modules/`, and `.DS_Store`

No package manager manifest, build script, test runner, linter configuration, or additional assistant rule files are present.

## Build, test, and lint commands

There are no configured build, test, or lint commands in the current repository state. Before running project commands, first check whether the repo has gained real tooling such as `package.json`, `pyproject.toml`, `go.mod`, a `Makefile`, or test/lint config files.

If you add the first real toolchain, update this file with:

- the primary build/test/lint commands
- how to run a single targeted test

## Architecture

There is no application architecture yet. Treat the repo as a flat workspace rather than assuming a service, library, CLI, or web app layout.

The only project-level documentation is the short root `README.md`, and the only content file is `test.txt`, so any non-trivial feature work will likely introduce the first real structure. Inspect the current tree before making architectural assumptions.

## Conventions

Keep changes aligned with the repository's current simplicity. Avoid introducing frameworks, directories, or workflow conventions unless the user asks for them or adds the supporting files.

Do not assume a language ecosystem from `.gitignore` entries alone. Even though `node_modules/` is ignored, there is currently no Node.js project configuration in the repo.

When tasks mention building, testing, or linting, verify the relevant config files exist before proposing or running commands.
