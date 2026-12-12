# Workflow Script Runner

> Run an existing business script against its contract: pre-check the inputs, execute, then report exactly what happened.

An Agent Skill that does one thing: **run scripts that already exist**. It does not write code, patch scripts, or invent business rules mid-run.

---

## The problem

Writing the script is only half the job. Running it still goes wrong:

- Badly assembled arguments, paths with spaces, commands split by the shell;
- Starting before the input is ready, then failing halfway;
- No clarity on whether this run is read-only or overwrites something important;
- On failure, all you get is "it errored" — no step, no cause, no next action.

This skill fixes the run to four steps, each with an explicit stop condition.

## Workflow

```text
Read the contract → Check inputs and impact → Execute safely → Report results
```

1. **Read the contract** — a given path is read directly; a business-only description is looked up in the workspace index (e.g. `config/scripts.json`); otherwise use the script's `--help` / argument declarations. If zero or several candidates match, stop and ask.
2. **Check inputs** — required arguments, input files/directories, credentials, output locations, external services. Call `--check` / `--preflight` first when available. Ask for everything missing in one go.
3. **Build arguments** — argument arrays or safe quoting, never shell string concatenation; only parameters declared by the contract.
4. **Execute** — once, in the directory the contract specifies. Record exit code, output summary, and log path. Non-zero is never reported as success: no automatic retry, no patching the script, no installing dependencies.
5. **Report** — sanitized command, exit code, status, artifact paths, backup path, log path, failure cause and next step.

## Safety rules

Run according to the script's risk policy instead of defaulting to a dry run:

| Action | Handling |
|---|---|
| Reading, computing, creating new files | Execute |
| Modifying ordinary files | Confirm the script backs up first |
| Overwriting important files, deleting, bulk changes, external writes | Confirm the exact target, scope, and recovery path |
| Unclear authorization, behavior differs from contract, backup failed | Stop and ask |

- Passwords are entered locally by the user; never pasted in chat, echoed, or logged.
- A "no" at a `confirm` step pauses the run; later writes do not proceed, and resuming may not skip confirmation steps.
- `--yes` is only for explicitly authorized unattended runs.

## Relation to workflow-script-builder

| | Responsibility |
|---|---|
| **[workflow-script-builder](https://github.com/Jenkin-z/workflow-script-builder)** | Clarify requirements; create or refactor the script project |
| **workflow-script-runner** (this repo) | Run an existing script against its contract |

If the user is still describing what they have, what they want, and how the process should work, this skill stops and hands off to the builder. It never designs while running.

## Install

```bash
git clone https://github.com/Jenkin-z/workflow-script-runner.git \
  ~/.config/opencode/skills/workflow-script-runner
```

Other agents: use their equivalent skills/rules directory and keep `SKILL.md` at the root of the folder.

## Usage

```text
Run last week's quote comparison script — inputs are in ~/Downloads/quotes/2026-12.
```

The skill reads the script contract and `--check` output, confirms input and output locations, runs it once, and reports the exit code, artifacts, and log location.

## Layout

```text
workflow-script-runner/
└── SKILL.md    # Run contract: locate, pre-check, arguments, execute, report
```

## License

MIT
