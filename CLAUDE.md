# Instructions for Claude Code

## Project context

Embedrive is an open-source "embeddable drive": a self-hosted file manager that developers plug into their own software.
This repo, `Embedrive/embedrive-core`, is the **core .NET library** (NuGet package `Embedrive.Core`).

Key decisions already made. Follow them:

- **Language:** C# on .NET 10. No web dependencies in the core library.
- **Scope of the core:** file and folder operations only. **No authentication, permissions or quotas in this repo**: those belong to the future `embedrive-api` app.
- **Storage:** local disk first. S3 and Azure come after v0.1.0, behind the same `IFileStorage` interface. They must be developed and tested against free local emulators (an S3-compatible server such as SeaweedFS or RustFS, and Azurite for Azure), never a paid cloud account. Don't use MinIO: it's no longer maintained.
- **Safety:** every path goes through `StoragePath` and must stay inside the configured root. Path traversal must be impossible.
- **Style:** async-first, every async method takes a `CancellationToken`, stream files (never load a whole file into memory), nullable reference types enabled.
- **Tests:** xUnit, in `tests/Embedrive.Core.Tests`.
- **Layout:** `src/Embedrive.Core`, `tests/Embedrive.Core.Tests`, `samples/`.
- **License:** MIT.

## Task: create the GitHub plan from ROADMAP.md

When asked to "set up the GitHub plan", "create the milestones and issues" or similar, do this with the `gh` CLI:

1. Check that `gh auth status` works and that the target repo is `Embedrive/embedrive-core`.
2. **Show the plan first** (how many labels, milestones and issues will be created) and wait for confirmation before creating anything.
3. **Labels:** create every label listed at the top of `ROADMAP.md` if it doesn't exist yet:
   `gh label create "<name>" --repo Embedrive/embedrive-core --color <hex> --force`
4. **Milestones:** create one per `## Milestone` heading, **without a due date**, skipping any that already exist:
   `gh api repos/Embedrive/embedrive-core/milestones -f title="<title>" -f description="<one-line goal>"`
   Check existing ones first with `gh api repos/Embedrive/embedrive-core/milestones?state=all`.
5. **Issues:** create one per numbered item, in order, skipping any whose title already exists (check with `gh issue list --repo Embedrive/embedrive-core --state all --limit 200`):
   `gh issue create --repo Embedrive/embedrive-core --title "<title>" --body "<body>" --milestone "<milestone title>" --label "<label1>" --label "<label2>"`
   The body should contain the description from `ROADMAP.md` plus an **Acceptance criteria** checklist (`- [ ] ...`) that you derive from it.
6. Finish with a summary listing what was created and what was skipped.

The commands must be safe to re-run: never create duplicates.

## Working on issues

- Work on one issue at a time, on a branch named `feat/<issue-number>-<short-name>` (or `chore/`, `docs/`, `test/`).
- Reference the issue in commits and close it from the PR (`Closes #<number>`).
- Run `dotnet build` and `dotnet test` before every commit.
