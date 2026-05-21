# CLAUDE.md

Guidance for AI assistants (and humans) working in this repository.

## Repository status

This is currently a near-empty repository. There is no application code, build
system, package manifest, test suite, or dependency configuration yet. As the
project grows, this file should be updated to document the real structure and
workflows. Keep it accurate — remove this notice once actual code lands.

## Current contents

- `README.md` — project title placeholder (`TEST`).
- `VV` — a small text file with placeholder content.
- `CLAUDE.md` — this file.

## Git workflow

- Default/integration branch: `main`.
- Do work on a dedicated feature branch, not directly on `main`.
- Open a pull request into `main`; history shows changes merge via PRs
  (e.g. PR #1 from a feature branch).
- Write clear, descriptive commit messages in the imperative mood
  (e.g. "Add X", "Fix Y"), matching the existing history.
- Do not create a pull request unless explicitly asked.

## Conventions for AI assistants

- Don't invent structure that doesn't exist. When asked to add code, place it
  sensibly and update this file to describe what was added (build/run/test
  commands, directory layout, key conventions).
- Prefer editing existing files over creating new ones unless a new file is
  clearly warranted.
- Keep this document in sync with the actual state of the repository on every
  meaningful change.

## When real code is added, document here

Fill these in as they become real:

- **Setup**: how to install dependencies.
- **Build**: how to build the project.
- **Run**: how to start the app locally.
- **Test**: how to run the test suite and a single test.
- **Lint/format**: tooling and commands.
- **Architecture**: top-level layout and how the pieces fit together.
