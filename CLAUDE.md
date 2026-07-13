# CLAUDE.md

Guidance for AI assistants (e.g. Claude Code) working in this repository.

> **Status: starter scaffold.** As of the last update this repository was
> empty — no source files, build config, or history. The sections below are a
> template to fill in once the codebase exists. Replace the _italic
> placeholders_ with real details as they land, and delete this note when the
> document reflects an actual project.

## Project overview

_One or two sentences: what this project is, who uses it, and what problem it
solves._

## Repository structure

_Describe the top-level layout once it exists, e.g.:_

```
.
├── src/        # application source
├── tests/      # test suites
└── ...
```

_List the directories an assistant should know about and what lives in each._

## Development workflow

_Fill in the real commands once tooling is set up. Typical entries:_

- **Install dependencies:** _e.g. `npm install`, `pip install -e .`_
- **Build:** _e.g. `npm run build`_
- **Run locally:** _e.g. `npm start`_
- **Test:** _e.g. `npm test` — note how to run a single test_
- **Lint / format:** _e.g. `npm run lint`, `ruff format`_
- **Type check:** _e.g. `tsc --noEmit`, `mypy`_

Always run the test and lint commands before committing.

## Conventions

_Capture the project's real conventions as they emerge:_

- **Language / runtime:** _versions and tooling_
- **Code style:** _formatter, naming, imports_
- **Commits:** _message format, branching model_
- **Testing:** _framework, where tests live, coverage expectations_

## Notes for AI assistants

- Prefer the project's own scripts and tooling over ad-hoc commands.
- Match the style and patterns of surrounding code.
- Keep this file up to date when structure, workflows, or conventions change.
